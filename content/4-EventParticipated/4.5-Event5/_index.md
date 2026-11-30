---
title: "Event 5"
date: 2026-11-14
weight: 5
chapter: false
pre: " <b> 4.5. </b> "
---

# Event Report: November MEET UP

### Event Information

| Item     | Details                                             |
| -------- | --------------------------------------------------- |
| Date     | November 14, 2026                                   |
| Time     | 09:00–12:00 (UTC+7)                                 |
| Location | Floor 26, Bitexco Financial Tower, Ho Chi Minh City |
| Role     | Attendee                                            |

### Purpose

Find out what an AI prototype needs before it can go to production, and how Amazon Bedrock AgentCore helps run agents safely and at scale.

### Featured Speakers

- **Trần Phương Huyền** – AI Engineer Fresher, FPT Software.
- **Nguyễn Lâm Anh** – AI Engineer, FCAJ.
- **Huỳnh An Khương** – AI Engineer, FPT Software.
- **Nguyễn Quốc Bảo** – Cloud Engineer, AWS First Cloud AI Journey.
- **Khang Dương** – FCAJ member.

### Sessions

#### Session 1: From Prototype to Production – Taking Enterprise AI to the Cloud Safely, Reliably, and at Scale (Khang Dương)

- The whole talk used a restaurant story: a prototype is like a home kitchen, enterprise AI is a restaurant chain, and the cloud is the central kitchen.
- AI in school only has to be accurate on a clean, fixed dataset; AI in a business has to create value with real, ever-changing data for millions of users, around the clock.
- A real AI system is more than a model: it needs a data pipeline, monitoring, and four pillars — security (KMS, IAM, Guardrails), elastic scaling (Lambda, Auto Scaling, Load Balancer), reliability (health checks, retries, failover, alarms), and cost (pay-per-use, right-sizing, caching).
- Use AI wisely: let a large model coordinate, give simple jobs to small and cheap models, and cache questions that come up again and again.

#### Session 2: Enterprise Challenges and Amazon Bedrock AgentCore (Nguyễn Lâm Anh)

- Prototypes struggle to reach production because every team rebuilds the same agent setup; the Duolingo story showed how much a shared agent platform is worth.
- Strands Agents SDK builds the agent inside the application (model plus tools, such as an order lookup tool), while AgentCore Runtime runs it on managed compute with isolated sessions and automatic scaling.
- AgentCore takes care of the runtime, but the team still owns business rules, data, tools, and testing.
- The AgentCore picture: Runtime, Identity, Gateway, Memory, and Observability.

#### Session 3: From Prototype to Production – Real Case Studies (Trần Phương Huyền)

- Three big challenges when moving agents to production: security and scale, integration and context, and observability and evaluation.
- Cox Automotive standardized its foundation on AgentCore (Runtime, Identity, Guardrails, Memory, Observability), shipping 17 agent solutions out of 57 ideas and cutting fleet repair estimates from 8–48 hours to about 30 minutes.
- Mobileye chose a hybrid design: tickets stay on-premises while a cloud support agent pulls live data through MCP, automating 66% of tickets with a 98% success rate.
- When an agent gets something wrong it does not throw an error like normal code, so every run must be traced and graded (code checks, LLM-as-a-judge, red teaming), with targets set before you start building.

#### Session 4: The Core of Agent – What's Inside AgentCore (Nguyễn Quốc Bảo & Huỳnh An Khương)

- **Identity:** inbound auth checks which user is calling the agent, outbound auth checks whether the agent may access resources on that user's behalf; the Workload Access Token carries both the agent's and the user's identity.
- **Gateway:** turns existing APIs and tools into MCP tools with tool search, fine-grained access control, and private connectivity, so the agent does not need a separate integration for every tool.
- **Memory:** short-term memory stores the raw conversation turns; long-term memory pulls out preferences, summaries, and past episodes into a vector store, split by namespace and encrypted.
- **Observability:** OpenTelemetry-based traces for tokens, tool calls, and LLM calls, integrated with CloudWatch.
- In a real application: multi-agent patterns with Strands (routing, sequential, parallel, evaluator–optimizer), the ReAct loop, RAG, human-in-the-loop approval, and Langfuse for tracing.

### Takeaways

- A demo that works is only the beginning; security, scaling, reliability, and cost need to be planned from day one.
- Agents are only truly useful when they can reach real systems and data, with clear permissions for what they are allowed to touch.
- Log and evaluate every agent run and set targets before building, because an agent can be wrong without ever raising an error.

### My Impressions

I am really glad and thankful that the speakers spent their time and effort sharing knowledge that will help me down the road. Having heard all this in advance, I will feel much less lost if I get the chance to work at large companies and join big projects. The amount of new knowledge was huge, but it was also genuinely engaging and cleared up many questions I had as someone just starting out with Cloud and AWS.

---

![Checked in at the event](/images/4-EventParticipated/4.5-Event5/check-in.webp)

_Checked in at the event_
