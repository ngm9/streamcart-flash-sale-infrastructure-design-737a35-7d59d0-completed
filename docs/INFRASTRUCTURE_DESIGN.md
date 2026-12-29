# StreamCart Flash Sale: Infrastructure Design

## 1. Summary

- CloudFront and WAF at the edge, with product images in private S3.
- Two **Nginx EC2** instances in two AZs handle TLS (Certbot) and reverse proxying. There is no ALB.
- The API runs on **ECS Fargate** and scales from 3 to 20 tasks across 3 AZs.
- Aurora PostgreSQL holds the orders; Redis caches reads.
- Email is asynchronous: outbox, SQS, worker, SES.

## 2. Architecture

```mermaid
flowchart TB
    U["Web and mobile users"] --> R53["Route 53"]
    R53 --> CF["CloudFront + WAF rate limit"]
    CF --> S3["S3 product images (private)"]

    subgraph VPC["VPC - 3 Availability Zones"]
        subgraph PUB["Public subnets"]
            N1["Nginx EC2 - AZ a<br/>Certbot TLS, port 443"]
            N2["Nginx EC2 - AZ b<br/>Certbot TLS, port 443"]
        end
        subgraph PRIV["Private subnets"]
            API["ECS Fargate API<br/>3 to 20 tasks, port 8080"]
            REL["Outbox relay"]
            W["Email worker (Fargate)"]
        end
        subgraph ISO["Isolated subnets"]
            RED["ElastiCache Redis Multi-AZ"]
            PX["RDS Proxy"]
            DBW["Aurora writer - AZ a"]
            DBR["Aurora reader - AZ b"]
        end
    end

    CF -->|HTTPS| N1
    CF -->|HTTPS| N2
    N1 --> API
    N2 --> API
    API --> RED
    API --> PX
    PX --> DBW
    DBW -.->|failover| DBR
    REL -->|read outbox| PX
    REL --> SQS["SQS email queue"]
    SQS --> W
    W --> SES["Amazon SES"]
    SQS -->|after 5 failures| DLQ["Dead-letter queue"]
    DLQ --> CW["CloudWatch alarms"]
```

CloudFront finds the Nginx nodes through a health-checked Route 53 record, `origin.example.com`.

## 3. Role of EC2 and Fargate

| | EC2 (Nginx) | Fargate (API and workers) |
|---|---|---|
| Job | TLS, reverse proxy, port mapping | Business logic, checkout, email |
| Count | Fixed: 2, one per AZ | 3 at baseline, 12 in a sale, 20 maximum |
| Disk | EBS gp3, 20 GB | 20 GB ephemeral storage |
| Swap | 2 GB safety net | Not supported |
| Patching | Our team | AWS manages the host |

Nginx does little work per request, so two small nodes are enough. The API does the heavy work, so that is the layer that scales.

## 4. EBS and swap during autoscaling

**Fargate**
- Fargate does not support swap. Each task gets a fixed 1 vCPU and 2 GB. A task that exceeds its memory is stopped and replaced by ECS.
- Tasks are stateless, so scaling out never copies or shares a disk. Images are in S3, orders in Aurora, cached data in Redis and logs in CloudWatch.
- When a task is removed, its temporary disk goes with it and no business data is lost.

**Nginx EC2**
- Each node is in its own Auto Scaling group of size 1. A failed node is replaced from a launch template.
- The replacement gets a new encrypted gp3 volume, creates its swap file and reattaches its Elastic IP at boot.
- Swap absorbs short memory spikes. It is slower than RAM and is not counted as capacity. Alarm if swap use exceeds 20%.

```bash
# EC2 user data: 2 GB swap
fallocate -l 2G /swapfile
chmod 600 /swapfile
mkswap /swapfile
swapon /swapfile
echo '/swapfile none swap sw 0 0' >> /etc/fstab
echo 'vm.swappiness=10' > /etc/sysctl.d/99-swap.conf
sysctl --system
```

## 5. Handling 200+ simultaneous requests

- Peak: 12,000 requests/min = **200 requests/s** (180 reads, 20 writes). Baseline is under 10 requests/s.
- Requests per second is not the same as users. If a user sends one request every 5 seconds, 200 requests/s is about **1,000 active users**.
- In-flight requests = 200 x 0.8 s = **160** at the latency limit, or about 13 per task with 12 tasks.
- Assumption: one task handles 50 requests/s. At 60% utilisation that is 30, so 200 / 30 = 7 tasks. We run **12**, and losing one AZ leaves 8.

| Policy | Setting |
|---|---|
| Scheduled scaling | 12 tasks, 15 minutes before a sale |
| Target tracking | 60% average CPU |
| Limits | Minimum 3, maximum 20 |
| Scale in | Slow cooldown, back to 3 after the sale |
| Email worker | Scales on SQS backlog per task |

Scheduled scaling matters because reactive scaling may lag a five-minute ramp. The 50 requests/s figure must be confirmed by load test.

## 6. How Redis protects the database

Redis is a cache. **Aurora remains the source of truth**, and orders are never stored only in Redis.

1. The API checks Redis for the product.
2. On a hit, it returns the data without touching Aurora.
3. On a miss, it reads Aurora, stores the result with a TTL and returns it.
4. When a product changes, the API updates Aurora and then deletes the cache key.

With an assumed 90% hit rate, 180 reads/s becomes about **18 reads/s** on Aurora, plus 20 writes/s.

- Product TTL: 60 s plus random jitter, so keys do not all expire together.
- A short lock per key lets one request refill a hot product.
- Checkout always verifies stock and price in Aurora, inside a transaction.
- If Redis fails, use a short timeout, fall back to Aurora and limit load.

## 7. Nginx, port mapping and free SSL

| From | To | Port |
|---|---|---|
| Viewer | CloudFront | 443 |
| CloudFront | Nginx | 443 |
| Nginx | Fargate API | 8080 |
| API, relay, worker | RDS Proxy, then Aurora | 5432 |
| API | Redis | 6379 |

Port 8080 is an assumption. Match it to the API port in the repository.

### Certbot

The DNS-01 challenge is used because there are two nodes. With HTTP-01, the validation request could reach the wrong node. DNS-01 also means port 80 can stay closed.

```bash
sudo apt update
sudo apt install -y nginx certbot python3-certbot-dns-route53

sudo certbot certonly --dns-route53 \
  -d origin.example.com \
  --agree-tos -m ops@example.com --non-interactive \
  --deploy-hook "systemctl reload nginx"

sudo certbot renew --dry-run
```

- The EC2 role needs `route53:ListHostedZones`, `route53:GetChange` and `route53:ChangeResourceRecordSets`.
- Let's Encrypt certificates are free. Certbot's timer renews them and the hook reloads Nginx.
- Alarm when a certificate has under 14 days left.
- The public site uses a free ACM certificate on CloudFront. Certbot secures the CloudFront-to-Nginx connection.

### Nginx config

```nginx
# /etc/nginx/conf.d/streamcart.conf
server {
    listen 443 ssl;
    server_name origin.example.com;

    ssl_certificate     /etc/letsencrypt/live/origin.example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/origin.example.com/privkey.pem;
    ssl_protocols TLSv1.2 TLSv1.3;

    # VPC DNS: picks up Fargate tasks as they scale
    resolver 169.254.169.253 valid=10s;
    set $api http://api.streamcart.local:8080;

    location = /healthz {
        access_log off;
        return 200 "ok";
    }

    location / {
        proxy_pass $api;
        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto https;
        proxy_connect_timeout 2s;
        proxy_read_timeout 10s;
        proxy_next_upstream error timeout;
    }
}
```

ECS registers each task in AWS Cloud Map as `api.streamcart.local`. Using a variable in `proxy_pass` makes Nginx look the name up again, so new tasks receive traffic without a reload.

### Trade-off of removing the ALB

| | Nginx on EC2 | ALB |
|---|---|---|
| Control | Full | Limited |
| Certificates | Certbot, our responsibility | ACM, automatic |
| Patching and failover | Our responsibility | Managed |
| Cost | About $35/month for 2 nodes | About $25/month |

Nginx gives routing control and keeps the current team's proxy setup, but adds operational work. Two nodes are required, because one would be a single point of failure.

## 8. Security boundaries

- Nginx accepts 443 only from the CloudFront and Route 53 health-check managed prefix lists.
- The API accepts 8080 only from the Nginx security group.
- RDS Proxy accepts 5432 only from the API, relay and worker. Aurora accepts 5432 only from RDS Proxy.
- Redis accepts 6379 only from the API.
- Database and cache subnets have no internet route.
- Administration uses SSM Session Manager, so there is no bastion and no open SSH port.
- Credentials are in Secrets Manager. S3, EBS, Aurora and SQS are encrypted.

## 9. Email flow

1. The order and an outbox row are saved in **one Aurora transaction**.
2. The customer gets a response immediately.
3. The relay publishes the outbox row to SQS.
4. The worker sends the email through SES.

An SQS or SES outage delays email but does not lose or block an order. SES sending limits must be raised before a sale.

## 10. Failure handling

| Failure | Response |
|---|---|
| Nginx node or its AZ | Route 53 health check removes it; expect roughly 1 minute of partial errors |
| Fargate task | ECS replaces it |
| Aurora writer or its AZ | Reader is promoted, typically in under 60 s. Test this before launch. |
| Data deleted or corrupted | Point-in-time restore: RPO about 5 min, RTO target 1 hour, tested quarterly |
| Duplicate message | Unique key on `order_id + email_type` |
| Duplicate checkout | Idempotency key with a unique constraint |
| Queue backlog | 14-day retention, message-age alarm, scale workers |
| Poison message | DLQ after 5 attempts, alarm, fix and redrive |

Aurora is chosen because a standard RDS Multi-AZ instance typically takes 60 to 120 seconds to fail over.

## 11. Observability

- CloudWatch dashboard: p95 latency, 5xx rate, task count, CPU, Redis hit rate, database connections and queue age.
- Alarms: p95 above 600 ms, 5xx above 1%, any DLQ message, Nginx node down.

## 12. Monthly cost estimate

Assumes us-east-1 and 20 sale hours per month. Approximate; verify in the AWS Pricing Calculator.

| Item | USD |
|---|---|
| Fargate API and workers | 125 |
| Nginx: 2 t4g.small, EBS, public IPs | 35 |
| Aurora Serverless v2, storage, backup | 235 |
| RDS Proxy | 90 |
| Redis, 2 small nodes | 45 |
| 3 NAT gateways | 100 |
| CloudFront, S3, WAF | 55 |
| CloudWatch, SQS, SES | 70 |
| **Total** | **about 755** |

Fargate and Aurora shrink after a sale. NAT, Redis, Nginx and RDS Proxy are mostly fixed.
