---
title: "Worklog Tuần 10"
date: 2026-12-07
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

Thời gian: 07/12/2026 - 13/12/2026

### Mục tiêu tuần 10

Nhóm dựng phần lưu state và mạng cho Retail Store. Với dự án cá nhân, em dựng web server ở hai Region để tuần sau thử Route 53.

### Công việc thực hiện trong tuần

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| :--: | :-- | :--: | :--: | :-- |
| 2 - 6 | **Dự án nhóm: lưu state**<br>Tạo bucket S3 lưu state, bật Versioning, mã hóa SSE-S3 và Block Public Access. | 07/12/2026 | 11/12/2026 | [S3 backend](https://developer.hashicorp.com/terraform/language/backend/s3)<br>[Workshop 5.3](../../5-workshop/5.3-network/) |
| 2 - 7 | **Route 53: đọc tiếp**<br>Đọc về health check, bốn routing policy và cách ALB kiểm tra target, chia tải. | 07/12/2026 | 12/12/2026 | [Routing policy](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/routing-policy.html)<br>[ALB](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/introduction.html) |
| 6 | **Route 53: thiết kế**<br>Thiết kế và vẽ sơ đồ kiến trúc hai Region bằng draw.io. | 11/12/2026 | 11/12/2026 | [Cloud-Route53](https://github.com/Giang1043/Cloud-Route53) |
| 7 - CN | **Dự án nhóm: VPC**<br>Chuyển state lên S3. Tạo VPC `10.0.0.0/16` có ba subnet public và ba subnet private trên ba Availability Zone. | 12/12/2026 | 13/12/2026 | [Lab 3](https://000003.awsfcaj.com/vi/)<br>[Workshop 5.3](../../5-workshop/5.3-network/) |
| 7 | **Route 53: hạ tầng hai Region**<br>Viết template `infra/region.yaml` (có AI hỗ trợ) và đưa mã lên GitHub. Tạo hosted zone, key pair, triển khai hai stack, kiểm thử rồi xóa tài nguyên. | 12/12/2026 | 12/12/2026 | [Lab 37](https://000037.awsfcaj.com)<br>[Cloud-Route53](https://github.com/Giang1043/Cloud-Route53) |
| 7 | **Khóa học cloud**<br>Viết ghi chép về hạ tầng toàn cầu, bảo mật và mạng. | 12/12/2026 | 12/12/2026 |  |

![Sơ đồ kiến trúc hai Region của dự án Route 53](/images/1-Worklog/route53-architecture.png)

*Sơ đồ em vẽ cho dự án Route 53. Phần cảnh báo qua SNS ở góc dưới bên phải để sang tuần 12.*

### Kết quả đạt được tuần 10

Ở dự án nhóm, state đã nằm trên S3 và VPC của Retail Store đã có. Ở dự án Route 53, mỗi Region có một VPC, hai máy EC2 t3.micro chạy Apache và một ALB. Em gọi mỗi ALB sáu lần bằng curl và cả hai máy phía sau đều có trả lời.

### Kiến thức và kinh nghiệm chính

#### Ba VPC em đã làm việc cùng

| | Lab tuần 3 | Retail Store | Route 53 |
| :-- | :-- | :-- | :-- |
| Region | Singapore | `us-east-1` | `us-east-1` và `us-west-2` |
| Dải địa chỉ | `10.10.0.0/24` | `10.0.0.0/16` | `10.10.0.0/16` và `10.20.0.0/16` |
| Subnet | 2 public, 2 private | 3 public, 3 private | 2 public ở mỗi Region |
| Availability Zone | 1 | 3 | 2 ở mỗi Region |
| Cách tạo | Console | Terraform | CloudFormation |

VPC của Retail Store cần dải rộng vì trên EKS mỗi Pod nhận một IP của VPC. Dải `/28` như trong lab chỉ có 11 địa chỉ, không đủ cho 35 Pod. Hai VPC của dự án Route 53 dùng dải khác nhau nên sau này có thể nối peering.

#### Security group

Web server của em nằm trong subnet public nhưng security group chỉ nhận cổng 80 từ security group của ALB và không mở cổng 22. Retail Store viết quy tắc giống vậy cho cơ sở dữ liệu: MySQL chỉ nhận cổng 3306 từ security group của EKS. Dùng security group làm nguồn thì khi máy đổi IP, quy tắc vẫn đúng.

#### Hai lớp kiểm tra sức khỏe

ALB gọi `/health` để loại máy hỏng trong một Region. Health check của Route 53 gọi `/health` qua ALB để biết cả Region còn trả lời không. Một máy hỏng thì ALB tự chuyển sang máy kia, Route 53 chỉ phải đổi hướng khi cả hai máy đều hỏng.

#### CloudFormation và Terraform

CloudFormation giữ trạng thái trong stack ở phía AWS, còn Terraform cần mình chuẩn bị nơi lưu state. Một template `region.yaml` dùng được cho cả hai Region vì dải mạng và key pair là tham số.

#### Thử DNS khi chưa có tên miền

Tên miền của em chưa đăng ký thật nên resolver công cộng không tìm thấy. Em dùng `dig` hỏi thẳng name server của hosted zone. Cách này đủ để thử routing policy nhưng trình duyệt không mở được bằng tên miền đó.
