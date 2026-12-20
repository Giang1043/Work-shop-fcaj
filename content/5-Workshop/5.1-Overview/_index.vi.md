---
title: "Theo dõi một đơn hàng"
date: 2026-12-20T00:00:00+07:00
weight: 1
chapter: false
pre: " <b> 5.1. </b> "
---

### Trước khi tạo tài nguyên

![Đường đi của yêu cầu qua các dịch vụ Retail Store trên Amazon EKS](/images/2-Proposal/retail-store.svg)

Trình duyệt gọi ALB qua HTTP ở cổng 80. Ingress trỏ đến Service của UI, cũng ở cổng 80. AWS Load Balancer Controller đăng ký IP của Pod UI với cổng đích 8080. Từ đó UI gọi bốn backend qua tên Service của Kubernetes.

| Khi khách làm gì? | Dịch vụ xử lý | Dấu hiệu cần thấy |
| --- | --- | --- |
| Mở cửa hàng | Catalog → RDS MySQL | Danh mục có sản phẩm |
| Thêm giỏ | Carts → DynamoDB | Đúng giỏ có một sản phẩm |
| Xác nhận giao hàng | Checkout → Redis | Đọc lại được phiên |
| Đặt hàng | Checkout → Orders → RDS PostgreSQL | Tra cứu lại đúng mã đơn |
| Theo dõi sự kiện | Orders → SQS | Phân biệt chỉ số hàng đợi và nội dung tin |

Terraform quản lý bài 01-04, manifest Kubernetes quản lý bài 05. Sơ đồ chỉ vẽ luồng của ứng dụng. NAT Gateway dùng cho lưu lượng từ node đi ra ngoài, không nằm trên đường từ trình duyệt tới UI.

Đọc thêm về [ALB trên EKS](https://docs.aws.amazon.com/eks/latest/userguide/alb-ingress.html).
