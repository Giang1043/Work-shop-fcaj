---
title: "Week 10 Worklog"
date: 2026-12-07
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

Period: 7 - 13 December 2026

### Week 10 objectives

The group sets up state storage and the network for Retail Store. For my own project, I set up web servers in two Regions so I could test Route 53 the week after.

### Work completed this week

| Day | Task | Start date | End date | References |
| :--: | :-- | :--: | :--: | :-- |
| Mon - Fri | **Group project: state storage**<br>Created the S3 bucket for state, with versioning, SSE-S3 encryption and Block Public Access. | 07/12/2026 | 11/12/2026 | [S3 backend](https://developer.hashicorp.com/terraform/language/backend/s3)<br>[Workshop 5.3](../../5-workshop/5.3-network/) |
| Mon - Sat | **Route 53: more reading**<br>Read about health checks, four routing policies, and how an ALB checks targets and spreads load. | 07/12/2026 | 12/12/2026 | [Routing policy](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/routing-policy.html)<br>[ALB](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/introduction.html) |
| Fri | **Route 53: design**<br>Designed the two-Region architecture and drew it in draw.io. | 11/12/2026 | 11/12/2026 | [Cloud-Route53](https://github.com/Giang1043/Cloud-Route53) |
| Sat - Sun | **Group project: VPC**<br>Moved the state to S3. Created the `10.0.0.0/16` VPC with three public and three private subnets across three Availability Zones. | 12/12/2026 | 13/12/2026 | [Lab 3](https://000003.awsfcaj.com)<br>[Workshop 5.3](../../5-workshop/5.3-network/) |
| Sat | **Route 53: two Regions**<br>Wrote the `infra/region.yaml` template (with AI assistance) and put the code on GitHub. Created the hosted zone and key pair, deployed two stacks, tested them and deleted the resources. | 12/12/2026 | 12/12/2026 | [Lab 37](https://000037.awsfcaj.com)<br>[Cloud-Route53](https://github.com/Giang1043/Cloud-Route53) |
| Sat | **Cloud course**<br>Wrote my notes on global infrastructure, security and networking. | 12/12/2026 | 12/12/2026 |  |

![Two-Region architecture of the Route 53 project](/images/1-Worklog/route53-architecture.png)

*My diagram for the Route 53 project. The SNS alarm in the bottom right corner is left for week 12.*

### Week 10 outcomes

In the group project, the state is in S3 and the Retail Store VPC exists. In the Route 53 project, each Region has a VPC, two t3.micro EC2 instances running Apache, and an ALB. I called each ALB six times with curl and both instances behind it answered.

### Main lessons

#### Three VPCs I worked with

| | Week 3 lab | Retail Store | Route 53 |
| :-- | :-- | :-- | :-- |
| Region | Singapore | `us-east-1` | `us-east-1` and `us-west-2` |
| Range | `10.10.0.0/24` | `10.0.0.0/16` | `10.10.0.0/16` and `10.20.0.0/16` |
| Subnets | 2 public, 2 private | 3 public, 3 private | 2 public in each Region |
| Availability Zones | 1 | 3 | 2 in each Region |
| Created with | Console | Terraform | CloudFormation |

The Retail Store VPC needs a large range because each Pod on EKS gets an IP from the VPC. A `/28` like the one in the lab has only 11 addresses, not enough for 35 Pods. The two VPCs of the Route 53 project use different ranges, so they can be peered later.

#### Security groups

My web servers are in public subnets, but their security group only accepts port 80 from the ALB security group and port 22 is closed. Retail Store writes the rule for its databases the same way: MySQL only accepts port 3306 from the EKS security group. With a security group as the source, the rule stays correct when an instance changes its IP.

#### Two layers of health checks

The ALB calls `/health` to take a failed instance out of service inside one Region. The Route 53 health check calls `/health` through the ALB to learn whether the whole Region still answers. When one instance fails, the ALB moves traffic to the other one. Route 53 only has to change direction when both fail.

#### CloudFormation and Terraform

CloudFormation keeps its state in the stack on the AWS side, while Terraform needs a place for its state that I prepare myself. One `region.yaml` template works for both Regions because the network range and key pair are parameters.

#### Testing DNS without a registered domain

My domain is not registered, so public resolvers cannot find it. I used `dig` to ask the name server of the hosted zone directly. That is enough to test routing policies, but a browser cannot open the domain.
