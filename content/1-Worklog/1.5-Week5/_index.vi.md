---
title: "Worklog Tuần 5"
date: 2026-11-02
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---

Thời gian: 02/11/2026 - 08/11/2026

### Mục tiêu tuần 5

Học AWS Lambda và tập vẽ sơ đồ kiến trúc.

### Công việc thực hiện trong tuần

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| :--: | :-- | :--: | :--: | :-- |
| 2 - CN | **AWS Lambda**<br>Học AWS Lambda. | 02/11/2026 | 08/11/2026 | [AWS Lambda](https://docs.aws.amazon.com/lambda/latest/dg/welcome.html)<br>[Lab 22](https://000022.awsfcaj.com/vi/) |
| 2 - CN | **Sơ đồ AWS**<br>Học cách vẽ sơ đồ AWS và vẽ một sơ đồ workshop mẫu. | 02/11/2026 | 08/11/2026 | [AWS Architecture Icons](https://aws.amazon.com/architecture/icons/) |
| 2 - CN | **AWS Skill Builder**<br>Học trên AWS Skill Builder dành cho sinh viên. | 02/11/2026 | 08/11/2026 | [AWS Skill Builder](https://skillbuilder.aws/) |
| 2 - CN | **FCAJ Community Day**<br>Xem lại buổi FCAJ Community Day ngày 31/10. | 02/11/2026 | 08/11/2026 |  |

### Kết quả đạt được tuần 5

Em vẽ được một sơ đồ workshop mẫu.

### Kiến thức và kinh nghiệm chính

#### Lambda

Lambda chạy mã khi có sự kiện hoặc lệnh gọi API, còn AWS lo máy chủ, vá lỗi và tăng giảm số bản chạy. Mỗi lần gọi hàm chạy độc lập, không chia sẻ trạng thái, nên dữ liệu cần giữ phải ghi ra ngoài, ví dụ vào DynamoDB.

Lambda tính tiền theo số lần gọi và thời gian chạy. Retail Store thì khác: năm dịch vụ chạy liên tục trong Pod, và EKS, NAT Gateway, RDS vẫn tính tiền khi không có khách. Đổi lại nhóm chạy được image có sẵn của ứng dụng mà không phải viết lại thành hàm.

#### Vẽ sơ đồ

Sơ đồ AWS lồng các khung theo thứ tự Region, VPC, Availability Zone rồi đến subnet, biểu tượng dịch vụ đặt đúng khung nó thuộc về. S3 và DynamoDB là dịch vụ cấp Region nên nằm ngoài VPC. 