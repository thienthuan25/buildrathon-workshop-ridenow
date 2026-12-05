---
title: "Prove It Day 01: Govern"
date: 2026-09-05
weight: 1
chapter: false
pre: " <b> 4.1. </b> "
---

# Report on "Prove It Day 01: Govern"

- Date: 05/09/2026, made up of two parts: Learn (35 minutes) and Practice (95 minutes). The Share part (20 minutes) in the original plan was dropped because the program ran behind its timeline.
- Location: held in person on the 26th Floor, Bitexco Tower, Hai Trieu Street, Saigon Ward, Ho Chi Minh City (Hanoi and Da Nang joined online).
- Organizers: **CloudThinker** together with **First Cloud AI Journey (FCAJ)**.

### Purpose of the Event

**Prove It** is a three-day hands-on workshop series organized by CloudThinker and FCAJ. On each day, participants give an AI agent **read-only** access to a cloud environment, use the agent to investigate, and then check every claim themselves before putting their name on a report. The three days of the series are:

- **Day 01: Govern** - set the agent's boundaries before it touches a cloud account, then run a read-only review of an AWS account.
- **Day 02: Investigate** - investigate a live incident on a Kubernetes cluster and find the real root cause.
- **Day 03: Prove It Arena** - the official competition: review an unfamiliar environment and trace an incident to its cause, with reports scored by an AI judge.

Day 1 has the theme **Govern**. Its goal is to connect a read-only agent to an AWS account, ask the agent what to optimize, label every claim by how well it is backed by evidence, and hand in one optimization report per team. The main message of the day is that a code repository is a folder you can undo, while a cloud account is a live system. An agent can pass every test in your repo and still be wrong about your account, so you must set the controls and demand evidence first.

### My Role

I took part in the event as a **contestant**, doing the lab together with my team. In the Learn part, I listened to the introduction and asked the speaker questions. In the Practice part, my team and I connected the AWS account, worked with the CloudThinker agent, labelled the claims and wrote the optimization report to hand in when the lab time ended.

### Speakers

- **Henry (Duc Bui)** - Head of Engineering at CloudThinker. He is the speaker for all three days. On day 1, he introduced the content of the whole Prove It series, presented the theory part and answered everyone's questions before the teams started the lab.
- **Nguyen Anh Thu** - Account Manager at CloudThinker, representing CloudThinker throughout the program.

### Content

The workshop has two parts: **Learn** (35 minutes) and **Practice** (95 minutes). The **Share** part (presenting and voting) was part of the program design but did not take place because the timeline ran out. Before starting, the organizers laid out the rules of the lab:

- The AWS account is connected in **read-only** mode only, preferably a staging or sandbox account.
- **Credentials stay with the owner**: the account owner connects the account on their own screen with a read-only IAM role and turns off **Allow writes**.
- **The agent recommends, people decide**: no change is applied during the lab.
- **Redact sensitive information** (account IDs, ARNs, endpoints, hostnames, customer data) before sharing a report.
- Each team hands in **one report file** when the Practice part ends.

#### Part 1: Learn - Five ideas that become five rules in the lab

**1. An agent = a model + an environment**

An agent has a goal, context, a model, tools and an environment, and works in a loop: act, observe, act again, check, stop. The model decides which tool to call and how to read the result, while the environment decides which tools exist, what each call is allowed to do and whether it can be undone. *"A better model makes better choices, but it cannot do anything you did not give it."*

**2. The cloud has no single workspace boundary**

Unlike a repo (one folder, where a mistake is easy to spot and undo), the cloud is made of many accounts, regions and roles, and a mistake affects real users right away and sometimes cannot be undone. The point people miss is **visibility**: if the agent says nothing about a resource, it does not mean the resource does not exist, the role may simply not be allowed to look. In CloudThinker, the boundary sits outside the agent in two places: the **IAM role** of the AWS connection and the **Approvals** settings.

**3. Auto-approve needs a stated intent**

When nobody is prompting (for example an alert starts the agent at 3 a.m.), the automatic reviewer has only its defaults. So the intent has to be written down, made up of: **Runbook** (what to do), **Boundary** (how far), **Permission** (what is possible at all), **Human approval** (who signs off before the irreversible step) and **Audit log** (what happened). In CloudThinker, **Approvals** does this job: the Rules are checked first, then the workspace's **Manual** or **Auto** mode decides which actions still need a person.

**4. One tool call passes through many layers**

A call passes through these layers: agent → sandbox → permission mode (Approvals) → IAM role → AWS resource. Each layer can only block some things and cannot see others. The key line of this part: *"A sandbox protects a laptop. Only IAM protects your account."* That is why the role in the lab is read-only at the IAM layer, not just by instruction in the prompt.

**5. Every cloud claim needs a source, scope and time**

For every line the agent returns, ask three questions: **Source** (which call produced it?), **Scope** (which account, region and role?) and **Time** (when was it true?). Then give it one of four labels:

| Label | Meaning | What you do |
| :--- | :--- | :--- |
| **Verified** | Raw output proves it | Act on it |
| **Inferred** | Reasoned from a verified fact | Check it before you use it |
| **Assumed** | Nothing backs it yet | Test it, or leave it out |
| **Blocked** | The role could not look | Write it down; this is still a valid result |

*"A finding is only as strong as its weakest step"*, and "not enough evidence" is also a valid answer.

#### Part 2: Practice - Reviewing an AWS account with a read-only agent

The task: **"What would you optimize in this AWS account?"** Each team uses one read-only agent and hands in one report. The steps were:

- **Set up the workspace and scope (10 minutes):** sign in to CloudThinker, invite the members into the same workspace through **Settings → Workspace → Members**, and write the question and the stop point for the agent at the top of the report.
- **Connect the AWS account (10 minutes):** go to **Settings → Workspace → Connections**, choose **Amazon Web Services** with the **Role-Based** method, run the script in **AWS CloudShell** to create the role `CloudThinkerAccessRole` with only the `ReadOnlyAccess` policy attached (its trust policy is conditioned on `sts:ExternalId`), paste the Role ARN and click **Connect**. Then turn off **Allow writes** so that CloudThinker refuses any change even before it reaches AWS.
- **Explore with the agent (25 minutes):** ask questions and have the agent give evidence instead of a generic list of best practices, for example:
  - "Give me an overview of this AWS account: regions in use, main services, and what your role could not read."
  - "What would you optimize in this account for cost? For each item, show the call you made and the raw output."
  - "Which of these findings can you prove from the output you already have, and which are inferences?"
- **Label the claims and write the report (40 minutes):** open each call in the chat to get the raw output, label every claim and put the output in the appendix together with the time it was copied.

The report has no fixed template, but it has at least three parts:

- **01: What you looked at** - the account, regions, role and what the role could not see.
- **02: What you'd optimize** - each finding with its source, scope, time and label, with the biggest impact first.
- **03: What happens next** - which changes need a person to approve, and which findings were dropped and why.

### What I Learned

- Understood the structure of an AI agent and the difference between the **model** (which makes choices) and the **environment** (which limits what can be done).
- Understood why the safety boundary must sit in the environment, namely the **IAM role** and **Approvals**, and not only in the prompt.
- Learned how to give an agent a safe AWS connection with a read-only IAM role, an **External ID** and the `ReadOnlyAccess` policy, with every agent call recorded in **CloudTrail**.
- Learned the **least privilege** principle and the idea of a **bounded task** (a goal, a scope, allowed tools and a stop point).
- Learned how to judge the agent's claims with the three questions **Source - Scope - Time** and the four labels **Verified, Inferred, Assumed, Blocked**.
- Understood that dropped findings and blocked checks are both valid results; the real failure is keeping a claim with no evidence as if it were true.
- Practiced writing a short report based on evidence: *"A short report with strong evidence beats a long list of best practices."*

### Applying This to My Work

The knowledge from day 1 can be applied directly to the RideNow project and to future work:

- When using AI agents or automation tools with the project's AWS account, always grant access through a read-only IAM role and widen it only when really needed.
- Apply least privilege to the services' IAM roles, such as the IRSA roles for each service and the ADOT Collector role that can only write to X-Ray in RideNow.
- When reviewing cost and security, state the source, scope and time of every finding instead of giving a generic list of recommendations.
- Any change that could lose data must be approved by a person first, and an audit trail must be kept for later checks.
- Use the three-part report format (what was looked at, what to optimize, what happens next) for the team's technical reports.

### Experience at the Event

The workshop was hands-on: the theory was short and every idea was turned into a rule that we applied right away in the lab. Henry's introduction and Q&A helped me understand the goal of the whole Prove It series before I started working.

What impressed me most was the "demand evidence" approach when working with an AI agent. Instead of trusting the agent's answer right away, I had to open each call, read the raw output and label every claim myself. This helped me see that many answers sound very reasonable but are really just inference or assumption. It was a useful workshop that gave me a more careful and responsible way of bringing AI into running cloud systems.

### Photos of Participation in the Event

![Prove It Day 01](/buildrathon-workshop-ridenow/images/4-EventParticipated/4.1-Event1/day1.png)

![Prove It Day 01](/buildrathon-workshop-ridenow/images/4-EventParticipated/4.1-Event1/day1.1.png)
