---
title: "Week 8 Worklog"
date: 2026-11-30
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---

### Week 8 Objectives:

* Finish module **5.12 Tracing with X-Ray** in Vietnamese and English, including the part on using X-Ray in the console and the troubleshooting section.
* Revise module 5.7 based on the team's feedback, merge my part of the workshop into the main branch and resolve the conflicts.
* Fork the team's workshop into a personal site `buildrathon-workshop-ridenow` and deploy it to GitHub Pages.
* Write the 8-week worklog in Vietnamese and English.
* Run a final end-to-end test, clean up the AWS resources and wrap up the project with the team.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| :-: | :--- | :----------: | :-------------: | :--- |
| 2 | - Write Part B of module 5.12 - Using X-Ray in the console: <br>&emsp; + Read the service map, the trace list and the timeline of a trace <br>&emsp; + Filter traces with filter expressions, create an X-Ray group <br>&emsp; + Follow the payment flow through SNS and SQS <br>&emsp; + Simulate a failure by stopping payment-service <br>&emsp; + Find the logs of a trace in CloudWatch Logs <br> - Write the "Values to record", "Verify the result" and "Troubleshooting" sections. <br> - Take screenshots and name the images with the `5.12` prefix. | 30/11/2026 | 30/11/2026 | - [X-Ray service map](https://docs.aws.amazon.com/xray/latest/devguide/xray-console-servicemap.html) <br> - [X-Ray groups](https://docs.aws.amazon.com/xray/latest/devguide/xray-console-groups.html) |
| 3 | - Translate module 5.12 into English, keeping the same structure and images. <br> - Revise module 5.7 based on the team's review feedback. <br> - Merge the `workshop/x-ray` branch with `main`: <br>&emsp; + Pull `main` and resolve the conflicts in modules 5.8 EKS and 5.13 Cleanup <br>&emsp; + Open a pull request and merge it into the main branch | 01/12/2026 | 01/12/2026 | - [Resolving a merge conflict](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/addressing-merge-conflicts/resolving-a-merge-conflict-using-the-command-line) |
| 4 | - Fork the team's workshop into the repository `buildrathon-workshop-ridenow`: <br>&emsp; + Change the `baseURL` and all image paths to match the new repository name <br>&emsp; + Turn on GitHub Pages with GitHub Actions as the source, with a workflow that builds Hugo and deploys <br>&emsp; + Update my personal information on the site | 02/12/2026 | 02/12/2026 | - [GitHub Pages](https://docs.github.com/en/pages) <br> - [Hugo - Host on GitHub Pages](https://gohugo.io/host-and-deploy/host-on-github-pages/) |
| 5 | - Fix the Hugo build error: the old theme uses `.Site.Languages` and `.Site.Data`, which were removed in newer Hugo; override `layouts/partials/menu.html` and `layouts/404.html` in the project instead of editing the theme. <br> - Write the 8-week worklog overview and the week 1 worklog in Vietnamese and English. | 03/12/2026 | 03/12/2026 | - [Hugo template lookup order](https://gohugo.io/templates/lookup-order/) |
| 6 | - Write the worklogs for week 2 to week 8 in Vietnamese and English. <br> - **Hands-on:** <br>&emsp; + Run a final end-to-end test: book a trip, complete the trip, check the events through SNS/SQS and the trace in X-Ray <br>&emsp; + Clean up the AWS resources following module 5.13 Cleanup <br> - Team meeting to wrap up the project. | 04/12/2026 | 04/12/2026 | |

### Week 8 Achievements:

* Finished module **5.12 Tracing with X-Ray** in both Vietnamese and English:
  * Part A: deploying the IAM policy, the IAM role, the ADOT Collector and finding the first trace
  * Part B: reading the service map, trace list and timeline, filtering traces, creating a group, following the SNS/SQS flow, simulating a failure and finding logs by trace
  * A "Verify the result" section and a troubleshooting section for common errors
* Finished revising module 5.7 from the feedback and merged my part of the workshop into the main branch after resolving the conflicts.
* Deployed my personal workshop site to GitHub Pages at `https://thienthuan25.github.io/buildrathon-workshop-ridenow/`, built automatically on every push to `main`.
* Fixed the build error caused by the theme being incompatible with newer Hugo, without editing the theme itself.
* Finished the 8-week worklog in both Vietnamese and English.
* Completed the final end-to-end test and cleaned up all AWS resources so no extra cost is incurred.
* Wrapped up the RideNow project with the team. Through the project I learned how to build an event-driven system with SNS/SQS and how to observe a microservices system with distributed tracing using OpenTelemetry and AWS X-Ray.
