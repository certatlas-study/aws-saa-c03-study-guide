# SAA-C03 Sample Flashcards: 15 Active-Recall Prompts

Fifteen original recall prompts for the AWS Certified Solutions Architect – Associate (SAA-C03) exam, spread across all four domains in proportion to their weights. Read the question, answer it in your own words (out loud or on paper), then click **Show answer** to check yourself. Mark any prompt you missed and come back to it the next day.

These are study prompts written for this guide. They are **not** exam questions.

[Back to README](../README.md) · [Quick-reference tables](quick-reference-tables.md) · [4-week roadmap](study-roadmap-4-weeks.md)

---

## Domain 1 · Design Secure Architectures (30%)

### 1. Credentials for an application on EC2

A reporting application running on Amazon EC2 needs to read objects from an S3 bucket. The team currently stores an IAM user's access keys in a configuration file on the instance. What is the more secure design?

<details>
<summary>Show answer</summary>

Create an **IAM role** with least-privilege permissions to the bucket and attach it to the instance through an **instance profile**. The AWS SDK then retrieves short-lived, automatically rotated credentials from the instance metadata service, so no long-lived keys are stored on the server.

To harden this further, require **IMDSv2**, which uses session tokens and reduces the risk of credentials being stolen through server-side request forgery.

</details>

### 2. Security groups vs. network ACLs

How do security groups and network ACLs differ, and which one would you use to block traffic from one specific malicious IP address?

<details>
<summary>Show answer</summary>

- **Security groups** work at the network interface level, are **stateful** (return traffic is allowed automatically), support **allow rules only**, and evaluate all rules together.
- **Network ACLs** work at the **subnet** level, are **stateless** (return traffic, including ephemeral ports, must be allowed explicitly), support **allow and deny** rules, and are evaluated in numbered order until the first match.

To block one specific IP address, add a **deny rule to the network ACL** with a lower rule number than the allow rules. A security group cannot express a deny.

</details>

### 3. Cross-account access for a vendor

A third-party auditing company needs temporary, read-only access to resources in your AWS account. Which approach follows AWS best practice, and what extra protection should you add?

<details>
<summary>Show answer</summary>

Create a **cross-account IAM role** in your account with read-only permissions, and a trust policy that allows the vendor's account to call `sts:AssumeRole`. The vendor receives temporary credentials instead of permanent ones.

Add an **external ID** condition to the trust policy. This protects against the **confused deputy** problem, where a third party could be tricked into using its access on behalf of someone else.

</details>

### 4. Audit trail for encryption keys

A compliance team requires that data in S3 be encrypted with keys whose use is logged, and whose access policy the team controls. Which S3 encryption option fits, and what can reduce KMS request costs at high volume?

<details>
<summary>Show answer</summary>

Use **SSE-KMS** with a **customer managed key**. Key usage is recorded in AWS CloudTrail, and the key policy lets you control who can use or manage the key. SSE-S3 does not give you this level of control or key-use auditing.

At high request rates, enable **S3 Bucket Keys**. S3 uses a bucket-level key derived from KMS, which reduces calls to KMS and can lower KMS request costs by up to 99%.

</details>

### 5. Protecting records from deletion

A financial firm must keep records in S3 for seven years, and no user, including the root user, may delete or overwrite them during that time. Which control meets this requirement?

<details>
<summary>Show answer</summary>

Enable **S3 Versioning** and **S3 Object Lock in compliance mode** with a seven-year retention period. In compliance mode, the retention cannot be shortened or removed, and protected object versions cannot be deleted or overwritten by anyone, including the root user.

**Governance mode** is different: users with the `s3:BypassGovernanceRetention` permission can override it. A **legal hold** has no expiry date and stays until it is removed.

</details>

---

## Domain 2 · Design Resilient Architectures (26%)

### 6. Processing orders in sequence

An order-processing system must handle messages in the exact order they were sent, and each message must be processed only once. Which messaging option fits?

<details>
<summary>Show answer</summary>

**Amazon SQS FIFO queues.** They preserve strict first-in, first-out ordering within a message group and provide exactly-once processing through a deduplication window.

**SQS Standard** queues offer best-effort ordering and at-least-once delivery, so duplicates and out-of-order messages are possible.

</details>

### 7. Multi-AZ vs. read replicas

A production Amazon RDS for PostgreSQL database must fail over automatically if an Availability Zone fails. A separate reporting workload is slowing down the main application. Which features address each need?

<details>
<summary>Show answer</summary>

- **Automatic failover:** an **RDS Multi-AZ** deployment keeps a synchronous standby in another AZ and fails over automatically. In a Multi-AZ DB instance deployment, the standby does not serve read traffic.
- **Reporting load:** add one or more **read replicas**, which use asynchronous replication and serve read-only queries, and point the reporting workload at them.

Multi-AZ is for availability; read replicas are for scaling reads.

</details>

### 8. Static IP addresses with path-based routing

A partner's firewall can allow-list only fixed IP addresses. Your web application also needs path-based routing and AWS WAF. How can you meet both requirements?

<details>
<summary>Show answer</summary>

Use a **Network Load Balancer**, which provides a static IP address per Availability Zone, with the **Application Load Balancer as its target**. The ALB provides path-based routing and supports AWS WAF.

**AWS Global Accelerator** in front of the ALB is another way to provide static anycast IP addresses with Layer 7 features behind them. An ALB alone has a DNS name but no static IP addresses.

</details>

### 9. Pilot light vs. warm standby

What is the difference between the pilot light and warm standby disaster recovery strategies?

<details>
<summary>Show answer</summary>

- **Pilot light:** the data layer is replicated and running in the recovery Region, but the application servers are **off** until a disaster occurs. Recovery requires starting or provisioning compute first.
- **Warm standby:** a **scaled-down copy of the full stack**, including running application servers, is always on in the recovery Region. It can serve reduced traffic immediately and then scale out.

Warm standby recovers faster but costs more than pilot light.

</details>

---

## Domain 3 · Design High-Performing Architectures (24%)

### 10. Choosing an EBS volume type

A self-managed database on EC2 needs more than 30,000 sustained IOPS with sub-millisecond latency. Separately, a log-processing server writes large files sequentially and needs low-cost throughput. Which volume type fits each?

<details>
<summary>Show answer</summary>

- **Database:** **io2 Block Express**, a provisioned IOPS SSD volume that supports up to 256,000 IOPS and sub-millisecond latency.
- **Log processing:** **st1 (Throughput Optimized HDD)**, designed for large, sequential workloads at lower cost. Note that st1 and sc1 cannot be boot volumes.

For general-purpose workloads, **gp3** is the usual default.

</details>

### 11. Shared storage for a Linux web tier

Several Linux EC2 instances in an Auto Scaling group across multiple Availability Zones need to read and write the same files at the same time. Which storage service fits, and why not EBS or S3?

<details>
<summary>Show answer</summary>

**Amazon EFS** in its Standard (multi-AZ) storage class. It is a shared NFS file system that many Linux instances can mount concurrently across AZs.

- An **EBS volume** is tied to one AZ and is normally attached to one instance (Multi-Attach is limited to provisioned IOPS volumes in the same AZ).
- **Amazon S3** is object storage accessed through an API, not a mounted POSIX file system.

If the clients were Windows servers using SMB, **Amazon FSx for Windows File Server** would be the better fit.

</details>

### 12. Microsecond reads from DynamoDB

A gaming application reads the same popular DynamoDB items millions of times per day and needs microsecond read latency, with as little application change as possible. What should you add?

<details>
<summary>Show answer</summary>

**DynamoDB Accelerator (DAX)**, an in-memory cache that is compatible with the DynamoDB API and serves cached reads in microseconds.

**Amazon ElastiCache** is a good general-purpose cache, but it requires application logic to manage cache reads and writes, and it is not API-compatible with DynamoDB.

</details>

---

## Domain 4 · Design Cost-Optimized Architectures (20%)

### 13. Private instances downloading from S3

Private EC2 instances download tens of terabytes per month from an S3 bucket in the same Region, and the traffic currently goes through a NAT gateway. How can you reduce the cost while keeping traffic private?

<details>
<summary>Show answer</summary>

Add an **S3 gateway VPC endpoint** and add a route for S3 to the private subnet route tables. Gateway endpoints for S3 and DynamoDB have **no hourly or per-GB charge**, and traffic stays on the AWS network.

An **S3 interface endpoint** also keeps traffic private, but it has hourly and per-GB charges. It is needed when S3 must be reached privately from **outside** the VPC, such as from on-premises over Direct Connect or VPN, because gateway endpoints are reachable only from within the VPC.

</details>

### 14. A flexible compute commitment

A company runs a steady baseline of EC2 instances but plans to move some services to AWS Fargate and AWS Lambda, and possibly change Regions, within the year. Which one-year commitment gives savings without locking it in?

<details>
<summary>Show answer</summary>

A **Compute Savings Plan**. It applies automatically across EC2 instance families, sizes, operating systems, and Regions, and also covers AWS Fargate and AWS Lambda usage.

**EC2 Instance Savings Plans** and **Standard Reserved Instances** offer a larger discount but are tied to one instance family and Region. **Spot Instances** are not suitable for a baseline that must not be interrupted.

</details>

### 15. Unknown S3 access patterns

A research team stores large files in S3. Some files are read heavily for a week, then untouched for months, and old files are sometimes requested again without warning. The team wants the most cost-effective storage with no retrieval fees. Which storage class fits?

<details>
<summary>Show answer</summary>

**S3 Intelligent-Tiering.** It moves objects automatically between access tiers based on changing access patterns, charges a small monthly monitoring fee per object, and has **no retrieval fees**.

Lifecycle rules to Standard-IA suit **predictable** schedules, but Standard-IA charges per-GB retrieval fees, which add up when old files are suddenly read often. The monitoring fee matters mainly for very large numbers of small objects.

</details>

---

## Keep practicing

- Flip more free sample cards and browse decision tables on the [interactive SAA-C03 study hub](https://certatlas.apps.grok.bot/aws-saa-c03.html).
- Get the 90-card free sample deck on [AnkiWeb](https://ankiweb.net/shared/info/821205716) or download the [free sample on Gumroad](https://certatlas.gumroad.com/l/saa-c03-sample) (8-page PDF, 90 Anki cards, and CSV).
- Follow the [4-week roadmap](study-roadmap-4-weeks.md) to schedule reviews.

---

*Unofficial study aid. Not affiliated with, sponsored by, or endorsed by Amazon Web Services, Inc. "AWS", "Amazon Web Services", and "AWS Certified" are trademarks of Amazon.com, Inc. or its affiliates. Original study prompts only; no exam dumps or recalled exam questions, and no guarantee of passing.*
