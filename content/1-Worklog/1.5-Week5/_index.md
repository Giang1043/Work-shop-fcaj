---
title: "Week 5 Worklog"
date: 2026-11-02
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---

Period: 2 - 8 November 2026

### Week 5 objectives

Study AWS Lambda and practice drawing architecture diagrams.

### Work completed this week

| Day | Task | Start date | End date | References |
| :--: | :-- | :--: | :--: | :-- |
| Mon - Sun | **AWS Lambda**<br>Studied AWS Lambda. | 02/11/2026 | 08/11/2026 | [AWS Lambda](https://docs.aws.amazon.com/lambda/latest/dg/welcome.html)<br>[Lab 22](https://000022.awsfcaj.com) |
| Mon - Sun | **AWS diagrams**<br>Learned how to draw AWS diagrams and drew one sample workshop diagram. | 02/11/2026 | 08/11/2026 | [AWS Architecture Icons](https://aws.amazon.com/architecture/icons/) |
| Mon - Sun | **AWS Skill Builder**<br>Studied on AWS Skill Builder for students. | 02/11/2026 | 08/11/2026 | [AWS Skill Builder](https://skillbuilder.aws/) |
| Mon - Sun | **FCAJ Community Day**<br>Watched the FCAJ Community Day of 31 October again. | 02/11/2026 | 08/11/2026 |  |

### Week 5 outcomes

I drew one sample workshop diagram.

### Main lessons

#### Lambda

Lambda runs code when there is an event or an API call, while AWS takes care of servers, patching and scaling. Each invocation runs on its own and shares no state, so data that must be kept has to be written somewhere else, such as DynamoDB.

Lambda charges by the number of calls and the running time. Retail Store is different: its five services run all the time in Pods, and EKS, the NAT Gateway and RDS cost money even without customers. In return, the group can run the existing images of the application without rewriting them as functions.

#### Drawing diagrams

An AWS diagram nests its boxes in the order Region, VPC, Availability Zone, subnet, and each service icon goes in the box it belongs to. S3 and DynamoDB are Regional services, so they sit outside the VPC. 