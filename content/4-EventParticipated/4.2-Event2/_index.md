---
title: "Event 2"
date: 2026-12-12
weight: 2
chapter: false
pre: " <b> 4.2. </b> "
---

# Reflection on “FCAJ x FPTU: Cloud Mastery”

- **Event Name:** FCAJ x FPTU: Cloud Mastery - CloudOps Enterprise in Action
- **Date & Time:** 9:00 AM - 12:00 PM, Saturday, December 12, 2026
- **Location:** 26th floor, Bitexco Financial Tower, 02 Hai Trieu Street, Sai Gon Ward, Ho Chi Minh City
- **Role:** Attendee

### Event Objectives

- Learn about the role of **CloudOps** in operating enterprise infrastructure reliably, securely, and cost-effectively
- Explore how to integrate security into development, choose deployment strategies, and control when features are released
- Learn how to automate infrastructure builds, resilience testing, and recovery on AWS
- Understand options for connecting networks across multiple AWS accounts and the principles of designing **high availability (HA)** for enterprise systems

### Speakers

- **Duy Khanh** - SCJ Admin
- **Phuc Khang** - FCAJ Member
- **Le Tan Luc** - Cloud Native Engineer, LBC Corporation
- **Nguyen Van Duy Khiem** - DevSecOps Engineer, STYL Solutions
- **Do Hoang Hieu** - CloudOps practitioner at an enterprise

### Key Highlights

#### Session 1: From Secure Code to Safe Release

- **CloudOps in the enterprise:** An overview of infrastructure, access, cost, monitoring, security, and networking operations that support multiple development teams.
- **Security with Snyk:** Scanned source code, dependencies and CVEs, container images, and Infrastructure as Code (IaC); integrated security checks early in the CI/CD process through a **shift-left** approach.
- **Deployment strategies:** Compared **Rolling**, **Blue-Green**, and **Canary** deployments in terms of traffic shifting, deployment speed, rollback capability, and infrastructure cost; also discussed the risks of Big Bang deployments.
- **Separating deployment from release:** Used **Feature Flags** with LaunchDarkly to control which users can access new features, gradually expand a release, or quickly turn off a feature if an issue occurs.

#### Session 2: Beyond Traditional CloudOps on AWS

- **Traditional CloudOps challenges:** When multiple teams depend on operations staff to provision environments, manual processes can create bottlenecks and slow development.
- **Build - standardize infrastructure:** Turn infrastructure into reusable templates and self-service workflows so development teams can request consistent environments instead of relying on individually handled requests.
- **Break - proactively validate:** Run controlled failure experiments with AWS Fault Injection Service (FIS) to observe how the system responds before a real incident occurs.
- **Heal - detect and recover:** Combine CloudWatch, EventBridge, Step Functions, and Lambda or Systems Manager Automation to detect anomalies, determine an appropriate action, roll back when suitable, and verify the outcome.
- **Applying AI progressively:** Distinguish rule-based automation from AI Ops, which analyzes metrics and logs to suggest causes, and Agentic Ops, which can take limited actions within its permissions. Risky actions still require human approval, and all actions should be recorded.

#### Session 3: VPC Peering & Transit Gateway: Connecting the Sky

- **Networking fundamentals:** Reviewed VPCs, CIDR blocks, subnets, Availability Zones, and route tables using a bank's mobile app, payment, and fraud systems as examples.
- **VPC Peering:** Creates a direct connection between two VPCs and works well for smaller architectures; as the number of VPCs grows, the number of connections and the effort to manage them also increase.
- **AWS Transit Gateway:** Uses a hub model to connect multiple VPCs and accounts centrally; traffic flows are managed with attachments, route tables, associations, and propagation.
- **Segmentation and sharing:** Uses AWS RAM to share a Transit Gateway across an organization while separating development and production traffic with appropriate route tables.
- **Enterprise networking:** Covered centralized NAT Gateways and firewalls, inspection VPCs, on-premises connectivity through Site-to-Site VPN or Direct Connect, and considerations such as cost and symmetric routing.

#### Session 4: Advanced High Availability on AWS

- **Failure scenarios:** Discussed instance or Availability Zone failures, NAT Gateway failures, and health checks that do not reflect the application's actual condition. A multi-AZ design alone does not guarantee availability.
- **Recovery metrics:** Explained **RTO** (target recovery time), **RPO** (the maximum acceptable amount of data loss), and **SLO** (service-level objective).
- **Capacity and static stability:** Maintain enough spare capacity for the remaining infrastructure to handle traffic when an AZ fails, rather than relying entirely on provisioning resources during an incident.
- **Health checks and recovery:** Configure health checks carefully to avoid replacing resources unnecessarily when a dependency such as a database has an issue; account for startup time and load balancer target deregistration.
- **Resilience testing:** Introduced options such as AWS Fault Injection Service and zonal shift to test architectural assumptions, find hidden dependencies, and evaluate recovery capabilities.

### Key Takeaways

#### Security and Software Releases

- Detecting issues early in source code, dependencies, containers, and IaC can reduce the cost of fixing them later.
- Deployment and release are different: code may be deployed while Feature Flags determine which users can access the feature.
- Rolling, Blue-Green, and Canary deployments have different trade-offs in time, resources, and rollback capability; choose a strategy based on the system's risk profile.

#### CloudOps Automation

- Standardized infrastructure and self-service reduce waiting time between development and operations teams.
- Validate resilience with controlled experiments rather than relying only on architecture diagrams or assumptions.
- Automated recovery should include verification. AI-assisted operations need permission boundaries, appropriate approval mechanisms, and audit logs.

#### Networking and High Availability

- VPC Peering works well for a small number of connections; Transit Gateway centralizes management as an architecture expands across VPCs and accounts.
- Design route tables and connectivity policies clearly to separate environments, restrict traffic, and prevent unintended access.
- Measure HA with RTO, RPO, and SLO, while accounting for capacity, dependencies, health checks, and recovery behavior when an AZ fails.

### Applying What I Learned at Work

- Integrate scans for source code, dependencies, containers, and IaC into pull requests or CI to find security issues early.
- Choose a deployment strategy that fits the application; consider Canary or Blue-Green deployments with Feature Flags to reduce release risk.
- Standardize infrastructure templates and self-service workflows; design alerting, rollback, and post-recovery verification processes.
- For systems with multiple VPCs, evaluate Transit Gateway, separate route tables for each environment, and an appropriate on-premises connectivity model.
- When designing HA, define RTO/RPO/SLO, plan capacity for an AZ failure, and test failure scenarios in a safe environment.

### Event Experience

The **“FCAJ x FPTU: Cloud Mastery”** workshop gave me a practical view of the work involved in bringing an application to the cloud and operating it in an enterprise environment. The sessions covered the full path from secure coding and controlled releases to CloudOps automation, AWS networking, and highly available system design.

#### Practical and Easy-to-Visualize Topics

- Examples of multiple development teams sharing infrastructure helped me understand why enterprises need standardized CloudOps processes instead of handling every request individually.
- Comparing Rolling, Blue-Green, and Canary deployments with Feature Flags clarified the difference between deploying code and making a feature available to users.
- The simulated banking architecture, with separate VPCs for mobile, payment, and fraud systems, illustrated how Transit Gateway supports multi-account connectivity.

#### Lessons from Demos and Discussions

- The Build-Break-Heal approach showed that automation is not only about deploying quickly; it also requires controlled testing and verification after recovery.
- The AZ failure and health-check scenarios highlighted that an architecture that appears redundant can still have single points of failure or hidden dependencies.
- Interactive questions and real-world examples helped connect AWS concepts with enterprise requirements for security, operations, and reliability.

#### Event Photos

![Event 2 check-in photo](/images/event2.jpg)

> The Cloud Mastery workshop helped me understand the journey from secure coding and controlled deployments to system operations and recovery. My main takeaway is to prepare for failures early, measure availability, and keep automation within well-defined safeguards.
