---
title: "Bài 05: Đưa ứng dụng lên EKS"
date: 2026-12-20T00:00:00+07:00
weight: 6
chapter: false
pre: " <b> 5.6. </b> "
---

### Kiểm tra manifest

Mỗi Deployment khai báo một replica và dùng image `1.3.0` trên Amazon ECR Public, nên bạn không phải build ứng dụng trên máy mình.

Mở `03_ingress/01_ingress_http_ip_mode.yaml`. Bản nhóm chạy thử mở HTTP cho `0.0.0.0/0`. Khi dựng lại, nên giới hạn CIDR về IP của người tham gia lab. Nếu context không đúng cụm thì dừng ở đây.

```bash
cd "$APP" || exit 1
m=02_RetailStore_Microservices
kubectl config current-context
kubectl -n default apply --dry-run=server -R \
  -f 01_secretproviderclass/ -f "$m/" -f 03_ingress/
```

Dry-run gửi yêu cầu lên API server để kiểm tra chứ chưa tạo gì. Nếu báo thiếu CRD của SecretProviderClass, quay lại tệp c16 của bài 03. Nếu ConfigMap còn endpoint của lần triển khai trước, sửa lại rồi mới đi tiếp.

### Triển khai theo thứ tự phụ thuộc

```bash
kubectl -n default apply -f 01_secretproviderclass/
kubectl -n default apply -f "$m/01_catalog/05_catalog_mysql_externalname_service.yaml"
kubectl -n default apply -f "$m/01_catalog/" -f "$m/02_cart/" -f "$m/04_orders/" -f "$m/03_checkout/"
kubectl -n default rollout status deploy/catalog deploy/carts deploy/orders deploy/checkout --timeout=240s
kubectl -n default apply -f "$m/05_ui/"
kubectl -n default rollout status deploy/ui --timeout=180s
kubectl -n default get pods,svc
kubectl -n default get secret catalog-db orders-db -o name
```

Đọc kết quả sau mỗi lệnh. Khi một Deployment không sẵn sàng, xem Events trước. Lỗi FailedMount thường nằm ở association, ServiceAccount, quyền đọc secret hoặc volume. Nếu bạn sửa một ConfigMap được nạp thành biến môi trường, Pod phải được tạo lại mới nhận giá trị mới, và cụm phải còn chỗ cho Pod đó.

### Mở cửa hàng qua ALB

Bước này tạo ALB và bắt đầu tính phí.

```bash
kubectl -n default apply -f 03_ingress/
kubectl -n default get ingress retail-store-http-ip-mode
kubectl -n default describe ingress retail-store-http-ip-mode
```

Chờ cột ADDRESS có hostname thật (hostname minh họa có chuỗi xxxx thì bỏ qua). Trong EC2, tìm ALB ở mục Load Balancers rồi mở Target Groups. Loại target phải là IP, cổng 8080, trạng thái Healthy. Đường dẫn kiểm tra là `/actuator/health/readiness`. Nếu mãi chưa có ALB, đọc Events, log của controller và kiểm tra tag của subnet public.

Tài liệu: [kubectl apply](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_apply/), [ALB trên EKS](https://docs.aws.amazon.com/eks/latest/userguide/alb-ingress.html).
