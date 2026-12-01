---
title: "Event 3"
date: 2026-10-08
weight: 3
chapter: false
pre: " <b> 4.3. </b> "
---

# Event report: AWS for Software & Financial Services Companies Day 2026

On 8 October 2026, I attended AWS for Software & Financial Services Companies Day at Sheraton Saigon Grand Opera Hotel in Ho Chi Minh City. Amazon Web Services (AWS) organized the event under the theme "AI Across Your Entire Engineering Lifecycle," focusing on using AI to develop, deploy, and operate software.

I am studying AWS during my internship and exploring how to integrate AI into practical applications. The topics covering AI agents, data, testing, and cloud deployment were therefore relevant to my learning. AWS shared the presentation slides after the event, which I used to review the technical material and prepare this report.

### Event information

- Event name: AWS for Software & Financial Services Companies Day 2026.
- Date and time: 09:00 to 18:00, Thursday, 8 October 2026 (GMT+7).
- Location: Sheraton Saigon Grand Opera Hotel, 88 Dong Khoi Street, Ho Chi Minh City.
- Organizer: Amazon Web Services (AWS).
- Audience: Software engineers, technology teams in financial services, and people interested in cloud computing, AI, and DevOps.
- Event language: Vietnamese.
- Main topics: AI-native development, agentic AI, data foundations for AI agents, cloud migration, application modernization, and practical workshops with Kiro and Amazon Bedrock AgentCore.

### Event objectives

The program introduced ways for engineering teams to use AI throughout the software development lifecycle. An AI agent that works in a test environment still needs further work before serving users: choosing data sources, limiting access permissions, controlling costs, monitoring errors, and evaluating answer quality.

AWS used the morning sessions to address these issues and introduce tools for deployment. The afternoon offered two workshop options: building an application with Kiro using spec-driven development, or developing and deploying an AI agent with Amazon Bedrock AgentCore.

I wanted to understand how to move from using AI to help write a piece of code to building a system that can be tested, maintained, and extended. These requirements also apply to my assignments and projects during the internship.

### Speakers and presentations

The speakers listed in the event slides were:

- **Hung Gia:** Manager, Solutions Architecture, AWS; delivered the welcome session and took part in Customer Spotlight.
- **Dzung Ha:** Solutions Architect; presented "From Demo to Deployment: Solving Agentic AI's Toughest Challenges."
- **Binh Tran:** Senior Solutions Architect, AWS; presented "Building High-Quality Data Products for AI Agents."
- **Taiki Dang:** Solutions Architect; presented "Migration at Scale with Agentic AI: AWS Transform and Beyond."
- **Bui Hoang Viet:** DevOps Engineer at Kyanon; guest speaker in Customer Spotlight.
- **Thi Nguyen:** Listed as a presenter at the end of the Workshop B slides on Amazon Bedrock AgentCore.

#### Agenda overview

| Time | Activity |
| --- | --- |
| Morning | Welcome and technical sessions on AI agents, AI-ready data, and AWS Transform |
| 10:50 to 11:15 | Morning break |
| 12:15 to 13:15 | Lunch break |
| Afternoon | Two workshop options using Kiro or Amazon Bedrock AgentCore |
| 15:15 to 15:35 | Afternoon break |
| End of the program | Customer Spotlight with a Kyanon representative, closing remarks, and networking |

This overview combines the event page with the times shown in the slides. The material does not give a separate start time for every presentation, so the agenda does not assign unconfirmed time slots to individual talks.

### Event highlights

#### 1. Moving from an AI agent demo to a deployable system

Presentation: "From Demo to Deployment: Solving Agentic AI's Toughest Challenges," by Dzung Ha.

The session began with a practical problem: many AI projects perform well in testing but encounter difficulties in production. When testing a few sample questions, I tend to focus on whether the model answers correctly. A system serving many users also needs to handle failures, control costs, and ensure that each user can access only their own data.

The speaker outlined four groups of requirements for AI agent development:

- Operational excellence: Monitor system activity and manage costs, latency, scalability, and agent governance.
- Data and context: Maintain data quality, retrieve the right information, and provide sufficient context to the model.
- Reliability: Check output consistency, evaluate quality, and handle incorrect agent behavior.
- Trust: Authenticate identities, control access, protect privacy, and set limits on agent actions.

I paid particular attention to observability. Without visibility into model and tool calls, it is difficult to identify why an agent produced an incorrect result. Logs and traces help developers locate errors, inspect the retrieved data, and determine where processing slows down.

The slides also discussed balancing cost, speed, and accuracy. Not every task needs a large model. For calculations, input validation, and clearly defined rules, the presentation recommended conventional code, with the agent coordinating functions where appropriate. This helped me distinguish tasks that need AI reasoning from tasks better handled by deterministic logic.

#### 2. Data quality and RAG in AI applications

Presentation: "Building High-Quality Data Products for AI Agents," by Binh Tran.

An AI agent may perform many steps, but its results will be unreliable if the input data is incorrect or lacks context. This session focused on AI-ready data: information that is accurate, meaningful in its business context, validated, and traceable before an agent uses it.

The presentation covered several components:

- Data contracts and quality: Define data structure, meaning, and validity conditions, and detect problems where the data originates.
- Traceability and governance: Track data sources, how information is used, and the reasons behind a result.
- Context layer: Add metadata, business terminology, and consistent interpretations across data sources.
- Data access and actions: Define how an agent reads, retrieves, or updates data through authorized tools.

For retrieval-augmented generation (RAG), I noted four factors affecting retrieval quality: document chunking, embedding quality, relevance ranking, and data freshness.

For example, an internal document chatbot needs to account for whether a document is current, whether a retrieved passage actually answers the question, and whether the user is allowed to view it. These checks come before evaluating the model's generated answer.

The session also distinguished semantic search from cases that need additional business context. Two passages may be similar in content yet have different meanings for a particular question. A RAG system needs enough metadata and retrieval rules to avoid selecting the wrong information.

#### 3. AI agent memory and controls on actions

Topics from the sessions on agentic AI and data for AI agents.

I also took notes on short-term and long-term memory. Short-term memory retains the current conversation context, while long-term memory stores information needed across sessions. The slides introduced Amazon Bedrock AgentCore Memory as a managed memory service with mechanisms to separate users' information.

Remembering history is useful only when the stored information is appropriate and protected. For an application with user accounts, I need to decide what data to retain, how long to keep it, and how to isolate each user's data.

The security discussion emphasized restricting permissions according to identity and task scope. An agent should not have access to all data when it needs to perform only a limited task. AWS showed an example using Amazon Bedrock Guardrails to reject requests outside the permitted scope. The data presentation also introduced deny-by-default access and permission checks before calling tools or accessing resources.

This is easy to overlook when first exploring AI. In a real application, a data update or API call may have a much greater impact than an incorrect answer. Permissions, confirmation steps, and activity logs therefore need to be designed early.

#### 4. Evaluating and testing AI agents after deployment

Topics from "From Demo to Deployment."

The slides introduced Amazon Bedrock AgentCore Evaluations for assessing agent interactions against different criteria. According to the presentation material, it supports built-in evaluators, on-demand evaluations or evaluations using operational data, and integration with information from Amazon CloudWatch.

I noted several testing practices for AI products:

- Define sample questions and expected results before changing a prompt or model.
- Rerun tests after agent updates to detect regressions.
- Track failures at each processing step, as well as checking the final answer.
- Evaluate latency, cost, and unusual behavior as request volume increases.
- Prepare a rollback option if quality declines significantly.

I want to create a small test suite early in development. For a document chatbot, it should include questions with known answers, questions the documents cannot answer, incomplete questions, and requests for data outside the user's access permissions.

#### 5. AWS Transform and cloud migration

Presentation: "Migration at Scale with Agentic AI: AWS Transform and Beyond," by Taiki Dang.

This session introduced AI agents in cloud migration and application modernization. Engineers moving a system typically need to inspect servers, assess configurations, check dependencies, plan the migration, and validate each step. Large systems can involve substantial repetitive work.

According to the slides, AWS Transform supports discovery, assessment, and migration implementation. The speaker described three approaches:

| Approach | Description in the presentation |
| --- | --- |
| Assist | Use AI for analysis and coordination alongside existing migration tools, such as Cloud Migration Factory and runbooks |
| Automate | Use AWS Transform to automate steps from assessment to migration, with human approval checkpoints |
| Orchestrate | Combine AWS Transform, Kiro, Amazon Bedrock AgentCore, and integrations to coordinate additional work across systems and teams |

The material also introduced Model Context Protocol (MCP) for connecting tools, allowing engineers to interact with migration tasks from development environments such as Kiro. Important steps still require review and confirmation by the person responsible. This preserves control over changes that may affect a live system.

Vietnamese examples in the slides included FPT Retail's runtime modernization and MoMo's workload migration to Amazon EKS. I treated these as AWS case studies showing how businesses organize this work. Each project's results depend on its infrastructure, scope, and requirements; its figures cannot simply be applied to another system.

#### 6. Workshop A: Building an application with Kiro

Topic: "Build with Kiro: From Spec to Working Application."

One afternoon workshop covered application development with Kiro, AWS's AI-powered development environment. It used spec-driven development, which starts with clear requirements before implementation.

The workshop material described these basic steps:

1. Describe the feature or problem the application needs to address.
2. Review and revise the requirements proposed by Kiro.
3. Review the design and task plan.
4. Use the tool to generate code according to the agreed steps.
5. Run the application, test its use cases, and fix errors.

I was most interested in writing requirements before coding. A vague request to an AI tool may produce code that runs but misses the intended goal, lacks input checks, or is difficult to maintain. Clear requirements and smaller tasks also make it easier to review each part instead of reading a large amount of generated code at once.

The slides introduced a browser-based practice option through Kiro Express and AWS Workshop Studio. I saved the [Kiro Express workshop](https://catalog.workshops.aws/kiro-express) so I could revisit it after the event.

#### 7. Workshop B: Building and deploying AI agents with Amazon Bedrock AgentCore

Topic: "Build & Deploy AI Agents on Amazon Bedrock AgentCore using Vibe Coding with Kiro."

The other workshop explored the AI agent lifecycle in more detail. According to the slides, participants used Kiro to build an agent, deployed it to Amazon Bedrock AgentCore, and gradually added components needed in a cloud environment.

The workshop gave me several concepts to explore further:

- AgentCore Runtime: An environment for running AI agents.
- AgentCore Identity: Identity and access management for agents.
- AgentCore Gateway: A way to expose tools that agents can call to perform tasks.
- Deployment and monitoring: Tracking agent activity after deployment.

Participants chose between the two workshops. I have recorded both here because both were included in the post-event materials. These notes do not mean that I personally completed both practical exercises.

#### 8. Customer Spotlight: Operating AI in a business

Guest session: Hung Gia (AWS) and Bui Hoang Viet (Kyanon).

Customer Spotlight provided another perspective on applying AI to engineering work. According to the speaker's public post after the event, the discussion concerned "Beyond Single-YAML: Taming the Blast Radius of LLM Remediation in Kubernetes."

When an LLM suggests a Kubernetes configuration fix, correcting one YAML file does not guarantee that the whole system will continue to work. A small change may affect another workload or dependency. Developers need to examine the cluster context and possible consequences before applying a suggestion.

This example relates closely to using AI for coding assistance. AI may suggest a fix that looks reasonable within one file, while the developer still needs to consider the project structure, runtime environment, and test results. Reviewing changes before deployment is particularly important for systems serving real users.

### What I learned

#### Treating an AI application as a complete software system

Previously, I tended to focus on prompts and displayed results when looking at AI agent examples. After reviewing the presentations, I added other requirements to my notes: suitable data sources, restricted access, logs for investigating errors, and tests for evaluating changes.

For a small AI product, I want to start with a few testable features. Before giving an agent many tools, for example, I can define one task, write test cases, and examine the errors that occur most often.

#### How data quality affects answer quality

The RAG session drew my attention to document preparation. Connecting a language model is only part of the work; the system also needs to find the right sources, select relevant passages, and handle missing information. I need to learn more about metadata and permissions because business documents are not necessarily available to every user.

#### Choosing between AI and conventional code

A calculation or a check governed by clear rules can often be handled with deterministic code. I will favor that approach when it is easier to test and uses fewer resources. AI agents are more suitable for steps that require flexible interpretation, tool selection, or coordination of several actions based on context.

#### Writing clear requirements before asking AI to generate code

The Kiro introduction helped me organize my approach to coding assistants. I want to write requirements, a design, and a task breakdown for a small feature before coding. I will then review the generated code, run it myself, and record what needs to be changed.

#### Considering the impact of operational changes

The Kubernetes and migration examples showed how configuration changes can affect multiple components. I need to develop the habit of checking dependencies, planning post-deployment checks, and preparing a recovery option. These practices will help as I learn more about cloud computing, DevOps, and software deployment.

### Applying what I learned during my internship and studies

#### Building a small AI agent example

I could start with document question answering or an AWS knowledge lookup application. The first version would need only a selected set of documents, test questions, and a way to respond when information is missing. I could then improve retrieval or add tool calls as needed.

#### Using spec-driven development in projects

Before implementing a screen or API, I plan to record its purpose, inputs, outputs, and error cases. If I use Kiro or another AI tool, these requirements will help me check whether the generated code matches the intended behavior.

#### Practicing error tracking and quality evaluation

For a practice project, I want to log important processing steps and create test cases that I can rerun after code changes. For an AI application, I will include model refusals, missing data, and failures when calling services.

#### Continuing to study related AWS services

The event helped me choose subjects to explore next: Amazon Bedrock, AgentCore, IAM, CloudWatch, AWS Lambda, and Amazon EKS, at a level appropriate to my current knowledge. I will first learn how components work together in a small application before trying more complex architectures.

### My experience

What stood out was how much of the program focused on putting solutions into real use. As someone learning programming and AWS, I am familiar with getting a program to run locally or demonstrating a feature. The presentations showed me the additional questions to address: how to handle unexpected requests, find the causes of errors, and evaluate output quality.

I was particularly interested in "From Demo to Deployment" and Kiro. The first helped me identify criteria for developing AI agents. Kiro was closer to my daily work of reading requirements, implementing features, fixing errors, and checking results. I want to try separating requirements, design, and tasks in a small project to see whether it helps me manage the work.

The AI-ready data session also encouraged me to spend more time studying RAG. I previously tended to assume that an incorrect answer meant the prompt or model needed changing. The presentations made me pay more attention to input documents and retrieval quality. If the system retrieves the wrong passage or outdated information, changing the prompt alone will not fix the cause.

The event also introduced engineering responsibilities beyond writing code, particularly migration, access control, and deployment risk management. I want to explore these topics as I study AWS to better understand an application's lifecycle.

### Lessons to carry into future projects

After the event, I recorded several practices I want to maintain:

- Define requirements and test cases before deciding that a feature is complete.
- Check data sources, context, and access permissions in AI applications.
- Use deterministic code for tasks with clear rules and add AI where there is a suitable need.
- Record logs and track errors so that unexpected results can be investigated.
- Assess the effect on related components before changing configurations or deploying a new version.

I plan to start with a small application using AWS and gradually add testing, monitoring, and security requirements. This approach fits my current experience and gives me a way to check what I have learned.

### Event photos

![Photo with fellow attendees at AWS for Software & Financial Services Companies Day 2026](/images/4-EventParticipated/4.3-Event3/aws-software-financial-services-day-2026.png)

### References

- [AWS for Software & Financial Services Companies Day on Luma](https://luma.com/pl0ubq8b).
- [Presentation slides shared by AWS after the event](https://drive.google.com/file/d/1hSUXbc7oM8ifcoWfVR3ZRnO2D3Ecq1-2/view).
- [AWS Workshop Studio: Kiro Express](https://catalog.workshops.aws/kiro-express).
