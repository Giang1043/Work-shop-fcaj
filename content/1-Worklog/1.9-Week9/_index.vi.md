---
title: "Worklog Tuần 9"
date: 2026-11-30
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---

Thời gian: 30/11/2026 - 06/12/2026

### Mục tiêu tuần 9

Nhóm chốt phạm vi dự án và xác định mỗi dịch vụ dùng kho dữ liệu nào. Với dự án cá nhân, em đọc về DNS và Route 53.

### Công việc thực hiện trong tuần

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| :--: | :-- | :--: | :--: | :-- |
| 2 - CN | **Dự án nhóm: phạm vi**<br>Nhóm chọn luồng cần trình bày, từ xem sản phẩm đến khi có mã đơn. | 30/11/2026 | 06/12/2026 | [Retail Store](https://github.com/aws-containers/retail-store-sample-app) |
| 2 - CN | **Dự án nhóm: chia năm bài**<br>Bốn bài Terraform gồm nơi lưu state, VPC, EKS và dịch vụ dữ liệu. Bài thứ năm là manifest Kubernetes. | 30/11/2026 | 06/12/2026 | [Terraform modules](https://developer.hashicorp.com/terraform/language/modules) |
| 2 - CN | **Dự án nhóm: phiên bản**<br>Nhóm chọn image `1.3.0` để tên biến cấu hình khớp với mã nguồn. | 30/11/2026 | 06/12/2026 | [Container images](https://kubernetes.io/docs/concepts/containers/images/) |
| 2 - CN | **Dự án nhóm: sơ đồ dữ liệu**<br>Nhóm vẽ kết nối giữa năm dịch vụ và các kho dữ liệu. | 30/11/2026 | 06/12/2026 | [RDS in a VPC](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_VPC.WorkingWithRDSInstanceinaVPC.html) |
| 5 - CN | **Route 53: DNS cơ bản**<br>Bắt đầu dự án cá nhân. Đọc về hosted zone, bản ghi DNS và routing policy. | 03/12/2026 | 06/12/2026 | [Route 53](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/Welcome.html)<br>[Lab 10](https://000010.awsfcaj.com/vi/1-introduce/) |

### Kết quả đạt được tuần 9

Catalog dùng MySQL, Carts dùng DynamoDB, Checkout dùng Redis, Orders dùng PostgreSQL và SQS. Nhóm dùng image có sẵn trên Amazon ECR Public và để phần CI/CD ngoài phạm vi. Các quyết định này nằm trong [Proposal](../../2-proposal/).

### Kiến thức và kinh nghiệm chính

#### Mỗi dịch vụ một kho dữ liệu

| Dịch vụ | Kho dữ liệu | Cách dùng |
| :-- | :-- | :-- |
| Catalog | RDS for MySQL | Danh mục sản phẩm có cấu trúc cố định, chủ yếu là đọc. |
| Carts | DynamoDB | Tìm và sửa giỏ hàng theo khóa, không cần nối bảng. |
| Checkout | ElastiCache for Redis | Giữ phiên đặt hàng trong thời gian ngắn. |
| Orders | RDS for PostgreSQL, SQS | Ghi đơn vào cơ sở dữ liệu, sau đó gửi sự kiện để nơi khác xử lý tiếp. |

Vì dữ liệu tách riêng, một kho gặp lỗi thì các dịch vụ khác có thể vẫn chạy. Trang chủ trả HTTP 200 chưa chứng minh được Catalog đọc được MySQL, phải mở danh sách sản phẩm mới biết.

#### DNS và Route 53

Hosted zone chứa các bản ghi của một tên miền. Bản ghi A trỏ tên đến địa chỉ IPv4, bản ghi CNAME trỏ tên đến một tên khác. TTL là số giây nơi hỏi được phép giữ câu trả lời trước khi hỏi lại.

Khi trình duyệt cần một tên miền, resolver của nhà mạng đi hỏi name server của tên miền đó và lưu kết quả theo TTL. Trong Route 53, name server của hosted zone là nơi áp dụng routing policy.

Lab 10 của FCAJ nói về Route 53 Resolver, một phần khác của dịch vụ. Inbound endpoint cho hệ thống tại chỗ hỏi tên nằm trong VPC, outbound endpoint và rule chuyển câu hỏi từ VPC về DNS tại chỗ. Dự án của em không có hệ thống tại chỗ nên chỉ dùng public hosted zone, health check và routing policy.
