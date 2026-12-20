---
title: "Week 10 Worklog"
date: 2026-12-06
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

### Week 10 Objectives:

- Design the user interface (UI/UX) and standardize the API Contract between Frontend and Backend.
- Author the **Workshop Overview** (`workshop-overview.md`) detailing the six-layer architecture and request flow.
- Specify the least-privilege IAM permission matrix and the presigned URL audio upload workflow.
- Coordinate with the Deployment sub-team to keep architecture documents aligned with the provisioned AWS infrastructure.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | ---- | ---------- | --------------- | ------------------ |
| 2 | - Design wireframes and user flows (UI/UX) for 4 main screens: Cognito Sign-in, Topic Selection, Real-time Speaking Room (with `maxSeconds` countdown), and Mistake History. <br> - Align JSON payload structures and environment variables between Frontend and Backend. | 30/11/2026 | 30/11/2026 | <https://vite.dev/guide/> <br> <https://docs.aws.amazon.com/apigateway/latest/developerguide/welcome.html> |
| 3 | - Write Part 1 of **Workshop Overview** (`workshop-overview.md`): system goals and component roles across the six architectural layers. <br> - Specify frontend security controls: mandatory HTTPS via CloudFront for browser microphone access and private S3 access via OAC. | 01/12/2026 | 01/12/2026 | <https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html> <br> <https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/Introduction.html> |
| 4 | - Define the least-privilege IAM permission matrix for 3 roles: `Lambda API`, `Lambda Worker`, and `IAM Role (Sonic)` (with scoped session policy and `userId` session tag). <br> - Design the secure audio upload flow to S3 Audio via short-lived presigned URLs and a 30-day S3 Lifecycle expiration rule. | 02/12/2026 | 02/12/2026 | <https://docs.aws.amazon.com/IAM/latest/UserGuide/introduction.html> <br> <https://docs.aws.amazon.com/AmazonS3/latest/userguide/UsingPresignedUrl.html> |
| 5 | - Write Part 2 of `workshop-overview.md`: explain the 13-step request flow and key technical notes (calling `InvokeModelWithBidirectionalStream` with text events and limiting Worker concurrency to avoid throttling). <br> - Design the system prompt and fixed JSON output schema for Lambda Worker mistake analysis. | 03/12/2026 | 03/12/2026 | <https://docs.aws.amazon.com/bedrock/latest/userguide/what-is-bedrock.html> <br> <https://docs.aws.amazon.com/lambda/latest/dg/welcome.html> |
| 6 | - Review alignment between the architecture design and the actual infrastructure provisioned during the week (S3, CloudFront, IAM, SQS/DLQ, CloudWatch Alarms). <br> - Update the architecture diagram and documentation to reflect deployment adjustments. | 04/12/2026 | 04/12/2026 | <https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/WhatIsCloudWatch.html> |

### Week 10 Achievements:

- Completed UI/UX designs for the 4 core screens and finalized the API Contract for the team.
- Finished the architecture overview (`workshop-overview.md`) covering Voice Broker, Bedrock bidirectional streaming, and security controls.
- Completed the least-privilege IAM specification and presigned URL audio upload workflow.
- Verified that design documents match the actual AWS infrastructure deployed by the team.
