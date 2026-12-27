# SAA-C03 Quick-Reference Tables

Scannable comparison tables for the AWS Certified Solutions Architect – Associate (SAA-C03) exam, aligned to the official Exam Guide v1.1 (October 29, 2026). Use them for review, not as a substitute for the official exam guide or AWS documentation. Task numbers are given where they help you find the topic in the exam guide.

[Back to README](../README.md) · [Sample flashcards](sample-flashcards.md) · [4-week roadmap](study-roadmap-4-weeks.md)

---

## 1. Amazon S3 storage classes (Tasks 3.1 and 4.1)

All S3 storage classes are designed for 99.999999999% (11 nines) durability across their designated Availability Zones.

| Storage class | Availability Zones | Minimum storage duration | Retrieval | Choose it when |
| --- | --- | --- | --- | --- |
| S3 Express One Zone | 1 AZ | None | Single-digit milliseconds | Lowest-latency access for analytics, AI/ML, or HPC (directory buckets) |
| S3 Standard | 3 or more AZs | None | Milliseconds | Frequently accessed data; no retrieval fee |
| S3 Intelligent-Tiering | 3 or more AZs | None | Milliseconds (archive tiers are asynchronous) | Access pattern is unknown or changing; automatic tiering, small per-object monitoring fee, no retrieval fees |
| S3 Standard-IA | 3 or more AZs | 30 days | Milliseconds | Infrequent access that still needs instant retrieval and multi-AZ resilience; per-GB retrieval fee |
| S3 One Zone-IA | 1 AZ | 30 days | Milliseconds | Infrequent, re-creatable or non-critical data; cheaper than Standard-IA, but lost if the AZ is lost |
| S3 Glacier Instant Retrieval | 3 or more AZs | 90 days | Milliseconds | Archive accessed rarely (for example once a quarter) that still needs instant access |
| S3 Glacier Flexible Retrieval | 3 or more AZs | 90 days | Minutes to hours (expedited, standard, or bulk) | Archive accessed about once a year; restore required before reading |
| S3 Glacier Deep Archive | 3 or more AZs | 180 days | Hours (standard about 12 hours, bulk up to 48 hours) | Lowest-cost long-term retention, such as 7–10 year compliance archives |

### S3 cost traps to remember

| Trap | What happens | Better choice |
| --- | --- | --- |
| Moving objects to IA before 30 days | Objects must stay in S3 Standard for at least 30 days before a lifecycle transition to Standard-IA or One Zone-IA | Keep short-lived data in S3 Standard |
| Early deletion | Deleting or transitioning an object before its minimum storage duration still bills the minimum | Match the class to how long data is kept |
| Tiny objects | Objects smaller than 128 KB are not auto-tiered by Intelligent-Tiering, and IA classes bill a 128 KB minimum per object | Aggregate small files (for example with Amazon Data Firehose) before archiving |
| Abandoned multipart uploads | Incomplete parts stay in the bucket and keep incurring storage charges | Add a lifecycle rule to abort incomplete multipart uploads |
| Old versions | With versioning on, noncurrent versions accumulate | Add lifecycle rules to transition or expire noncurrent versions |
| Predictable vs. unknown access | Lifecycle rules suit known schedules; Intelligent-Tiering suits changing patterns | Pick based on whether the access pattern is known |

### S3 performance tips

- **Multipart upload:** recommended for objects over 100 MB and required for objects over 5 GB (maximum object size 5 TB).
- **Byte-range fetches:** download large objects in parallel ranges.
- **S3 Transfer Acceleration:** speeds up long-distance uploads and downloads by routing through CloudFront edge locations.
- **Request rate:** S3 scales request rates per prefix, so spreading keys across prefixes increases aggregate throughput.

---

## 2. Amazon EBS volume types and instance store (Tasks 3.1 and 4.1)

| Volume type | Media | Max IOPS | Max throughput | Boot volume? | Choose it when |
| --- | --- | --- | --- | --- | --- |
| gp3 (General Purpose SSD) | SSD | 16,000 | 1,000 MB/s | Yes | Default choice; 3,000 IOPS and 125 MB/s included, and IOPS and throughput scale independently of size |
| gp2 (legacy General Purpose SSD) | SSD | 16,000 | 250 MB/s | Yes | Legacy volumes; IOPS scale with size. Migrating to gp3 usually lowers cost |
| io2 Block Express | Provisioned IOPS SSD | 256,000 | 4,000 MB/s | Yes | Mission-critical databases needing more than 16,000 IOPS, sub-millisecond latency, or Multi-Attach |
| io1 / io2 | Provisioned IOPS SSD | 64,000 | 1,000 MB/s | Yes | Sustained high-IOPS databases; io2 has higher durability than io1 |
| st1 (Throughput Optimized HDD) | HDD | 500 | 500 MB/s | No | Large sequential workloads: log processing, big data, streaming |
| sc1 (Cold HDD) | HDD | 250 | 250 MB/s | No | Lowest-cost EBS for infrequently accessed sequential data |
| EC2 instance store | Local NVMe | Very high | Very high | Depends on AMI | Temporary scratch, buffers, or caches only |

### EBS facts that decide answers

- **AZ scope:** an EBS volume lives in one Availability Zone. To move it, create a snapshot, copy it if needed, and create a new volume in the target AZ.
- **Elastic Volumes:** you can increase size, change type, or adjust IOPS on a live volume, but you cannot shrink it.
- **Snapshots:** stored in Amazon S3 and incremental. Volumes restored from snapshots load blocks lazily on first read; Fast Snapshot Restore removes that initialization delay.
- **Multi-Attach:** only io1 and io2 volumes, attached to instances in the same AZ, and it needs a cluster-aware file system.
- **Instance store persistence:** data survives a reboot, but it is lost when the instance is stopped, hibernated, or terminated, or if the host fails.
- **Encryption:** enable EBS encryption by default per Region. To encrypt an existing unencrypted volume, snapshot it, copy the snapshot with encryption, and create a new volume from the copy.

---

## 3. Shared file storage: EFS vs. the FSx family (Task 3.1)

| Service | Protocol | Best fit | Watch out |
| --- | --- | --- | --- |
| Amazon EFS | NFS (Linux) | Shared Linux file system across EC2, containers, and Lambda; elastic scaling; Standard (multi-AZ) or One Zone | Not for Windows SMB clients |
| Amazon FSx for Windows File Server | SMB | Windows workloads, Active Directory integration, Windows ACLs, DFS | Choose when the scenario names Windows or SMB |
| Amazon FSx for Lustre | Lustre (POSIX) | HPC, machine learning, and media processing; can link to an S3 bucket | Scratch file systems are temporary and not replicated |
| Amazon FSx for NetApp ONTAP | NFS, SMB, iSCSI | Multi-protocol access and migrations from NetApp | More features than a simple shared folder needs |
| Amazon FSx for OpenZFS | NFS | Low-latency Linux workloads and migrations from ZFS file servers | Linux-focused |

**Hybrid access:** Storage Gateway gives on-premises applications ongoing, low-latency cached access to AWS storage. AWS DataSync is for fast bulk or scheduled transfers. AWS Transfer Family provides managed SFTP, FTPS, FTP, and AS2 endpoints backed by S3 or EFS.

---

## 4. Databases: RDS vs. Aurora vs. DynamoDB vs. ElastiCache (Tasks 2.2, 3.3, and 4.3)

| Need | Start with | Why |
| --- | --- | --- |
| Relational database on a specific engine (MySQL, PostgreSQL, MariaDB, Oracle, SQL Server) | Amazon RDS | Managed relational database with Multi-AZ options and read replicas |
| Relational, MySQL- or PostgreSQL-compatible, with higher performance, fast failover, or global reach | Amazon Aurora | Storage replicated 6 ways across 3 AZs; up to 15 replicas; Aurora Global Database for cross-Region reads and disaster recovery |
| Relational with intermittent or unpredictable traffic | Amazon Aurora Serverless v2 | Scales capacity automatically and can pause when idle |
| Key-value or document data at any scale, single-digit millisecond latency | Amazon DynamoDB | Serverless NoSQL; Global Tables for multi-Region, multi-active writes |
| Microsecond reads on DynamoDB with minimal code change | DynamoDB Accelerator (DAX) | In-memory cache compatible with the DynamoDB API |
| Sub-millisecond cache, session store, leaderboards, pub/sub | Amazon ElastiCache (Valkey, Redis OSS, or Memcached) | In-memory data store in front of databases or for shared state |
| Analytics and data warehousing (OLAP) | Amazon Redshift | Columnar, massively parallel warehouse; Redshift Spectrum queries data in S3 |
| Ad hoc SQL on data in S3 | Amazon Athena | Serverless; pay per data scanned, so use Parquet and partitions |

### High availability vs. read scaling

| Option | Replication | Standby readable? | Main purpose |
| --- | --- | --- | --- |
| RDS Multi-AZ DB instance | Synchronous to one standby in another AZ | No | Automatic failover for high availability |
| RDS Multi-AZ DB cluster | Synchronous to two readable standbys across 3 AZs | Yes | Faster failover plus readable standbys |
| RDS read replicas | Asynchronous | Yes (read-only) | Offload read traffic; can be cross-Region; promotion is manual |
| Amazon Aurora | 6 copies across 3 AZs | Up to 15 replicas | High availability, read scaling, and self-healing storage |
| Amazon RDS Proxy | Connection pooling | — | Protects RDS or Aurora from connection storms, for example from Lambda; reduces failover impact |

**Rule of thumb:** Multi-AZ is for availability; read replicas are for scaling reads. A read replica is not an automatic failover target unless you promote it.

---

## 5. Load balancers: ALB vs. NLB vs. GWLB (Task 2.2)

| Feature | Application Load Balancer | Network Load Balancer | Gateway Load Balancer |
| --- | --- | --- | --- |
| OSI layer | Layer 7 (HTTP, HTTPS, gRPC, WebSocket) | Layer 4 (TCP, UDP, TLS) | Layer 3 gateway plus Layer 4 load balancing |
| Routing | Path, host, header, query string, and HTTP method | Flow-based on protocol, port, and addresses | Sends traffic transparently through appliances |
| Static IP | No (DNS name only) | Yes, one static IP or Elastic IP per AZ | — |
| Client source IP | In the `X-Forwarded-For` header | Preserved natively | Preserved (transparent) |
| AWS WAF | Supported | Not supported | Not supported |
| Targets | EC2, IP addresses, Lambda, containers | EC2, IP addresses, an ALB | Third-party virtual appliances |
| Choose it when | Web applications need content-based routing, WAF, or user authentication | Extreme performance, static IPs, UDP, or PrivateLink endpoint services | Inline firewalls, intrusion detection, or deep packet inspection appliances |

**Static IP plus Layer 7 features:** put an NLB (or AWS Global Accelerator) in front of an ALB.

---

## 6. VPC and hybrid connectivity options (Tasks 3.4 and 4.4)

| Option | Connects | Key properties | Choose it when |
| --- | --- | --- | --- |
| VPC peering | Two VPCs | Not transitive; CIDR ranges must not overlap; no hourly charge | A few VPCs need full private connectivity at lowest cost |
| AWS Transit Gateway | Many VPCs, VPNs, and Direct Connect | Hub-and-spoke with transitive routing; supports inter-Region peering | Many VPCs and on-premises networks need a central hub |
| AWS PrivateLink (interface endpoint) | A VPC to one specific service | One-way (consumer to provider); works with overlapping CIDRs; no internet gateway or peering needed | Exposing or consuming a single service privately, including SaaS |
| Gateway VPC endpoint | A VPC to Amazon S3 or DynamoDB | Route table entry; no hourly or per-GB charge; reachable only from within the VPC | Private EC2 instances access same-Region S3 or DynamoDB without a NAT gateway |
| Interface VPC endpoint | A VPC to many AWS services | Elastic network interface with a private IP; hourly plus per-GB charge; reachable from on-premises over VPN or Direct Connect | Private access to services such as SQS, KMS, or Secrets Manager, or to S3 from on-premises |
| NAT gateway | Private subnets to the internet | Outbound only; hourly plus per-GB processing charge; deploy one per AZ for resilience | Private instances need outbound internet access, such as OS updates or third-party APIs |
| Site-to-Site VPN | On-premises to AWS | IPsec encrypted over the internet; quick to set up | Fast, low-cost, or encrypted backup connectivity |
| AWS Direct Connect | On-premises to AWS | Dedicated private connection; consistent bandwidth and latency; not encrypted by default; takes weeks to provision | High, steady hybrid traffic or lower data transfer costs |

---

## 7. Messaging and streaming: SQS vs. SNS vs. EventBridge vs. Kinesis (Tasks 2.1 and 3.5)

| Service | Pattern | Ordering and delivery | Retention and replay | Choose it when |
| --- | --- | --- | --- | --- |
| Amazon SQS Standard | Queue, pulled by consumers | Best-effort ordering; at-least-once delivery | 1 minute to 14 days (4 days by default) | Decouple components and buffer spikes; consumers must be idempotent |
| Amazon SQS FIFO | Queue, pulled by consumers | Strict ordering; exactly-once processing | Same as Standard | Order matters and duplicates are not acceptable |
| Amazon SNS | Push publish/subscribe, one to many | Standard topics: best effort; FIFO topics available | No storage; messages are pushed to subscribers | Fan out one event to several SQS queues, Lambda functions, email, or SMS |
| Amazon EventBridge | Event bus with content-based rules | Near real-time delivery to targets | Archive and replay supported | Route AWS service, SaaS, or custom events by content; scheduled rules |
| Amazon Kinesis Data Streams | Ordered stream read by many consumers | Ordered per shard | 24 hours by default, up to 365 days; replayable | Real-time processing where several consumers read and replay the same data |
| Amazon Data Firehose | Delivery stream | Near real-time, buffered | No storage or replay | Load streaming data into S3, Redshift, or OpenSearch with minimal operations |
| Amazon MSK | Managed Apache Kafka | Ordered per partition | Configurable retention | Migrate or run existing Kafka applications |
| Amazon MQ | Managed ActiveMQ or RabbitMQ broker | Broker protocols such as JMS, AMQP, and MQTT | Broker-managed | Lift and shift existing applications that use standard broker protocols |

### Patterns worth knowing

- **Fan-out:** publish to SNS (or EventBridge), then subscribe several SQS queues so each consumer processes independently and durably.
- **Load leveling:** put SQS between a spiky front end and workers; scale the worker Auto Scaling group on queue depth per instance.
- **Dead-letter queue:** move messages that fail repeatedly to a DLQ for inspection and later redrive.
- **Visibility timeout:** a received message is hidden from other consumers until the timeout expires; extend it if processing takes longer.
- **Long polling:** reduces empty responses and SQS request costs compared with short polling.
- **Large messages:** store the payload in S3 and send a pointer through SQS.

---

## 8. IAM and KMS security patterns (Domain 1)

### Identity and access

| Situation | Recommended pattern |
| --- | --- |
| An application on EC2 needs to call S3 or DynamoDB | Attach an IAM role through an instance profile; never store access keys on the instance |
| A third party or another account needs temporary access | Cross-account IAM role with `sts:AssumeRole`; add an external ID for third parties to avoid the confused deputy problem |
| Employees need single sign-on across many accounts | IAM Identity Center with permission sets |
| A mobile or web app has many end users | Amazon Cognito (user pools for sign-in, identity pools for temporary AWS credentials) |
| Limit what member accounts can ever do | Service control policies (SCPs) in AWS Organizations; they set a maximum and grant nothing by themselves |
| Let developers create roles without privilege escalation | IAM permissions boundaries |
| Find resources shared outside the account or organization | IAM Access Analyzer |
| Protect instance role credentials from SSRF | Require IMDSv2 |

### Policy evaluation in brief

1. Every request is denied by default (implicit deny).
2. An explicit deny anywhere overrides any allow.
3. SCPs and permissions boundaries limit the maximum permissions; they do not grant permissions.
4. Within one account, an identity-based policy or a resource-based policy can allow access. Cross-account access requires permission on both sides.

### Security groups vs. network ACLs

| Attribute | Security group | Network ACL |
| --- | --- | --- |
| Scope | Network interface or resource | Subnet |
| State | Stateful: return traffic is allowed automatically | Stateless: return traffic must be allowed explicitly, including ephemeral ports |
| Rules | Allow rules only | Allow and deny rules |
| Evaluation | All rules evaluated together | Numbered order, first match wins |
| Typical use | Default workload firewall; reference other security groups as sources | Block a specific IP address or range at the subnet boundary |

### KMS keys and S3 encryption

| Option | Who controls the key | Notes |
| --- | --- | --- |
| AWS owned key | AWS | Not visible in your account; no monthly key charge |
| AWS managed key | AWS, on your behalf | Visible in KMS with a read-only key policy; cannot be shared cross-account |
| Customer managed key | You | Full key policy control, rotation settings, and CloudTrail audit of use; needed for cross-account sharing |
| Multi-Region key | You | Related keys with the same key ID and material in multiple Regions |
| AWS CloudHSM | You, in a single-tenant HSM | For requirements that call for a dedicated hardware security module |

| S3 encryption | Key management | Choose it when |
| --- | --- | --- |
| SSE-S3 | S3 manages keys | Default encryption with no key management |
| SSE-KMS | AWS KMS | You need key policies and an audit trail of key use; enable S3 Bucket Keys to cut KMS requests |
| DSSE-KMS | AWS KMS, two layers | Compliance requires dual-layer server-side encryption |
| SSE-C | You supply the key with each request | You manage keys outside AWS but want S3 to encrypt; HTTPS required |
| Client-side encryption | You encrypt before upload | Data must be encrypted before it reaches S3 |

**Envelope encryption:** KMS directly encrypts data up to 4 KB. For larger data, KMS generates a data key; the application encrypts the data locally and stores the encrypted data key alongside it.

### Secrets and data protection

| Need | Service |
| --- | --- |
| Store database credentials with automatic rotation | AWS Secrets Manager |
| Store configuration or secrets at lowest cost, without built-in rotation | Systems Manager Parameter Store (SecureString for encryption) |
| Discover sensitive data such as personal information in S3 | Amazon Macie |
| Prevent deletion or overwrite, even by the root user | S3 Object Lock in compliance mode (requires versioning) |
| Allow designated users to override retention | S3 Object Lock in governance mode |
| Keep objects locked until a legal matter ends | S3 Object Lock legal hold |
| Make backups immutable across services | AWS Backup Vault Lock |
| Issue and renew public TLS certificates for ALB, NLB, CloudFront, or API Gateway | AWS Certificate Manager (certificates for CloudFront must be in us-east-1) |

---

## 9. Edge, DNS, and disaster recovery (Tasks 2.2 and 3.4)

### CloudFront vs. Global Accelerator

| Attribute | Amazon CloudFront | AWS Global Accelerator |
| --- | --- | --- |
| Protocols | HTTP and HTTPS | TCP and UDP |
| Caching | Yes, at edge locations | No; routes traffic over the AWS network |
| IP addresses | DNS name | Two static anycast IP addresses |
| Choose it when | Cache static or dynamic web content near users and reduce origin load and egress cost | Non-HTTP traffic, static IPs for allow-listing, or fast failover without DNS caching delays |

### Route 53 routing policies

| Policy | Use it for |
| --- | --- |
| Simple | A single resource |
| Weighted | Canary releases, blue/green, or A/B testing |
| Latency-based | Sending users to the Region with the lowest latency |
| Failover | Active-passive disaster recovery |
| Geolocation | Routing by the user's country or continent, for example for content rules |
| Geoproximity | Shifting traffic between Regions by distance with an optional bias |
| IP-based | Routing based on the user's IP range |
| Multivalue answer | Returning several healthy records as simple DNS load distribution |

**Alias vs. CNAME:** use an alias record for the zone apex (for example `example.com`) pointing to AWS resources such as an ALB, CloudFront, or an S3 website endpoint.

### Disaster recovery strategies

| Strategy | What runs in the recovery Region | Relative RTO/RPO | Relative cost |
| --- | --- | --- | --- |
| Backup and restore | Backups only; infrastructure is deployed during recovery | Hours | Lowest |
| Pilot light | Data is replicated and core services are ready; application servers are off until needed | Tens of minutes | Low |
| Warm standby | A scaled-down copy of the full stack is always running | Minutes | Moderate |
| Multi-site active-active | Full production capacity serves users in more than one Region | Near zero | Highest |

**Pilot light vs. warm standby:** in pilot light the application servers are off; in warm standby a smaller version of the whole stack is already running.

---

## 10. Cost optimization levers (Domain 4)

| Area | Lever | Choose it when |
| --- | --- | --- |
| Compute | Compute Savings Plans | Steady usage that may change instance family, Region, or move to Fargate or Lambda |
| Compute | EC2 Instance Savings Plans or Standard Reserved Instances | Steady usage locked to one instance family and Region |
| Compute | Spot Instances | Fault-tolerant, interruptible work such as batch, CI, or stateless workers |
| Compute | On-Demand | Short, unpredictable, or new workloads |
| Compute | Dedicated Hosts | Bring-your-own-license software tied to physical sockets or cores |
| Compute | AWS Graviton | Compatible Linux and container workloads seeking better price-performance |
| Compute | Stop non-production instances outside business hours | Development and test environments |
| Databases | DynamoDB on-demand | Unpredictable or spiky traffic |
| Databases | DynamoDB provisioned with auto scaling | Predictable, steady traffic |
| Databases | RDS Reserved Instances | Steady production databases |
| Networking | S3 or DynamoDB gateway endpoint | Private instances transfer large volumes to S3 or DynamoDB |
| Networking | CloudFront in front of S3 or an ALB | Global users download content; data transfer from AWS to CloudFront is free |
| Networking | Private IP addresses within the same AZ | Instances in the same AZ communicate with each other |
| Analytics | Parquet or ORC plus partitioning in Athena | Repeated queries scan large datasets |
| Logging | CloudWatch Logs retention settings and export to S3 | Logs are kept forever by default |

### Which cost tool answers which question?

| Question | Tool |
| --- | --- |
| Which resources are over-provisioned? | AWS Compute Optimizer |
| Which resources are idle or misconfigured against best practices? | AWS Trusted Advisor |
| What did we spend, and what will we spend next quarter? | AWS Cost Explorer |
| Alert me when spending crosses a threshold | AWS Budgets |
| Why did spending suddenly spike? | AWS Cost Anomaly Detection |
| Give me line-item billing data for custom reports | AWS Cost and Usage Report |

---

*Unofficial study aid. Not affiliated with, sponsored by, or endorsed by Amazon Web Services, Inc. "AWS", "Amazon Web Services", and "AWS Certified" are trademarks of Amazon.com, Inc. or its affiliates. Original study content only; no exam dumps or recalled exam questions, and no guarantee of passing.*
