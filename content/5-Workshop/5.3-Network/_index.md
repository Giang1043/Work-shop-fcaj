---
title: "Stages 01-02: State and VPC"
date: 2026-12-20T00:00:00+07:00
weight: 3
chapter: false
pre: " <b> 5.3. </b> "
---

### Stage 01: state storage

If the bucket already exists and manages this environment, check the bucket name, Region and key in `c1-versions.tf`. If Terraform asks to migrate or replace the backend and you did not intend that, stop and find out why. If the plan matches, go on to stage 02.

To start from nothing, work in a separate copy. The backend block in the code points to a specific bucket, so before the first `init` you need to remove the `backend "s3"` block of stage 01 for now and leave the provider and version settings alone. In this run Terraform keeps its state on your machine.

```bash
cd "$BOOT" || exit 1
terraform init
terraform validate
terraform plan
```

The plan should contain the bucket, versioning, SSE-S3 encryption and Block Public Access. Create the bucket and read its real name.

```bash
terraform apply
terraform output -raw tfstate_bucket_id
```

Put the backend block back with the new bucket name, key `bootstrap/dev/terraform.tfstate`, region `us-east-1`, `encrypt = true` and `use_lockfile = true`. Check that the destination key is empty before you agree to copy the state.

```bash
terraform init -migrate-state
terraform state list
terraform plan
```

The state object should now be in S3 and the plan should show no changes. Keep the state backup somewhere safe. Then update the bucket name in three places: the c1 files of stages 02-04, `c3_remote-state.tf` in stage 03 and `local.state_bucket` in c4 of stage 04.

With `use_lockfile = true`, Terraform locks the state in S3 itself. The DynamoDB `Items` table in stage 04 stores shopping carts and has nothing to do with locking.

### Stage 02: network

In a new environment, take `imports.tf` out of your copy, because the route ID in it belongs to another VPC. In an existing environment, compare the real route with the state before you edit the import. The [Terraform documentation](https://developer.hashicorp.com/terraform/language/import) explains how import works.

The nodes need a way out to the internet, so `enable_nat_gateway` in `lab.tfvars` must be `true`. The S3 and DynamoDB endpoints only serve those two services.

```bash
cd "$VPC" || exit 1
terraform init
terraform fmt -check -recursive
terraform validate
terraform plan -var-file=lab.tfvars
```

Apply if the plan is right and does not delete a network you still use.

```bash
terraform apply -var-file=lab.tfvars
terraform output -json private_subnet_ids | jq length
```

The count must be 3. In the VPC Console, the Resource map shows three public and three private subnets across three Availability Zones. The public route table has a default route to the internet gateway. The private route table has a default route to the NAT, two prefix list routes to the gateway endpoints and the local route.

Documentation: [S3 backend](https://developer.hashicorp.com/terraform/language/backend/s3), [Gateway endpoints](https://docs.aws.amazon.com/vpc/latest/privatelink/gateway-endpoints.html).
