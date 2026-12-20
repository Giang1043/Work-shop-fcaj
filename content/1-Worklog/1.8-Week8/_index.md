---
title: "Week 8 Worklog"
date: 2026-11-23
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---

Period: 23 - 29 November 2026

### Week 8 objectives

The group agrees on how to split the Terraform code before creating real resources.

### Work completed this week

| Day | Task | Start date | End date | References |
| :--: | :-- | :--: | :--: | :-- |
| Mon - Sun | **Initializing Terraform**<br>The group looked at what `terraform init` prepares for the provider and backend. | 23/11/2026 | 29/11/2026 | [terraform init](https://developer.hashicorp.com/terraform/cli/commands/init) |
| Mon - Sun | **Environment variables**<br>The group moved the values specific to the lab into `lab.tfvars`. | 23/11/2026 | 29/11/2026 | [Input variables](https://developer.hashicorp.com/terraform/language/values/variables) |
| Mon - Sun | **Reading the plan**<br>The group read the output of `terraform plan` to spot resources that would be replaced or deleted. | 23/11/2026 | 29/11/2026 | [terraform plan](https://developer.hashicorp.com/terraform/cli/commands/plan) |
| Mon - Sun | **Remote state**<br>The group looked at how one part of the infrastructure reads outputs from the state of another. | 23/11/2026 | 29/11/2026 | [Remote state](https://developer.hashicorp.com/terraform/language/state/remote-state-data) |

### Week 8 outcomes

The group separated the environment configuration from the reusable code. Resources that cost money are turned on and off with flags in `lab.tfvars`.

### Main lessons

- State is where Terraform records which real resource belongs to which block of code. Without it, Terraform does not know which resources are its own.
- Retail Store keeps its state in S3 and locks it with `use_lockfile = true`, so two group members cannot overwrite each other's state.
- Network, EKS and data each have their own state. The EKS part reads the VPC and subnet IDs from the outputs of the network part, so the build order is network, EKS, data, and the delete order is the reverse.
- `terraform plan` shows `+` for add, `~` for change, `-` for destroy and `-/+` for replace. For a database, `-/+` means the old instance is deleted, so it must be read carefully before typing `yes`.
- Turning off a flag such as `enable_eks_addons` makes Terraform plan to remove that part. The other flags must therefore stay as they are each time `lab.tfvars` changes.
- State can contain sensitive data. The group used `password_wo` when creating RDS, so the password is not written to state.

The hands-on steps are in [section 5.3](../../5-workshop/5.3-network/) and [section 5.4](../../5-workshop/5.4-eks/) of the Workshop.
