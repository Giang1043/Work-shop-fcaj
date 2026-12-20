---
title: "Bài 03: EKS và quyền của Pod"
date: 2026-12-20T00:00:00+07:00
weight: 4
chapter: false
pre: " <b> 5.4. </b> "
---

### Cụm và worker node

Trong `terraform.tfvars`, thay `admin_ipv4s` bằng danh sách IPv4 công khai của người quản trị. Tệp c7 tự thêm `/32`. Tên cụm được ghép từ bộ phận, môi trường và tên ngắn. Kiểm tra tên này ra đúng `retail-dev-eksdemo1`, vì `verify.sh` của bài 05 dùng context cố định đó.

Khi tạo cụm từ đầu, bật `enable_eks_cluster`, `enable_ondemand_nodegroup`, `enable_spot_nodegroup` và đặt `spot_desired_size = 3` trong `lab.tfvars`. Lượt đầu để `enable_eks_addons = false`, kiểm tra API của cụm chạy được rồi mới cài Helm. Nếu cụm đã có add-on thì giữ nguyên cờ đang bật, vì tắt đi Terraform sẽ lên kế hoạch gỡ chúng.

```bash
cd "$EKS" || exit 1
terraform init
terraform fmt -check -recursive
terraform validate
terraform plan -var-file=lab.tfvars
```

Xem hai nhóm node có nằm trong subnet private không và có tài nguyên nào bị thay thế không, rồi mới nhập `yes`.

```bash
terraform apply -var-file=lab.tfvars
aws eks update-kubeconfig --region "$AWS_REGION" --name "$CLUSTER" \
  --alias "$CLUSTER" --kubeconfig "$KUBECONFIG"
kubectl config current-context
kubectl get nodes -L eks.amazonaws.com/capacityType
```

Cấu hình này yêu cầu một node On-Demand và ba node Spot. Số node trong EKS Console (Clusters, tab Compute) phải khớp với `:nodes` trong K9s. Spot có lúc thiếu công suất nên có thể chưa lên đủ ba máy. Nếu cụm đã có sẵn và đúng cấu hình, bạn chỉ cần cập nhật kubeconfig và kiểm tra.

### Add-on

Đổi `enable_eks_addons = true`, giữ nguyên các cờ khác và đọc plan trước khi áp dụng.

```bash
terraform plan -var-file=lab.tfvars
terraform apply -var-file=lab.tfvars
kubectl -n kube-system get deploy,ds,pods
kubectl get csidriver
kubectl get nodes -o custom-columns='NAME:.metadata.name,PODS:.status.allocatable.pods'
```

Trong `kube-system` cần có CoreDNS, aws-node, kube-proxy, Pod Identity Agent, AWS Load Balancer Controller, EBS CSI Driver, Secrets Store CSI Driver và ASCP. EBS CSI được cài sẵn cho lab nhưng năm dịch vụ ở đây không dùng PVC, vì đơn hàng lưu trong RDS.

### Một số lỗi kết nối

- Lỗi nhắc tới `localhost:8080` nghĩa là kubectl chưa đọc đúng kubeconfig. Kiểm tra context và biến `KUBECONFIG`.
- Lỗi `no such host` thường do endpoint cũ. So endpoint trong kubeconfig với EKS Console rồi kiểm tra DNS.
- Khi bị timeout, kiểm tra mạng và xem IP của bạn có trong danh sách `/32` không.
- Pod kẹt ở Pending thì chạy `kubectl describe pod` và đọc Events trước khi nghĩ tới việc thêm node.

Provider trong c12 lấy endpoint và CA từ Terraform, còn K9s đọc kubeconfig. Vì vậy Terraform có thể chạy bình thường trong khi K9s báo lỗi.

Tài liệu: [kubeconfig](https://docs.aws.amazon.com/eks/latest/userguide/create-kubeconfig.html), [EKS Pod Identity](https://docs.aws.amazon.com/eks/latest/userguide/pod-identities.html).
