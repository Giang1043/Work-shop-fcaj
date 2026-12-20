---
title: "Worklog Tuần 2"
date: 2026-10-12
weight: 2
chapter: false
pre: " <b> 1.2. </b> "
---

Thời gian: 12/10/2026 - 18/10/2026

### Mục tiêu tuần 2

Biết theo dõi chi phí, tìm hỗ trợ và quản lý quyền truy cập trước khi tạo nhiều tài nguyên.

### Công việc thực hiện trong tuần

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| :--: | :-- | :--: | :--: | :-- |
| 2 - CN | **Kiro và AWS Builder**<br>Tìm hiểu Kiro và AWS Builder. | 12/10/2026 | 18/10/2026 | [Kiro](https://kiro.dev/)<br>[AWS Builder](https://builder.aws.com/) |
| 2 - CN | **Quản lý chi phí**<br>Làm lab Managing Costs with AWS Budgets. Tạo bốn budget rồi xóa khi dọn lab. | 12/10/2026 | 18/10/2026 | [Lab 7](https://000007.awsfcaj.com/vi/) |
| 2 - CN | **Hỗ trợ từ AWS**<br>Làm lab Getting Help with AWS Support. Tìm hiểu các gói hỗ trợ và cách mở yêu cầu. | 12/10/2026 | 18/10/2026 | [Lab 9](https://000009.awsfcaj.com/vi/) |
| 2 - CN | **Quản lý quyền truy cập**<br>Làm lab Access Management with IAM. Tạo nhóm `AdminGroup` và user `AdminUser`, sau đó xóa cả hai. | 12/10/2026 | 18/10/2026 | [Lab 2](https://000002.awsfcaj.com/vi/) |

![Danh sách bốn budget em tạo trong lab](/images/1-Worklog/week2-budgets.png)

*Bốn budget em tạo trong lab 7, chụp trước khi xóa.*

### Kết quả đạt được tuần 2

Em làm xong ba bài lab. Bốn budget gồm một budget chi phí 100 USD mỗi tháng, một Zero-Spend Budget, một budget theo Savings Plans và một budget giới hạn 10 giờ sử dụng.

### Kiến thức và kinh nghiệm chính

#### Budgets và Support

- AWS Budgets có bốn loại: Cost, Usage, Reservation (RI) và Savings Plans.
- Khi tạo RI budget phải chọn dịch vụ. Em để trống ô này thì console báo "Service cannot be empty".
- Budget gửi cảnh báo khi chi phí vượt ngưỡng hoặc được dự báo sẽ vượt. Nó không tự tắt tài nguyên nếu mình chưa cấu hình budget action.
- AWS Support hiện có bốn gói là Basic, Business Support+, Enterprise Support và Unified Operations. Gói Basic miễn phí và trả lời được câu hỏi về tài khoản, hóa đơn.

#### IAM

IAM quản lý việc ai được làm gì với tài nguyên nào. Quyền viết trong policy. Policy gắn vào group để cấp cho nhiều user, hoặc gắn vào role để người dùng hay dịch vụ nhận quyền tạm thời.

Nguyên tắc đặc quyền tối thiểu là chỉ cấp vừa đủ quyền để làm xong việc. Retail Store làm theo nguyên tắc này: Carts được thao tác trên bảng giỏ hàng, Catalog và Orders được đọc thông tin đăng nhập cơ sở dữ liệu, chỉ Orders được gửi tin đến SQS.