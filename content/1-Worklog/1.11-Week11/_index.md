---
title: "Week 11 Worklog"
date: 2026-12-13
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---

### Week 11 Objectives:

- Build end-to-end test cases and sample data for conversation topics.
- Create the 100-MAU traffic assumption model (`Giả định lưu lượng.docx`) and estimate monthly costs in **AWS Pricing Calculator**.
- Coordinate with the Deployment sub-team to update AWS Budgets alert thresholds and run User Acceptance Testing (UAT).
- Finalize the architecture overview and cost analysis sections on the Hugo report website and review all deliverables.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | ---- | ---------- | --------------- | ------------------ |
| 2 | - Design end-to-end test cases covering both happy paths (sign-in, voice session request, live conversation, mistake analysis) and edge cases (429 rate limits on WAF/Voice Broker, failed messages routed to DLQ). <br> - Prepare seed data for the `Topics` table (conversation topics and AI roleplay prompts). | 07/12/2026 | 07/12/2026 | <https://docs.aws.amazon.com/waf/latest/developerguide/waf-chapter.html> <br> <https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-dead-letter-queues.html> |
| 3 | - Build the **Traffic Assumptions** model for 100 MAU (8 sessions/user/month, 5 minutes/session, 800 sessions/month, ~12,000 API requests, ~4 GB audio recordings/month). <br> - Estimate speech token volume (~25 tokens/second) and text token volume for Bedrock cost calculations. | 08/12/2026 | 08/12/2026 | <https://aws.amazon.com/bedrock/pricing/> <br> <https://docs.aws.amazon.com/nova/latest/userguide/speech.html> |
| 4 | - Run detailed cost estimation in **AWS Pricing Calculator** for Tokyo (`ap-northeast-1`) and N. Virginia (CloudFront WAF), converting Nova 2.5 Sonic Speech and Text pricing via Nova Lite units. <br> - Finalize the monthly estimate (~USD 66.91 - 76.50/month including CloudFront Web ACL) and export the PDF report. | 09/12/2026 | 09/12/2026 | <https://calculator.aws/> <br> AWS Pricing Calculator Report (PDF) |
| 5 | - Hand off the cost estimate to the Deployment sub-team to update the **AWS Budgets** threshold to USD 80/month. <br> - Integrate the architecture overview, system diagrams, and cost breakdown into the team's **Hugo** report site. | 10/12/2026 | 10/12/2026 | <https://gohugo.io/documentation/> <br> <https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-managing-costs.html> |
| 6 | - Participate in full-system UAT with the Deployment sub-team on the CloudFront environment, verifying UI behavior and backend data flows against the design. <br> - Review all documentation, screenshots, and team worklogs before resource cleanup and final submission. | 11/12/2026 | 11/12/2026 | <https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/WhatIsCloudWatchLogs.html> <br> <https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html> |

### Week 11 Achievements:

- Completed the end-to-end test suite and sample topic dataset for the application.
- Finalized the 100-MAU traffic model and AWS Pricing Calculator report (USD 76.50/month, within the USD 80/month budget).
- Completed UAT together with the Deployment sub-team, confirming the deployed system works as designed.
- Published the overview and cost analysis sections on Hugo and aligned all team documentation and worklogs.
