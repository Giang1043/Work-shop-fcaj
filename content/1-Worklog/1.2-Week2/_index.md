---
title: "Week 2 Worklog"
date: 2026-10-12
weight: 2
chapter: false
pre: " <b> 1.2. </b> "
---

Period: 12 - 18 October 2026

### Week 2 objectives

Learn how to track cost, get support and manage access before creating many resources.

### Work completed this week

| Day | Task | Start date | End date | References |
| :--: | :-- | :--: | :--: | :-- |
| Mon - Sun | **Kiro and AWS Builder**<br>Read about Kiro and AWS Builder. | 12/10/2026 | 18/10/2026 | [Kiro](https://kiro.dev/)<br>[AWS Builder](https://builder.aws.com/) |
| Mon - Sun | **Cost management**<br>Did the lab Managing Costs with AWS Budgets. Created four budgets and deleted them during cleanup. | 12/10/2026 | 18/10/2026 | [Lab 7](https://000007.awsfcaj.com) |
| Mon - Sun | **Support from AWS**<br>Did the lab Getting Help with AWS Support. Looked at the support plans and how to open a case. | 12/10/2026 | 18/10/2026 | [Lab 9](https://000009.awsfcaj.com) |
| Mon - Sun | **Access management**<br>Did the lab Access Management with IAM. Created the `AdminGroup` group and the `AdminUser` user, then deleted both. | 12/10/2026 | 18/10/2026 | [Lab 2](https://000002.awsfcaj.com) |

![The four budgets I created in the lab](/images/1-Worklog/week2-budgets.png)

*The four budgets I created in lab 7, before deleting them.*

### Week 2 outcomes

I finished three labs. The four budgets were a USD 100 monthly cost budget, a Zero-Spend Budget, a Savings Plans budget and a usage budget of 10 hours.

### Main lessons

#### Budgets and Support

- AWS Budgets has four types: Cost, Usage, Reservation (RI) and Savings Plans.
- An RI budget needs a service. When I left that field empty, the console showed "Service cannot be empty".
- A budget sends an alert when cost passes the threshold or is forecast to pass it. It does not stop resources unless a budget action is configured.
- AWS Support currently has four plans: Basic, Business Support+, Enterprise Support and Unified Operations. Basic is free and covers questions about accounts and billing.

#### IAM

IAM controls who can do what with which resource. Permissions are written in policies. A policy can be attached to a group to cover many users, or to a role so that a person or a service receives temporary permissions.

Least privilege means granting only what is needed to finish the job. Retail Store follows this rule: Carts can work with the cart table, Catalog and Orders can read the database credentials, and only Orders can send messages to SQS. 