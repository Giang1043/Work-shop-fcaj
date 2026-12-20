---
title: "Week 3 Worklog"
date: 2026-10-19
weight: 3
chapter: false
pre: " <b> 1.3. </b> "
---

Period: 19 - 25 October 2026

### Week 3 objectives

Create a network on AWS by myself, understand how an EC2 instance is built and how an application on it gets permissions.

### Work completed this week

| Day | Task | Start date | End date | References |
| :--: | :-- | :--: | :--: | :-- |
| Fri | **VPC lab**<br>Created the `fcaj-01` VPC with range `10.10.0.0/24` in Singapore, four `/28` subnets, an Internet Gateway and a route table for the two public subnets. | 23/10/2026 | 23/10/2026 | [Lab 3](https://000003.awsfcaj.com) |
| Mon - Sun | **Connecting to EC2**<br>Created an instance in the VPC, saved the key pair, connected with Remote - SSH in VS Code and tried ping. | 19/10/2026 | 25/10/2026 | [Lab 3](https://000003.awsfcaj.com/4-createec2server/)<br>[Remote - SSH](https://code.visualstudio.com/docs/remote/ssh) |
| Mon - Sun | **EC2 instances**<br>Went through the lab Compute Essentials with Amazon EC2 and took notes on how an EC2 instance is built. | 19/10/2026 | 25/10/2026 | [Lab 4](https://000004.awsfcaj.com) |
| Mon - Sun | **IAM roles for EC2**<br>Read the lab Instance Profiling with IAM Roles for EC2. | 19/10/2026 | 25/10/2026 | [Lab 48](https://000048.awsfcaj.com) |
| Sat | **Event 3**<br>Attended the First Cloud AI Journey meetup in the Bitexco building. | 24/10/2026 | 24/10/2026 | [Event 3](../../4-eventparticipated/4.3-event3/) |

![Associating the two public subnets with the route table](/images/1-Worklog/week3-subnets.png)

*The four subnets in the lab. I associated the two public ones with the route table that leads to the Internet Gateway.*

### Week 3 outcomes

I created a VPC with two public and two private subnets. My notes on the meetup are on the [Event 3](../../4-eventparticipated/4.3-event3/) page.

### Main lessons

#### CIDR and subnets

The number after the slash is how many bits belong to the network part. `/24` leaves 32 - 24 = 8 bits for addresses, which is 256 addresses, for example `10.10.0.0` to `10.10.0.255`. Each step up cuts the number of addresses in half.

Before CIDR, addresses were given out by class. A class C network has 256 addresses and a class B has 65,536. An organization that needed about 300 addresses had to take a whole class B and waste more than 65,000.

The smallest subnet in a VPC is `/28`, with 16 addresses. AWS keeps the first four and the last one, so 11 are usable. A subnet range must sit inside the VPC range and must not overlap another subnet. My VPC was `10.10.0.0/24`, so `10.10.0.16/28` is valid and `10.10.1.0/28` is not.

#### Public and private

A subnet is public when its route table has a `0.0.0.0/0` route to an Internet Gateway. Naming it `public-subnet-1` does not make it public. It has to be associated with the right route table. Resources in a private subnet reach the Internet through a NAT Gateway.

In the lab I picked `ap-southeast-1a` for the subnets. That is enough for learning, but the whole VPC then depends on one Availability Zone. Retail Store spreads its subnets over three Availability Zones and the Route 53 project uses two.

#### EC2

- EC2 runs on AWS physical servers, with a hypervisor layer that divides the hardware between virtual machines.
- An AMI is the template for an instance. It contains the operating system and the root volume. One AMI can create many identical instances.
- The placement option puts instances close together for lower latency, or apart so that one hardware failure does not take down several of them.
- The first snapshot stores all data. Later ones store only the changes.
- The public key is on the instance and I keep the private key. Without the private key, SSH with that key pair no longer works.

#### IAM roles and access keys

Lab 48 has an application upload a file to S3 in two ways: with an access key written in the code, then with an IAM role attached to EC2. An access key in code can leak when the code is pushed to GitHub. With an IAM role the application receives temporary credentials. EKS Pod Identity in Retail Store uses the same idea but grants permissions per ServiceAccount, so Pods on the same node can have different permissions.
