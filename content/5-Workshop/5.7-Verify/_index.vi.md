---
title: "Kiểm chứng một đơn hàng"
date: 2026-12-20T00:00:00+07:00
weight: 7
chapter: false
pre: " <b> 5.7. </b> "
---

### Kiểm tra trạng thái hệ thống

```bash
cd "$APP" || exit 1
kubectl config current-context
./verify.sh
kubectl -n default get ingress retail-store-http-ip-mode \
  -o jsonpath='{.status.loadBalancer.ingress[0].hostname}{"\n"}'
```

Trong lần kiểm tra ngày 20/12/2026, năm Deployment đều đạt 1/1, UI nối được cả 4 backend, Catalog có 12 sản phẩm và trang chủ trả HTTP 200. Script này chỉ đọc trạng thái và loại kho dữ liệu, không tạo đơn.

### Đặt một đơn thử

1. Chạy lệnh đếm tin của SQS ở cuối danh sách và ghi lại con số. Sau đó mở cửa hàng qua HTTP bằng hostname hiện tại.
2. Chọn Aqua Ace GT nếu sản phẩm còn trong danh mục và thêm một cái vào giỏ. Mở DynamoDB, mục Explore items, truy vấn theo mã khách thử bằng chỉ mục `idx_global_customerId` để xem đúng giỏ đó.
3. Vào Checkout, nhập dữ liệu giả cho phần giao hàng và thanh toán. Giỏ hàng phải được giữ nguyên qua các bước.
4. Xác nhận đơn một lần và ghi lại mã đơn. Tra mã này qua Orders, mở lại giỏ rồi đếm tin SQS lần nữa.

```bash
QUEUE_URL=$(terraform -chdir="$DATA" output -raw orders_sqs_queue_url)
aws sqs get-queue-attributes --queue-url "$QUEUE_URL" --region us-east-1 \
  --attribute-names ApproximateNumberOfMessages
```

### Kết quả nhóm ghi nhận

Nhóm vào UI bằng `kubectl port-forward`. Sau khi thêm hàng, DynamoDB và phiên Checkout trên Redis đều ghi nhận một sản phẩm. Đặt hàng xong, Orders trả về đúng một đơn khớp mã xác nhận và số lượng trong giỏ về 0.

[Số tin khả dụng ước tính trên SQS](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/APIReference/API_GetQueueAttributes.html) tăng từ 0 lên 1. Nhóm chưa mở nội dung tin, nên con số này mới cho biết có một tin được gửi đi.

### Tra mã đơn qua Orders API

Nhập mã đầy đủ trên màn hình xác nhận. Lệnh cần quyền `services/proxy` và tải cả danh sách đơn về máy trước khi `jq` lọc, nên chỉ dùng trong lab riêng với dữ liệu giả.

```bash
set -o pipefail
kubectl config current-context
read -r -p 'Order ID: ' ORDER_ID
kubectl -n default get --raw \
  '/api/v1/namespaces/default/services/http:orders:http/proxy/orders' |
  jq --arg id "$ORDER_ID" '
    if ($id | length) == 0 then error("Missing order ID")
    else [.[] | select(.id == $id)] | length end'
```

Kết quả đúng là `1`. Nếu không thấy mã đơn, kiểm tra lại mã và cụm đang kết nối trước khi đặt đơn khác.

### Kiểm tra chỗ cho Pod

Mở K9s ở tất cả namespace. Lúc nhóm chạy thử, 30 Pod hệ thống và 5 Pod ứng dụng dùng hết 35 chỗ của cụm. Thư mục `04_Verification_Pods` có năm manifest nữa, nhóm mới chạy dry-run chứ chưa tạo. Vì vậy đừng `apply` cả thư mục bài 05 một lúc.
