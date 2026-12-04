---
title: "Week 3 Worklog"
date: 2026-10-26
weight: 3
chapter: false
pre: " <b> 1.3. </b> "
---

### Week 3 Objectives:

* Understand Amazon SNS in depth: topics, subscriptions, delivery protocols, raw message delivery and subscription filter policies.
* Understand Amazon SQS in depth: standard and FIFO queues, visibility timeout, long polling, and how messages are deleted after processing.
* Master the SNS → SQS fan-out pattern and event filtering so each queue only receives the event types it needs to handle.
* Understand dead-letter queues (DLQ), redrive policy, `maxReceiveCount` and why consumers must be idempotent.
* Build the RideNow event flow locally with LocalStack before deploying to AWS.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| :-: | :--- | :----------: | :-------------: | :--- |
| 2 | - Learn Amazon SNS: <br>&emsp; + Topics, publishers, subscribers <br>&emsp; + Subscription protocols: SQS, Lambda, HTTP/S, email <br>&emsp; + Message attributes and raw message delivery <br>&emsp; + Subscription filter policy, filter scope on `MessageAttributes` and `MessageBody` <br> - **Hands-on:** <br>&emsp; + Create an SNS topic, add an email subscription and publish a test message in the console | 26/10/2026 | 26/10/2026 | - [Amazon SNS Developer Guide](https://docs.aws.amazon.com/sns/latest/dg/welcome.html) <br> - [SNS message filtering](https://docs.aws.amazon.com/sns/latest/dg/sns-message-filtering.html) |
| 3 | - Learn Amazon SQS: <br>&emsp; + Standard queue and FIFO queue <br>&emsp; + Visibility timeout, message retention <br>&emsp; + Short polling and long polling <br>&emsp; + Message lifecycle: receive, process, delete <br> - **Hands-on:** <br>&emsp; + Create an SQS queue, send, receive and delete messages with the AWS CLI <br>&emsp; + Let a message exceed its visibility timeout and watch it return to the queue | 27/10/2026 | 27/10/2026 | - [Amazon SQS Developer Guide](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/welcome.html) |
| 4 | - Learn the SNS → SQS fan-out pattern: <br>&emsp; + One topic delivers events to many queues <br>&emsp; + SQS access policy that lets SNS send messages to the queue <br>&emsp; + Use a filter policy so each queue only receives the events it needs <br> - Learn dead-letter queues: <br>&emsp; + Redrive policy and `maxReceiveCount` <br>&emsp; + Redrive messages from the DLQ back to the source queue <br>&emsp; + At-least-once delivery and why consumers must be idempotent <br> - **Hands-on:** <br>&emsp; + Build one topic and two queues with filter policies, each with a DLQ, in the console | 28/10/2026 | 28/10/2026 | - [Fanout to Amazon SQS queues](https://docs.aws.amazon.com/sns/latest/dg/sns-sqs-as-subscriber.html) <br> - [Amazon SQS dead-letter queues](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-dead-letter-queues.html) |
| 5 | - Design the RideNow event flow: <br>&emsp; + One shared SNS topic for all events <br>&emsp; + The `matching` queue only receives `trip.requested` <br>&emsp; + The `payment` queue only receives `trip.completed` and `trip.cancelled` <br>&emsp; + The `notifications` queue receives every event <br>&emsp; + Each queue has a DLQ, `maxReceiveCount` = 5 <br> - Talk to the teammates responsible for trip-service, payment-service, matching-service and notification-worker to agree on the name and payload of each event. | 29/10/2026 | 29/10/2026 | |
| 6 | - Learn LocalStack to emulate SNS and SQS locally. <br> - **Hands-on:** <br>&emsp; + Write an init script in `localstack/init/ready.d`: create the topic, three queues, three DLQs, subscriptions and filter policies <br>&emsp; + Add a healthcheck in Docker Compose so the services only start once all 3 subscriptions exist <br>&emsp; + Publish a test event with `awslocal` and check the message lands in the right queue | 30/10/2026 | 30/10/2026 | - [LocalStack Docs](https://docs.localstack.cloud/) <br> - [LocalStack Init Hooks](https://docs.localstack.cloud/references/init-hooks/) |

### Week 3 Achievements:

* Understood the core concepts of Amazon SNS:
  * Topics, publishers, subscribers and subscription protocols
  * Raw message delivery, so SQS receives the event content as is, without the extra JSON wrapper from SNS
  * Subscription filter policies to filter events by attribute or by message body
* Understood the core concepts of Amazon SQS:
  * The difference between standard and FIFO queues
  * Visibility timeout, long polling and the lifecycle of a message
* Mastered the SNS → SQS fan-out pattern: an event is published once and received independently by many services, which do not need to know about each other.
* Understood dead-letter queues and redrive policy:
  * A message that fails more than `maxReceiveCount` times moves to the DLQ instead of blocking the queue
  * SQS guarantees at-least-once delivery, so consumers must process messages idempotently to avoid duplicates
* Finished the event flow design for RideNow: one SNS topic, three SQS queues (`matching`, `payment`, `notifications`) with filter policies and three DLQs, agreed with the teammates who own the related services.
* Built the event flow locally with LocalStack:
  * The init script automatically creates the topic, queues, DLQs, subscriptions and filter policies every time LocalStack starts
  * The Docker Compose healthcheck makes sure the messaging infrastructure is ready before the services run
  * Verified that events are routed to the right queue without any AWS cost
