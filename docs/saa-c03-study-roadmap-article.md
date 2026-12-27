The AWS Certified Solutions Architect – Associate exam, code SAA-C03, tests one skill more than any other: choosing the right AWS service for a stated requirement. Most questions describe a workload, add a constraint such as “most cost-effective” or “least operational overhead,” and offer answers that all work technically. Only one fits the constraint best.

This guide covers the exam snapshot from Exam Guide v1.1, the four official domain weights, the architecture trade-offs that decide many scenario questions, a recall method that works better than rereading, and a four-week plan.

## Quick exam snapshot

Here are the current SAA-C03 details in one place:

- **Exam:** AWS Certified Solutions Architect – Associate, exam code SAA-C03
- **Exam guide:** Official SAA-C03 Exam Guide v1.1 (October 29, 2026)
- **Questions:** 65 in total, of which 50 are scored and 15 are unscored pretest questions
- **Question types:** Multiple choice (one correct answer out of four) and multiple response (two or more correct answers out of five or more options)
- **Time:** 130 minutes
- **Passing score:** 720 on a scaled score of 100 to 1,000
- **Scoring model:** Compensatory, so you pass or fail the exam as a whole
- **Target candidate:** At least 1 year of hands-on experience designing cloud solutions that use AWS services
- **Exam fee:** 150 USD

The one year of experience is a target profile, not an entry requirement. If you have less hands-on time, plan extra hours for building small architectures yourself.

**The unscored questions are not marked.** You cannot tell which 15 of the 65 do not count, so answer every question as if it counts. Unanswered questions are scored as incorrect, and there is no penalty for guessing, so never leave a question blank.

**The score is scaled.** A 720 is not “72 percent correct,” and AWS does not publish how many scored questions you need to get right. Treat practice-exam percentages as a readiness signal, not as a predicted exam score.

**Compensatory scoring changes how you review.** You do not need to pass each domain separately. A weak Domain 4 can be offset by a strong Domain 1. Track misses by domain and fix the largest gaps first.

## How SAA-C03 questions are built

A typical question describes the current setup, then states the requirement and the priority. The priority is often the deciding factor.

- **“Most cost-effective”:** Look for a cheaper storage class, a gateway VPC endpoint instead of a NAT gateway, Spot for interruptible work, or a commitment discount for steady usage.
- **“Least operational overhead”:** Prefer managed and serverless services, such as Lambda, Fargate, DynamoDB, or Data Firehose, over self-managed EC2 fleets.
- **“Highest availability”:** Look for Multi-AZ designs, Auto Scaling groups behind a load balancer, and removing single points of failure.
- **“Lowest latency”:** Look for caching, edge services, DynamoDB with DAX, or Kinesis Data Streams.
- **“Minimal code changes”:** Look for options that keep the existing protocol, such as Amazon MQ for legacy messaging protocols.

**Read the last sentence of the scenario first.** It usually tells you what to optimize for. Then read the setup, and eliminate answers that break a hard requirement before you compare the rest.

Multiple-response questions state how many options to select. Select exactly that number.

## The four SAA-C03 domains and how to split your hours

Weights come from the official SAA-C03 Exam Guide v1.1 and apply to scored content.

- **Domain 1, Design Secure Architectures: 30%.** Secure access, secure workloads, and data security controls.
- **Domain 2, Design Resilient Architectures: 26%.** Loosely coupled architectures, and highly available or fault-tolerant architectures.
- **Domain 3, Design High-Performing Architectures: 24%.** Storage, compute, databases, networking, and data ingestion.
- **Domain 4, Design Cost-Optimized Architectures: 20%.** Cost-optimized storage, compute, databases, and networking.

The guide breaks these domains into 14 task statements: three in Domain 1, two in Domain 2, five in Domain 3, and four in Domain 4. Use them as your checklist.

A simple rule: **give each domain a share of your study hours close to its exam weight, then move time toward the domains you miss in practice.**

### Example: a 40-hour plan

- Domain 1, 30%: about 12 hours
- Domain 2, 26%: about 10.5 hours
- Domain 3, 24%: about 9.5 hours
- Domain 4, 20%: about 8 hours

Forty hours is a planning example, not an AWS estimate. Adjust it to your hands-on experience.

Two adjustments are worth making on purpose:

- **Do not study Domain 4 last and rush it.** Cost questions reuse services from every other domain. Knowing S3 storage classes for performance is not the same as knowing their minimum storage durations and retrieval fees.
- **Do not treat the domains as separate silos.** One scenario can ask for a secure, resilient, and cost-effective design at once.

### What to be able to do in each domain

**Domain 1: Design Secure Architectures (30%)**

For secure access, know the shared responsibility model, least privilege, and how IAM users, groups, roles, and policies fit together. Explain when to use IAM roles and AWS STS for cross-account access, when IAM Identity Center fits workforce sign-in, how service control policies limit accounts in an organization, and when a resource policy such as an S3 bucket policy is simpler.

For secure workloads, know public and private subnets, security groups, network ACLs, and NAT gateways. Match services to threats: AWS WAF for web exploits such as SQL injection, AWS Shield for DDoS protection, Amazon GuardDuty for threat detection, and AWS Secrets Manager for credentials.

For data security, know encryption at rest with AWS KMS, TLS certificates from AWS Certificate Manager, key policies, key rotation, backups, and S3 Object Lock.

**Domain 2: Design Resilient Architectures (26%)**

For loose coupling, know queues, publish/subscribe messaging, event buses, and workflow orchestration with AWS Step Functions. Understand stateless versus stateful workloads and horizontal versus vertical scaling.

For high availability, know Multi-AZ deployments, Auto Scaling groups, load balancers, and Route 53 failover. Know the disaster recovery strategies: backup and restore, pilot light, warm standby, and multi-site active-active, and match each to an RTO and an RPO.

**Domain 3: Design High-Performing Architectures (24%)**

Compare object, block, and file storage: Amazon S3, Amazon EBS, Amazon EFS, and the Amazon FSx family. For compute, know EC2 choices, placement groups, Lambda, Fargate, and AWS Batch. For databases, know when to use Amazon RDS, Amazon Aurora, Amazon DynamoDB, ElastiCache, Amazon Redshift, or Amazon Athena. For networking, know CloudFront, AWS Global Accelerator, Transit Gateway, and VPC endpoints. For ingestion, know Kinesis Data Streams, Amazon Data Firehose, AWS Glue, and Athena.

**Domain 4: Design Cost-Optimized Architectures (20%)**

Know S3 Lifecycle rules and S3 Intelligent-Tiering, and when each is cheaper. Know gp3 versus older EBS volume types. For compute, compare Savings Plans, Reserved Instances, Spot Instances, and Graviton. For databases, compare DynamoDB on-demand and provisioned capacity, and know when Aurora Serverless fits. For networking, know NAT gateway charges, the free S3 and DynamoDB gateway endpoints, and data transfer costs across Availability Zones.

## Architecture trade-offs that decide scenario questions

Both options in each pair are real services that solve similar problems. Learn the deciding phrase.

### Security groups vs. network ACLs

- **Security groups** are stateful, attach to network interfaces, and support allow rules only. Return traffic is allowed automatically.
- **Network ACLs** are stateless, attach to subnets, support allow and deny rules, and are evaluated in rule-number order.

**Deciding phrase:** “Block one specific malicious IP address” points to a network ACL deny rule, because security groups cannot deny.

### RDS Multi-AZ vs. read replicas

- **Multi-AZ deployments** replicate synchronously to a standby in another Availability Zone and fail over automatically. The standard standby does not serve reads.
- **Read replicas** replicate asynchronously and serve read traffic, in the same Region or another Region. Promotion for disaster recovery is manual.

**Deciding phrase:** “Automatic failover” points to Multi-AZ. “Offload reporting queries” points to read replicas.

### NAT gateway vs. VPC endpoints

- **NAT gateways** let private instances reach the public internet, and charge hourly plus per GB processed.
- **Gateway VPC endpoints** give private access to Amazon S3 and DynamoDB at no extra charge.
- **Interface VPC endpoints** use AWS PrivateLink to reach many other AWS services privately, with hourly and per-GB charges.

**Deciding phrase:** “Private instances read from S3, reduce NAT costs” points to an S3 gateway endpoint.

### CloudFront vs. Global Accelerator

- **Amazon CloudFront** is a content delivery network for HTTP and HTTPS that caches content at edge locations.
- **AWS Global Accelerator** routes TCP and UDP traffic over the AWS global network, provides two static anycast IP addresses, and does not cache.

**Deciding phrase:** “Cache a website or video” points to CloudFront. “Static IP addresses” or “UDP” points to Global Accelerator.

### Application Load Balancer vs. Network Load Balancer

- **Application Load Balancer** works at Layer 7 and supports path-based and host-based routing.
- **Network Load Balancer** works at Layer 4, handles TCP and UDP at very high throughput, and can provide static IP addresses.

**Deciding phrase:** “Route /api and /images to different targets” points to an ALB. “Static IP” or “UDP” points to an NLB.

### SQS vs. SNS vs. EventBridge vs. Kinesis

- **Amazon SQS** is a queue. Workers pull messages, which buffers bursts and decouples producers from consumers. FIFO queues keep strict order within a message group.
- **Amazon SNS** pushes one message to many subscribers, such as several SQS queues, Lambda, email, or SMS.
- **Amazon EventBridge** routes events by matching JSON content, connects AWS services and SaaS partners, and supports scheduled rules.
- **Kinesis Data Streams** handles high-volume, ordered streaming data that several consumers can read, and retains records for replay.

**Deciding phrase:** “Buffer and decouple” points to SQS. “Fan out” points to SNS. “Route by event content” points to EventBridge. “Replay a clickstream” points to Kinesis Data Streams.

### Pilot light vs. warm standby

- **Pilot light** keeps data replicated in the recovery Region, but application servers stay switched off until a disaster.
- **Warm standby** keeps a scaled-down but fully functional copy running, so it can take traffic quickly.

**Deciding phrase:** “Database replicating, servers not running” points to pilot light. “Small version always running” points to warm standby.

### Savings Plans vs. Spot Instances

- **Savings Plans and Reserved Instances** discount steady usage in exchange for a one- or three-year commitment. Compute Savings Plans apply across EC2, Fargate, and Lambda.
- **Spot Instances** use spare capacity at a large discount but can be interrupted, so they fit fault-tolerant jobs such as batch processing.

**Deciding phrase:** “Steady production workload” points to a commitment discount. “Interruptible overnight jobs” points to Spot.

## Why active recall beats rereading

Rereading feels productive because the page looks familiar. Familiarity is not recall. On exam day you do not get the comparison chart back. You get a scenario and several plausible answers.

Active recall means you try to produce the answer before you look. Spaced repetition means you review that item again after a delay, and lengthen the delay when you get it right. Cards you miss come back sooner. That schedule spends your limited hours on weak items instead of on pages you already recognize.

Flashcards do not replace hands-on labs, the official exam guide, or practice questions. They are good at the distinctions SAA-C03 likes to test: Multi-AZ versus read replicas, gateway versus interface endpoints, SQS versus Kinesis.

A useful card has one question and a short answer. Add a “why not” line for the closest wrong option, because that is usually where scenario questions catch people.

### Five recall pairs to try now

Cover the answer. Say yours out loud. Then check.

**1. Multi-AZ or read replica?**

An RDS MySQL database serves a busy application. Reporting queries slow down customer transactions. The team also wants automatic failover if an Availability Zone fails. Which feature solves which problem?

**Answer:** A read replica solves the reporting problem, because reporting queries can run against the replica. A Multi-AZ deployment solves the failover problem, because it keeps a synchronous standby and fails over automatically.

**2. Gateway endpoint or interface endpoint?**

EC2 instances in private subnets upload logs to an S3 bucket in the same Region through a NAT gateway, and the NAT processing charges are growing. The traffic must stay on the AWS network. What is the most cost-effective change?

**Answer:** Add an S3 gateway VPC endpoint and route the private subnet traffic to S3 through it. Gateway endpoints for S3 and DynamoDB have no hourly or per-GB charge. An S3 interface endpoint would also keep traffic private, but it has hourly and per-GB charges.

**3. SQS or Kinesis Data Streams?**

A web application sends image-processing jobs to a fleet of workers. Traffic spikes, and each job should be handled by one worker. Separately, a clickstream must be read in near real time by three analytics applications, and one needs to reprocess yesterday’s data. Which service fits each case?

**Answer:** SQS fits the image jobs, because it buffers spikes and lets workers pull jobs independently. Kinesis Data Streams fits the clickstream, because multiple consumers can read the same stream and records are retained so they can be read again.

**4. CloudFront or Global Accelerator?**

An online game uses a custom UDP protocol. The company wants two static IP addresses that partners can allow-list, plus fast failover to another Region. Which service fits?

**Answer:** AWS Global Accelerator. It supports TCP and UDP, provides two static anycast IP addresses, and routes users over the AWS global network with fast regional failover. CloudFront is built for HTTP and HTTPS delivery and caching.

**5. Which S3 storage class?**

A company keeps compliance records for seven years. They are rarely accessed, and a retrieval time of 12 hours is acceptable. A separate set of application files has an unknown, changing access pattern. Which storage classes fit?

**Answer:** S3 Glacier Deep Archive fits the compliance records, because it is the lowest-cost S3 class and standard retrieval takes about 12 hours. S3 Intelligent-Tiering fits the files with unknown access patterns, because it moves objects between tiers automatically. If the schedule were predictable, a Lifecycle rule would usually be cheaper than Intelligent-Tiering monitoring fees.

If you missed one, write it as a card in your own words and review it tomorrow, not in an hour after you have just read the answer.

## A practical four-week roadmap

This plan assumes about 10 focused hours a week, plus daily reviews of 15 to 20 minutes.

Use the official exam guide as the checklist. After each task statement, close the document and write what you can still explain.

### Week 1: Domain 1, secure architectures

- Read the official exam guide once, including the in-scope services list, and mark every task statement you cannot explain.
- Study IAM roles and policies, policy evaluation, STS, cross-account access, IAM Identity Center, and service control policies.
- Work through VPC security: subnets, route tables, security groups, network ACLs, and NAT gateways.
- Match WAF, Shield, GuardDuty, Inspector, Macie, and Secrets Manager to their use cases.
- Cover KMS keys and key policies, S3 encryption, TLS with ACM, backups, and S3 Object Lock.
- Make recall cards only for items you missed or hesitated on.

By the end of the week, you should be able to explain how an EC2 application gets S3 access without stored access keys.

### Week 2: Domain 2, resilient architectures

- Study loose coupling with SQS, SNS, EventBridge, and Step Functions, including dead-letter queues.
- Review Auto Scaling groups and stateless tiers.
- Compare load balancers, and study Route 53 routing policies and health checks.
- Compare Multi-AZ deployments and read replicas.
- Learn the four disaster recovery strategies and match each to an RTO and RPO.
- Do a mixed recall review of Weeks 1 and 2.

By the end of the week, you should be able to pick a disaster recovery strategy from a stated RTO and RPO.

### Week 3: Domain 3, then Domain 4

- Cover S3 storage classes, EBS volume types, EFS, and the FSx family.
- Review EC2, placement groups, Lambda, Fargate, and AWS Batch.
- Work through the database decision: relational versus non-relational, transactions versus analytics, and caching.
- Study CloudFront, Global Accelerator, Transit Gateway, and VPC peering.
- Cover Kinesis Data Streams, Data Firehose, Glue, and Athena.
- Move to Domain 4: Lifecycle rules, Intelligent-Tiering, Savings Plans, Spot, DynamoDB capacity modes, and NAT gateway versus gateway endpoint costs.

By the end of the week, you should be able to pick a storage class from an access pattern and explain why a “cheapest” option is not always cheapest in practice.

### Week 4: Mixed recall, practice questions, and weak domains

- Take a timed practice exam of about 65 questions in 130 minutes. Note misses by task statement.
- Reallocate the remaining hours to the weakest domains.
- Review the confusable pairs again, and explain each deciding phrase out loud.
- Practice multiple-response questions.
- In the last two days, stop collecting new resources. Review missed cards and the trade-offs you still confuse.
- Book the exam only when your misses are scattered across domains.

**A four-week plan is a schedule, not a guarantee.** If Week 3 shows large gaps in networking, databases, or IAM, add a fifth week.

## Free study resources

These are optional study aids from CertAtlas. Start with the free ones.

- **Free interactive flashcards and decision tables:** [CertAtlas AWS SAA-C03 study page](https://certatlas.apps.grok.bot/aws-saa-c03.html). Use it to review the domain weights, storage, compute, and routing decision tables, and sample cards in the browser.
- **Free public study guide on GitHub:** [AWS SAA-C03 study guide repository](https://github.com/certatlas-study/aws-saa-c03-study-guide). It includes quick-reference comparison tables, 15 self-quiz flashcards across the four domains, and a day-by-day four-week plan.
- **Free 90-card AnkiWeb sample:** [AWS SAA-C03 free sample deck on AnkiWeb](https://ankiweb.net/shared/info/821205716). This is the spaced-repetition version of the sample deck. A newly shared AnkiWeb deck can take about a day before it is visible to everyone. If the page is not public yet, the same sample is on Gumroad.
- **Free 8-page PDF and 90-card Anki sample:** [SAA-C03 free sample on Gumroad](https://certatlas.gumroad.com/l/saa-c03-sample). The price is $0+, so you can download it without paying.

The sample deck is split across the four domains in proportion to the official weights: 27 cards for Domain 1, 23 for Domain 2, 22 for Domain 3, and 18 for Domain 4.

Use any of these beside the official exam guide and AWS documentation, not instead of them.

## Disclosure

CertAtlas also offers an optional paid bundle: a 56-page visual atlas in A4 and US Letter, plus a 720-card Anki deck, priced at $24. It is here if you want the longer set: [SAA-C03 complete bundle](https://certatlas.gumroad.com/l/saa-c03). Importing it keeps review progress from the free 90-card sample. The free sample is enough to try the recall format. You do not need the paid bundle to follow this roadmap.

## Disclaimer

This article is an unofficial study aid. CertAtlas is not affiliated with, sponsored by, or endorsed by Amazon Web Services, Inc. AWS, Amazon Web Services, AWS Certified, and the names of AWS services are trademarks of Amazon.com, Inc. or its affiliates.

The scenarios and answers in this article are original study prompts written to practice distinctions in the published exam guide. They are not exam questions. This guide contains zero exam dumps and zero recalled exam questions. Nothing here guarantees that you will pass SAA-C03.

Always check the current exam details and exam guide on the AWS Certification site before you book, and confirm service behavior and pricing against current AWS documentation, because both can change.
