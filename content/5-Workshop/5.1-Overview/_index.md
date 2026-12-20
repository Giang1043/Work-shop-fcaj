---
title: "Tracing a purchase"
date: 2026-12-20T00:00:00+07:00
weight: 1
chapter: false
pre: " <b> 5.1. </b> "
---

### Before creating resources

![Request path through the Retail Store services on Amazon EKS](/images/2-Proposal/retail-store.svg)

The browser calls the ALB over HTTP on port 80. The Ingress points to the UI Service, also on port 80. The AWS Load Balancer Controller registers the UI Pod IPs with target port 8080. From there the UI calls four backends by their Kubernetes Service names.

| Shopper action | Service path | Expected observation |
| --- | --- | --- |
| Open store | Catalog → RDS MySQL | Products are available |
| Add to cart | Carts → DynamoDB | One item in the right cart |
| Enter delivery details | Checkout → Redis | The session can be retrieved |
| Submit order | Checkout → Orders → RDS PostgreSQL | The same order ID is retrievable |
| Observe an event | Orders → SQS | Distinguish queue metrics from message content |

Terraform manages stages 01-04 and Kubernetes manifests manage stage 05. The diagram only shows application traffic. The NAT gateway carries outbound traffic from the nodes and is not on the path from the browser to the UI.

Read more about [ALB on EKS](https://docs.aws.amazon.com/eks/latest/userguide/alb-ingress.html).
