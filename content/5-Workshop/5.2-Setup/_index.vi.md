---
title: "Chuẩn bị tài khoản và mã nguồn"
date: 2026-12-20T00:00:00+07:00
weight: 2
chapter: false
pre: " <b> 5.2. </b> "
---

### Dùng một phiên Bash cho cả bài

Bạn cần bộ mã `devops-on-aws` gồm các bài 01-05, Terraform từ bản 1.12, AWS CLI v2, kubectl hợp với phiên bản cụm, jq, curl và Python 3. Có thêm K9s thì tiện theo dõi Pod, không có cũng được. Repository Retail Store của AWS chứa mã ứng dụng, còn `devops-on-aws` chứa phần hạ tầng của bài lab này. Nếu đặt thư mục ở chỗ khác thì đổi biến `LAB`.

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

Kiểm tra lại bạn đang ở đúng tài khoản lab và có quyền tạo tài nguyên, gán IAM Role, quản lý EKS. Phiên bản EKS trong `terraform.tfvars` phải còn được hỗ trợ ở Region này. Khi chụp màn hình, nhớ che account ID, ARN và IP.

Nếu làm trên tài khoản mới, hãy chép mã sang một thư mục sạch và bỏ state, cache, tệp plan cùng thông tin xác thực của lần chạy cũ. Bản gốc để nguyên.

### Chi phí

Cấu hình một máy On-Demand và ba máy Spot, tính cả các dịch vụ đi kèm, ước tính 1,27 USD cho 4 giờ hoặc 223,48 USD cho 730 giờ, với giá Spot giả định 0,010 USD/máy/giờ. Thời gian chờ tạo tài nguyên, snapshot giữ lại và tài nguyên quên xóa sẽ làm số này tăng. Bạn có thể tính lại theo thời gian của mình bằng [AWS Pricing Calculator](https://calculator.aws/).

Từ phần sau, các lệnh `apply` bắt đầu tính phí. Chỉ nhập `yes` khi đã đọc plan.
