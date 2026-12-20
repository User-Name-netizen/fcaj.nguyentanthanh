---
title: "Blogs Posted"
date: 2026-12-15
weight: 3
chapter: false
pre: " <b> 3. </b> "
---

# Retry Is Not Enough: Designing a Self-Healing Data Reconciliation Pipeline on AWS Serverless

Hi everyone,

While designing an audio upload workflow on AWS Serverless, I ran into a very practical problem: a user uploads an audio file to Amazon S3 successfully, yet the application stays stuck in the “processing” state. The cause is a Lambda failure when updating the session in Amazon DynamoDB; after several failed retries, the message is moved to a Dead-Letter Queue (DLQ). As a result, the file is already stored in S3, while its metadata in DynamoDB was never updated.

This scenario shows that retries only handle transient failures; they do not guarantee data consistency across services. In this post, I share how to add a **Self-Healing Data Reconciliation Pipeline** to detect, classify, and resolve these discrepancies.

## Architecture Overview

This design combines the standard event-driven processing flow with a scheduled reconciliation flow and a batch audit pipeline:

- **Amazon S3:** stores audio files uploaded by users.
- **Amazon DynamoDB:** stores metadata, session details, and processing states.
- **Amazon EventBridge:** receives events from S3 and routes them to the queue.
- **Amazon SQS and DLQ:** buffers messages, handles retries, and isolates failed messages.
- **AWS Lambda:** processes primary events, scans for discrepancies, and executes recovery logic.
- **EventBridge Scheduler:** triggers the reconciliation workflow on a schedule.
- **Amazon CloudWatch and Amazon SNS:** monitors the system and sends alerts when anomalies occur.
- **S3 Inventory, DynamoDB Export to S3, AWS Glue, and Amazon Athena:** supports large-scale batch data auditing; **Amazon QuickSight** can be added if dashboard visualization is needed.

### Figure 1. Self-Healing Data Reconciliation Pipeline Architecture

![Self-Healing Data Reconciliation Pipeline Architecture for AWS Serverless](/images/3-BlogsPosted/architecture.jpg)

## The Problem Scenario

A typical audio upload flow goes through the following steps:

1. The user uploads an audio file to Amazon S3 successfully.
2. S3 emits an event for the new object and sends it through EventBridge to Amazon SQS.
3. Lambda polls the message from SQS to update the corresponding metadata in DynamoDB.
4. Writing to DynamoDB fails (for example, due to timeout, throttling, or a logic error).
5. SQS automatically retries the message according to the configured retry policy.
6. Once retries are exhausted, the message is moved to the DLQ.

At this point, the state across components becomes inconsistent:

| Component | State After Failure |
| --- | --- |
| Amazon S3 | Audio file already exists |
| Amazon DynamoDB | Session is still in `UPLOADING` |
| Application | Displays the wrong status (still shows processing) |

If the system relies only on retries, the message sits in the DLQ and the data between S3 and DynamoDB remains out of sync until someone intervenes manually.

## Why Retries Are Not Enough

In an event-driven architecture, each service operates independently and communicates via events or messages rather than sharing a single distributed transaction. A successful write to S3 does not guarantee that the subsequent write to DynamoDB will succeed.

Retries simply repeat the failed operation, which works well for brief network glitches or throttling. They do not verify whether the object actually exists in S3, nor do they compare it against DynamoDB to repair the state. That is why a dedicated **Data Reconciliation** layer is needed.

## Building the Self-Healing Data Reconciliation Pipeline

Instead of blindly overwriting records whenever a mismatch appears, I split the workflow into four clear steps:

### 1. Detection - Finding Discrepancies

EventBridge Scheduler periodically triggers a Lambda function to scan for sessions stuck in the `UPLOADING` state longer than expected, then calls `HeadObject` on S3 to check whether the actual file exists.

To quickly query potentially stuck records, you can use a DynamoDB Global Secondary Index (GSI). However, keep in mind that GSIs only support *eventual consistency*. Therefore, GSI results should only be used to build the list of records to inspect; before making any changes, always re-read the latest item from the base table using a **Strongly Consistent Read (`ConsistentRead=true`)**.

### 2. Classification - Categorizing Mismatches

After verifying the actual state, discrepancies fall into three main categories:

| Scenario | Handling Approach |
| --- | --- |
| File exists in S3, but DynamoDB is still `UPLOADING` | Verify file details and current session state, then advance to the next processing step |
| File does not exist in S3, but DynamoDB records it as present | Check elapsed wait time and upload status before marking as failed or routing to another branch |
| File exists in S3, but no matching metadata is found in DynamoDB | Attempt to correlate the file with a session; if information is insufficient, route to manual review |

### 3. Recovery - Restoring Consistency

Confirmed discrepancies are sent to a **Recovery Queue**. A Recovery Worker (Lambda) consumes each message and executes the following sequence:

1. Re-read the latest session state from the DynamoDB base table (`ConsistentRead=true`).
2. Re-verify the object's existence in S3 using `HeadObject`.
3. Choose the appropriate action based on the discrepancy type.
4. Update DynamoDB using a **Conditional Write**.

For example, if the file exists in S3 but the session is still stuck in `UPLOADING`, the worker updates the status with a `ConditionExpression` (such as `#status = :uploading`). This prevents overwriting data if the primary flow happened to finish just milliseconds earlier.

### 4. Idempotency and Grace Period

In distributed systems, duplicate event or message delivery is completely normal. Because of this, the Recovery Worker must be **idempotent**:

- Always read and verify the latest state before writing.
- Only update when the business condition still holds.
- Reprocessing the same message must not cause duplicate side effects.
- Route cases that lack enough information for safe auto-recovery to a DLQ or alert for human review.

Additionally, configure a **Grace Period** (for example, 5-10 minutes) before reconciling. Scanning too early risks interfering with files that are still being uploaded or processed normally by the main Lambda function.

## Adding Batch Data Auditing

Alongside scheduled reconciliation, systems with large data volumes can add a batch audit pipeline for full-dataset verification:

1. **S3 Inventory** exports a scheduled list of objects in the bucket (daily or weekly).
2. **DynamoDB Export to S3** exports table data to S3 (note: this requires Point-in-Time Recovery (PITR) to be enabled).
3. **AWS Glue** catalogs and prepares data from both exports.
4. **Amazon Athena** runs SQL queries to cross-check and identify mismatched records.
5. **Amazon QuickSight** (optional) visualizes discrepancy trends over time on a dashboard.

The batch audit flow runs through the following services:

![Batch Audit Flow](/images/3-BlogsPosted/optional.png)

This approach catches silent drift that real-time flows might miss: orphaned S3 files without metadata, metadata pointing to missing files, or sessions stuck for extended periods. Keep in mind that **S3 Inventory is designed for periodic auditing, not real-time detection**, so it complements rather than replaces event-driven processing.

## Key Takeaways

Designing this architecture highlighted a few important points:

- **Retries and reconciliation solve different problems:** retries handle transient failures, while reconciliation repairs cross-service state drift.
- **Do not rely blindly on GSI reads:** always re-read from the base table with `ConsistentRead=true` and verify directly against S3 before writing.
- **Design for idempotency from the start:** assume events and messages can be duplicated, and use `ConditionExpression` to protect state transitions.
- **Not every case should be auto-repaired:** automate only when the state is unambiguous; uncertain cases still need a DLQ and operational alerts.

## Conclusion

In Serverless and event-driven architectures on AWS, data spread across services like S3 and DynamoDB can easily drift out of sync if you rely solely on retries. Combining fast event-driven processing, a controlled scheduled reconciliation pipeline, and a batch audit layer keeps the system resilient while protecting long-term data integrity.

## References

**Related AWS Documentation:**

1. Amazon S3 Event Notifications: https://docs.aws.amazon.com/AmazonS3/latest/userguide/EventNotifications.html
2. Amazon SQS Dead-Letter Queues: https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-dead-letter-queues.html
3. DynamoDB Read Consistency: https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/HowItWorks.ReadConsistency.html
4. DynamoDB Condition Expressions: https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Expressions.ConditionExpressions.html
5. Amazon S3 Inventory: https://docs.aws.amazon.com/AmazonS3/latest/userguide/storage-inventory.html
6. Exporting DynamoDB Table Data to Amazon S3: https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/S3DataExport.HowItWorks.html

## Post Link

https://www.facebook.com/groups/awsstudygroupfcj/permalink/2371631426935149
