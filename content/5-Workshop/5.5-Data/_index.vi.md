---
title: "Bài 04: Kết nối dữ liệu"
date: 2026-12-20T00:00:00+07:00
weight: 5
chapter: false
pre: " <b> 5.5. </b> "
---

### Chuẩn bị thông tin đăng nhập

Mã Terraform tìm một secret tên `retailstore-db-secret-1` có hai trường `username` và `password`. Đối chiếu lại tên này trong `c6_03_catalog_rds_mysql_credentials.tf`. Sau đó ở `us-east-1`, vào Secrets Manager, chọn Store a new secret rồi Other type of secret để tạo.

Trường `username` phải trùng với `local.catalog_db_username`. Mật khẩu nên sinh ngẫu nhiên và hợp lệ với cả MySQL lẫn PostgreSQL. Nếu secret đã có sẵn, kiểm tra quyền và tên để tránh ghi đè. Không để giá trị này lọt vào ảnh chụp hoặc Git.

### Tạo các dịch vụ dữ liệu

Trong `lab.tfvars` của bài 04, bật đủ năm cờ. State của EKS phải trỏ đúng cụm đang dùng.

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

Plan sẽ có hai máy RDS Single-AZ, mỗi máy 20 GiB, đặt trong DB subnet group riêng. Kiểm tra `publicly_accessible = false` và nguồn kết nối chỉ là Security Group của EKS, với cổng 3306 cho MySQL, 6379 cho Redis và 5432 cho PostgreSQL.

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

So từng giá trị vừa in ra với các tệp trong `02_RetailStore_Microservices` của bài 05. Địa chỉ PostgreSQL đã gồm cổng, giữ nguyên như vậy. Với Carts, AWS SDK tự chọn endpoint cùng Region nên để trống phần ghi đè endpoint.

| Dịch vụ | Tệp cần đối chiếu | Giá trị |
| --- | --- | --- |
| Catalog | `01_catalog/05_catalog_mysql_externalname_service.yaml` | `catalog_rds_endpoint` |
| Carts | `02_cart/02_cart_configmap.yaml` | `cart_configmap_yaml`, Items, us-east-1 |
| Checkout | `03_checkout/02_checkout_configmap.yaml` | `redis://<host>:6379` |
| Orders | `04_orders/02_orders_configmap.yaml` | `<host>:5432`, ordersdb, `orders_sqs_queue_name` |

Trước khi sang bài 05, RDS và Redis phải ở trạng thái Available, bảng Items là Active, hàng đợi đã xuất hiện và danh sách association có đủ `catalog`, `carts`, `orders`. Association có thể được tạo trước ServiceAccount. Nếu tạo lại cụm thì kiểm tra lại danh sách này.

Mật khẩu đi theo hai đường. Terraform đọc tạm thời lúc tạo RDS, còn ASCP cấp cho Pod khi mount volume.

### Đọc quy tắc kết nối từ Catalog đến MySQL

![Catalog chạy trên worker node, Security Group của EKS là nguồn được phép vào RDS MySQL ở cổng 3306](/images/5-Workshop/retail-store/catalog-mysql.png)

Trong EC2, mở Security Groups, chọn nhóm của RDS MySQL và xem Inbound rules. Ở mã Terraform, `security_group_id` là nhóm nhận quy tắc, còn `referenced_security_group_id` là nhóm nguồn được phép kết nối. Kiểm tra nhóm nguồn có thật sự gắn vào network interface của node.

Tài liệu: [Secrets Manager](https://docs.aws.amazon.com/secretsmanager/latest/userguide/create_secret.html), [Pod Identity association](https://docs.aws.amazon.com/eks/latest/userguide/pod-id-association.html).
