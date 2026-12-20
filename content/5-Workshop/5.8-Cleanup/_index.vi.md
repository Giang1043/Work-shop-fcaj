---
title: "Dọn lab và kiểm soát chi phí"
date: 2026-12-20T00:00:00+07:00
weight: 8
chapter: false
pre: " <b> 5.8. </b> "
---

### Lập danh sách trước khi gỡ

Chỉ dọn khi đã chắc chắn kết thúc demo và tài nguyên đúng là của lab này. Lưu bằng chứng, sao lưu dữ liệu cần giữ và kiểm tra lại tài khoản. Các lệnh sau chỉ đọc, chưa xóa gì.

```bash
kubectl config current-context
kubectl -n default get ingress,svc,deploy
terraform -chdir="$DATA" state list
terraform -chdir="$EKS" state list
terraform -chdir="$VPC" state list
```

### Gỡ từ bài 05 về bài 01

1. Ở bài 05, gỡ Ingress trong namespace `default` trước và đợi ALB, listener, target group biến mất trong EC2. Load Balancer Controller phải còn chạy đến lúc đó. Sau đó gỡ manifest của ứng dụng và hai SecretProviderClass, giữ lại namespace.
2. Ở bài 04, chạy `terraform plan -destroy -var-file=lab.tfvars` và đọc xem bảng, hàng đợi, cache, cơ sở dữ liệu nào sẽ mất. Kiểm tra tên final snapshot trong c6 và c9. Nếu tên đã tồn tại thì đổi tên khác và áp dụng cấu hình mới trước khi xóa cơ sở dữ liệu. Secret tạo tay trong Secrets Manager phải xử lý riêng.
3. Ở bài 03, gỡ các Helm release và add-on của lab khi API của EKS còn chạy. Tiếp theo là node group, EC2, EBS và cuối cùng là cụm. Nếu tắt từng cờ một, giữ nguyên các cờ khác và đọc plan giữa mỗi lượt.
4. Ở bài 02, đợi RDS, ALB và EKS nhả hết network interface rồi mới gỡ NAT, Elastic IP, endpoint và VPC. Kiểm tra NAT đã xóa và Elastic IP đã trả lại.
5. Bucket state của bài 01 gỡ sau cùng, khi không còn phần nào cần state. Nếu bỏ hẳn, chép state ra chỗ khác trước khi xóa bucket và các phiên bản cũ.

Cuối buổi, xem lại Console, các snapshot giữ lại và Cost Explorer khi dữ liệu đã cập nhật. Đừng chỉ tắt EC2 bằng tay, vì node group có thể tạo máy mới thay thế.

Tài liệu: [xóa cụm EKS](https://docs.aws.amazon.com/eks/latest/userguide/delete-cluster.html), [xóa RDS và snapshot](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_DeleteInstance.html).
