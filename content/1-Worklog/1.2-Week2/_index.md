---
title: "Week 2 Worklog"
date: 2026-10-02
weight: 2
chapter: false
pre: " <b> 1.2. </b> "
---

Topic: Application availability and monitoring  
Period: 28 Sep 2026 – 02 Oct 2026

### Week 2 objectives:

* Review security concepts and learn about reliability.
* Explore the topics covered at AWS Cloud & AI Day Hanoi and the watch party in Ho Chi Minh City.
* Learn about Multi-AZ designs, monitoring with CloudWatch, and notifications through SNS.
* Distinguish the roles of Application Load Balancer and EC2 Auto Scaling in a web application.

### Tasks for this week:

| Day | Task | Start date | Completion date | Reference material |
| --- | --- | --- | --- | --- |
| Monday | Review security concepts; learn about reliability and the requirements for designing reliable systems. | 28 Sep 2026 | 28 Sep 2026 | [Access Control with IAM](https://000002.awsfcaj.com/)<br>[Availability with Auto Scaling Groups](https://000006.awsfcaj.com/) |
| Tuesday | Attend the AWS Cloud & AI Day watch party in Ho Chi Minh City; watch content streamed from Hanoi and take notes on agentic AI, software development, data, and application operations. | 29 Sep 2026 | 29 Sep 2026 | [Supplementary reading: Kiro Spec-Driven Development](https://000180.awsfcaj.com/)<br>[Event 2 report](../../4-eventparticipated/4.2-event2/) |
| Wednesday | Study high availability, fault tolerance, Availability Zones, and single points of failure. Review a design with EC2 instances in two AZs behind an ALB, including health checks and dependencies such as the database. | 30 Sep 2026 | 30 Sep 2026 | [Load Balancing and Availability](https://000006.awsfcaj.com/4-setup-load-balancer/)<br>[Deploying an Application with Auto Scaling Groups](https://000006.awsfcaj.com/) |
| Thursday | Explore CloudWatch metrics, logs, alarms, and SNS notifications. Review CPU monitoring, the need for an agent to collect memory metrics, and how to choose alarm thresholds and evaluation periods. | 1 Oct 2026 | 1 Oct 2026 | [AWS CloudWatch Workshop](https://000008.awsfcaj.com/)<br>[CloudWatch Alarms and SNS Notifications](https://000008.awsfcaj.com/5-cloud-watch-alarm/) |
| Friday | Study Application Load Balancer, target groups, health checks, and EC2 Auto Scaling. Note minimum, desired, and maximum capacity, instance startup time, session storage, and scaling costs. | 2 Oct 2026 | 2 Oct 2026 | [Setting Up a Load Balancer](https://000006.awsfcaj.com/4-setup-load-balancer/)<br>[Creating an Auto Scaling Group](https://000006.awsfcaj.com/6-create-auto-scaling-group/) |

### Week 2 outcomes:

* Identified how security, availability, and system recovery relate to one another.
* Recorded the cloud, AI, and application modernization topics covered at AWS Cloud & AI Day.
* Explained the role of Multi-AZ designs and identified single points of failure in a reference application.
* Distinguished metrics, logs, and alarms and identified the information needed to design operational alerts.
* Distinguished ALB traffic distribution from Auto Scaling capacity management and noted session and shared-data considerations for application design.

I studied availability using a diagram with EC2 in two Availability Zones behind an ALB. With CloudWatch, I separated two questions: which metric to watch and what condition should trigger an alarm. So far, I have analyzed the reference architecture without running a failure-injection test.
