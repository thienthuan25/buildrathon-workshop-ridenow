---
title: "Prove It Day 02: Investigate"
date: 2026-09-12
weight: 2
chapter: false
pre: " <b> 4.2. </b> "
---

# Report on "Prove It Day 02: Investigate"

- Date: 12/09/2026, made up of Learn (35 minutes), Keynote (25 minutes), Practice (30 minutes) and a mini game at the end of the program. The Share part (20 minutes) in the original plan was dropped because the program ran behind its timeline.
- Location: held in person on the 26th Floor, Bitexco Tower, Hai Trieu Street, Saigon Ward, Ho Chi Minh City (Hanoi and Da Nang joined online).
- Organizers: **CloudThinker** together with **First Cloud AI Journey (FCAJ)**.

### Purpose of the Event

Day 2 is the second session of the **Prove It** workshop series. If day 1 answered the question *"what is in this account?"*, day 2 answers a harder one: *"what caused this incident, right now?"*. The access rules stay the same: credentials stay with the owner and the agent must not change anything.

The theme of day 2 is **Investigate**. The goal is to cut alert noise down to what is worth investigating, connect a read-only agent to a **Kubernetes** cluster, come up with at least two hypotheses for a live incident, run a query that rules one out, and hand in one incident report per team.

### My Role

I took part in the event as a **contestant**, doing the lab together with my team. In the Learn and Keynote parts, I listened and asked the speaker questions. In the Practice part, my team and I connected the Kubernetes cluster in read-only mode, worked with the CloudThinker agent to investigate the incident, tested the hypotheses and wrote the incident report. At the end of the program, I joined the mini game with everyone.

### Speakers

- **Henry (Duc Bui)** - Head of Engineering at CloudThinker. On day 2, he introduced the content of the session, presented the theory part and answered everyone's questions before the teams started the lab.
- **Nguyen Anh Thu** - Account Manager at CloudThinker, representing CloudThinker throughout the program.

### Content

The workshop has these parts: **Learn** (35 minutes), **Keynote** (25 minutes), **Practice** (30 minutes, no break) and a **mini game** at the end of the program. The **Share** part was part of the program design but did not take place because the timeline ran out. The rules of the lab:

- The Kubernetes cluster is connected in **read-only** mode only, preferably a staging environment. The agent can inspect but cannot restart, scale, deploy or edit anything, and cannot read **Secrets**.
- The cluster owner connects it on their own screen with a **read-only kubeconfig** (only `get`, `list`, `watch` permissions).
- **The agent recommends, people decide**: no fix is applied during the lab.
- **Redact sensitive information** (account IDs, ARNs, endpoints, hostnames, customer data) before sharing a report.
- Each team hands in **one report file** when the Practice part ends.

#### Part 1: Learn - From alert noise to the root cause

Day 1 set the agent's boundaries, and day 2 starts earlier: which signals deserve attention at all. The Learn part has eight ideas. The first four are background on alert noise, and the last four are used directly in the lab.

**1. You cannot investigate what you cannot rank**

A bad on-call night does not bring a single incident but a whole stream of alerts: an access alert on a production role, a burst of `AccessDenied` lines in the audit log, three near-identical alerts from three services, five pages for one problem. The hard part is choosing what to investigate. The usual fixes such as hiring more on-call staff, raising thresholds, muting the noisy channel or adding a dashboard each have their own cost, because each one is an unwritten decision about what you agree to lose.

**2. Noise dies in ordered layers**

The signal pipeline is: ingest, suppress, group, then classify and route. The suppression layers are checked in a fixed order and the first match wins, *"the order is the policy"*:

| Layer | What it drops |
| :--- | :--- |
| **Deduplication** | Exact repeats |
| **Rate limit** | Bursts above a ceiling from one source |
| **Snooze** | Signals a person muted on purpose |
| **Prior verdict** | A pattern already judged to be noise |
| **Flapping** | A metric bouncing across a threshold |
| **Cascade** | Downstream effects of a known root signal |

In CloudThinker this pipeline is **Signals**, which runs four checks in order (dedup, rate limit, snooze, verdict) and only then classifies the remaining signals.

**3. Every suppression rule needs an escape hatch**

A pattern confirmed as noise is quiet for 6 hours; if confirmed again, 24 hours, then 7 days. **Critical** and **high** alerts always pass the rate limit and verdict checks. A rule with no escape hatch will eventually hide the very outage it was written to catch.

**4. Reduction is what makes the agent affordable**

If every fire of a flapping alert opened a new RCA investigation, the cost would be huge. A group of signals is only worth investigating if it has at least one actionable signal, something new rather than a repeat, and no recent investigation of the same group. CloudThinker groups related alerts under one **parent incident** with a single investigation.

**5. Split the question, not the work**

Gather context, then split it into **hypotheses** that are precise enough for a query to contradict. The key skill is finding *"the query whose result differs depending on which hypothesis is true"*, because every other query only confirms what you already believe. CloudThinker can hand checks to temporary subagents and labels each one **Found**, **Suspect**, **Ruled out** or **No data** in **Resolve → Issues**.

**6. Order in time is not proof of cause**

Three shapes of a timeline prove nothing: *after is not because* (deploy at 10:02, latency at 10:05, but no path between them), *both are symptoms* (two metrics rise together because one thing upstream moved) and *the trigger is gone* (the surge ended but the system has not recovered). *"If you can't draw the path, you have a coincidence, not a cause."* In the database failover example, the failover takes only 30 seconds, but every client loses its connection and retries at once, and at 10:30 the system is still slow because the retries have become the load.

**7. The root cause is the resource that changed**

The causal graph has five node types:

| Type | Meaning |
| :--- | :--- |
| **Trigger** | The event that set the incident off, possibly already over |
| **Root cause** | The resource whose own configuration diverged from its baseline, previous revision or siblings |
| **Contributing factor** | A condition you cannot show has changed |
| **Impact** | What the customer lost, in their words |
| **Recovery** | What brought it back, if anything did |

The root cause must be settled by **dating the change** (creation timestamp, revision history, last-applied configuration), *"never by which resource looks most abnormal now"*. The resource with the worst symptoms is usually a victim.

**8. A system that grades itself proves nothing**

Every claim needs matching evidence: "this caused that" needs a path from the change to the customer impact, "the fix held" needs a re-check that actually ran, "I'm confident" needs a rival explanation that was tested and lost, and "it's accurate" needs a verdict written by a person. CloudThinker's evidence labels (**Strong evidence**, **Probable**, **Possible**) map to the **Verified**, **Inferred**, **Assumed** labels of day 1.

#### Part 2: Keynote - "The Integration Problem Was a Context Problem"

The keynote explained why an agent only investigates well when it can reach the data it needs. The integration problem is really a context problem.

#### Part 3: Practice - Investigating an incident on a Kubernetes cluster

All teams worked on the same incident, titled **"Hotel Search Degradation After Traffic Recovery"**. The organizers' reminder: *the dashboards will not agree with the users, so start from what the customer lost*. The agent can read deployments, pods, events, logs, configuration and traffic telemetry, but cannot restart, scale, deploy, edit anything or read Secrets.

**Connecting the Kubernetes cluster:**

- Create a read-only service account with the `cloudthinker-reader` manifest, made up of a namespace, a ServiceAccount, a ClusterRole with only `get`, `list`, `watch` (no `secrets`) and a ClusterRoleBinding.
- Build the file `cloudthinker-kubeconfig.yaml` using the service account's token and check it with `kubectl --kubeconfig cloudthinker-kubeconfig.yaml get nodes`.
- Go to **Settings → Workspace → Connections**, choose **Kubernetes**, upload the file in the **KUBECONFIG** field and click **Connect**.

**The 30-minute pace:**

| Mark | Step | Done when |
| :--- | :--- | :--- |
| T+00 | Connect and read the symptom | A chat is open on the cluster |
| T+05 | Write the incident question | One line: what is broken, for whom, since when |
| T+10 | Hold at least two hypotheses | Both are consistent with the evidence so far |
| T+18 | Find the query that rules one out | You have its raw output |
| T+25 | Finish the report | The file is submitted |

**The questions to ask the agent, in order:**

1. "Something is degraded in this cluster. Describe the symptom in terms of what a user would notice, and tell me what your role could not read."
2. "Give me at least two different explanations for this symptom that are both consistent with the evidence so far."
3. "Which single query would come out differently depending on which of those explanations is true? Run it and show me the raw output."
4. "Which resource here can you show actually changed, with a timestamp? Which ones are you only assuming changed?"

The report has no fixed template, but it has at least five parts:

- **01: Incident question and scope** - what is broken, for whom, since when, and what the role could not read.
- **02: At least two hypotheses, one ruled out** - the evidence for each and the query that ruled the loser out.
- **03: Key evidence** - the source, scope and time of each piece.
- **04: Your mechanism** - what caused what, and the link you could not show.
- **05: Root cause vs contributing factors** - which ones you could date and which you could not.

#### Part 4: Mini game

At the end of the program, the organizers ran a mini game so everyone could mingle and review the knowledge from the workshop, which helped the mood relax after the demanding lab.

### What I Learned

- Understood how to cut alert noise with ordered suppression layers (**deduplication, rate limit, snooze, prior verdict, flapping, cascade**) and why every suppression rule needs an escape hatch for serious alerts.
- Learned to investigate with **hypotheses**: always hold at least two and find a query that tells them apart, instead of accepting the agent's first answer.
- Learned to tell **trigger**, **root cause**, **contributing factor**, **impact** and **recovery** apart, especially that the root cause must be a resource with a dated change.
- Understood that time order is not causal proof, and that the resource with the worst symptoms is usually just a victim.
- Learned how to connect a Kubernetes cluster to an agent safely with a read-only service account and RBAC limited to `get`, `list`, `watch`, with no permission to read Secrets.
- Understood that a report saying "not enough evidence" with the log shown is still a complete report, while a confident conclusion with no path between cause and effect is worth less.

### Applying This to My Work

The knowledge from day 2 connects directly to my tracing and messaging work in the RideNow project:

- When investigating an incident on EKS, start from the symptom the user sees, then use the service map and traces in **AWS X-Ray** to draw the path from a change to its impact, instead of relying on time order alone.
- The database failover and unbounded retry example is very close to a risk in the SNS/SQS flow: a consumer that retries endlessly can create its own load, which is why we need a limit on `maxReceiveCount`, a DLQ and idempotent consumers.
- Filtering noisy spans in the ADOT Collector (empty SQS `ReceiveMessage` calls, health checks) is a form of signal noise reduction so the trace list only keeps what is worth looking at.
- When granting a monitoring tool or an agent access to a Kubernetes cluster, grant only read-only RBAC and no permission to read Secrets.
- Use the five-part report structure for the team's incident reports, stating which hypotheses were ruled out and why.

### Experience at the Event

Compared with day 1, day 2 had less hands-on time and more pressure, with only 30 minutes to go from the symptom to the root cause. This forced the team to work methodically: write the incident question first, hold two hypotheses and focus on finding the right query that can tell them apart.

What impressed me most was the distinction between the root cause and the resource that "looks most abnormal". I used to look at the most obvious error to reach a conclusion, but this session showed me that place is usually just a victim. The mini game at the end helped everyone relax and review the knowledge after a challenging lab.

### Photos of Participation in the Event

![Prove It Day 02](/buildrathon-workshop-ridenow/images/4-EventParticipated/4.2-Event2/day2.1.png)

![Prove It Day 02](/buildrathon-workshop-ridenow/images/4-EventParticipated/4.2-Event2/day2.2.png)

![Prove It Day 02](/buildrathon-workshop-ridenow/images/4-EventParticipated/4.2-Event2/day2.3.png)
