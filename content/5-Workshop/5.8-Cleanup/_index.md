---
title: "Cleanup and cost control"
date: 2026-12-20T00:00:00+07:00
weight: 8
chapter: false
pre: " <b> 5.8. </b> "
---

### List what you have before removing it

Clean up only when you are sure the demo is over and the resources belong to this lab. Save the evidence, back up the data you need and check the account again. The commands below only read and delete nothing.

```bash
kubectl config current-context
kubectl -n default get ingress,svc,deploy
terraform -chdir="$DATA" state list
terraform -chdir="$EKS" state list
terraform -chdir="$VPC" state list
```

### Remove from stage 05 back to stage 01

1. In stage 05, remove the Ingress from the `default` namespace first and wait until the ALB, listeners and target groups are gone from EC2. The Load Balancer Controller has to keep running until then. Next remove the application manifests and the two SecretProviderClass objects, and keep the namespace.
2. In stage 04, run `terraform plan -destroy -var-file=lab.tfvars` and read which table, queue, cache and databases will go. Check the final snapshot names in c6 and c9. If a name is already taken, change it and apply the new configuration before deleting the database. A secret created by hand in Secrets Manager has to be handled separately.
3. In stage 03, remove the lab's Helm releases and add-ons while the EKS API is still up. Then come the node groups, EC2, EBS and finally the cluster. If you turn switches off one by one, leave the others alone and read the plan each time.
4. In stage 02, wait until RDS, ALB and EKS have released their network interfaces before removing the NAT, Elastic IP, endpoints and VPC. Check that the NAT is deleted and the Elastic IP released.
5. The state bucket of stage 01 goes last, when nothing needs the state any more. Before deleting the bucket and its old versions, copy the state somewhere else.

At the end, look through the Console, the retained snapshots and Cost Explorer once its data has caught up. Stopping the EC2 instances by hand is not enough, because the node group may create new ones.

Documentation: [deleting an EKS cluster](https://docs.aws.amazon.com/eks/latest/userguide/delete-cluster.html), [deleting RDS and snapshots](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_DeleteInstance.html).
