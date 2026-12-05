---
title: "Prove It Day 03: Prove It Arena"
date: 2026-09-19
weight: 3
chapter: false
pre: " <b> 4.3. </b> "
---

# Report on "Prove It Day 03: Prove It Arena"

- Date: 19/09/2026, about 150 minutes long.
- Location: held in person on the 26th Floor, Bitexco Tower, Hai Trieu Street, Saigon Ward, Ho Chi Minh City (Hanoi and Da Nang joined online).
- Organizers: **CloudThinker** together with **First Cloud AI Journey (FCAJ)**.
- Team result: **2nd Runner-up**.

### Purpose of the Event

Day 3 is the last day and the official competition of the **Prove It** series. Teams were given two completely unfamiliar cloud environments, a countdown clock and an **AI judge** that only sees what the team writes. The competition has two scored rounds:

- **Round 1 - Find the Gaps:** a read-only review of an environment based on the pillars of AWS Well-Architected.
- **Round 2 - Find the Cause:** investigate an incident and trace it to its root cause.

In each round, every team hands in one Markdown report for the AI judge to score. This was the chance to apply everything learned on day 1 (setting boundaries, labelling evidence) and day 2 (hypotheses, root cause) under real time pressure.

### My Role

I took part as a **contestant**, competing with my team in both rounds. Together we worked with the CloudThinker agent to review the environment, verify the findings, investigate the incident and write the reports submitted to the AI judge.

### Speakers

- **Nguyen Anh Thu** - Account Manager at CloudThinker, the MC of the program, who opened and hosted the competition.
- **Nguyen Gia Hung** - Head of Solutions Architect - Vietnam & Cambodia | Champion Authorized Instructor, representing FCAJ. He gave a talk to inspire the teams and cheer them on before the competition.
- **Henry (Duc Bui)** - Head of Engineering at CloudThinker, the speaker for all three days. On day 3, he presented an overview of the rules, the regulations and how the competition is scored before the teams started.

### Content

#### Part 1: Opening

Thu opened the program as the MC. Next came the talk by **Nguyen Gia Hung**, who shared his thoughts with everyone and cheered the teams on before the official competition.

#### Part 2: Sharing the day 2 work

The team with the highest and most impressive result from day 2 presented its work: how it framed the incident question, the hypotheses it came up with, the query it used to rule out the wrong hypothesis and how it identified the root cause. Days 1 and 2 had no sharing part because their timelines ran out, so this was very useful for the teams to compare their own approach before the competition.

#### Part 3: Competition rules

Henry gave an overview of the rules and regulations:

- **Read-only:** the agent can look at resources, configuration, telemetry and logs, but cannot change anything or read Secrets.
- **No credentials:** teams join with a **team code**, and the environments are operated by the organizers.
- **Nothing executes:** every change in a report is only a recommendation, with a named owner who approves it.
- **One to four people per team**, with one laptop being enough.
- **One Markdown report per round**. Teams can **Save version** as often as they like, but only the version marked with **Mark final & grade** is scored.
- **Three graded attempts per round**, with a **3-minute cooldown** between attempts, and the highest score in the round counts. A round with no final scores zero. In a tie, the team that marked its final earlier wins.
- The **AI judge** grades each final three times and takes the median, returning a score with a short note so the team can improve on the next attempt, but it never reveals the answer. In round 2, teams cannot see their own score until the results are revealed.

Some scoring principles were stressed: *"One proved finding beats five guessed ones"*, a report that states its own gaps scores better than one that hides them, and an answer that only names the symptom reads as a guess.

#### Part 4: The competition begins - and an unscripted incident

Teams went to **arena.cloudthinker.io** and entered their team code to open the **Team console**. Right as the competition started, **the cloudthinker.io site went down**, and the organizers had to fix it in a hurry. This made the already short time even more intense. It was also a rather fun "real incident", very much in the spirit of the program's incident investigation theme.

#### Round 1: Find the Gaps

- **Task:** a read-only review of the environment, using the pillars **Cost Optimization, Security, Performance Efficiency, Reliability, Operational Excellence** as a frame, not as a quota.
- **Approach:** ask the agent what is unusual in this environment compared with a default one, have it separate real risks backed by evidence from things that only look alarming, then label each finding **Verified / Inferred / Assumed / Blocked**.
- **Report:** three parts: *What we looked at*, *What we would fix* (biggest impact first) and *What needs a person*.
- **Team result:** **3/10**. This was not a good result. Round 1 was short and was also affected by the site outage, so the team did not have time to strengthen the evidence for its findings before time ran out.

#### Round 2: Find the Cause

- **Task:** trace an incident to its root cause.
- **Approach:** read the symptom in the customer's words before looking at any dashboard, write the incident question (what is broken, for whom, since when), come up with at least two hypotheses along with the query that could rule each one out, then identify the resource with a dated change.
- **Report:** five parts: *Question and scope*, *Hypotheses, one ruled out*, *Evidence*, *Mechanism* and *Root cause and response*.
- **Team result:** after round 1, the team learned from its mistakes, submitted a final early to make use of the AI judge's note, and focused on evidence rather than the number of findings. The team broke through and scored **63/70**.

#### Part 5: Results

The scores of both rounds were revealed at the same time, and then the organizers explained the answers for each round. Thanks to the breakthrough in round 2, our team won **2nd Runner-up**.

### What I Learned

- Applied the full process from day 1 and day 2 under competition conditions: setting the scope, labelling evidence, holding several hypotheses and finding the query that tells them apart.
- Understood the **AWS Well-Architected** framework better by using its pillars as a frame to review an unfamiliar environment.
- Saw the value of **submitting early to get feedback**: the AI judge's note on the first attempt showed the team what to improve, which was worth far more than a few extra minutes of writing.
- Understood that **the quality of evidence matters more than the number of findings**, and that clearly stating what could not be verified counts in your favor, not against you.
- Practiced teamwork and keeping calm under unexpected incidents and time pressure.

### Applying This to My Work

- Use the pillars of AWS Well-Architected as a checklist to review the RideNow infrastructure myself, especially Security, Reliability and Cost Optimization.
- When investigating an incident in the SNS/SQS flow or on EKS, always start from the user-facing symptom and use traces in X-Ray to prove the path from a change to its impact.
- Adopt an "early feedback" mindset: give a draft to the team for review early instead of trying to perfect it alone before sending it.
- Every proposed change in a technical report should name who approves it and how to check it after the change.

### Experience at the Event

Day 3 was the most memorable day of the Prove It series. Hung's talk gave everyone more energy before the competition, and the presentation by the best team of day 2 showed me what a good piece of work looks like.

The competition was very intense, especially when the cloudthinker.io site went down right at the start. In round 1 the team scored only 3/10, which put us under quite a lot of pressure. But that very result made the team rethink its approach: instead of listing many findings, we focused on proving each point with raw output and submitted early to get feedback. Thanks to that, the team broke through in round 2 with 63/70 and won **2nd Runner-up**. It was a very practical lesson in learning from mistakes quickly and not giving up after a rough start.

### Photos of Participation in the Event

![Prove It Day 03](/buildrathon-workshop-ridenow/images/4-EventParticipated/4.3-Event3/day3.1.png)

![Prove It Day 03](/buildrathon-workshop-ridenow/images/4-EventParticipated/4.3-Event3/day3.2.png)

![Prove It Day 03](/buildrathon-workshop-ridenow/images/4-EventParticipated/4.3-Event3/day3.3.png)

![Prove It Day 03](/buildrathon-workshop-ridenow/images/4-EventParticipated/4.3-Event3/day3.4.png)

![Prove It Day 03](/buildrathon-workshop-ridenow/images/4-EventParticipated/4.3-Event3/day3.5.png)
