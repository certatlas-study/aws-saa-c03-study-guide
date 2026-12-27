# SAA-C03 4-Week Study Roadmap

A practical plan for preparing for the AWS Certified Solutions Architect – Associate (SAA-C03) exam in four weeks. It splits study time roughly by the official domain weights in Exam Guide v1.1 and pairs concept review with hands-on practice and daily spaced repetition.

[Back to README](../README.md) · [Quick-reference tables](quick-reference-tables.md) · [Sample flashcards](sample-flashcards.md)

---

## Before you start

- **Download the official SAA-C03 exam guide** from AWS and use its task statements as your checklist. Tick off each task as you can explain it without notes.
- **Pick a daily time budget.** This plan assumes about **1.5–2 hours per study day**, six days a week, with one lighter review day. If you have more or less time, keep the proportions and stretch or compress the calendar.
- **Set up a free AWS account for labs.** Many services have a free tier or low-cost usage, but always check pricing first, set an **AWS Budget** alert on day one, and delete lab resources when you finish.
- **Set up spaced repetition.** Use any flashcard app that schedules reviews (for example Anki). Review due cards at the **start** of every session, before learning new material. The free [90-card SAA-C03 sample deck on AnkiWeb](https://ankiweb.net/shared/info/821205716) is a ready-made starting point.
- **Keep a miss log.** Write down every concept you get wrong, with the domain. Your final week is built around this log.

### How the time is weighted

| Domain | Weight | Approx. share of the 4 weeks | Main days |
| --- | --- | --- | --- |
| 1. Design Secure Architectures | 30% | ~6 days | Week 1, Days 1–6 |
| 2. Design Resilient Architectures | 26% | ~5 days | Week 2, Days 1–5 |
| 3. Design High-Performing Architectures | 24% | ~5 days | Week 2, Day 6 and Week 3, Days 1–4 |
| 4. Design Cost-Optimized Architectures | 20% | ~4 days | Week 3, Days 5–6 and Week 4, Days 1–2 |
| Mixed review and practice | — | ~4 days | Week 4, Days 3–6, plus weekly review days |

Each week ends with a lighter **review day** for catching up, doing a hands-on checkpoint, and clearing due flashcards.

### Daily session template (about 90–120 minutes)

| Block | Time | What to do |
| --- | --- | --- |
| 1. Spaced review | 15–25 min | Review all due flashcards. Say the answer before revealing it. |
| 2. Concept study | 35–50 min | Read or watch the day's topics; take short notes in your own words, focusing on when to choose each service. |
| 3. Hands-on lab | 20–30 min | Build the day's small lab in the AWS console or CLI, then delete the resources. |
| 4. Active recall | 15–20 min | Close your notes and write or explain what you learned. Use the [sample flashcards](sample-flashcards.md) for that domain. |
| 5. New cards and miss log | 10 min | Add cards for anything you could not recall; update your miss log. |

---

## Week 1 · Secure architectures (Domain 1, 30%)

| Day | Focus | Study tasks | Hands-on lab | Recall practice |
| --- | --- | --- | --- | --- |
| 1 | Task 1.1: IAM basics | Root user hygiene and MFA; users, groups, and roles; identity-based vs. resource-based policies; STS temporary credentials; IMDSv2 | Create an IAM role for EC2 with read-only S3 access, launch a small instance with it, and list a bucket without any access keys | Prompt 1 |
| 2 | Task 1.1: policy evaluation and multi-account governance | Implicit and explicit deny; SCPs and permissions boundaries; AWS Organizations and Control Tower; IAM Access Analyzer | Write a policy with an explicit deny and test it with the IAM Policy Simulator | — |
| 3 | Task 1.1: federation and cross-account access | IAM Identity Center; Amazon Cognito user pools and identity pools; cross-account roles and external ID; AWS RAM; S3 bucket policies, access points, and presigned URLs | Create a presigned URL for a private S3 object and open it in a browser before it expires | Prompt 3 |
| 4 | Task 1.2: VPC security | Public, private, and isolated subnets; security groups vs. network ACLs; security group chaining; VPC Flow Logs; Systems Manager Session Manager | Build a VPC with public and private subnets; allow the database security group to accept traffic only from the app security group | Prompt 2 |
| 5 | Task 1.2: edge protection, secrets, and detection | AWS WAF, Shield, Network Firewall, and Firewall Manager; Secrets Manager vs. Parameter Store; GuardDuty, Inspector, Security Hub, CloudTrail, and AWS Config | Store a parameter as a SecureString in Parameter Store; create a CloudTrail trail to S3 | — |
| 6 | Task 1.3: data security | KMS key types and envelope encryption; S3 encryption options and Bucket Keys; CloudHSM; ACM; Macie; S3 Object Lock and Backup Vault Lock | Enable default encryption on an S3 bucket; add a bucket policy that denies requests where `aws:SecureTransport` is false | Prompts 4 and 5 |
| 7 | Review and lab checkpoint | Redo the Domain 1 tables from memory; review your miss log | **Checkpoint:** draw a three-tier VPC (public load balancer, private app tier, isolated database) and label every security control | All Domain 1 cards |

**End-of-week check:** Can you explain why an explicit deny wins, choose between a role and a resource policy for cross-account access, and pick the right S3 encryption option for a compliance requirement?

---

## Week 2 · Resilient architectures, then storage (Domains 2 and 3)

| Day | Focus | Study tasks | Hands-on lab | Recall practice |
| --- | --- | --- | --- | --- |
| 1 | Task 2.1: decoupling | SQS Standard vs. FIFO; visibility timeout, long polling, and dead-letter queues; SNS fan-out; EventBridge rules; Amazon MQ; Step Functions | Create an SQS queue with a dead-letter queue, send a message, and watch what happens when it is received but not deleted | Prompt 6 |
| 2 | Task 2.2: high availability and scaling | Multi-AZ design; stateless applications and external session state; Auto Scaling policies, warm pools, and lifecycle hooks; NAT gateway per AZ | Create a launch template and an Auto Scaling group across two AZs behind a load balancer | — |
| 3 | Task 2.2: load balancing and DNS | ALB vs. NLB vs. GWLB; the eight Route 53 routing policies; alias vs. CNAME records; Route 53 health checks | Create an ALB with two path-based listener rules; create a Route 53 alias record if you have a hosted zone | Prompt 8 |
| 4 | Task 2.2: resilient databases | RDS Multi-AZ vs. read replicas; Aurora high availability and Global Database; RDS Proxy; backups, snapshots, and point-in-time recovery | Compare the Multi-AZ and read replica options shown when creating an RDS database (delete it afterward to avoid charges) | Prompt 7 |
| 5 | Task 2.2: replication and disaster recovery | S3 CRR and SRR; AWS Backup; the four disaster recovery strategies; RTO vs. RPO | Enable versioning on two buckets and set up a replication rule between them | Prompt 9 |
| 6 | Task 3.1: high-performing storage | S3 storage classes and performance features; EBS volume types and instance store; EFS vs. the FSx family; Storage Gateway, DataSync, and Transfer Family | Create a gp3 volume and modify its IOPS; create a lifecycle rule on a test bucket | Prompts 10 and 11 |
| 7 | Review and lab checkpoint | Redo the Domain 2 tables and the storage tables from memory; review your miss log | **Checkpoint:** sketch a highly available web application across two AZs, naming the load balancer, scaling, database, and session-state choices | All Domain 2 cards |

**End-of-week check:** Can you choose between SQS, SNS, and EventBridge for a decoupling scenario, and explain when Multi-AZ and when read replicas are the right answer?

---

## Week 3 · High-performing architectures, then cost (Domains 3 and 4)

| Day | Focus | Study tasks | Hands-on lab | Recall practice |
| --- | --- | --- | --- | --- |
| 1 | Task 3.2: compute | EC2 instance families; placement groups; ENA vs. EFA; Lambda limits and concurrency; containers on ECS, EKS, and Fargate; AWS Batch | Create a simple Lambda function and change its memory setting; note how execution time changes | — |
| 2 | Task 3.3: databases | Choosing between RDS, Aurora, DynamoDB, ElastiCache, Redshift, and Athena; DAX; DynamoDB indexes, streams, and TTL; caching strategies | Create a DynamoDB table, add a global secondary index, and query it | Prompt 12 |
| 3 | Task 3.4: networking | CloudFront vs. Global Accelerator; VPC peering, Transit Gateway, and PrivateLink; gateway vs. interface endpoints; Direct Connect vs. Site-to-Site VPN | Create an S3 gateway endpoint and check that the route appears in the route table | — |
| 4 | Task 3.5: data ingestion and analytics | Kinesis Data Streams, Amazon Data Firehose, and Amazon MSK; AWS Glue, Athena, EMR, and Lake Formation | Upload a small CSV file to S3 and query it with Athena | All Domain 3 cards |
| 5 | Tasks 4.1 and 4.2: cost-optimized storage and compute | S3 lifecycle rules vs. Intelligent-Tiering; minimum storage durations; gp2 to gp3; EFS lifecycle; Savings Plans vs. Reserved Instances vs. Spot; Graviton; Compute Optimizer | Add lifecycle rules that transition and expire objects; look at Savings Plans recommendations in the Billing console | Prompt 15 |
| 6 | Tasks 4.3 and 4.4: cost-optimized databases and networking | DynamoDB on-demand vs. provisioned; Aurora Serverless v2; RDS Reserved Instances; NAT gateway vs. VPC endpoints; data transfer costs; Athena and CloudWatch Logs savings | Create an AWS Budget with an alert threshold | Prompts 13 and 14 |
| 7 | Review and lab checkpoint | Redo the Domain 3 and Domain 4 tables from memory; review your miss log | **Checkpoint:** take one architecture you sketched earlier and list three changes that would lower its cost without reducing availability | All Domain 3 and 4 cards |

**End-of-week check:** Can you pick the right database for a given data model, and explain why a gateway endpoint is usually the answer when private instances access S3?

---

## Week 4 · Finish cost optimization, then mixed review (Domain 4 and all domains)

| Day | Focus | Study tasks | Hands-on lab | Recall practice |
| --- | --- | --- | --- | --- |
| 1 | Domain 4: cost scenarios | Revisit cost levers across storage, compute, databases, and networking; practice spotting the "most cost-effective" constraint in scenarios | Review Cost Explorer and identify your own lab spending by service | Prompts 13–15 |
| 2 | Domain 4: cost tools and review | Cost Explorer, AWS Budgets, Cost Anomaly Detection, Cost and Usage Report, Trusted Advisor, Compute Optimizer; clean up all remaining lab resources | Delete unused volumes, snapshots, load balancers, and Elastic IP addresses from your labs | All Domain 4 cards |
| 3 | Mixed review: Domain 1 | Work through your miss log for Domain 1; redo the IAM, VPC security, and encryption tables from memory | — | All Domain 1 cards |
| 4 | Mixed review: Domains 2 and 3 | Work through your miss log for Domains 2 and 3; practice explaining service choices in scenarios out loud | — | All Domain 2 and 3 cards |
| 5 | Mixed review: all domains | Redo every comparison table from memory; review confusable pairs | — | All 15 prompts |
| 6 | Full practice and final check | Take a timed practice test from a reputable source under exam conditions (65 questions in 130 minutes); tag every miss by domain; review the official exam guide checklist for gaps | — | All due cards |
| 7 | Light review | Skim the [quick-reference tables](quick-reference-tables.md), review remaining misses, and rest before exam day | — | Light review only |

**End-of-week check:** Every task statement in the official exam guide is ticked, and your miss log contains only items you have since re-answered correctly.

---

## Spaced repetition tips

- **Review every day, even on busy days.** Ten minutes of due cards keeps memories from fading.
- **Make cards that ask one thing.** "Multi-AZ or read replicas: which one gives automatic failover?" is better than "Explain RDS availability."
- **Write cards for contrasts.** Most confusion comes from similar services, so make cards that force you to choose between them.
- **Include the constraint.** Add the deciding phrase to scenario cards, such as "lowest cost", "least operational overhead", or "lowest latency".
- **Turn misses into cards.** Every item in your miss log should become a card or a short note you revisit.
- **Don't just recognize answers.** If you can only pick the right answer from options, practice recalling it with no options.

---

## Free practice resources

- [Interactive SAA-C03 study hub](https://certatlas.apps.grok.bot/aws-saa-c03.html): free sample flashcards and decision tables in your browser
- [90 free SAA-C03 cards on AnkiWeb](https://ankiweb.net/shared/info/821205716)
- [Free sample on Gumroad](https://certatlas.gumroad.com/l/saa-c03-sample): 8-page PDF visual quick atlas, 90 Anki cards, and CSV ($0+, pay what you want)

---

*Unofficial study aid. Not affiliated with, sponsored by, or endorsed by Amazon Web Services, Inc. "AWS", "Amazon Web Services", and "AWS Certified" are trademarks of Amazon.com, Inc. or its affiliates. Original study content only; no exam dumps or recalled exam questions, and no guarantee of passing.*
