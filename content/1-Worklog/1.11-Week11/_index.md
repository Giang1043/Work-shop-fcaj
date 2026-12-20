---
title: "Week 11 Worklog"
date: 2026-12-14
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---

Period: 14 - 20 December 2026

### Week 11 objectives

The group gets Retail Store running on EKS and places a test order. In my own project, I configure four routing policies and check each one with `dig`.

### Work completed this week

| Day | Task | Start date | End date | References |
| :--: | :-- | :--: | :--: | :-- |
| Mon - Thu | **Group project: EKS**<br>Created the EKS cluster with On-Demand and Spot node groups. Installed the Pod Identity Agent, AWS Load Balancer Controller and CSI drivers. | 14/12/2026 | 17/12/2026 | [Managed node groups](https://docs.aws.amazon.com/eks/latest/userguide/managed-node-groups.html)<br>[Workshop 5.4](../../5-workshop/5.4-eks/) |
| Wed | **Cloud course**<br>Wrote my notes on cloud concepts and cost. | 16/12/2026 | 16/12/2026 |  |
| Fri - Sat | **Group project: data**<br>Created RDS MySQL, RDS PostgreSQL, DynamoDB, ElastiCache for Redis and SQS. Started deploying the UI. | 18/12/2026 | 19/12/2026 | [Lab 5](https://000005.awsfcaj.com)<br>[Workshop 5.5](../../5-workshop/5.5-data/) |
| Sat | **Route 53: configuration**<br>Wrote the `infra/route53.yaml` template with 2 health checks and 9 records (with AI assistance) and checked it with cfn-lint. Wrote the test script and the failover timing script. | 19/12/2026 | 19/12/2026 | [Routing policy](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/routing-policy.html)<br>[Health checks](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/dns-failover.html) |
| Sat | **Route 53: testing**<br>Set up both Regions again, deployed the `r53lab-dns` stack, ran the tests and deleted the resources. Added the logs and screenshots to the repository. | 19/12/2026 | 19/12/2026 | [Cloud-Route53](https://github.com/Giang1043/Cloud-Route53) |
| Sat | **Cloud course**<br>Wrote my notes on EC2, storage, databases, the Well-Architected Framework and Auto Scaling. | 19/12/2026 | 19/12/2026 |  |
| Sun | **Group project: testing**<br>Checked the five Deployments, opened the home page through the ALB and placed a test order through `kubectl port-forward`. | 20/12/2026 | 20/12/2026 | [Workshop 5.7](../../5-workshop/5.7-verify/) |

### Group project results

All five Deployments reached 1/1 Pods, the home page returned HTTP 200 through the ALB, and Orders returned exactly one order matching the confirmation ID. The SQS message count went from 0 to 1. Details are in [section 5.7 of the Workshop](../../5-workshop/5.7-verify/).

### Route 53 project results

| Policy | How the answer is chosen | When to use it | Measured on 19 December |
| :-- | :-- | :-- | :-- |
| Weighted | By the weight of each record | Releasing a new version to part of the users | Weights 70/30: out of 100 queries, 69 went to `us-east-1` and 31 to `us-west-2` |
| Latency | The Region with the lowest latency to the requester | An application running in several Regions | Virginia and Germany IPs went to `us-east-1`, Oregon and Vietnam IPs to `us-west-2` |
| Geolocation | The country or continent of the requester | Content that differs by country | US IPs went to `us-east-1`, the Vietnam IP to `us-west-2`, and the Germany IP matched the Default record |
| Failover | The primary record while it is healthy, otherwise the secondary | A standby Region | Switched to `us-west-2` after 96 seconds and back after 111 seconds, measured once so far |

![Failover log of 19 December](/images/1-Worklog/week11-failover.png)

*The end of the failover log. The answer changed to `us-west-2` at 07:45:03 UTC and back to `us-east-1` at 07:46:55.*

The full logs are in the [evidence folder](https://github.com/Giang1043/Cloud-Route53/tree/main/docs/bang-chung/tuan2).

### Main lessons

#### Latency and Geolocation are different

For the Oregon IP, Latency returned `us-west-2` because its latency is lower, while Geolocation returned `us-east-1` because it only looks at the country. Geolocation needs a Default record. Without it, a location that matches no country gets no answer.

I could test several locations from one machine with the `+subnet` option of `dig`. It sends a simulated IP range along with the query, and Route 53 works out the location from that range.

#### Failover time

The health check runs every 30 seconds and needs 3 failures in a row, so it takes about 90 seconds to mark the endpoint as failed. The measured 96 seconds is close to that. I asked the name server directly, so TTL is not included. Real users may wait up to 60 seconds more because their resolver still holds the old answer.

#### CNAME and Alias

I used CNAME so I could set the TTL to 60 seconds and so `dig` would print the ALB name, which contains the Region. For real use, an Alias record suits an ALB better: it can sit at the root of the domain, and AWS does not charge for Alias queries to AWS resources. The TTL cannot be set by hand, though.

#### Connection to Retail Store

Retail Store is currently opened with the DNS name of the ALB over HTTP. To offer it to customers, the group would need a hosted zone, an Alias record pointing to the ALB and an ACM certificate for HTTPS. This has not been done, and it is one of the risks listed in section 7 of the [Proposal](../../2-proposal/). Failing over to another Region would also need the data in that Region, because the group's RDS and Redis only run in `us-east-1`.

#### Problems I ran into

- I opened the wrong lab environment. It had no key pair or hosted zone, so both stacks failed. I went back to the right account, checked it with `aws sts get-caller-identity` and ran them again.
- I pressed Ctrl+C by accident when `failover.sh` had already stopped the EC2 instances. On the next run the script found no running instances, so I had to start them with `aws ec2 start-instances`.
- The ALB DNS names change every time the stacks are rebuilt, so records created by hand would be wrong. I moved the records into the template and took the ALB names from the stack outputs. Retail Store has a similar issue: when RDS is recreated, its address in the ConfigMap must be updated.
