---
title: "Week 12 Worklog"
date: 2026-12-20
weight: 12
chapter: false
pre: " <b> 1.12. </b> "
---

Period: 21 - 27 December 2026

This page is a plan written on 20 December 2026. I will add the results at the end of the week.

### Week 12 objectives

Test the missing parts of the workshop and clean up, add an alarm to the Route 53 project and finish the internship report.

### Plan for the week

| Day | Task | Start date | End date | References |
| :--: | :-- | :--: | :--: | :-- |
| Mon - Tue | **Group project: repeat the workshop**<br>Rebuild the environment from code, leave room for new Pods, update only the UI and place another order through the ALB. | 21/12/2026 | 22/12/2026 | [Workshop 5.7](../../5-workshop/5.7-verify/) |
| Tue | **Group project: cleanup**<br>Clean up and update the Proposal and Workshop with the new results. | 22/12/2026 | 22/12/2026 | [Workshop 5.8](../../5-workshop/5.8-cleanup/) |
| Wed | **Route 53: alarm**<br>Create an SNS topic and a CloudWatch alarm on the `HealthCheckStatus` of `us-east-1`, then stop EC2 to see whether the email arrives. | 23/12/2026 | 23/12/2026 | [Monitoring health checks](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/monitoring-health-checks.html) |
| Thu | **Route 53: failover timing**<br>Measure three times with a 30-second interval and three times with a 10-second interval, then compare the average seconds. | 24/12/2026 | 24/12/2026 | [Health checks](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/dns-failover.html) |
| Fri | **Route 53: diagram and security**<br>Fix the diagram, review open ports and IMDSv2, and look for keys or secrets left in the repository. | 25/12/2026 | 25/12/2026 | [Cloud-Route53](https://github.com/Giang1043/Cloud-Route53) |
| Sat | **Route 53: report**<br>Put the alarm into the template, save the logs and write the report. | 26/12/2026 | 26/12/2026 | [Lab 37](https://000037.awsfcaj.com)<br>[Cloud-Route53](https://github.com/Giang1043/Cloud-Route53) |
| Sun | **Internship report**<br>Finish the self-evaluation and feedback parts. | 27/12/2026 | 27/12/2026 |  |

The workshop comes first because the EKS environment costs about USD 1.27 for every four hours, so cleaning up early saves money.

### Questions to answer

- When only the UI is updated, do the other four services keep their versions, and do customers see HTTP errors?
- With a 10-second interval and 3 failures, detection should take about 30 seconds in theory. How far off is the measured time?
- Health check metrics exist only in `us-east-1`, so the alarm must be created there. How long after EC2 stops does the email arrive?
