# AWS Certified Solutions Architect – Associate (SAA-C03) Study Guide

A free, original study guide for the **AWS Certified Solutions Architect – Associate (SAA-C03)** exam. It has quick-reference comparison tables for the most common architecture decisions, self-quiz flashcards you can use right here on GitHub, and a 4-week study plan built around the official domain weights.

Everything here is written as an **unofficial study aid**. It is meant to sit alongside the official AWS exam guide, AWS documentation, and your main course, not replace them.

---

## Exam snapshot: SAA-C03

| Item | Detail |
| --- | --- |
| Exam | AWS Certified Solutions Architect – Associate |
| Exam code | SAA-C03 |
| Exam guide | Official SAA-C03 Exam Guide **v1.1 (October 29, 2026)** |
| Questions | 65 (50 scored and 15 unscored pretest questions) |
| Question types | Multiple choice and multiple response |
| Time | 130 minutes |
| Passing score | 720 on a scaled score of 100–1,000 |
| Scoring | Compensatory: you pass or fail the exam as a whole, not per domain |
| Domains | 4 (see table below) |

> Always confirm current exam details and the latest exam guide on the official AWS Certification website before you book.

---

## The 4 domains and how to split your study time

| # | Domain | Weight | Suggested share of study time | Task statements (Exam Guide v1.1) |
| --- | --- | --- | --- | --- |
| 1 | Design Secure Architectures | **30%** | ~3 in 10 sessions | 1.1 Secure access to AWS resources · 1.2 Secure workloads and applications · 1.3 Appropriate data security controls |
| 2 | Design Resilient Architectures | **26%** | ~1 in 4 sessions | 2.1 Scalable and loosely coupled architectures · 2.2 Highly available and/or fault-tolerant architectures |
| 3 | Design High-Performing Architectures | **24%** | ~1 in 4 sessions | 3.1 Storage · 3.2 Compute · 3.3 Databases · 3.4 Networking · 3.5 Data ingestion and transformation |
| 4 | Design Cost-Optimized Architectures | **20%** | ~1 in 5 sessions | 4.1 Storage · 4.2 Compute · 4.3 Databases · 4.4 Networking |

### Study-time tips

- **Weight your hours, don't split them evenly.** Domains 1 and 2 together are 56% of the scored content, so they deserve a little more than half of your time.
- **Don't skip Domain 4 because it is the smallest.** Cost questions often reuse services from the other domains, and the deciding phrase is usually "most cost-effective."
- **Learn decision patterns, not just service definitions.** Most scenario questions hinge on telling similar options apart: Multi-AZ vs. read replicas, ALB vs. NLB, SQS vs. Kinesis, gateway vs. interface VPC endpoints, Savings Plans vs. Spot.
- **Read the last sentence of a scenario first.** It tells you what to optimize for: lowest cost, least operational overhead, lowest latency, or highest availability.
- **Review daily with spaced repetition.** Short daily reviews beat long cram sessions. See the [4-week roadmap](docs/study-roadmap-4-weeks.md).
- **Practice explaining each answer out loud.** If you can't say *why* one service fits the constraint better than the others, flag it for another pass.

---

## What's in this repository

| File | What it gives you |
| --- | --- |
| [docs/quick-reference-tables.md](docs/quick-reference-tables.md) | Scannable comparison tables: S3 storage classes, EBS volume types, file storage, databases, load balancers, VPC connectivity, messaging and streaming, IAM and KMS patterns, disaster recovery, and cost levers |
| [docs/sample-flashcards.md](docs/sample-flashcards.md) | 15 original active-recall prompts spread across all 4 domains, with click-to-reveal answers, so you can quiz yourself on GitHub |
| [docs/study-roadmap-4-weeks.md](docs/study-roadmap-4-weeks.md) | A day-by-day 4-week plan that weights each domain by its official percentage and combines concept review, hands-on labs, and spaced repetition |

### Suggested way to use it

1. Read the [4-week roadmap](docs/study-roadmap-4-weeks.md) and adjust the hours to your schedule.
2. Keep the [quick-reference tables](docs/quick-reference-tables.md) open while you study each domain.
3. End each study session with the [sample flashcards](docs/sample-flashcards.md) for the domain you covered, answering before you reveal.
4. In the final week, mix all domains and revisit anything you got wrong.

---

## Free interactive preview and 90-card Anki sample

- **Interactive SAA-C03 study hub:** flip free sample flashcards and browse decision tables in your browser: <https://certatlas.apps.grok.bot/aws-saa-c03.html>
- **90 free Anki cards on AnkiWeb:** <https://ankiweb.net/shared/info/821205716>
- **Free sample download on Gumroad** ($0+, pay what you want): 8-page PDF visual quick atlas, 90 Anki cards, and a CSV: <https://certatlas.gumroad.com/l/saa-c03-sample>

---

## Contributing

Found a typo or a service behavior that could be explained more clearly? Issues and pull requests that improve accuracy or clarity are welcome. Please don't submit exam questions, recalled exam content, or copyrighted material.

## License

The original study content in this repository is released under the [MIT License](LICENSE). The license does not grant any rights to AWS or Amazon trademarks.

---

## Optional full bundle

If you want a larger set after trying the free material, CertAtlas also offers an optional [$24 complete SAA-C03 bundle](https://certatlas.gumroad.com/l/saa-c03) (56-page visual atlas in A4 and US Letter, plus a 720-card Anki deck).

---

## Disclaimer

This repository is an **unofficial, independent study aid**. It is **not affiliated with, sponsored by, endorsed by, or approved by Amazon Web Services, Inc.** "AWS", "Amazon Web Services", and "AWS Certified" are trademarks of Amazon.com, Inc. or its affiliates, used here only to identify the exam this guide is written for.

All content is original study material aligned to the publicly published SAA-C03 Exam Guide v1.1. It contains **no exam dumps and no recalled or real exam questions**, and it **does not guarantee** that you will pass the exam. Service limits and pricing change over time, so confirm details against current AWS documentation before using them in production.
