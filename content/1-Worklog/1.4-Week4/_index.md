---
title: "Week 4 Worklog"
date: 2026-11-02
weight: 4
chapter: false
pre: " <b> 1.4. </b> "
---

### Week 4 Objectives:

* Move the messaging design from LocalStack to AWS with a CloudFormation stack: the SNS topic, three SQS queues, three DLQs, subscriptions and filter policies.
* Integrate the publish side into the services: publish events to SNS only after the transaction has committed.
* Integrate the consume side: read SQS with long polling and delete a message only after it is processed successfully, so failed messages move to the DLQ on their own.
* Make sure the consumers process messages idempotently, because SQS may deliver a message more than once.
* Write tests for the SNS → SQS flow and verify it end to end on AWS.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| :-: | :--- | :----------: | :-------------: | :--- |
| 2 | - Write the CloudFormation template `05-messaging.yaml`: <br>&emsp; + SNS topic `ridenow-prod-events` <br>&emsp; + Three queues `matching`, `payment`, `notifications`, each with its own DLQ <br>&emsp; + Turn on SSE-SQS encryption, a 60-second visibility timeout, and 14-day retention on the DLQs <br>&emsp; + Redrive policy with `maxReceiveCount` as a stack parameter <br> - **Hands-on:** <br>&emsp; + Deploy the stack to the team's AWS account and check the resources in the console | 02/11/2026 | 02/11/2026 | - [AWS::SNS::Topic](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-resource-sns-topic.html) <br> - [AWS::SQS::Queue](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-resource-sqs-queue.html) |
| 3 | - Finish the subscription part of the template: <br>&emsp; + Three SNS → SQS subscriptions with raw message delivery <br>&emsp; + Filter policy on the `type` field in the message body (`FilterPolicyScope: MessageBody`) <br>&emsp; + SQS queue policy that only lets the right topic send messages to the queue <br> - Export the topic ARN and the queue URLs through Outputs for other stacks and services to use. <br> - **Hands-on:** <br>&emsp; + Publish each event type with the AWS CLI and check the message lands in the right queue | 03/11/2026 | 03/11/2026 | - [SNS subscription filter policies](https://docs.aws.amazon.com/sns/latest/dg/sns-subscription-filter-policies.html) <br> - [SQS access policy](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-basic-examples-of-sqs-policies.html) |
| 4 | - Integrate the publish side into trip-service, payment-service and matching-service: <br>&emsp; + A `DomainEventPublisher` interface with two implementations: log-only when running locally, and publish to SNS when the `sns` profile is on <br>&emsp; + Publish events with `@TransactionalEventListener(phase = AFTER_COMMIT)` so events of a rolled-back transaction are never sent <br>&emsp; + Configure the topic ARN and the endpoint through environment variables so the same code runs on LocalStack and AWS | 04/11/2026 | 04/11/2026 | - [AWS SDK for Java 2.x - SNS](https://docs.aws.amazon.com/sdk-for-java/latest/developer-guide/examples-simple-notification-service.html) <br> - [Spring Transaction-bound Events](https://docs.spring.io/spring-framework/reference/data-access/transaction/event.html) |
| 5 | - Integrate the consume side into payment-service, matching-service and notification-worker: <br>&emsp; + Read SQS with scheduled long polling <br>&emsp; + Delete a message only after the handler finishes; on failure the message returns to the queue and goes to the DLQ after 5 tries <br>&emsp; + Skip messages that cannot be read or are not the expected event type <br>&emsp; + Process idempotently: payment never captures twice, notification never sends a duplicate | 05/11/2026 | 05/11/2026 | - [AWS SDK for Java 2.x - SQS](https://docs.aws.amazon.com/sdk-for-java/latest/developer-guide/examples-sqs.html) <br> - [SQS long polling](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-short-and-long-polling.html) |
| 6 | - Write tests: <br>&emsp; + Unit tests for the consumers and handlers <br>&emsp; + SNS → SQS integration test with LocalStack <br> - **Hands-on:** <br>&emsp; + Run the end-to-end flow: request a trip, complete the trip and check the events reach the right services <br>&emsp; + Deliberately make a handler fail to check the message lands in the DLQ, then redrive it to the source queue <br> - Report progress at the team meeting at the end of the week. | 06/11/2026 | 06/11/2026 | - [Testcontainers LocalStack](https://java.testcontainers.org/modules/localstack/) |

### Week 4 Achievements:

* Finished the CloudFormation stack `05-messaging.yaml` and deployed it to AWS:
  * One SNS topic, three SQS queues (`matching`, `payment`, `notifications`) and three DLQs
  * SSE-SQS encryption on every queue, and DLQs that keep messages for 14 days so there is time to investigate failures
  * Filter policies on the `type` field, so each queue only receives the event types it needs to handle
  * A queue policy that only lets the project's topic send messages to the queues
* The same code runs on both LocalStack and AWS, only the environment variables change.
* Integrated the publish side:
  * Events are published only after the transaction commits, so we never announce data that does not exist
  * A log-only implementation lets teammates run their services locally without SNS
* Integrated the consume side:
  * Long polling reduces the number of empty API calls
  * A message is deleted only after successful processing, and failed messages move to the DLQ after 5 tries
  * The handlers are idempotent, so receiving a duplicate message does not corrupt data
* Wrote unit tests and integration tests for the SNS → SQS flow.
* Verified end to end on AWS: `trip.requested` reaches matching-service, `trip.completed` and `trip.cancelled` reach payment-service, and every event reaches notification-worker. The failure scenario moved the message to the DLQ and the redrive brought it back to the source queue as designed.
