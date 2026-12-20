---
title: "Event 3"
date: 2026-12-19
weight: 3
chapter: false
pre: " <b> 4.3. </b> "
---

# Summary Report: “AWS FCAJ & DurrowJones: The Software Factory”

- **Event Name:** AWS FCAJ & DurrowJones - The Software Factory
- **Time:** 09:00 - 12:00, Saturday, December 19, 2026
- **Location:** 26th Floor, Bitexco Financial Tower, 02 Hai Trieu Street, Saigon Ward, Ho Chi Minh City
- **Role:** Attendee

### Event Objectives

- Understand the shift from standalone coding agents to a secured, scalable **Software Factory** with automated verification
- Examine the three-layer anatomy of a coding agent, the role of context, and real-world risks in Agentic Software Engineering
- Discuss 5 core tensions across speed, quality, autonomy, safety, and junior engineer learning
- Learn from **DurrowJones**'s production Software Factory model and identify the 3 core capabilities for the next generation of engineers

### Speakers

- **Anurag (Anu)** - CEO, DurrowJones
- **Nguyen Hoai Nhan** - AI Engineering Lead, DurrowJones

### Key Highlights

#### Session 1: From Coding Agents towards the Software Factory

- **The shift in software development:** Software is moving from being written solely by human teams to being largely built by AI systems, redefining how engineers write and review code.
- **The role of Context:** Agents need four areas of context beyond a prompt: **Codebase** (architecture, tech stack), **Documents** (specs, ADRs, API contracts, runbooks), **Business Rules** (domain constraints, compliance), and **History** (past decisions and prior failures).
- **Three-layer Anatomy of a Coding Agent (Claude Code):** Consists of the **Foundation Model** (reasoning, planning, tool-call generation), the **Inner Harness** (agentic loop, tool execution, permissions, context compaction, subagents), and the **Outer Harness** maintained by the team (`CLAUDE.md`, Skills, MCP, Hooks, Governance).
- **Benchmark progress:** Autonomous issue resolution rose from 33.4% (Claude 3 Opus) to 80.9% (Opus 4.5) and approached 95.0% on SWE-bench Verified (archived in Sep 2026 in favor of harder benchmarks like FrontierCode 2.0 and FrontierSWE v2).
- **Six challenges in Agentic Software Engineering:** *Speed Gap* (verification becomes the bottleneck), *Security Gap* (prompt injection), *Compliance Gap* (data residency), *Cost Gap* (token spend), *Comprehension Debt* (working code nobody fully understands), and *Intent Debt* (code does not explain *why*).

#### Session 2: 5 Tensions in AI-Led Software Engineering

- **Speed vs. Quality:** Fast code is not a win if it keeps breaking in production.
- **Autonomy vs. Control:** Higher AI autonomy means lower human visibility (from *AI suggests, you write* to *AI runs alone*). A 3:00 AM scenario where an agent ships a security-sensitive feature without human review highlights the need for clear control boundaries.
- **Generation vs. Verification:** The AI that builds the code should not be the only entity checking it.
- **Power vs. Safety:** Limiting an agent's permissions reduces uncertain outcomes.
- **Productivity vs. Learning:** Engineers build judgment by writing code, fixing bugs, and seeing impact; when AI handles entry-level tasks, junior engineers need new ways to develop *Good judgment*.

#### Session 3: Software Factory - Concepts & Learnings

- **Turning manual steps into infrastructure:** A Software Factory standardizes four pillars: **Intake rules** (which issues agents pick up), **Workspaces** (pre-built environments), **Verification** (automated checks before humans look), and **The engineer** (accountable decision-making).
- **Automated verification before human review:** When up to 100 AI agents write code in parallel, an **Auto verification** layer filters failures so AI fixes them first; humans only review and approve changes that pass automated checks.
- **DurrowJones's Software Factory (5 Human Gates, G1-G5):** The workflow runs through `Interview -> Triage -> G1 (Product Owner picks work) -> Plan -> Tests Driven -> G2 (Architect approves plan & tests) -> Build -> Review -> G3 (Developer approves PR) -> UAT -> G4 (Product Owner accepts result) -> G5 (Release Manager approves go-live) -> Production`.
- **Calibrating autonomy:** Custom industry apps, complex business rules, strict compliance, and sufficient budgets warrant more gates. Core principle: *"Start with more gates. Remove one only when you trust the results."*

#### Session 4: The Next Generation of Engineers

- **Systems Thinking:** Understanding how models, data, infrastructure, and business logic interact in production. In a *Refund* example covering payment provider, inventory, ledger, and notifications, key rules are documented as an **ADR** (*"A refund is a new ledger record, never an edit"*) and added to `CLAUDE.md`.
- **Engineering Judgement:** Writing clear acceptance criteria, reviewing validation reports critically, and blocking substandard releases.
- **System Ownership:** Taking accountability for production reliability; a 2:00 AM wrong-refund incident requires an **As-built note**, a **Decision log**, and a **Runbook** so the system can explain itself without its author.
- **How junior engineers learn now:** Shifting from typing faster to owning decisions: writing acceptance criteria, drafting ADRs with rationale, reviewing validation reports, owning runbooks, and maintaining a **Knowledge Hub** (`CLAUDE.md`, `decisions.md`, `checklist.md`).

### Key Takeaways

#### Coding Agent Architecture and Context

- What sets a team apart is building the **Outer Harness** (conventions, context, tools, and governance), rather than simply calling a model.
- Missing context and undocumented decisions quickly accumulate **Comprehension Debt** and **Intent Debt**, creating serious maintenance risks.
- Every AI adoption choice involves trade-offs among speed, quality, autonomy, and safety, depending on the project.

#### Operating a Software Factory

- Automated verification is essential to scale parallel AI agents without overwhelming human reviewers.
- The **5-gate model (G1-G5)** shows that humans remain accountable at critical checkpoints for scope, architecture, code quality, acceptance, and release.
- The safest adoption path is to start with more gates and remove one only after consistent trust is earned.

#### Developing Next-Generation Engineering Skills

- Engineering value is shifting from *producing code* to *producing reliable outcomes*.
- **Systems Thinking**, **Engineering Judgement**, and **System Ownership** are the three core capabilities needed to direct AI tools rather than passively accept their output.
- Maintaining a **Knowledge Hub** (`CLAUDE.md`, `decisions.md`, `checklist.md`) keeps both new teammates and AI agents aligned on project context.

### Applying to Work

- Maintain a **Knowledge Hub** (`CLAUDE.md`, `decisions.md`, `checklist.md`) in project repositories to standardize conventions and record architectural decisions (ADRs).
- Combine test-driven development (TDD) with automated verification (linting, schema checks, unit tests) before manual review when using coding agents.
- Add clear *decision logs* and incident *runbooks* (covering DLQ handling, throttling, and budget alerts) to current cloud/serverless projects.
- Separate code generation from verification and enforce explicit approval gates for security-sensitive or production-impacting changes.

### Event Experience

Attending **“The Software Factory”** hosted by **AWS FCAJ** and **DurrowJones** on Saturday morning (December 19, 2026) at the AWS Vietnam Office offered a candid, practical perspective on the future of software engineering.

#### Practical perspective from leadership and engineering
- **Anurag (Anu)** and **Nguyen Hoai Nhan** addressed both opportunities and hard challenges, such as *Comprehension Debt*, *Intent Debt*, and how DurrowJones runs its 5-gate Software Factory for European clients.

#### Engaging scenario discussions
- Real-world scenarios (a 3:00 AM autonomous security deployment and a 2:00 AM refund incident) made the boundary between automation and human ownership concrete and memorable.

#### Some event photos
![Event 3 check-in photo](/images/event3.jpg)

> Overall, the workshop gave me a structured, realistic view of Agentic Software Engineering and clarified the habits and skills needed to grow as a next-generation software engineer.
