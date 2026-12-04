---
title: "Week 7 Worklog"
date: 2026-11-23
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---

### Week 7 Objectives:

* Hold a team meeting to agree on the workshop structure, the order of the modules and shared writing conventions for the whole team.
* Get familiar with Hugo and the workshop theme to write and preview content locally.
* Write module **5.7 Messaging & Cache: SNS, SQS and Valkey** in Vietnamese and English, as a step-by-step guide with screenshots.
* Start writing module **5.12 Tracing with X-Ray**: build the outline and write the tracing deployment part.
* Redo the workshop steps on the AWS account myself to make sure readers can follow them.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| :-: | :--- | :----------: | :-------------: | :--- |
| 2 | - Team meeting to plan the workshop: <br>&emsp; + Agree on the module list from 5.1 to 5.13 and the owner of each module <br>&emsp; + Agree on conventions: the structure of each page (Overview, steps, Values to record, Verify the result), image naming, and resource naming `ridenow-prod-...` <br>&emsp; + I took module 5.7 Messaging and 5.12 Tracing <br> - Install Hugo, clone the workshop repository and run `hugo server` to preview locally. | 23/11/2026 | 23/11/2026 | - [Hugo Documentation](https://gohugo.io/documentation/) <br> - [Hugo Theme Learn](https://learn.netlify.app/en/) |
| 3 | - Outline module 5.7: <br>&emsp; + Overview: the SNS → SQS event flow, the role of the DLQs and Valkey <br>&emsp; + List the steps: SNS topic, three DLQs, three work queues, three subscriptions, subnet group, security group, Valkey replication group <br> - **Hands-on:** <br>&emsp; + Redo each step in the console and take a screenshot for each one | 24/11/2026 | 24/11/2026 | - [Amazon SNS](https://docs.aws.amazon.com/sns/latest/dg/welcome.html) <br> - [Amazon SQS](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/welcome.html) <br> - [Amazon ElastiCache](https://docs.aws.amazon.com/AmazonElastiCache/latest/dg/WhatIs.html) |
| 4 | - Write the Vietnamese version of module 5.7: <br>&emsp; + Step-by-step instructions with screenshots <br>&emsp; + An event flow check: publish a test event and see the message land in the right queue <br>&emsp; + A "Values to record" section (topic ARN, queue URLs, Valkey endpoint) for the later modules <br>&emsp; + A "Verify the result" section | 25/11/2026 | 25/11/2026 | |
| 5 | - Translate module 5.7 into English, keeping the same structure and images. <br> - Rename the modules to generic terminology and renumber them with the team. <br> - Fix the image paths to match the new module names. | 26/11/2026 | 26/11/2026 | |
| 6 | - Start module 5.12 Tracing with X-Ray: <br>&emsp; + Outline two parts: Part A deploying tracing, Part B using X-Ray in the console <br>&emsp; + Write Part A: create the IAM policy and IAM role for the ADOT Collector, deploy the collector, send a request and find the first trace <br> - Send module 5.7 to the team for review. | 27/11/2026 | 27/11/2026 | - [AWS X-Ray Developer Guide](https://docs.aws.amazon.com/xray/latest/devguide/aws-xray.html) <br> - [AWS Distro for OpenTelemetry](https://aws-otel.github.io/docs/introduction) |

### Week 7 Achievements:

* The team agreed on the workshop structure, the owner of each module and shared writing conventions, so all pages follow the same layout.
* Ran the workshop locally with Hugo to preview content before pushing.
* Finished module **5.7 Messaging & Cache: SNS, SQS and Valkey** in both Vietnamese and English:
  * Step-by-step instructions to create the SNS topic, three DLQs, three work queues, three subscriptions and the Valkey replication group
  * A screenshot for every step, named by the shared convention
  * An event flow check and a list of values to record for the later modules
* Redid the whole module on the AWS account myself, found the unclear steps and fixed them.
* Finished the outline of module **5.12 Tracing with X-Ray** and wrote Part A: the IAM policy, the IAM role for the ADOT Collector, deploying the collector and finding the first trace.
* Sent module 5.7 to the team for review, to be revised the following week.
