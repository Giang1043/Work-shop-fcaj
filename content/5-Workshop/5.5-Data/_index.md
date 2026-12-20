---
title: "Stage 04: Connecting data services"
date: 2026-12-20T00:00:00+07:00
weight: 5
chapter: false
pre: " <b> 5.5. </b> "
---

### Prepare the credentials

The Terraform code looks for a secret named `retailstore-db-secret-1` with two fields, `username` and `password`. Check the name in `c6_03_catalog_rds_mysql_credentials.tf`. Then, in `us-east-1`, open Secrets Manager and choose Store a new secret, Other type of secret.

`username` must match `local.catalog_db_username`. Generate a random password that both MySQL and PostgreSQL accept. If the secret already exists, check its name and permissions so you do not overwrite it. Keep the value out of screenshots and Git.

### Create the data services

Turn on all five switches in the stage 04 `lab.tfvars`. The EKS state must point to the cluster you are using.

```hcl
enable_catalog_rds     = true
enable_cart_dynamodb   = true
enable_checkout_redis  = true
enable_orders_postgres = true
enable_orders_sqs      = true
```

```bash
cd "$DATA" || exit 1
terraform init
terraform fmt -check -recursive
terraform validate
terraform plan -var-file=lab.tfvars
```

The plan contains two Single-AZ RDS instances with 20 GiB each, in their own DB subnet group. Check that `publicly_accessible = false` and that the only allowed source is the EKS security group, on port 3306 for MySQL, 6379 for Redis and 5432 for PostgreSQL.

```bash
terraform apply -var-file=lab.tfvars
terraform output -raw catalog_rds_endpoint
terraform output -raw checkout_redis_endpoint
terraform output -raw orders_rds_postgresql_endpoint
terraform output -raw orders_rds_postgresql_db_name
terraform output -raw orders_sqs_queue_name
terraform output -raw cart_configmap_yaml
aws eks list-pod-identity-associations --cluster-name "$CLUSTER" \
  --region "$AWS_REGION" --namespace default --query 'associations[].serviceAccount'
```

Compare each printed value with the files in `02_RetailStore_Microservices` of stage 05. The PostgreSQL endpoint already includes its port, so leave it like that. For Carts, the AWS SDK picks the endpoint of the same Region, so the endpoint override stays empty.

| Service | Target file | Value |
| --- | --- | --- |
| Catalog | `01_catalog/05_catalog_mysql_externalname_service.yaml` | `catalog_rds_endpoint` |
| Carts | `02_cart/02_cart_configmap.yaml` | `cart_configmap_yaml`, Items, us-east-1 |
| Checkout | `03_checkout/02_checkout_configmap.yaml` | `redis://<host>:6379` |
| Orders | `04_orders/02_orders_configmap.yaml` | `<host>:5432`, ordersdb, `orders_sqs_queue_name` |

Before stage 05, RDS and Redis must be Available, the Items table Active, the queue visible, and the association list must contain `catalog`, `carts` and `orders`. An association can exist before its ServiceAccount. Check the list again if you recreate the cluster.

The password travels two ways. Terraform reads it temporarily while creating RDS, and ASCP gives it to the Pod when the volume is mounted.

### Read the rule from Catalog to MySQL

In EC2, open Security Groups, pick the RDS MySQL group and look at its Inbound rules. In the Terraform code, `security_group_id` is the group that receives the rule and `referenced_security_group_id` is the source group allowed to connect. Check that the source group is really attached to the network interface of the nodes.

Documentation: [Secrets Manager](https://docs.aws.amazon.com/secretsmanager/latest/userguide/create_secret.html), [Pod Identity association](https://docs.aws.amazon.com/eks/latest/userguide/pod-id-association.html).
