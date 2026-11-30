---
title: "Event 1"
date: 2026-09-26
weight: 1
chapter: false
pre: " <b> 4.1. </b> "
---

# Event Report: The Thinking Behind Building the Bot

**The Thinking Behind Building the Bot** was a talkshow co-hosted by **CMC Global and VietAWS**. It focused on how to think when building an AI Agent: starting from programming problems, moving to real business use, and asking how much a bot should be allowed to decide on its own.

### Event Information

| Item       | Details                                                                                |
| ---------- | -------------------------------------------------------------------------------------- |
| Date       | Saturday, September 26, 2026                                                           |
| Time       | 09:00–12:00 (UTC+7)                                                                    |
| Location   | 26th Floor, Bitexco Financial Tower, 2 Hai Trieu Street, Saigon Ward, Ho Chi Minh City |
| Organizers | CMC Global × VietAWS                                                                   |
| Role       | Attendee                                                                               |

### Event Objectives

- See what makes an AI Agent different from a chatbot: it does not just answer, it also picks tools and works step by step toward a goal.
- See how an agent can help business and development teams in different time zones by keeping ticket context, logging progress, flagging issues, and acting only within agreed limits.
- Get to know the AI Agent Challenge and hear about Cloud & AI skills, real projects, and career paths.

### Featured Speakers

- **Bùi Nhật Trường** – Technical Leader, CMC Global.
- **Nguyễn Gia Hưng** – Head of Solutions Architect, AWS.

### Key Highlights

#### 1. Event Schedule

| Time (UTC+7) | Activity                                  | What it covered                                                                     |
| ------------ | ----------------------------------------- | ----------------------------------------------------------------------------------- |
| 09:00–09:30  | Buildathon Kickoff                        | The challenge, its goals, how it is judged, and an overview of AWS Cloud and GenAI. |
| 09:30–09:45  | Ice-breaking                              | Getting to know each other and getting ready to work in teams.                      |
| 09:45–10:30  | Talkshow: Building a Career in Cloud & AI | Industry views, real projects, and job opportunities.                               |
| 10:30–10:45  | Q&A                                       | Questions about AWS, GenAI, careers, certifications, and the challenge.             |
| 10:45–11:15  | AI Agent Challenge                        | Prompt engineering, RAG, knowledge bases, and agent concepts.                       |
| 11:15–11:20  | Closing Remarks                           | Wrap-up, learning materials, and community activities.                              |

#### 2. The Thinking Behind an Agent

The main part of the session explained how an AI Agent understands context, uses memory, chooses its next step, and supports a developer the way a teammate would. That leads to the real design questions: which work should go to the agent, and how much should the system decide by itself?

The speakers looked at this from several angles: software development, business applications, and a challenge about understanding how a bot works. Besides the technical talks, there was also time to meet companies, chat, and even take part in interviews.

#### 3. Demo: Business and Dev Working Across Time Zones, with QA

- The demo showed a business team and a development team in different time zones. After the developers had logged off, the business team kept sending tickets, and an AI Agent picked them up.
- The agent worked on the requests, wrote down what it did and what went wrong, and left notifications so the developers could review everything the next morning. It was a clear example of an agent helping teams work without being online at the same time, while keeping the context intact.

### Key Takeaways

#### 1. Set a Clear Goal and Design the Work Loop

- Spell out the task, what "done" means, which tools the agent may use, and when it should stop. In an LLM-based agent, the model only suggests the next step; the application code is what actually calls the allowed tool and passes the result back. See [how AWS describes agent orchestration](https://docs.aws.amazon.com/bedrock/latest/userguide/agents-how.html).
- The ticket demo showed that progress notes should separate what is finished, what is blocked, and what the developer needs to do next. For QA work, saying "done" should come with test results, or a clear note of what still needs checking.

#### 2. Context, Memory, and RAG Are Three Different Things

- Conversation history keeps context during an exchange; memory needs a clear way to store and recall information. RAG looks up relevant documents to back an answer, which is not the same as remembering what a user asked before. See [AgentCore Memory](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/memory.html) and [Bedrock Knowledge Bases](https://docs.aws.amazon.com/bedrock/latest/userguide/knowledge-base.html).
- When handing over across time zones, the developer needs to see the original request, what the agent already did, and the open questions. Keeping ticket state and looking up documents are separate jobs; source quality and who can see the data still need their own checks.

#### 3. Give the Agent Permissions That Match the Risk

- Only hand out the tools the agent needs and always validate parameters. Anything that touches important data or systems should have an approval step and a way to roll back; the model's choice never replaces proper authorization. AWS's [user confirmation for agent actions](https://docs.aws.amazon.com/bedrock/latest/userguide/agents-userconfirmation.html) is one example.
- Track completion rate, failure cases, latency, and cost, and look at traces when the agent behaves unexpectedly. These checks are what turn a nice demo into an application that can keep running and improving. See [AgentCore Observability](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/observability.html).

### My Impressions

This was the first event I joined during my internship, so I was a little nervous at first, but the more I listened the more excited I got. What stuck with me most was the time-zone demo: it was the first time I saw an AI Agent pick up tickets, take notes, and report back to developers just like a member of the team. The career talk on Cloud & AI and the Q&A also showed me which skills I should work on next. I really appreciate the CMC Global and VietAWS speakers for taking the time to share; thanks to this session, AI Agents and AWS feel a lot less intimidating to me.

### References

- [Event program and poster](https://luma.com/8fe9vvps)
- [CMC Global Careers: event recap](https://vn.linkedin.com/company/cmc-global-careers)
- [AWS: What are AI Agents?](https://aws.amazon.com/what-is/ai-agents/)
- [AWS: AgentCore Memory](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/memory.html)
- [AWS: Amazon Bedrock Knowledge Bases](https://docs.aws.amazon.com/bedrock/latest/userguide/knowledge-base.html)
- [AWS: Agent action confirmation](https://docs.aws.amazon.com/bedrock/latest/userguide/agents-userconfirmation.html)
- [AWS: AgentCore Observability](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/observability.html)

---

![Checked in at the event](/images/4-EventParticipated/4.1-Event1/check-in.png)

_Checked in at the event_
