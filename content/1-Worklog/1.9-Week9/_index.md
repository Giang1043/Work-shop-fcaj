---
title: "Week 9 Worklog"
date: 2026-11-30
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---

Period: 30 November - 6 December 2026

### Week 9 objectives

The group settles the project scope and decides which data store each service uses. For my own project, I read about DNS and Route 53.

### Work completed this week

| Day | Task | Start date | End date | References |
| :--: | :-- | :--: | :--: | :-- |
| Mon - Sun | **Group project: scope**<br>The group chose the flow to present, from viewing products to getting an order ID. | 30/11/2026 | 06/12/2026 | [Retail Store](https://github.com/aws-containers/retail-store-sample-app) |
| Mon - Sun | **Group project: five parts**<br>Four Terraform parts cover state storage, VPC, EKS and data services. The fifth part is the Kubernetes manifests. | 30/11/2026 | 06/12/2026 | [Terraform modules](https://developer.hashicorp.com/terraform/language/modules) |
| Mon - Sun | **Group project: version**<br>The group chose image `1.3.0` so the configuration variable names match the source code. | 30/11/2026 | 06/12/2026 | [Container images](https://kubernetes.io/docs/concepts/containers/images/) |
| Mon - Sun | **Group project: data diagram**<br>The group drew the connections between the five services and their data stores. | 30/11/2026 | 06/12/2026 | [RDS in a VPC](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_VPC.WorkingWithRDSInstanceinaVPC.html) |
| Thu - Sun | **Route 53: DNS basics**<br>Started my own project. Read about hosted zones, DNS records and routing policies. | 03/12/2026 | 06/12/2026 | [Route 53](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/Welcome.html)<br>[Lab 10](https://000010.awsfcaj.com/1-introduce/) |

### Week 9 outcomes

Catalog uses MySQL, Carts uses DynamoDB, Checkout uses Redis, and Orders uses PostgreSQL and SQS. The group uses the existing images on Amazon ECR Public and leaves CI/CD out of scope. These decisions are in the [Proposal](../../2-proposal/).

### Main lessons

#### One data store per service

| Service | Data store | How it is used |
| :-- | :-- | :-- |
| Catalog | RDS for MySQL | The product list has a fixed structure and is mostly read. |
| Carts | DynamoDB | Finds and updates a cart by key, with no joins. |
| Checkout | ElastiCache for Redis | Keeps the checkout session for a short time. |
| Orders | RDS for PostgreSQL, SQS | Writes the order to the database, then sends an event for later processing. |

Because the data is separate, other services may keep running when one store fails. An HTTP 200 from the home page does not prove that Catalog can read MySQL. The product list has to be opened to know that.

#### DNS and Route 53

A hosted zone contains the records of a domain. An A record points a name to an IPv4 address and a CNAME record points a name to another name. TTL is the number of seconds an answer may be kept before asking again.

When a browser needs a domain, the resolver of the Internet provider asks the name server of that domain and keeps the answer for the TTL. In Route 53, the name server of the hosted zone is where the routing policy is applied.

FCAJ lab 10 covers Route 53 Resolver, another part of the service. An inbound endpoint lets on-premises systems look up names inside a VPC, while an outbound endpoint and its rules forward queries from the VPC to the on-premises DNS. My project has no on-premises system, so it only uses a public hosted zone, health checks and routing policies.
