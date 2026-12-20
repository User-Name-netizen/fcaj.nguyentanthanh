---
title: "Self-Assessment"
date: 2026-12-14
weight: 6
chapter: false
pre: " <b> 6. </b> "
---

During the 12-week **First Cloud AI Journey - AWS Workforce Bootcamp**, I had the chance to organize my cloud computing knowledge and apply it directly to our team project, **"AI SpeakApp"**, a real-time English speaking practice application on AWS. Our team designed, deployed, and tested the serverless architecture end-to-end, covering live voice conversations with Amazon Bedrock Nova 2.5 Sonic and post-session transcript storage and analysis. My main responsibilities were researching the relevant AWS services, connecting the end-to-end flow, reviewing permissions, session quotas, and operating costs, and running UI tests on the deployed app.

## 1. Knowledge and Skills Gained

### 1.1 Technical Knowledge

- Learned how the six architectural layers fit together: CloudFront and S3 for the static UI; Cognito and API Gateway for request authentication; Lambda for business logic; Bedrock for voice processing; DynamoDB for persistence; SQS/DLQ for background decoupling; and CloudWatch, SNS, and AWS Budgets for monitoring.
- Gained hands-on understanding of bidirectional streaming with Nova 2.5 Sonic and how Lambda (Worker) sends transcripts via `TEXT` events for asynchronous analysis, validates JSON responses, and stores mistakes in DynamoDB.
- Saw in practice how the Voice Broker and AWS STS issue temporary credentials with narrow session policies, and why permissions need to be separated across the browser, Lambda (API), and Lambda (Worker).
- Worked with session quota controls in `VoiceSessions` (active session locks, usage duration, heartbeats, and `expiresAt`) alongside `voice_enabled`, retries, and concurrency limits.
- Recognized that AWS Budgets only provides cost alerts, and that our USD 76.50/month estimate for 100 MAU depends on traffic assumptions that should be tracked further under real usage.

### 1.2 Practical Skills

Throughout the project, I practiced the following skills:

- Breaking down requirements into architectural components and mapping the flow from user sign-in and session requests through live conversation and transcript analysis.
- Reviewing permission boundaries across Cognito, STS, Lambda functions, and two separate S3 buckets, and defining how WAF, session policies, and presigned URLs fit into the security design.
- Connecting business requirements to DynamoDB schemas, SQS queues, DLQ handling, and operational alarms.
- Documenting cost assumptions, running end-to-end UI tests on the deployed system, and recording remaining limitations in the project documentation.

### 1.3 Teamwork and Work Habits

Working with the team helped me improve several day-to-day habits:

- Looking up official AWS documentation whenever a technical question came up.
- Cross-checking constraints between services and writing down the reasoning behind each design choice.
- Keeping progress transparent and aligning specifications between the Design and Deployment sub-teams.
- Taking feedback constructively and presenting technical flows step by step so teammates could review them easily.

## 2. Self-Assessment Table

| No. | Criteria | Comments | Good | Fair | Average |
| --: | -------- | -------- | :--: | :--: | :-----: |
| 1 | Discipline and work ethic | Attended program sessions and briefings regularly; kept the Worklog updated and met team deadlines. | ✅ | ☐ | ☐ |
| 2 | AWS and serverless knowledge | Solid grasp of the core services and how they work together after real deployment; still need deeper practice with Infrastructure as Code (IaC). | ☐ | ✅ | ☐ |
| 3 | Willingness to learn | Read AWS documentation independently on new mechanisms and adjusted the design whenever gaps showed up. | ✅ | ☐ | ☐ |
| 4 | Sense of responsibility | Completed assigned tasks on time and double-checked that numbers across architecture, security, and cost estimates stayed consistent. | ✅ | ☐ | ☐ |
| 5 | Problem-solving | Spotted potential failure modes early and tested the main flows; need more practice with load testing and complex edge cases. | ☐ | ✅ | ☐ |
| 6 | Teamwork | Contributed to documentation, shared progress updates, ran cross-checks, and reviewed technical decisions with teammates. | ✅ | ☐ | ☐ |
| 7 | Time management | Tracked progress with the Worklog; next time I should allocate time earlier for testing and bilingual document review. | ☐ | ✅ | ☐ |
| 8 | Overall outcome | The team completed the design, deployment, and end-to-end testing; advanced operational items (IaC, CI/CD, dashboards) remain for future work. | ☐ | ✅ | ☐ |

## 3. Strengths

### 3.1 Tracing Systems End-to-End

When researching a solution, I usually trace a request from the moment a user signs in until the transcript is stored and analyzed. This helped me spot cross-service dependencies that are easy to overlook, such as Lambda (Worker) sharing Bedrock's 20-concurrent-stream quota with live users, which makes concurrency limits necessary.

### 3.2 Attention to Security Boundaries and Operations

Besides checking that the main flow works, I make a point of asking about least-privilege permissions, preventing duplicate sessions, and handling background failures. That pushed us to include DLQs, CloudWatch/SNS alarms, and AWS Budgets in the design from the beginning rather than patching them in later.

### 3.3 Documenting Technical Decisions

During team discussions, I made a habit of writing down each service's role along with its assumptions in our shared docs. That gave everyone a clear basis to challenge architecture choices and cost numbers instead of only looking at a high-level diagram.

## 4. Areas for Improvement

### 4.1 Measuring Performance and Cost at Larger Scale

The system is deployed and verified on our core end-to-end scenarios, but testing so far has been at small scale. I still need to measure response latency and real token usage under higher concurrency to compare more accurately against our USD 76.50/month estimate.

### 4.2 Evaluating Mistake Analysis on Broader Sample Data

The transcript analysis pipeline works and returns valid JSON against our schema, but building a broader set of sample conversations across proficiency levels (A2 to C1) would help evaluate accuracy and fine-tune the prompt.

### 4.3 Deeper Testing of Security and Load Edge Cases

Beyond the completed test cases (TC01-TC08), a few scenarios have not been tested directly yet, including the AWS WAF 429 rate-limit rule, Bedrock/DynamoDB throttling, and mid-session network drops during heartbeats.

### 4.4 Infrastructure Automation and Faster Issue Reporting

Most AWS resources were provisioned manually through the Console. I want to learn more about Infrastructure as Code (CDK/Terraform), CI/CD pipelines, and CloudWatch Dashboards to view metrics in one place. Also, when reporting blockers to teammates, I should attach relevant logs and the steps already tried to speed up troubleshooting.

## 5. Improvement Plan

For the next phase and future projects, I plan to focus on five concrete steps:

1. Run light load tests on both the voice stream and Worker analysis flows, recording real latency and token counts to refine the AWS Pricing Calculator estimate.
2. Add tests for the AWS WAF 429 rate-limit rule, throttling alarms for Lambda/Bedrock/DynamoDB, and mid-session disconnects.
3. Build a sample transcript set across multiple English levels to tune Nova 2.5 Sonic's mistake-analysis prompt.
4. Move manually created resources into AWS CDK or Terraform, add CI/CD, and set up a centralized CloudWatch Dashboard.
5. Keep updating weekly progress and test results so technical conclusions are always backed by data.

## 6. Conclusion

Over the 12 weeks of building AI SpeakApp, I gained practical experience combining AWS serverless services into a working AI application with clear controls over access, session duration, and asynchronous processing. Our team completed the design, deployment, and end-to-end testing; my next steps are automating infrastructure with IaC, running load tests, and gathering more real operational metrics.
