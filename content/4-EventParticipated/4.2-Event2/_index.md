---
title: "Event 2"
date: 2026-09-29
weight: 2
chapter: false
pre: " <b> 4.2. </b> "
---

# Event report: AWS Cloud Day & AI Day Hanoi 2026 - Watch Party Ho Chi Minh City

On 29 September 2026, I attended AWS Cloud Day & AI Day Hanoi 2026 - Watch Party Ho Chi Minh City at the AWS office on the 26th floor of Bitexco Financial Tower. The main event took place at JW Marriott Hotel Hanoi. Attendees in Ho Chi Minh City could watch presentations streamed from Hanoi and meet the local technology community.

As I am studying AWS during my internship, I wanted to hear how engineers and businesses apply cloud and AI technologies in their work. Agentic AI and AI-assisted software development were particularly relevant to my interests. The watch party gave me another perspective on what it takes to introduce new technology into a product that people already use.

### Event information

- Event name: AWS Cloud Day and AI Day Hanoi 2026 - Watch Party Ho Chi Minh City.
- Date and time: 08:00 to 17:00, Tuesday, 29 September 2026 (GMT+7).
- Watch party location: 26th floor, Bitexco Financial Tower, 2 Hai Trieu Street, Saigon Ward, Ho Chi Minh City.
- Main event location: JW Marriott Hotel Hanoi, Hanoi.
- Organizer: Amazon Web Services (AWS).
- Format: A watch party in Ho Chi Minh City featuring a livestream of the keynote and selected technical sessions from Hanoi, combined with in-person networking.
- Topics: AWS Cloud, generative AI, agentic AI, application modernization, data, and software development workflows.

### Event objectives

AWS Cloud and AI Day Hanoi provided technology updates, shared customers' implementation experiences, and brought technical practitioners together with AWS experts. The watch party allowed people in Ho Chi Minh City to follow the livestreamed sessions without traveling to Hanoi.

I was interested in how businesses decide whether an AI solution is ready for use. When studying independently, I usually start by making a feature work. The program's topics drew my attention to the other requirements: input data, security, testing, usage costs, and monitoring when something goes wrong.

The event also gave me an opportunity to explore careers in cloud computing, DevOps, and AI-enabled application development. These fields require programming and infrastructure knowledge, along with an understanding of how different system components work together.

### Speakers and program

AWS listed the following speakers and guests for the keynote program at the main event in Hanoi:

- **Dr. Werner Vogels:** CTO of Amazon.com.
- **Eric Yeo:** Country General Manager for Malaysia, Vietnam, and Indochina at AWS.
- **Mai Le:** Director of Product Management at Katalon.
- **Dr. Jens Lottner:** Chief Executive Officer of Techcombank.

These speakers were part of the main event in Hanoi. I attended the Ho Chi Minh City watch party and accessed presentations through the livestream; I did not meet these speakers in person at Bitexco.

#### Overall agenda for the Hanoi event

| Time | Activity in the AWS program |
| --- | --- |
| 07:30 | Registration and exhibition |
| 09:00 | Keynote |
| 10:15 | Break and networking |
| 11:00 | Technical sessions |
| 12:05 | Lunch and networking |
| 13:10 | Technical sessions resume |
| 14:50 | Break |
| 15:20 | Afternoon technical sessions |
| 17:00 | Event closes |

This is the overall agenda published by AWS for the Hanoi event. The Ho Chi Minh City watch party streamed selected content. Attendance at Bitexco does not imply attendance at every session, workshop, or activity in Hanoi.

### Event highlights

#### Keynote: Using cloud and AI to solve practical problems

The keynote focused on how organizations use AWS to develop products, modernize systems, and apply AI. Agentic AI was discussed as an emerging approach in which AI systems coordinate multiple processing steps, use tools, and work with data to complete tasks.

This topic helped me understand why trying an AI model with a few prompts is not enough to evaluate an application. For a system with real users, I need to define which tasks AI is allowed to perform, how results are checked, and what happens when the model gives an incorrect answer or a tool fails to respond.

I was also interested in examples of cloud adoption in businesses. Large systems often have interconnected storage, data processing, access management, and monitoring components. Even a small feature change can affect other components without appropriate testing and deployment procedures.

#### Builders x AI: Developing software with agentic AI

One session introduced for the Ho Chi Minh City watch party was "Building software like never before with agentic AI," part of the Builders x AI track. The official AWS agenda included a watch party entry for this session.

The topic prompted me to consider how AI fits into software development. A developer needs to analyze requirements, define the program structure, write code, test it, and fix errors. AI can help with some of these steps, particularly when instructions are clear and enough project context is provided.

The final product still needs to meet specific criteria. If I ask AI to generate an API, for example, I must review the data structures, exception handling, input validation, and access controls. Code that works for a sample case may still need work before deployment.

One practice I want to adopt is writing requirements and test cases before using AI tools to help implement a feature. This gives me a basis for evaluating the code instead of relying entirely on the generated result.

#### Challenges in deploying AI agents to production

The Hanoi event's technical session catalog included "From Demo to Deployment: Solving Agentic AI's Toughest Challenges." This topic relates to a problem I often encounter when reading about AI: a demo may work well with test data, while a real system must handle less predictable situations.

When exploring an AI agent application, I need to consider:

- Observability: Record logs, traces, and tool calls so that task failures can be investigated.
- Reliability: Design tests and define how to handle unexpected results from the model or dependent services.
- Security: Limit the agent's access so that it cannot read or modify data outside its permitted scope.
- Cost and latency: Consider model call counts, response times, and operating costs as usage grows.

Many of these requirements also apply to conventional web applications. Adding model-based processing makes output evaluation and behavior control more complex.

#### Data, AI-ready foundations, and security

The Hanoi program also included "Build an AI-ready data foundation." I understood this topic as preparing well-organized, high-quality data that AI applications can use.

When I first studied retrieval-augmented generation (RAG), I thought connecting a model to a document store was the most important part. Further study showed me that document preparation also needs attention: whether the information is current, whether it contains duplicates, whether it can answer the user's question, and whether the user has permission to read it.

For a company question-answering system, I need to use only authorized documents, retrieve passages relevant to the question, and clearly handle cases where the documents do not contain an answer. These principles apply even to a small project.

#### Cloud migration and application modernization

AWS also listed "Migration at Scale with Agentic AI: AWS Transform and Beyond" in the Hanoi event catalog. This topic explores using AI for tasks that involve multiple steps and often take substantial engineering time, including assessing existing systems, planning migrations, and supporting cloud deployment.

Studying migration helped me see why a system needs to be assessed before choosing a solution. An older application may have issues with operating system versions, databases, network connections, or library dependencies. Moving it to the cloud without checking these factors may simply carry existing risks into the new infrastructure.

As an AWS learner, I want to start with small examples, such as deploying an application on EC2, configuring access permissions, and checking connectivity, before exploring more complex migration processes.

#### Meeting the AWS community in Ho Chi Minh City

The watch party also provided a space to meet people in person at the AWS office in Ho Chi Minh City. Watching a technical program together gave people interested in cloud and AI topics to discuss.

I appreciated being able to access content from a large event locally. When I heard a new term or example, I could note it for further study while also having an opportunity to connect with others in the field.

### What I learned

#### Distinguishing an AI demo from an application ready for operation

A demo usually focuses on showing that the main feature works. An application in use also needs authentication, access permissions, error monitoring, and operating cost considerations. These criteria should be part of the initial requirements, rather than added only after implementation.

#### Using AI in a development workflow

AI can help me analyze requirements, suggest a project structure, write repetitive code, or propose test cases. I still need to understand the code and the reasons behind technical decisions. Before considering a feature complete, I need answers to questions such as "Does this API validate its inputs?" and "What happens if an external service fails?"

#### How data and security affect AI quality

When an AI agent retrieves data from multiple sources, incorrect data or poorly configured access permissions can lead to unwanted results. I need to learn more about data quality, IAM, and access controls, especially when building applications with user accounts or internal data.

#### Understanding development options on AWS

The event gave me further reasons to keep studying AWS fundamentals. Learning EC2, S3, IAM, CloudWatch, and Lambda will help me understand the components behind a cloud application. With that foundation, I can better assess which services meet particular deployment, security, and cost requirements.

### Applying what I learned

After the event, I identified several tasks to work on:

1. Write clearer requirements before coding. For each feature, record the inputs, expected results, error cases, and tests before asking AI to help generate code.
2. Try a small application on AWS. Deploy a simple application, learn its service configuration, and check connectivity, permissions, and error logs.
3. Explore CloudWatch and IAM. Practice reading logs, monitoring a system, and applying least-privilege access to each component.
4. Experiment with a document-based AI feature. Start with a small dataset, explore retrieval, and evaluate answers that are correct, incorrect, or unsupported.
5. Record what I do not yet understand. When I encounter a new term in a presentation or AWS documentation, research it, create a small example, and record the result in my internship journal.

These are goals for work after the event. I will consider them complete only after implementing and testing them myself.

### My experience

The watch party allowed me to take part in a large AWS program from Ho Chi Minh City. I went to Bitexco to watch content streamed from Hanoi and spend time with people interested in cloud and AI.

While studying, I often encounter new service and tool names without knowing how they relate to one another. The event's topics helped me organize my learning: an application needs a clear purpose, its data needs to be reliable, and its operation needs monitoring and controls. I paid particular attention to AI-assisted software development because I can practice it in my current learning projects.

I also recognized that I need more experience deploying and operating applications. Alongside implementing features, I want to practice reading logs, testing APIs, and investigating unexpected behavior. After the event, I plan to continue with small examples and record the errors I encounter, as well as the final results.

The watch party encouraged me to follow more AWS community activities. For future events, I want to prepare questions, note resources to read, and choose a topic to practice soon afterward. I think this will help me make more sustained use of what I learn at these sessions.

### Event photos

![Group photo with fellow attendees at the AWS Cloud Day & AI Day Watch Party in Ho Chi Minh City](/images/4-EventParticipated/4.2-Event2/anhminhchung.jpg)

*Photo documenting my attendance at Event 2 — the AWS Cloud Day & AI Day Watch Party in Ho Chi Minh City, together with fellow attendees.*

### References

- [AWS Cloud and AI Day Hanoi 2026: Program overview](https://aws.amazon.com/events/cloud-day-hanoi/)
- [AWS Cloud and AI Day Hanoi 2026: Official agenda](https://aws.amazon.com/events/cloud-day-hanoi/agenda/)
- [AWS Cloud & AI Day Vietnam 2026: Watch Party in Ho Chi Minh City (AWS Builder Center)](https://builder.aws.com/post/3JPC5pe2ZdvsCp134Z1ntLhF3fp_p/aws-cloud-and-ai-day-vietnam-2026-watch-party-in-ho-chi-minh-city-sep-29)
