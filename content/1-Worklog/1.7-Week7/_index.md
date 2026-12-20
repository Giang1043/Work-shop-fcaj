---
title: "Week 7 Worklog"
date: 2026-11-16
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---

Period: 16 - 22 November 2026

### Week 7 objectives

The group chooses the Amazon EKS cluster configuration for the Retail Store project.

### Work completed this week

| Day | Task | Start date | End date | References |
| :--: | :-- | :--: | :--: | :-- |
| Mon - Sun | **EKS cluster**<br>The group looked at which parts of the cluster AWS manages and which we must configure. | 16/11/2026 | 22/11/2026 | [Amazon EKS](https://docs.aws.amazon.com/eks/latest/userguide/what-is-eks.html)<br>[Lab 126](https://000126.awsfcaj.com) |
| Mon - Sun | **EC2 node groups**<br>The group compared running only On-Demand with a mix of On-Demand and Spot. | 16/11/2026 | 22/11/2026 | [Managed node groups](https://docs.aws.amazon.com/eks/latest/userguide/managed-node-groups.html) |
| Mon - Sun | **Room for Pods**<br>The group counted the Pod slots on each node, including system Pods. | 16/11/2026 | 22/11/2026 | [Choosing an instance type for EKS](https://docs.aws.amazon.com/eks/latest/userguide/choosing-instance-type.html) |
| Mon - Sun | **Application permissions**<br>The group read about granting AWS permissions to an application through a ServiceAccount. | 16/11/2026 | 22/11/2026 | [EKS Pod Identity](https://docs.aws.amazon.com/eks/latest/userguide/pod-identities.html) |

### Week 7 outcomes

The group chose a mix of On-Demand and Spot, placed the worker nodes in private subnets and used EKS Pod Identity for permissions. This configuration is in section 3 of the [Proposal](../../2-proposal/).

### Main lessons

#### Kubernetes objects in the workshop

- An image is the packaged application and a container is a running copy of it. Retail Store uses existing images on Amazon ECR Public.
- A Pod runs containers. A Deployment keeps the declared number of Pods and creates a new one when an old one is lost.
- A Service keeps a fixed name for a group of Pods. The UI calls `http://catalog`, so it needs no change when the IP of the Catalog Pod changes.
- An Ingress declares the way in from outside. The AWS Load Balancer Controller reads it and creates the ALB.
- A readiness probe tells whether a Pod can accept requests. A Pod that is running but not ready receives no traffic.

#### Cluster and nodes

AWS manages the control plane. The rest is the group's job: nodes, add-ons, permissions and networking. Spot instances are cheaper, but AWS can take them back with only two minutes of notice, so the cluster keeps one On-Demand instance.

Each instance type has a Pod limit that depends on its network interfaces and IP addresses. A `t3.small`, for example, runs at most 11 Pods. System Pods take slots too. In the run on 20 December, 30 system Pods and 5 application Pods filled all 35 slots of the cluster, so the group could not yet test updating the UI while the store was running.
