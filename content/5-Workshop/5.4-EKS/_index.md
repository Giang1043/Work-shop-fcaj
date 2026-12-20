---
title: "Stage 03: EKS and Pod permissions"
date: 2026-12-20T00:00:00+07:00
weight: 4
chapter: false
pre: " <b> 5.4. </b> "
---

### Cluster and worker nodes

In `terraform.tfvars`, set `admin_ipv4s` to the public IPv4 addresses of the administrators. The c7 file adds `/32`. The cluster name is built from the division, environment and short name. Check that it comes out as `retail-dev-eksdemo1`, because `verify.sh` in stage 05 uses that fixed context.

For a new cluster, turn on `enable_eks_cluster`, `enable_ondemand_nodegroup` and `enable_spot_nodegroup`, and set `spot_desired_size = 3` in `lab.tfvars`. Leave `enable_eks_addons = false` in the first run so you can check the cluster API before installing anything with Helm. If the cluster already has add-ons, keep that switch on. Turning it off makes Terraform plan their removal.

```bash
cd "$EKS" || exit 1
terraform init
terraform fmt -check -recursive
terraform validate
terraform plan -var-file=lab.tfvars
```

Check that both node groups are in private subnets and that nothing is being replaced, then type `yes`.

```bash
terraform apply -var-file=lab.tfvars
aws eks update-kubeconfig --region "$AWS_REGION" --name "$CLUSTER" \
  --alias "$CLUSTER" --kubeconfig "$KUBECONFIG"
kubectl config current-context
kubectl get nodes -L eks.amazonaws.com/capacityType
```

This configuration asks for one On-Demand node and three Spot nodes. The nodes in the EKS Console (Clusters, Compute tab) should match `:nodes` in K9s. Spot capacity can run short, so all three may not come up at once. If you already have a correct cluster, just refresh kubeconfig and check it.

### Add-ons

Set `enable_eks_addons = true`, leave the other switches alone and read the plan before applying.

```bash
terraform plan -var-file=lab.tfvars
terraform apply -var-file=lab.tfvars
kubectl -n kube-system get deploy,ds,pods
kubectl get csidriver
kubectl get nodes -o custom-columns='NAME:.metadata.name,PODS:.status.allocatable.pods'
```

`kube-system` should contain CoreDNS, aws-node, kube-proxy, the Pod Identity Agent, the AWS Load Balancer Controller, the EBS CSI Driver, the Secrets Store CSI Driver and ASCP. EBS CSI is installed for the lab, but the five services here use no PVCs because orders are stored in RDS.

### Connection errors

- An error that mentions `localhost:8080` means kubectl is not reading the right kubeconfig. Check the context and the `KUBECONFIG` variable.
- `no such host` usually comes from an old endpoint. Compare the endpoint in kubeconfig with the EKS Console, then check DNS.
- On a timeout, check your network and whether your IP is in the `/32` list.
- If a Pod stays Pending, run `kubectl describe pod` and read its Events before you think about adding nodes.

The providers in c12 get the endpoint and CA from Terraform, while K9s reads kubeconfig. Terraform can therefore run normally while K9s reports an error.

Documentation: [kubeconfig](https://docs.aws.amazon.com/eks/latest/userguide/create-kubeconfig.html), [EKS Pod Identity](https://docs.aws.amazon.com/eks/latest/userguide/pod-identities.html).
