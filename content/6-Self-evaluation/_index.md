---
title: "Self-Assessment"
date: 2026-11-26
weight: 6
chapter: false
pre: " <b> 6. </b> "
---

I joined the First Cloud AI Journey (FCAJ) Workforce Bootcamp at Amazon Web Services Viet Nam Company Limited on 21 September 2026. The internship is planned to continue until 21 December 2026. This assessment is updated through 27 November 2026, while I am preparing to submit the workshop and report template on 30 November.

In the first weeks, I studied the AWS CLI, EC2, Systems Manager, VPC, IAM, and S3. I then explored the API Gateway-to-Lambda flow, RDS and DynamoDB selection, CloudWatch, and Infrastructure as Code. Reading documentation and keeping a journal helped me understand what each service does and which settings to check when combining services in an application.

I started FLASHRUSH in Week 8 (9–13 November) while continuing to study AWS. The workshop has screenshots and notes for DynamoDB, SQS, and IAM. Application deployment, end-to-end testing, retries, idempotency, and cleanup still need verified results. I also need to record my own responsibilities separately from the team's shared results.

The events on 26 September, 29 September, and 8 October gave me further topics to explore in AI Agents, data, and application operations. I wrote event reports and retained attendance photos. I recorded the workshop material for further study; I have not completed every practical exercise introduced at those events.

### Self-assessment by criterion

The following ratings reflect my self-assessment at this stage.

| No. | Criterion | Description | Good | Fair | Average |
| --- | --- | --- | :---: | :---: | :---: |
| 1 | **Professional knowledge and skills** | Understanding the field, applying knowledge in practice, using tools, and quality of work | ✅ | ☐ | ☐ |
| 2 | **Ability to learn** | Acquiring new knowledge and learning quickly | ✅ | ☐ | ☐ |
| 3 | **Proactiveness** | Exploring topics independently and taking on tasks without waiting for instructions | ☐ | ✅ | ☐ |
| 4 | **Sense of responsibility** | Completing work on time and meeting quality requirements | ☐ | ✅ | ☐ |
| 5 | **Discipline** | Following schedules, rules, and work procedures | ☐ | ✅ | ☐ |
| 6 | **Willingness to improve** | Being open to feedback and working on self-improvement | ✅ | ☐ | ☐ |
| 7 | **Communication** | Presenting ideas and reporting work clearly | ☐ | ✅ | ☐ |
| 8 | **Teamwork** | Working effectively with colleagues and participating in the team | ☐ | ✅ | ☐ |
| 9 | **Professional conduct** | Respecting colleagues, partners, and the working environment | ✅ | ☐ | ☐ |
| 10 | **Problem-solving** | Identifying problems, proposing solutions, and thinking creatively | ☐ | ✅ | ☐ |
| 11 | **Contribution to the project/organization** | Work effectiveness, improvement initiatives, and recognition from the team | ☐ | ✅ | ☐ |
| 12 | **Overall** | Overall assessment of the internship | ✅ | ☐ | ☐ |

### Strengths

- I have continued reading AWS documentation and keeping weekly notes. Studying CloudWatch and IaC helped me ask more specific questions about logs, configurations, and result verification.
- I can compare service choices at a foundational level, such as EC2 versus serverless or RDS versus DynamoDB, against application requirements.
- I record lessons from events and relate them to my studies. Topics such as data, access permissions, and test cases help me prepare for further practice.

### Areas to improve

I need more practice before I can independently deploy and verify a complete application. Most of my current results are notes, analysis, and configuration outlines. For CloudFormation, I have a proposed lab procedure but no confirmed successful stack deployment.

I also need to update my journal more consistently. Some activity dates in Weeks 4–7 and daily workshop tasks still need checking. I need to record results immediately after practice, including configurations, screenshots, and errors, rather than reconstructing them while preparing the report.

In technical discussions, I want to be more concise about what I am doing, what result I expect, and where I am stuck. For team tasks, I need to record my work, assistance received, and anything awaiting review so that my contribution can be assessed against actual records.

### Lessons learned

The IAM simulation helped me distinguish Allow, Implicit Deny, and Explicit Deny. When an action is denied, I need to check its Action, Resource, and applicable Deny statements. Evidence for case 5 still needs to be added. Policy Simulator results reflect the supplied policy logic and do not establish successful access to a real S3 bucket.

CloudWatch and the event sessions on AI Agents made me pay more attention to finding the cause of unexpected behavior. I need to know where to look for logs and define the cases I want to test in advance. A successful demo does not establish how an application handles missing data, repeated requests, or insufficient permissions.

Preparing FLASHRUSH also made me distinguish different kinds of results. A configuration screenshot shows the state of one component; evaluating the complete order flow requires corresponding test results. This helps me report what has been done accurately and identify remaining work.

### Further development

The career goal is to become a DevOps Engineer. Preparing for this role means continuing to build knowledge of AWS and cloud infrastructure while improving communication, teamwork, and time management skills.

The next practical focus is automation, building CI/CD pipelines, and managing infrastructure with Infrastructure as Code. Alongside application deployment, gaining experience in monitoring and cloud security will help develop the skills to observe system behavior, detect errors, and manage access during operations.
