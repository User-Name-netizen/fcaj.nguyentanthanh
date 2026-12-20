---
title: "Week 9 Worklog"
date: 2026-11-29
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---

### Week 9 Objectives:

- Finalize the **AI SpeakApp** project topic, assign roles between the Design and Deployment sub-teams, and align on project scope.
- Complete upper-intermediate to advanced labs directly supporting AI SpeakApp: IAM Roles & Conditions, edge protection with AWS WAF, and event-driven processing with Amazon SQS/SNS.
- Practice monitoring serverless workloads with Amazon CloudWatch and AWS X-Ray, learn how to request AWS service quota increases, and explore Amazon AI services.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | ---- | ---------- | --------------- | ------------------ |
| 2 | - Team kickoff meeting to finalize **AI SpeakApp**, split responsibilities between Design/Documentation and Deployment teams. <br> - Define project scope: focus on the core serverless architecture, excluding phoneme-level pronunciation scoring and CI/CD pipelines. | 23/11/2026 | 23/11/2026 |  |
| 3 | - Grant Application Access to AWS Services with IAM Roles <br> - IAM Role & Condition <br> - AWS Web Application Firewall | 24/11/2026 | 24/11/2026 | <https://000048.awsfcaj.com/> <br> <https://000044.awsfcaj.com/> <br> <https://000026.awsfcaj.com/> <br> <https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles.html> <br> <https://docs.aws.amazon.com/waf/latest/developerguide/waf-chapter.html> |
| 4 | - Working with Amazon SNS <br> - Building Event-Driven Architectures with Amazon SNS and SQS <br> - Serverless - Order Processing with SQS-SNS | 25/11/2026 | 25/11/2026 | <https://000059.awsfcaj.com/> <br> <https://000077.awsfcaj.com/> <br> <https://000083.awsfcaj.com/> <br> <https://docs.aws.amazon.com/sns/latest/dg/welcome.html> <br> <https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/welcome.html> |
| 5 | - Amazon CloudWatch Hands-on <br> - Serverless - Monitoring Serverless Applications with CloudWatch and X-Ray | 26/11/2026 | 26/11/2026 | <https://000008.awsfcaj.com/> <br> <https://000085.awsfcaj.com/> <br> <https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/WhatIsCloudWatch.html> <br> <https://docs.aws.amazon.com/xray/latest/devguide/aws-xray.html> |
| 6 | - Requesting a Service Quota Increase <br> - Exploring Amazon AI Services | 27/11/2026 | 27/11/2026 | <https://000063.awsfcaj.com/> <br> <https://000056.awsfcaj.com/> <br> <https://docs.aws.amazon.com/servicequotas/latest/userguide/intro.html> <br> <https://docs.aws.amazon.com/bedrock/latest/userguide/what-is-bedrock.html> |

### Week 9 Achievements:

- Finalized the AI SpeakApp topic, workshop scope, and team task allocation.
- Practiced least-privilege IAM Roles with Conditions and AWS WAF rules to protect edge and API endpoints.
- Built event-driven workflows using Amazon SQS and SNS, laying the foundation for asynchronous transcript analysis and system alerts in AI SpeakApp.
- Configured Amazon CloudWatch logs/alarms and AWS X-Ray tracing for Lambda, reviewed the AWS Service Quota increase process, and explored Amazon AI services.