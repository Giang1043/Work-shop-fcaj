---
title: "Worklog Tuần 3"
date: 2026-10-19
weight: 3
chapter: false
pre: " <b> 1.3. </b> "
---

Thời gian: 19/10/2026 - 25/10/2026

### Mục tiêu tuần 3

Tự tạo một mạng trên AWS, hiểu cấu tạo của máy ảo EC2 và cách cấp quyền cho ứng dụng chạy trên máy đó.

### Công việc thực hiện trong tuần

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| :--: | :-- | :--: | :--: | :-- |
| 6 | **Lab VPC**<br>Tạo VPC `fcaj-01` dải `10.10.0.0/24` ở Singapore, bốn subnet `/28`, Internet Gateway và route table cho hai subnet public. | 23/10/2026 | 23/10/2026 | [Lab 3](https://000003.awsfcaj.com/vi/) |
| 2 - CN | **Kết nối vào EC2**<br>Tạo máy ảo trong VPC, lưu key pair, dùng Remote - SSH của VS Code để kết nối và thử ping. | 19/10/2026 | 25/10/2026 | [Lab 3](https://000003.awsfcaj.com/vi/4-createec2server/)<br>[Remote - SSH](https://code.visualstudio.com/docs/remote/ssh) |
| 2 - CN | **Máy ảo EC2**<br>Xem lab Compute Essentials with Amazon EC2 và ghi chép về cấu tạo của một EC2 instance. | 19/10/2026 | 25/10/2026 | [Lab 4](https://000004.awsfcaj.com/vi/) |
| 2 - CN | **IAM Role cho EC2**<br>Tìm hiểu lab Instance Profiling with IAM Roles for EC2. | 19/10/2026 | 25/10/2026 | [Lab 48](https://000048.awsfcaj.com/vi/) |
| 7 | **Event 3**<br>Tham dự First Cloud AI Journey meetup ở tòa nhà Bitexco. | 24/10/2026 | 24/10/2026 | [Event 3](../../4-eventparticipated/4.3-event3/) |

![Gắn hai subnet public vào route table](/images/1-Worklog/week3-subnets.png)

*Bốn subnet trong lab. Em gắn hai subnet public vào route table có đường ra Internet Gateway.*

### Kết quả đạt được tuần 3

Em tạo được một VPC có hai subnet public và hai subnet private. Nội dung buổi meetup em ghi ở trang [Event 3](../../4-eventparticipated/4.3-event3/).

### Kiến thức và kinh nghiệm chính

#### CIDR và subnet

Số sau dấu gạch chéo là số bit dành cho phần mạng. `/24` còn 32 - 24 = 8 bit cho địa chỉ, tức 256 địa chỉ, ví dụ từ `10.10.0.0` đến `10.10.0.255`. Mỗi lần tăng thêm 1 thì số địa chỉ giảm một nửa.

Trước khi có CIDR, địa chỉ được cấp theo lớp. Lớp C có 256 địa chỉ, lớp B có 65.536. Nơi nào cần khoảng 300 địa chỉ phải lấy cả một lớp B và bỏ phí hơn 65.000 địa chỉ.

Subnet nhỏ nhất trong VPC là `/28`, có 16 địa chỉ. AWS giữ lại bốn địa chỉ đầu và một địa chỉ cuối nên còn 11 địa chỉ dùng được. Dải của subnet phải nằm trong dải của VPC và không trùng nhau. VPC của em là `10.10.0.0/24` nên `10.10.0.16/28` hợp lệ, còn `10.10.1.0/28` thì không.

#### Public và private

Subnet là public khi route table của nó có đường `0.0.0.0/0` đến Internet Gateway. Đặt tên `public-subnet-1` chưa làm nó thành public, phải gắn nó vào đúng route table. Tài nguyên trong subnet private ra Internet qua NAT Gateway.

Trong lab em chọn `ap-southeast-1a` cho các subnet. Cách này đủ để học nhưng cả VPC phụ thuộc vào một Availability Zone. Retail Store trải subnet trên ba Availability Zone, dự án Route 53 dùng hai.

#### EC2

- EC2 chạy trên máy chủ vật lý của AWS, ở giữa có lớp hypervisor chia phần cứng cho từng máy ảo.
- AMI là khuôn mẫu để tạo máy, chứa hệ điều hành và ổ gốc. Một AMI tạo được nhiều máy giống nhau.
- Placement option cho chọn đặt máy gần nhau để giảm độ trễ, hoặc tách xa để một phần cứng hỏng không kéo theo nhiều máy.
- Snapshot đầu tiên lưu toàn bộ dữ liệu, các lần sau chỉ lưu phần thay đổi.
- Public key nằm trên máy ảo, private key do mình giữ. Mất private key thì không SSH vào bằng cặp khóa đó được nữa.

#### IAM Role và access key

Lab 48 cho ứng dụng tải tệp lên S3 theo hai cách: ghi access key vào mã, rồi đổi sang IAM Role gắn vào EC2. Access key nằm trong mã dễ bị lộ khi đẩy lên GitHub. Với IAM Role, ứng dụng nhận thông tin xác thực tạm thời. EKS Pod Identity trong Retail Store dùng cùng ý tưởng này nhưng cấp quyền cho từng ServiceAccount, nên các Pod trên cùng một máy có quyền khác nhau.
