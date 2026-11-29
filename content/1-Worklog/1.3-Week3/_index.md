---
title: "Week 3 Worklog"
date: 2026-10-09
weight: 3
chapter: false
pre: " <b> 1.3. </b> "
---

Topic: Networking, storage, and application flow  
Period: 05 Oct 2026 – 09 Oct 2026

### Week 3 objectives:

* Learn about subnet design, routing, and access controls in Amazon VPC.
* Consolidate knowledge of S3 storage and event-driven processing with Lambda.
* Combine the services studied into a reference web architecture and review permissions and costs.
* Explore data, testing, and operational requirements for AI agents at AWS for Software & Financial Services Companies Day.

### Tasks for this week:

| Day | Task | Start date | Completion date | Reference material |
| --- | --- | --- | --- | --- |
| Monday | Study VPCs, public and private subnets, route tables, Internet Gateways, and NAT Gateways. Compare security groups with network ACLs and review a design with an ALB in public subnets and EC2 backends in private subnets. | 5 Oct 2026 | 5 Oct 2026 | [Amazon VPC: Subnets, Routing, and Firewalls](https://000003.awsfcaj.com/) |
| Tuesday | Explore S3 buckets and objects, versioning, storage classes, and lifecycle rules. Note how to recover earlier data versions, choose a storage class, and review bucket and object permissions. | 6 Oct 2026 | 6 Oct 2026 | [Getting Started with Amazon S3](https://000057.awsfcaj.com/)<br>[S3 Bucket Versioning](https://000057.awsfcaj.com/8-versioning/)<br>[S3: Access Control, Storage Classes, and Lifecycle](https://000057.awsfcaj.com/12-notes/) |
| Wednesday | Study AWS Lambda and an API Gateway integration with Lambda. Review runtimes, handlers, execution roles, execution time limits, startup latency, and considerations for choosing serverless. | 7 Oct 2026 | 7 Oct 2026 | [Serverless with Lambda, API Gateway, and SAM](https://000066.awsfcaj.com/) |
| Thursday | Attend AWS for Software & Financial Services Companies Day at Sheraton Saigon Grand Opera Hotel; explore AI agents, AI-ready data, AWS Transform, and material on Kiro and AgentCore. Summarize how VPC, EC2, ALB, Auto Scaling, S3, and CloudWatch work together in a reference web architecture. | 8 Oct 2026 | 8 Oct 2026 | [Application Architecture with Auto Scaling Groups](https://000006.awsfcaj.com/)<br>[Supplementary reading: Kiro Spec-Driven Development](https://000180.awsfcaj.com/)<br>[Event 3 report](../../4-eventparticipated/4.3-event3/) |
| Friday | Review the architecture against security, reliability, and cost optimization requirements. Revisit IAM permissions, redundancy, and the purpose of each resource; note costs to estimate, organize study materials, and list the next labs to work on. | 9 Oct 2026 | 9 Oct 2026 | [Cost and Usage Governance with IAM](https://000064.awsfcaj.com/)<br>[Cost Management with AWS Budgets](https://000007.awsfcaj.com/) |

### Week 3 outcomes:

* Distinguished public and private subnets and understood how routing, security groups, and network ACLs control traffic.
* Consolidated knowledge of S3 versioning and lifecycle rules, including access permissions and cost considerations when choosing a storage class.
* Described the API Gateway-to-Lambda request flow and the settings to review before deploying a function.
* Outlined a web architecture using ALB, EC2, Auto Scaling, S3, and CloudWatch, and recorded questions about sessions, database redundancy, and IAM permission scope.
* Recorded data, testing, monitoring, and access-control requirements for AI agents from the 8 October event; explored writing requirements, designs, and tasks before using AI coding assistance.
* Listed the next practical tasks: setting up a VPC, configuring IAM, deploying a backend, creating a CloudWatch alarm, and checking S3 access permissions.

While reviewing a reference application flow, I connected what I had learned about VPC, S3, and Lambda, then considered the permissions needed at each step. After the 8 October event, I paid more attention to input data and failure cases when writing test cases.
