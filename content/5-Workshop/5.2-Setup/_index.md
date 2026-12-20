---
title: "Preparing the account and source"
date: 2026-12-20T00:00:00+07:00
weight: 2
chapter: false
pre: " <b> 5.2. </b> "
---

### Use one Bash session throughout

You need the `devops-on-aws` code with stages 01-05, Terraform 1.12 or later, AWS CLI v2, a kubectl version that matches the cluster, jq, curl and Python 3. K9s is handy for watching Pods but optional. The AWS Retail Store repository holds the application code, while `devops-on-aws` holds the infrastructure for this lab. Change the `LAB` variable if your folder is somewhere else.

```bash
export AWS_REGION=us-east-1
export LAB="$HOME/Cloud/Workshop/devops-on-aws"
export BOOT="$LAB/01_remote_backend_s3bucket/terraform-manifests"
export VPC="$LAB/02_VPC_terraform_manifests"
export EKS="$LAB/03_EKS_terraform-manifests_with_addons"
export DATA="$LAB/04_AWS_Data_Plane_terraform-manifests"
export APP="$LAB/05_RetailStore_k8s_manifests_with_Data_Plane"
export CLUSTER=retail-dev-eksdemo1
export KUBECONFIG="$HOME/.kube/$CLUSTER.yaml"
terraform version
aws --version
aws sts get-caller-identity
kubectl version --client
for dir in "$BOOT" "$VPC" "$EKS" "$DATA" "$APP"; do
  test -d "$dir" || printf 'Missing directory %s\n' "$dir"
done
for cmd in jq curl python3 bash; do command -v "$cmd"; done
```

Check that you are in the right lab account and can create resources, pass IAM roles and manage EKS. The EKS version in `terraform.tfvars` must still be supported in this Region. Hide account IDs, ARNs and IP addresses in screenshots.

For a new account, copy the code to a clean folder and leave out the state, cache, plan files and credentials of earlier runs. Keep the original as it is.

### Cost

One On-Demand and three Spot instances, with the services around them, come to an estimated USD 1.27 for 4 hours or USD 223.48 for 730 hours. This assumes a Spot price of USD 0.010 per instance-hour. Provisioning time, retained snapshots and forgotten resources add to it. You can work out your own session with the [AWS Pricing Calculator](https://calculator.aws/).

From the next section on, `apply` commands start to cost money. Type `yes` only after reading the plan.
