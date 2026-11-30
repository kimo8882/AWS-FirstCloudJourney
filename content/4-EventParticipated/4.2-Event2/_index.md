---
title: "Event 2"
date: 2026-09-29
weight: 2
chapter: false
pre: " <b> 4.2. </b> "
---

# Event Report: AWS Cloud Day and AI

AWS Cloud Day and AI was a full-day event about cloud architecture, data modernization, and Agentic AI, told through real business problems. This report sums up the engineering mindset from the keynote and the standout sessions, all circling one question: what does it take for an AI-powered system to run reliably, stay under control, and deliver real value?

### Event Information

| Item     | Details                                             |
| -------- | --------------------------------------------------- |
| Date     | September 29, 2026                                  |
| Time     | 09:00–17:00 (UTC+7)                                 |
| Location | Floor 26, Bitexco Financial Tower, Ho Chi Minh City |
| Role     | Attendee                                            |

### Event Objectives

- Understand why workload characteristics, systems thinking, and operational skills have to go together.
- See how data platforms, agent architecture, and AI-assisted software development fit together across the whole application lifecycle.
- Connect enterprise case studies to decisions about reliability, security, cost, and human accountability.

### Featured Speakers

Speakers from the keynote and the 39 sessions in the program, grouped by organization.

| Organization / Group | Speakers and roles |
| --- | --- |
| Amazon / Keynote | **Dr. Werner Vogels** – Chief Technology Officer and Vice President, Amazon (Keynote) |
| AWS – Solutions Architects | **Phuc Nguyen**, **Diep Nguyen Hoang**, **Dzung Ha**, **Khoi Phan**, **Quan Phuong**, **Trung Nguyen**, **Thanh Dang**, **Taiki Dang**, **Hien** |
| AWS – Senior / Specialist Solutions Architects | **Thi Nguyen**, **Lai Trung Hieu**, **Huy Tran** – Senior Solutions Architect; **Trung Tri Nguyen** – Analytics Specialist Solutions Architect; **Toan Huynh** – Specialist Solutions Architect |
| AWS – Customer / Account Management | **Hung Hoang**, **Linh Pham** – Senior Customer Solutions Manager; **Luu Thuy Linh** – Account Manager; **Tan Huynh**, **Trung Nguyen** – Technical Account Manager |
| AWS Professional Services | **Thanh Nguyen** – Senior Delivery Consultant |
| VPBank | **Thai Hong Pham** – Head of Enterprise Data Architect; **Yen Trinh** – Application Platform Engineer |
| Techcom Securities (TCBS) | **Đoàn Thế Long** – Senior Manager, Software Engineering |
| Vietnam International Bank (VIB) | **Tuan Le** – Head of AI Center; **Hoang Nguyen** – AWS Cloud Engineer |
| TechX Corporation | **Ngô Mạnh Hà** – CEO |
| Techcom Life | **Pham Tan Anh Khoa** – Head of Technology Governance & Delivery; **Vu Quang Tam** – Project Manager, AI Initiatives |
| G-AsiaPacific Vietnam | **Vo Xuan Minh Tuan** – Senior Solutions Architect; **Phạm Thị Hồng Hạnh** – Cloud Consultant |
| FCAJ | **Phuong Nguyen Huu** – Cloud Engineering; **Bui Huy Hoang** – Data Engineer |
| VinUni | **Nguyen Duc Manh** – AI Researcher |
| Canon Vietnam | **Dinh Ngoc Hieu** – System Administrator |
| SoftwareOne Việt Nam | **Nguyen Huu Toan** – Solution Architect |
| eCloudvalley | **Vu Gia Khanh** – Solution Architect Lead |
| Cloud Kinetics | **Dung Luong Tien** – Cloud Engineer |
| Katalon | **Vu Bui** – Technical Director |
| NTQ Solution | **Phạm Minh Quang** – DevOps Engineer |
| Renova Cloud | **Nguyễn Thái Bình** – Head of DevOps |
| Datadog | **Bang Truong** – Sales Engineer |
| Vingroup | **Kha Văn** – Cloud Infrastructure Security Specialist |
| GoTymeX | **Nguyễn Trung Trực** – Senior Platform Engineer; **Huỳnh Văn Toán** – Platform Lead |

### Keynote: Systems Thinking and the Renaissance Developer

#### 1. Pick the Architecture Based on How the System Is Really Used

- A story about a major database outage at Amazon showed why one technology cannot serve every access pattern. Simple key-value lookups and relational business logic need different things, and working through those needs helped shape Dynamo.
- The lesson: choose a data store by query pattern, consistency needs, scale, and how it behaves when things fail.

#### 2. Design and Measure as if Failures Will Happen

- Tail latency exposes slow requests that averages or medians can hide. P99.9 is the latency that covers about 99.9% of observed requests; it is not the same thing as service availability.
- Fault isolation, failover tests, recovery runbooks, and GameDay drills turn "our system is resilient" into something you can actually verify. Being ready to operate also means knowing how your dependencies react during an incident.

#### 3. Grow Beyond Generating Code

- A Renaissance Developer combines curiosity, systems thinking, ownership, T-shaped skills, and good communication. Even when AI speeds up delivery, you still need to understand the business goal and explain why you chose one architecture over another.
- AI-written code still has to be checked for correctness, security, and edge cases. Engineers own what they ship to production, so they need to see the impact across the whole system.

### Key Highlights

#### 1. AI-Ready Data Platforms and Analytics

- VPBank shared how it consolidated more than 600 TB from legacy data stores into a Redshift analytics platform, combined with a lakehouse and data sharing between teams. The hard part was letting many teams analyze shared data while keeping copies, performance, and governance under control.
- Other sessions covered Amazon S3, Apache Iceberg, open catalogs, and consistent governance. How fresh the data is, where it came from, its quality, and who can access it decide whether an agent should rely on it for answers or actions.

#### 2. Building Software with AI and Verifying Quality Independently

- TCBS talked about adopting Kiro and AI-DLC and cutting development time by 26% in their project. The bigger idea is bringing AI into requirements, design, testing, documentation, and handover, instead of measuring progress by how much code it writes.
- Spec-driven development makes requirements and acceptance criteria clearer. Katalon's quality example stressed verifying AI's work independently and keeping test evidence and decisions so they can be traced later.

#### 3. Agent Architecture, Frameworks, and Operational Services

- Sessions on agent harnesses, Strands, LangGraph, and Bedrock AgentCore walked through orchestration, tool execution, state, memory, and observability. Frameworks handle the processing flow, while managed operational services take care of other parts of the system.
- The ReAct loop, MCP tools, knowledge retrieval, and splitting work across multiple agents connect reasoning to actions and outside context. But every extra agent or tool adds coordination and latency, so add them only when the task truly needs it.
- MCP and a Knowledge Server on the codebase give coding assistants AWS guidance and dependency graphs, making it easier to see how far a change reaches.

#### 4. GitOps, Platform Engineering, and Modernization

- Vinamilk's example combined AI-assisted infrastructure with GitOps, EKS, Argo CD, human approval steps, and temporary access. Related IaC sessions used pull requests to review generated Terraform/OpenTofu and to handle configuration drift.
- Moving a NestJS/Angular app from EC2/PM2 to EKS with FluxCD showed Git as the source of truth, with rollback as simple as a Git revert. An internal developer platform on EKS used Backstage, Crossplane, and Terragrunt to standardize multi-account provisioning and cut down on "open a ticket and wait."
- Sessions on EKS Hybrid Nodes and AWS Transform covered containerization, SQL Server/.NET modernization, and migrating in waves; dependencies, compatibility, and the cutover plan still need careful checks.

#### 5. Security, Workload Identity, and Controlled Autonomy

- Workload identity sessions tied IAM, STS, short-lived sessions, and identity context to least privilege across services and accounts. Getting rid of static keys is only part of it; the real work is defining which workload may do what.
- Defense in depth and governance combine data protection, evaluation, policies, and human approval. An agent's access should only grow with verified evidence, the right business authority, and a clearly named owner.
- A Landing Zone for DevOps Agent raised questions about infrastructure read access, compliance, and hidden costs. AWS Security Agent adds security reviews based on an organization's own rules and on-demand application pentesting.

#### 6. Cost Control and Observability for GenAI

- Sessions on Bedrock cost and model routing covered long prompts, repeating agent loops, traffic spikes, and picking a model based on task difficulty. Usage tracking should come with limits and a near-real-time kill switch; the most powerful model is not always the best fit for every request.
- Monitoring adds cost, safety, and answer quality on top of latency, errors, traffic, and saturation. A session on S3 storage tiering made a similar point: a cheaper tier still has to meet retrieval speed, access frequency, and recovery needs.

#### 7. Business Applications and Evidence-Based Operations

- TechcomLife showed cloud-native insurance. Amazon Quick Suite and an Enterprise Knowledge Hub connect scattered data to controlled actions; the Quick workshop covered building agents, knowledge bases, prompts, skills, and deep research.
- Fraud detection combined Iceberg/Athena, a Neptune graph, XGBoost, and GraphRAG to uncover suspicious links. In manufacturing, SCADA, Historian, and MES data were joined into an Industrial Data Fabric for analysis with context.
- GoTymeX's incident investigation used AWS DevOps Agent to correlate APM traces, Datadog metrics, and infrastructure signals across services and accounts, while TechX's Xora linked incident context to human-controlled recovery and result verification. A plausible root-cause theory still needs evidence and checks after recovery.

### Key Takeaways

- **Start from the workload:** Understand access patterns, expected quality, and business constraints before choosing a database, model, or agent architecture.
- **Engineers stay in charge:** Review requirements, proposed changes, test evidence, and rollback plans, even when AI does most of the work.
- **Production readiness is a whole-system job:** Data governance, identity, resilience, observability, and cost control have to work together.
- **Measure business results:** Look at completed tasks, reliable recovery, handover quality, and cost per useful result, not just how fast code gets written.

### My Impressions

It was my first time at a full-day event as big as AWS Cloud Day, so I felt a bit overwhelmed but also really eager. The highlight for me was Dr. Werner Vogels' keynote, especially the story about the database outage at Amazon. It made me realize that technology choices should come from how a system is actually used, not from forcing one tool onto every problem. Sessions from companies like VPBank and TCBS showed me how businesses really put AI into operation, with plenty of security, reliability, and cost requirements I had never thought about. Many thanks to the speakers; after this event I see Cloud and AI much more broadly and feel more motivated to keep learning.

---

![Checked in at the event](/images/4-EventParticipated/4.2-Event2/check-in.png)

_Checked in at the event_
