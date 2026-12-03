---
title: "Week 1 Worklog"
date: 2026-10-12
weight: 1
chapter: false
pre: " <b> 1.1. </b> "
---

### Week 1 Objectives:

* Hold the first team meeting, agree on how we work together (communication channel, repository, meeting schedule) and review the rules, timeline and evaluation criteria of the Buildrathon program.
* Brainstorm and choose a project idea that can be finished in 8 weeks and makes good use of many AWS services.
* Sketch the scope and main features of the chosen project.
* Prepare the shared working environment: the team's AWS account, access rights and development tools.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| :-: | :--- | :----------: | :-------------: | :--- |
| 2 | - First meeting of the five team members (Phuong Anh, Thuan, Dao, Hao, Nhi): <br>&emsp; + Review the rules, the 8-week timeline and the reporting milestones <br>&emsp; + Learn the product evaluation criteria and the documents to submit (proposal, workshop, demo) <br> - Create the group chat and agree on a weekly team meeting schedule. | 12/10/2026 | 12/10/2026 | |
| 3 | - Team brainstorm of ideas: <br>&emsp; + Each member brings two or three ideas <br>&emsp; + Discuss the pros and cons of each idea <br> - Look at AWS reference architectures for microservices and event-driven systems. | 13/10/2026 | 13/10/2026 | - [AWS Architecture Center](https://aws.amazon.com/architecture/) |
| 4 | - Score the ideas against these criteria: <br>&emsp; + Can it be finished in 8 weeks <br>&emsp; + Does it use many AWS services in a sensible way <br>&emsp; + Can it be demoed visually <br> - Choose the ride-hailing platform idea and name it **RideNow**. | 14/10/2026 | 14/10/2026 | |
| 5 | - Sketch the scope of RideNow: <br>&emsp; + User roles: rider, driver <br>&emsp; + Main flows: book a trip, match a driver, track the trip in real time, pay, notify <br> - List the AWS service groups we may use: containers (EKS), databases, messaging, monitoring. | 15/10/2026 | 15/10/2026 | - [Microservices on AWS](https://docs.aws.amazon.com/whitepapers/latest/microservices-on-aws/microservices-on-aws.html) |
| 6 | - Prepare the shared working environment: <br>&emsp; + Join the shared GitHub repository <br>&emsp; + Get access to the team's AWS account and configure the AWS CLI with a personal profile <br>&emsp; + Install the tools: Docker, kubectl, Java, Node.js <br> - Team meeting to wrap up week 1 and agree on the work for week 2. | 16/10/2026 | 16/10/2026 | - [AWS CLI User Guide](https://docs.aws.amazon.com/cli/latest/userguide/cli-chap-welcome.html) |

### Week 1 Achievements:

* Understood the rules, the 8-week timeline, the reporting milestones and the evaluation criteria of the Buildrathon program.
* Agreed on the communication channel, the shared repository and the weekly meeting schedule for the five-member team.
* Chose the **RideNow** project idea together with the team, a ride-hailing platform built as microservices:
  * Many services talk to each other, which suits messaging and tracing
  * Clear business flows that are easy to demo visually
  * Large enough to use many AWS services, yet possible to finish in 8 weeks
* Sketched the project scope: user roles, the main flows (book a trip, match a driver, real-time tracking, payment, notification) and the AWS service groups we plan to use.
* Finished preparing the working environment: access to the team's repository and AWS account, a configured AWS CLI and all the development tools installed.
