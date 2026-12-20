---
title: "Event 1"
date: 2026-10-24
weight: 1
chapter: false
pre: " <b> 4.1. </b> "
---

# Reflection on “First Cloud AI Journey: Weekly Meet Up”

- **Event Name:** First Cloud AI Journey: Weekly Meet Up
- **Date & Time:** 09:00 - 12:00, Saturday, October 24, 2026
- **Location:** 26th Floor, Bitexco Tower, 02 Hai Trieu Street, Saigon Ward, Ho Chi Minh City
- **Role:** Attendee

### Event Objectives

- Learn about enterprise use cases and implementation experiences with **Cloud, Voice AI, and AI Agents**
- Explore ways to improve Vietnamese voice conversation experiences on AWS
- Learn how to share AWS resources across multiple accounts and incorporate security assessments into the development workflow
- Get familiar with **Amazon Bedrock AgentCore** and ways to apply AI assistants to everyday work

### Speakers

- **Kiet Tran** - AI Engineer, Revve AI
- **Long Huynh** - DevSecOps, Styl Solution
- **Thinh Nguyen** - Styl Solution
- **Xuan An** - Leader, AWS Student Builder Group HCMUTE
- **Khoa Kieu** - Technical Lead and **Nghi Danh** - AWS Community Builder

### Key Highlights

#### Session 1: Vietnamese Voice-AI Contact Center on AWS

- **Conversation architectures:** Compared cascade models using STT/ASR, language processing, and TTS with speech-to-speech and full-duplex approaches; each offers different latency and task-handling capabilities.
- **System design:** Explored a call flow using SIP, WebRTC, noise cancellation, end-of-turn detection, and an AI model to generate spoken responses.
- **Latency and Vietnamese language optimization:** The speaker shared results for a question-and-answer turn in the presented solution, along with challenges such as regional accents, background noise, and pronunciation of abbreviations.
- **Live demo:** An AI agent called to conduct an initial interview for a Cloud position. The session also emphasized recording call content, checking quality, and having a human evaluate the results.

#### Session 2: AWS Resource Access Manager (RAM)

- **Cross-account resource sharing:** Used RAM to share AWS resources, such as subnets or VPCs, across accounts in an AWS Organization; some scenarios also support sharing across Regions or outside the organization.
- **Access management:** Combined granted permissions with IAM policies and Service Control Policies (SCPs) to restrict the actions that recipient accounts can perform.
- **Monitoring and deployment:** Used CloudTrail to trace sharing activity and managed sharing configurations with CloudFormation or Terraform.

#### Session 3: AWS Security Agent

- **Infrastructure design review:** Analyzed IaC configurations to identify design risks, such as placing a server in a public subnet when that does not meet security requirements.
- **Source code review:** Integrated security checks into pull requests or CI/CD to detect issues and suggest fixes early.
- **Application testing:** Security Agent can simulate user actions to test an application. The speaker advised running penetration tests in **SIT/UAT** environments rather than production, and independently verifying findings.

#### Session 4: Amazon Bedrock AgentCore - Runtime and Memory

- **AgentCore Runtime:** Learned about the environment for managing agent execution, endpoints, and sessions. The presentation introduced MicroVMs on EC2 Spot as an option for optimizing costs.
- **Deployment workflow:** Packaged an agent, uploaded a container to ECR or a file to S3, and then deployed it through the runtime. The speaker also discussed quota limits that may affect experimentation.
- **Memory tiers:** Short-term memory stores conversation turns within a session; long-term memory extracts information such as summaries, preferences, and knowledge to support future sessions. Long-term memory writes are handled asynchronously.
- **Context isolation:** Associating conversation data with the appropriate session and identity helps prevent context from leaking between conversations.

#### Session 5: Kiro Crew

- **Remote and scheduled tasks:** The demo ran Kiro on EC2, connected it to Telegram for requests, and scheduled AWS service checks and summary briefings.
- **Code review support:** Built a pull request review application based on a system prompt, skills, and standards documentation. The AI could leave comments on GitHub for developers to review and address.
- **Visual report generation:** Demonstrated gathering job information from multiple sources and creating a dashboard or artifact.
- **Context management and safety:** Discussed auto-compact, inspecting context usage, cleaning up unnecessary memory, controlling sensitive actions, and limiting secret exposure.

### Key Takeaways

#### AI and Voice AI Architecture

- Latency, Vietnamese speech recognition quality, and noise handling all directly affect the conversational experience.
- Do not rely solely on English benchmarks; test models with data and scenarios that reflect the actual use case.
- AI can support initial interviews, but people still need to review the results and remain responsible for final decisions.

#### AWS Governance and Security

- AWS RAM helps organize resource sharing; combine it with least-privilege permissions, SCPs, and CloudTrail for governance and auditing.
- Checking IaC, source code, and applications early helps identify risks before deployment; automated findings still need verification.
- Penetration testing should take place in an appropriate test environment, not directly in production.

#### Building and Operating AI Agents

- Runtime and memory are important components when moving agents from experimentation into operation.
- Manage sessions and context deliberately to prevent data mix-ups, unnecessary context usage, or unexpected costs.
- When running agents automatically, restrict permissions, require approval for risky actions, and protect confidential information.

### Applying What I Learned at Work

- When designing a multi-account AWS environment, consider using **AWS RAM** with IAM policies, SCPs, and CloudTrail to share resources in a controlled way.
- Integrate IaC and source code reviews into pull requests or CI/CD; run security testing in SIT/UAT and verify findings before remediation.
- When building an agent, define its sessions and short-term/long-term memory, and choose a runtime that fits cost and scalability requirements.
- For AI-powered development tools, limit access, review memory and context, and require confirmation before actions that could affect infrastructure.

### Event Experience

The **“First Cloud AI Journey: Weekly Meet Up”** meetup gave me an opportunity to hear speakers share practical Cloud and AI experiences. The five sessions covered Voice AI architecture, multi-account resource governance and security, agent operations, and applying AI to software development workflows.

#### Technical Experiences and Live Demos

- The Voice AI phone interview helped me better understand how a system combines speech recognition, a language model, and speech synthesis.
- The AWS Security Agent demo showed how infrastructure design, source code, and applications can be assessed early in the development process.
- The Kiro demo stood out for connecting through Telegram, running scheduled tasks, reviewing pull requests, and generating visual reports.

#### Q&A and Lessons Learned

- Questions about regional accents, background noise, GitLab access, and operating costs showed that real-world deployment requires balancing quality, security, and cost.
- AI agents can automate many tasks, but their permissions and approval workflows should be designed carefully rather than allowing unrestricted access to systems.
- I also realized that learning from the community and asking questions helps connect foundational knowledge with problems being solved in businesses.

#### Event Photos

![Event 1 check-in photo](/images/event1.jpg)

> The **First Cloud AI Journey: Weekly Meet Up** gave me a more practical perspective on building and operating Cloud, security, and AI Agent solutions. My main takeaway was the need to balance user experience, cost, and safety when bringing AI solutions into use.
