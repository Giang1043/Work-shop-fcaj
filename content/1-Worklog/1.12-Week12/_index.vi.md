---
title: "Worklog Tuần 12"
date: 2026-12-20
weight: 12
chapter: false
pre: " <b> 1.12. </b> "
---

Thời gian: 21/12/2026 - 27/12/2026

Trang này là kế hoạch, viết ngày 20/12/2026. Kết quả sẽ được cập nhật khi hết tuần.

### Mục tiêu tuần 12

Thử những phần còn thiếu của workshop rồi dọn tài nguyên, thêm cảnh báo cho dự án Route 53 và hoàn thành báo cáo thực tập.

### Kế hoạch trong tuần

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| :--: | :-- | :--: | :--: | :-- |
| 2 - 3 | **Dự án nhóm: chạy lại workshop**<br>Dựng lại môi trường từ mã cấu hình, chừa chỗ cho Pod mới, cập nhật riêng UI và đặt lại một đơn qua ALB. | 21/12/2026 | 22/12/2026 | [Workshop 5.7](../../5-workshop/5.7-verify/) |
| 3 | **Dự án nhóm: dọn tài nguyên**<br>Dọn tài nguyên và sửa Proposal, Workshop theo kết quả mới. | 22/12/2026 | 22/12/2026 | [Workshop 5.8](../../5-workshop/5.8-cleanup/) |
| 4 | **Route 53: cảnh báo**<br>Tạo SNS topic và CloudWatch alarm theo `HealthCheckStatus` của `us-east-1`, thử nhận email khi tắt EC2. | 23/12/2026 | 23/12/2026 | [Theo dõi health check](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/monitoring-health-checks.html) |
| 5 | **Route 53: đo failover**<br>Đo ba lần với chu kỳ 30 giây, ba lần với chu kỳ 10 giây và so sánh số giây trung bình. | 24/12/2026 | 24/12/2026 | [Health checks](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/dns-failover.html) |
| 6 | **Route 53: sơ đồ và bảo mật**<br>Sửa sơ đồ, rà soát cổng mở, IMDSv2 và tìm key, secret còn sót trong repository. | 25/12/2026 | 25/12/2026 | [Cloud-Route53](https://github.com/Giang1043/Cloud-Route53) |
| 7 | **Route 53: báo cáo**<br>Đưa alarm vào template, lưu log và viết báo cáo. | 26/12/2026 | 26/12/2026 | [Lab 37](https://000037.awsfcaj.com)<br>[Cloud-Route53](https://github.com/Giang1043/Cloud-Route53) |
| CN | **Báo cáo thực tập**<br>Hoàn thành phần tự đánh giá và góp ý. | 27/12/2026 | 27/12/2026 |  |

Nhóm làm workshop trước vì môi trường EKS tốn khoảng 1,27 USD cho mỗi bốn giờ, dọn sớm thì đỡ phí.

### Câu hỏi cần trả lời

- Khi cập nhật riêng UI, bốn dịch vụ còn lại có giữ nguyên phiên bản và khách có gặp lỗi HTTP không?
- Với chu kỳ 10 giây và 3 lần lỗi, phát hiện sự cố mất khoảng 30 giây trên lý thuyết. Số đo thật chênh bao nhiêu?
- Metric của health check chỉ có ở `us-east-1`, nên alarm phải tạo ở Region này. Email báo đến sau khi tắt EC2 bao lâu?
