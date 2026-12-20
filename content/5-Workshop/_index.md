---
title: "Workshop"
date: 2026-12-20T00:00:00+07:00
weight: 5
chapter: false
pre: " <b> 5. </b> "
---

## Deploying a microservices application on Amazon EKS

This workshop is joint work by Cao Cự Giang and Võ Đàm Thành Luân, based on the group's [Proposal](../2-proposal/). You will use Terraform to create the AWS infrastructure, put the five Retail Store services on Amazon EKS and place a test order to see whether they can reach one another. You need to be comfortable with a terminal and have permission to create resources in an AWS lab account.

| Stage | Outcome |
| --- | --- |
| [5.1: Overview](5.1-overview/) | Trace a request across five services. |
| [5.2: Setup](5.2-setup/) | Check account, tools and estimated cost. |
| [5.3: S3 and VPC](5.3-network/) | Separate four states and verify subnet routes. |
| [5.4: EKS](5.4-eks/) | Connect to the right cluster and count Pod slots. |
| [5.5: Data](5.5-data/) | Connect databases, cache, table and queue. |
| [5.6: Application](5.6-app/) | Deploy the five applications and check the ALB. |
| [5.7: Verification](5.7-verify/) | Read back a test order and check the cart. |
| [5.8: Cleanup](5.8-cleanup/) | Release resources in dependency order. |

Read section 5.8 before creating anything, because EKS, NAT, ALB, EC2 and the data stores all cost money. If you only want to see our results, go to section 5.7. The store runs over HTTP, so enter fake data only.

![Retail Store home page](/images/5-Workshop/retail-store/home.png)

*The home page during the check on 20 December 2026. The Aqua Ace GT is the product used for the test order in section 5.7.*

#### References

- [Retail Store Sample App](https://github.com/aws-containers/retail-store-sample-app), the AWS sample application.
- [Ultimate DevOps Real-World Project Implementation AWS Cloud](https://ifg.udemy.com/course/aws-eks-kubernetes-karpenter-devops-production/), the Udemy course whose Terraform examples we referred to.
