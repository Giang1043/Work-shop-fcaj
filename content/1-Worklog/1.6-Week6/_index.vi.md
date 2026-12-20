---
title: "Worklog Tuần 6"
date: 2026-11-09
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---

Thời gian: 09/11/2026 - 15/11/2026

### Mục tiêu tuần 6

Đọc tiếp về Lambda và DynamoDB, cài công cụ dòng lệnh và viết nháp workshop cho ứng dụng thời tiết.

### Công việc thực hiện trong tuần

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| :--: | :-- | :--: | :--: | :-- |
| 2 - CN | **AWS Lambda**<br>Đọc tài liệu AWS Lambda và ghi chép ba kiểu chạy của Lambda. | 09/11/2026 | 15/11/2026 | [AWS Lambda](https://docs.aws.amazon.com/lambda/latest/dg/welcome.html) |
| 2 - CN | **Amazon DynamoDB**<br>Tìm hiểu bảng, khóa và cách truy vấn. | 09/11/2026 | 15/11/2026 | [Lab 60](https://000060.awsfcaj.com/vi/) |
| 2 - CN | **AWS CLI**<br>Cài AWS CLI và kết nối với VS Code. | 09/11/2026 | 15/11/2026 | [Lab 11](https://000011.awsfcaj.com/vi/)<br>[AWS Toolkit for VS Code](https://000087.awsfcaj.com) |
| 3 | **Công cụ hỗ trợ**<br>Cài Agent Toolkit for AWS và bộ hướng dẫn về Lambda web functions cho trợ lý AI trong VS Code. | 10/11/2026 | 10/11/2026 | [Agent Toolkit for AWS](https://github.com/aws/agent-toolkit-for-aws) |
| 2 - CN | **Nháp workshop thời tiết**<br>Viết phần tổng quan, các bước chuẩn bị và giai đoạn backend (có AI hỗ trợ). | 09/11/2026 | 15/11/2026 | [Amazon API Gateway](https://docs.aws.amazon.com/apigateway/latest/developerguide/welcome.html) |
| 7 | **Event 4**<br>Tham dự First Cloud AI Journey meetup lần hai. | 14/11/2026 | 14/11/2026 | [Event 4](../../4-eventparticipated/4.4-event4/) |

### Kết quả đạt được tuần 6

Em đã cài AWS CLI, kết nối với VS Code và viết nháp được phần tổng quan, các bước chuẩn bị và giai đoạn backend của ứng dụng thời tiết. Phần giao diện, bản đồ và theo dõi vị trí liên tục chưa viết. Bài workshop chính thức là Retail Store làm chung với Luân nên bản nháp này không nằm trong phần Workshop.

Nội dung buổi meetup em ghi ở trang [Event 4](../../4-eventparticipated/4.4-event4/).

### Kiến thức và kinh nghiệm chính

#### Ba kiểu chạy của Lambda

Event Functions chạy khi có sự kiện hoặc lệnh gọi API, mỗi lần gọi là một lượt riêng. Web Functions chạy ứng dụng web Node.js như một máy chủ HTTP mà không cần bộ chuyển đổi. MicroVMs là môi trường tách biệt cho từng người dùng hoặc từng việc, tồn tại tối đa 8 giờ.

#### DynamoDB

Bảng trong bản nháp có partition key là `userId` và sort key là `timestamp`. Các bản ghi của cùng một người nằm cạnh nhau theo thứ tự thời gian, nên lấy lịch sử mới nhất bằng Query mà không phải quét cả bảng. Trường `expireAt` dùng cho TTL để DynamoDB tự xóa bản ghi sau 30 ngày. Chế độ on-demand tính tiền theo số lần đọc ghi, hợp với bảng chưa biết trước tải.

Retail Store dùng DynamoDB cho giỏ hàng. Bảng `Items` có thêm chỉ mục `idx_global_customerId` để tìm giỏ theo mã khách. Nhóm dùng chính chỉ mục này khi kiểm tra đơn thử ở [phần 5.7](../../5-workshop/5.7-verify/).

#### Khóa API và quyền

Bản nháp lưu khóa OpenWeatherMap trong Secrets Manager, Lambda đọc lúc chạy nên khóa không nằm trong mã. Retail Store cũng lưu thông tin đăng nhập cơ sở dữ liệu ở Secrets Manager.

Role của Lambda trong bản nháp dùng `AmazonDynamoDBFullAccess` và `SecretsManagerReadWrite`. Hai policy này rộng hơn mức cần. Hàm ghi thời tiết chỉ cần `PutItem` trên một bảng và đọc một secret, hàm đọc lịch sử chỉ cần `Query`. Nếu làm tiếp thì đây là chỗ phải sửa trước.

#### AWS CLI

`aws configure` lưu access key, Region mặc định và định dạng kết quả. Sau đó `aws sts get-caller-identity` cho biết mình đang dùng tài khoản nào. Em dùng lại lệnh này ở tuần 11, khi mở nhầm môi trường lab.
