---
title: "Week 6 Worklog"
date: 2026-11-09
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---

Period: 9 - 15 November 2026

### Week 6 objectives

Read more about Lambda and DynamoDB, install the command line tools and draft a workshop for the weather app.

### Work completed this week

| Day | Task | Start date | End date | References |
| :--: | :-- | :--: | :--: | :-- |
| Mon - Sun | **AWS Lambda**<br>Read the AWS Lambda documentation and took notes on its three ways of running code. | 09/11/2026 | 15/11/2026 | [AWS Lambda](https://docs.aws.amazon.com/lambda/latest/dg/welcome.html) |
| Mon - Sun | **Amazon DynamoDB**<br>Read about tables, keys and queries. | 09/11/2026 | 15/11/2026 | [Lab 60](https://000060.awsfcaj.com) |
| Mon - Sun | **AWS CLI**<br>Installed the AWS CLI and connected it to VS Code. | 09/11/2026 | 15/11/2026 | [Lab 11](https://000011.awsfcaj.com)<br>[AWS Toolkit for VS Code](https://000087.awsfcaj.com) |
| Tue | **Supporting tools**<br>Installed Agent Toolkit for AWS and its Lambda web functions guide for the AI assistant in VS Code. | 10/11/2026 | 10/11/2026 | [Agent Toolkit for AWS](https://github.com/aws/agent-toolkit-for-aws) |
| Mon - Sun | **Weather workshop draft**<br>Wrote the overview, the preparation steps and the backend stage (with AI assistance). | 09/11/2026 | 15/11/2026 | [Amazon API Gateway](https://docs.aws.amazon.com/apigateway/latest/developerguide/welcome.html) |
| Sat | **Event 4**<br>Attended the second First Cloud AI Journey meetup. | 14/11/2026 | 14/11/2026 | [Event 4](../../4-eventparticipated/4.4-event4/) |

### Week 6 outcomes

I installed the AWS CLI, connected it to VS Code and drafted the overview, the preparation steps and the backend stage of the weather app. The interface, the map and continuous location tracking are not written. The official workshop is Retail Store, done with Luân, so this draft is not part of the Workshop section.

My notes on the meetup are on the [Event 4](../../4-eventparticipated/4.4-event4/) page.

### Main lessons

#### Three ways to run code on Lambda

Event Functions run on an event or an API call, one separate run per call. Web Functions run a Node.js web application as an HTTP server without an adapter. MicroVMs are isolated environments for each user or job and last up to 8 hours.

#### DynamoDB

The table in the draft uses `userId` as the partition key and `timestamp` as the sort key. Items of one user are stored together in time order, so the latest history can be read with a Query and no full table scan. The `expireAt` field is for TTL, which lets DynamoDB delete items after 30 days. On-demand mode charges by reads and writes and fits a table whose load is not known yet.

Retail Store uses DynamoDB for carts. Its `Items` table also has the `idx_global_customerId` index to find a cart by customer ID. The group used this index to check the test order in [section 5.7](../../5-workshop/5.7-verify/).

#### API keys and permissions

The draft keeps the OpenWeatherMap key in Secrets Manager and Lambda reads it at run time, so the key is not in the code. Retail Store also keeps its database credentials in Secrets Manager.

The Lambda role in the draft uses `AmazonDynamoDBFullAccess` and `SecretsManagerReadWrite`. Both are broader than needed. The function that stores the weather only needs `PutItem` on one table and read access to one secret. The function that reads the history only needs `Query`. If I continue this draft, I should fix that first.

#### AWS CLI

`aws configure` stores the access key, the default Region and the output format. After that, `aws sts get-caller-identity` shows which account is in use. I used this command again in week 11, when I had opened the wrong lab environment.
