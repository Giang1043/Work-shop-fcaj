---
title: "Bài 01-02: State và VPC"
date: 2026-12-20T00:00:00+07:00
weight: 3
chapter: false
pre: " <b> 5.3. </b> "
---

### Bài 01: tạo nơi lưu state

Nếu bucket đã có và đang quản lý môi trường này, kiểm tra tên bucket, Region và key trong `c1-versions.tf`. Khi Terraform hỏi chuyển hoặc thay backend mà bạn không chủ định, hãy dừng lại xem vì sao. Nếu plan khớp, đi tiếp sang bài 02.

Nếu tạo từ đầu, làm trên một bản sao riêng. Khối backend trong mã đang trỏ tới một bucket cụ thể, nên trước lần `init` đầu tiên cần tạm bỏ khối `backend "s3"` của bài 01 và giữ nguyên phần provider, phiên bản. Lần chạy này Terraform lưu state trên máy.

```bash
cd "$BOOT" || exit 1
terraform init
terraform validate
terraform plan
```

Plan phải có bucket, Versioning, mã hóa SSE-S3 và Block Public Access. Sau đó tạo bucket và lấy tên thật của nó.

```bash
terraform apply
terraform output -raw tfstate_bucket_id
```

Khôi phục khối backend với tên bucket vừa tạo, key `bootstrap/dev/terraform.tfstate`, region `us-east-1`, `encrypt = true` và `use_lockfile = true`. Trước khi đồng ý chép state, kiểm tra key đích đang trống.

```bash
terraform init -migrate-state
terraform state list
terraform plan
```

Trong S3 phải thấy object state, và plan không báo thay đổi. Cất bản sao state ở chỗ an toàn. Sau đó sửa tên bucket ở ba chỗ: tệp c1 của bài 02-04, `c3_remote-state.tf` của bài 03 và `local.state_bucket` trong c4 của bài 04.

Với `use_lockfile = true`, Terraform khóa state ngay trên S3. Bảng DynamoDB `Items` ở bài 04 là để lưu giỏ hàng, không dùng để khóa state.

### Bài 02: tạo mạng

Ở môi trường mới, bỏ `imports.tf` ra khỏi bản sao vì ID route trong đó thuộc về một VPC khác. Ở môi trường đang có, đối chiếu route thật với state trước khi sửa phần import. Cách hoạt động của import có trong [tài liệu Terraform](https://developer.hashicorp.com/terraform/language/import).

Node cần đường ra Internet nên `enable_nat_gateway` trong `lab.tfvars` phải là `true`. Endpoint của S3 và DynamoDB chỉ phục vụ hai dịch vụ đó.

```bash
cd "$VPC" || exit 1
terraform init
terraform fmt -check -recursive
terraform validate
terraform plan -var-file=lab.tfvars
```

Nếu plan đúng và không xóa mạng nào đang dùng thì áp dụng.

```bash
terraform apply -var-file=lab.tfvars
terraform output -json private_subnet_ids | jq length
```

Lệnh đếm phải trả về 3. Trong VPC Console, mở Resource map sẽ thấy ba subnet public và ba subnet private trên ba Availability Zone. Route table public có tuyến mặc định đến Internet Gateway. Route table private có tuyến mặc định đến NAT, hai tuyến prefix list đến Gateway Endpoint và tuyến local.

Tài liệu: [S3 backend](https://developer.hashicorp.com/terraform/language/backend/s3), [Gateway endpoints](https://docs.aws.amazon.com/vpc/latest/privatelink/gateway-endpoints.html).
