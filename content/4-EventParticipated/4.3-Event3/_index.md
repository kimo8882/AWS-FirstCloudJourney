---
title: "Event 3"
date: 2026-10-24
weight: 3
chapter: false
pre: " <b> 4.3. </b> "
---

# Event Report: October MEET UP

### Event Information

| Item     | Details                                             |
| -------- | --------------------------------------------------- |
| Date     | October 24, 2026                                    |
| Time     | 09:00–12:00 (UTC+7)                                 |
| Location | Floor 26, Bitexco Financial Tower, Ho Chi Minh City |
| Role     | Attendee                                            |

### Purpose

Learn about AI agents, how to share resources across accounts, and how to run security checks on AWS.

### Featured Speakers

- **Kiệt Trần** – AI Engineer, Revve AI.
- **Long Huỳnh** – DevSecOps, Styl Solution.
- **Thịnh Nguyễn** – Styl Solution.
- **Xuân An** – Leader, AWS Student Builder Group HCMUTE.
- **Khoa Kiều** – Tech Lead, ACB.
- **Nghi Danh** – AWS Community Builder.

### Sessions

#### Session 1: Hear, Think, Speak – Voice AI in Vietnamese

- The demo had an AI call a Cloud Engineer candidate and run a roughly three-minute interview in Vietnamese, then produce a transcript, a summary, and a score on its own.
- The call followed a set order: greeting → experience → two technical questions → questions from the candidate → goodbye.
- The STT → LLM → TTS chain has to understand Vietnamese well, cope with people cutting in, keep latency low, and check the content before speaking it aloud.

#### Session 2: AWS Resource Access Manager

- Lets several accounts share subnets, Transit Gateways, and Resolver rules instead of each account building its own copy.
- The owning account still manages the resources; who can use them is controlled through RAM permissions, IAM, and SCPs.
- A great fit for companies with many teams and accounts that want to manage networking in one place.

#### Session 3: AWS Continuum / Security Agent

- The agent reviews designs, Terraform code, and PRs/MRs on GitHub/GitLab, leaves comments right on the problem lines, and suggests fixes.
- It can pentest SIT/UAT environments with test accounts, trace chains of linked vulnerabilities, and return an attack graph with evidence. After a fix, the test needs to run again.
- When running it, keep an eye on login flows, business context, and how many task-hours it uses.

#### Session 4: Amazon Bedrock AgentCore

- Runtime runs agents in a separate MicroVM per session, with versioning and separate DEV/PROD endpoints.
- Memory keeps short-term conversation history (STM) and extracts long-term information (LTM) in the background so it can be reused later.
- Available strategies: Summary, User Preferences, Semantic (knowledge), and Episodic (how a task was handled before).

#### Session 5: Kiro Crew

- Agents help review code and watch systems around the clock. The demo had an agent collect job-market data and draw charts as Artifacts right inside the chat.
- Auto Compact shrinks the context; Break down context shows how many tokens each part uses. Old memories should be cleaned up to keep usage down.
- Permissions must be limited so the agent cannot delete infrastructure on its own or accidentally leak secrets and credentials.

### Takeaways

- **Voice AI needs more than a good model:** the whole STT → LLM → TTS chain has to handle Vietnamese, interruptions, and latency, and check content before it is spoken.
- **Share infrastructure, but keep control:** AWS RAM lets many accounts reuse subnets and Transit Gateways without rebuilding them, yet access still needs tight management through RAM permissions, IAM, and SCPs.
- **Security should run alongside development:** review code and PRs and pentest early in SIT/UAT; after fixing something, test it again instead of calling it done.
- **Manage context and memory well:** keep short-term and long-term memory separate, compact the context, and clear out old memories so the agent remembers the right things without wasting tokens.
- **Limit what the agent can do:** grant only the permissions it needs, check its output, and never let it delete infrastructure or expose secrets and credentials on its own.

### My Impressions

I really enjoyed this MEET UP because it covered everything from AI to networking and security, which showed me many different sides of AWS. The Vietnamese AI interview demo surprised me the most; I did not expect an AI to talk that naturally and score a candidate like that. My favorite part was the Kiro Crew Q&A, because the speakers went straight to very practical topics like tokens, memory, and agent permissions — exactly the things I was wondering about while building AI features for our team project. After this session I understood that building an agent is not just about getting it to run; you also have to think about cost and safety. Thank you to all the speakers for sharing such useful knowledge.

---

![Checked in at the event](/images/4-EventParticipated/4.3-Event3/check-in.png)

_Checked in at the event_
