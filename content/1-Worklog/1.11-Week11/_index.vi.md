---
title: "Worklog Tuần 11"
date: 2026-12-14
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---

Thời gian: 14/12/2026 - 20/12/2026

### Mục tiêu tuần 11

Nhóm đưa Retail Store lên EKS và đặt được một đơn thử. Ở dự án cá nhân, em cấu hình bốn routing policy và kiểm chứng từng cái bằng `dig`.

### Công việc thực hiện trong tuần

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| :--: | :-- | :--: | :--: | :-- |
| 2 - 5 | **Dự án nhóm: EKS**<br>Dựng cụm EKS với hai nhóm node On-Demand và Spot. Cài Pod Identity Agent, AWS Load Balancer Controller và các CSI driver. | 14/12/2026 | 17/12/2026 | [Managed node groups](https://docs.aws.amazon.com/eks/latest/userguide/managed-node-groups.html)<br>[Workshop 5.4](../../5-workshop/5.4-eks/) |
| 4 | **Khóa học cloud**<br>Viết ghi chép về khái niệm cloud và chi phí. | 16/12/2026 | 16/12/2026 |  |
| 6 - 7 | **Dự án nhóm: dữ liệu**<br>Tạo RDS MySQL, RDS PostgreSQL, DynamoDB, ElastiCache for Redis và SQS. Bắt đầu triển khai UI. | 18/12/2026 | 19/12/2026 | [Lab 5](https://000005.awsfcaj.com)<br>[Workshop 5.5](../../5-workshop/5.5-data/) |
| 7 | **Route 53: cấu hình**<br>Viết template `infra/route53.yaml` tạo 2 health check và 9 bản ghi (có AI hỗ trợ), kiểm tra bằng cfn-lint. Viết script kiểm chứng và script đo failover. | 19/12/2026 | 19/12/2026 | [Routing policy](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/routing-policy.html)<br>[Health checks](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/dns-failover.html) |
| 7 | **Route 53: kiểm chứng**<br>Dựng lại hai Region, triển khai stack `r53lab-dns`, chạy kiểm chứng rồi xóa tài nguyên. Đưa log và ảnh lên repository. | 19/12/2026 | 19/12/2026 | [Cloud-Route53](https://github.com/Giang1043/Cloud-Route53) |
| 7 | **Khóa học cloud**<br>Viết ghi chép về EC2, lưu trữ, cơ sở dữ liệu, Well-Architected Framework và Auto Scaling. | 19/12/2026 | 19/12/2026 |  |
| CN | **Dự án nhóm: kiểm thử**<br>Kiểm tra năm Deployment, truy cập trang chủ qua ALB và đặt một đơn thử qua `kubectl port-forward`. | 20/12/2026 | 20/12/2026 | [Workshop 5.7](../../5-workshop/5.7-verify/) |

### Kết quả dự án nhóm

Năm Deployment đều đạt 1/1 Pod, trang chủ trả HTTP 200 qua ALB và Orders trả đúng một đơn khớp mã xác nhận. Số tin trên SQS tăng từ 0 lên 1. Chi tiết ở phần [5.7 của Workshop](../../5-workshop/5.7-verify/).

### Kết quả dự án Route 53

| Policy | Cách chọn câu trả lời | Dùng khi | Kết quả đo ngày 19/12 |
| :-- | :-- | :-- | :-- |
| Weighted | Theo tỷ lệ trọng số của từng bản ghi | Đưa phiên bản mới ra cho một phần người dùng | Trọng số 70/30, 100 truy vấn có 69 lần về `us-east-1`, 31 lần về `us-west-2` |
| Latency | Region có độ trễ thấp nhất với nơi hỏi | Ứng dụng chạy ở nhiều Region | IP Virginia và Đức về `us-east-1`, IP Oregon và Việt Nam về `us-west-2` |
| Geolocation | Quốc gia hoặc châu lục của nơi hỏi | Nội dung khác nhau theo nước | IP ở Mỹ về `us-east-1`, IP Việt Nam về `us-west-2`, IP Đức rơi vào bản ghi Default |
| Failover | Bản ghi chính khi còn khỏe, hỏng thì sang bản dự phòng | Có một Region dự phòng | Chuyển sang `us-west-2` sau 96 giây, quay về sau 111 giây, mới đo một lần |

![Log đo failover ngày 19/12](/images/1-Worklog/week11-failover.png)

*Phần cuối log failover. Câu trả lời đổi sang `us-west-2` lúc 07:45:03 UTC và quay về `us-east-1` lúc 07:46:55.*

Log đầy đủ nằm trong [thư mục bằng chứng](https://github.com/Giang1043/Cloud-Route53/tree/main/docs/bang-chung/tuan2).

### Kiến thức và kinh nghiệm chính

#### Latency khác Geolocation

Với IP Oregon, Latency trả `us-west-2` vì độ trễ thấp hơn, còn Geolocation trả `us-east-1` vì chỉ xét quốc gia là Mỹ. Geolocation cần có bản ghi Default. Thiếu nó, nơi nào không khớp quốc gia sẽ không nhận được câu trả lời.

Em thử được nhiều vị trí từ một máy nhờ tùy chọn `+subnet` của `dig`. Tùy chọn này gửi kèm dải IP giả lập để Route 53 tính vị trí theo dải đó.

#### Thời gian failover

Health check gọi mỗi 30 giây và cần 3 lần lỗi liên tiếp, tức khoảng 90 giây mới coi là hỏng. Kết quả 96 giây gần với con số này. Em đo bằng cách hỏi thẳng name server nên chưa tính TTL. Người dùng thật có thể chờ thêm tới 60 giây vì resolver còn giữ câu trả lời cũ.

#### CNAME và Alias

Em dùng CNAME để tự đặt TTL 60 giây và để `dig` in ra tên ALB có chứa Region. Khi dùng thật, bản ghi Alias hợp với ALB hơn: đặt được ở tên miền gốc và AWS không tính tiền truy vấn Alias đến tài nguyên AWS. Đổi lại không tự đặt được TTL.

#### Liên hệ với Retail Store

Retail Store đang mở bằng tên DNS của ALB qua HTTP. Nếu đưa ra cho khách, nhóm cần một hosted zone, một bản ghi Alias trỏ đến ALB và chứng chỉ ACM để chạy HTTPS. Phần này chưa làm và cũng là một rủi ro đã ghi ở mục 7 của [Proposal](../../2-proposal/). Failover sang Region khác thì cần cả dữ liệu ở Region đó, vì RDS và Redis của nhóm chỉ chạy ở `us-east-1`.

#### Lỗi em gặp

- Em mở nhầm một môi trường lab khác. Ở đó không có key pair và hosted zone nên hai stack tạo lỗi. Em chuyển về đúng tài khoản, kiểm tra bằng `aws sts get-caller-identity` rồi chạy lại.
- Em lỡ bấm Ctrl+C khi `failover.sh` đã tắt EC2. Chạy lại thì script báo không thấy máy nào đang chạy, nên em phải bật lại bằng `aws ec2 start-instances`.
- Mỗi lần dựng lại stack thì tên DNS của ALB đổi, bản ghi tạo tay sẽ sai. Em đưa bản ghi vào template và lấy tên ALB từ output của hai stack. Retail Store cũng gặp chuyện tương tự: tạo lại RDS thì phải sửa địa chỉ trong ConfigMap.
