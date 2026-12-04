---
title: "Week 2 Worklog"
date: 2026-10-19
weight: 2
chapter: false
pre: " <b> 1.2. </b> "
---

### Week 2 Objectives:

* Work with the team to turn the RideNow idea into a concrete list of requirements for riders, drivers and admins, then cut it down to a scope we can finish in 8 weeks.
* Understand the RideNow microservices architecture: seven services, each owning its own database, and the data boundaries between them.
* Understand how the services talk to each other: when to use a synchronous HTTP call and when to publish an asynchronous event.
* Learn the project's tech stack (Java, Spring Boot, PostgreSQL, Valkey, Docker, Kubernetes/EKS) and the planned deployment architecture on AWS.
* Hold a team meeting to split the work and take on **Messaging** (Amazon SNS, Amazon SQS) and **Tracing** (AWS X-Ray).

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| :-: | :--- | :----------: | :-------------: | :--- |
| 2 | - Team meeting to define the requirements: <br>&emsp; + List what riders, drivers and admins need to be able to do <br>&emsp; + Cut the features down to a version that can be finished in 8 weeks <br> - Write down the main business flows: book a trip, match a driver, track the trip, pay, notify. | 19/10/2026 | 19/10/2026 | |
| 3 | - Learn the RideNow microservices architecture: <br>&emsp; + Seven services: user, driver, trip, payment, matching, notification-worker and realtime-gateway <br>&emsp; + Each service owns its own PostgreSQL database and never reads another service's database <br>&emsp; + The role of Valkey for driver locations, Redis GEO and caching <br> - **Hands-on:** <br>&emsp; + Clone the repository and read `ARCHITECTURE.md` and `SERVICES.md` <br>&emsp; + Run the whole system locally with Docker Compose | 20/10/2026 | 20/10/2026 | - [Microservices on AWS](https://docs.aws.amazon.com/whitepapers/latest/microservices-on-aws/microservices-on-aws.html) <br> - [Docker Compose](https://docs.docker.com/compose/) |
| 4 | - Learn how the services communicate: <br>&emsp; + Synchronous HTTP when the caller needs an answer to continue (for example trip-service asking payment-service to authorize a payment) <br>&emsp; + Asynchronous events when we only need to announce that something happened (`trip.requested`, `trip.completed`, `payment.*`) <br> - List the events in the system, which service publishes each one and which services consume it. | 21/10/2026 | 21/10/2026 | - [Event-driven architecture](https://aws.amazon.com/event-driven-architecture/) |
| 5 | - Learn the planned deployment architecture on AWS: <br>&emsp; + VPC with public and private subnets <br>&emsp; + Amazon EKS to run the services, Amazon ECR to store images <br>&emsp; + Amazon RDS for PostgreSQL, Amazon ElastiCache (Valkey) <br>&emsp; + Amazon SNS and Amazon SQS for the event flow <br>&emsp; + Application Load Balancer, Amazon CloudWatch <br> - Review the architecture diagram the team drew and ask questions about the unclear parts. | 22/10/2026 | 22/10/2026 | - [Amazon EKS User Guide](https://docs.aws.amazon.com/eks/latest/userguide/what-is-eks.html) |
| 6 | - Team meeting to split the work: <br>&emsp; + Each member takes one area <br>&emsp; + I took **Messaging** (SNS, SQS, DLQ) and **Tracing** with AWS X-Ray <br> - Make a personal plan for the coming weeks: week 3 learn SNS/SQS, week 4 build messaging, weeks 5–6 tracing, weeks 7–8 write the workshop. | 23/10/2026 | 23/10/2026 | - [Amazon SNS](https://docs.aws.amazon.com/sns/latest/dg/welcome.html) <br> - [Amazon SQS](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/welcome.html) <br> - [AWS X-Ray](https://docs.aws.amazon.com/xray/latest/devguide/aws-xray.html) |

### Week 2 Achievements:

* Finished the requirements list with the team and cut the RideNow scope down to what can be done in 8 weeks, with these main flows: book a trip, match a driver, real-time trip tracking, payment and notification.
* Understood the RideNow microservices architecture:
  * Seven services: user-service, driver-service, trip-service, payment-service, matching-service, notification-worker and realtime-gateway
  * Each service has its own PostgreSQL database and stores other services' IDs only as UUIDs
  * Valkey is used for the drivers' live state, finding the nearest drivers with Redis GEO, and caching
* Ran the whole system locally with Docker Compose.
* Can tell the two kinds of communication between services apart:
  * Synchronous HTTP when an answer is needed right away
  * Asynchronous events when we only need to announce that something happened, so the services do not depend directly on each other
* Understood the planned deployment architecture on AWS: VPC, EKS, ECR, RDS, ElastiCache, SNS, SQS, ALB and CloudWatch.
* Took on **Messaging** (SNS, SQS, DLQ) and **Tracing** with AWS X-Ray, with a clear personal plan for the remaining weeks.
