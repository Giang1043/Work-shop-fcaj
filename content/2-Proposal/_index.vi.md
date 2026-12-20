---
title: "Bản đề xuất"
date: 2026-12-20T00:00:00+07:00
weight: 2
chapter: false
pre: " <b> 2. </b> "
---

## Triển khai ứng dụng theo kiến trúc microservices trên Amazon EKS

Đây là dự án chung của nhóm, do Cao Cự Giang và Võ Đàm Thành Luân thực hiện trong kỳ thực tập First Cloud AI Journey.

### 1. Tóm tắt đề xuất

Một cửa hàng trực tuyến hay phải đổi giao diện và danh mục sản phẩm. Nhóm phát triển muốn cập nhật từng dịch vụ mà không đụng tới phiên bản của các dịch vụ còn lại. Khi dựng lại môi trường, người vận hành phải nối đúng từng dịch vụ với cơ sở dữ liệu của nó và cấp đủ quyền truy cập.

Nhóm đề xuất chạy ứng dụng mẫu [Retail Store của AWS](https://github.com/aws-containers/retail-store-sample-app) trên Amazon Elastic Kubernetes Service (Amazon EKS). Ứng dụng có năm dịch vụ. UI hiển thị giao diện, Catalog cung cấp danh mục sản phẩm, Carts quản lý giỏ hàng, Checkout xử lý các bước đặt hàng và Orders lưu đơn.

Hạ tầng AWS được viết bằng Terraform, còn năm dịch vụ được khai báo bằng manifest Kubernetes. Nhờ vậy nhóm xem trước được thay đổi của hạ tầng và triển khai riêng từng dịch vụ.

### 2. Bài toán, mục tiêu và phạm vi

#### Vì sao cần một quy trình triển khai chung?

Đổi giao diện thì chỉ cần cập nhật UI. Tạo lại cơ sở dữ liệu MySQL thì phải kiểm tra thêm địa chỉ kết nối trong cấu hình của Catalog. Nếu Catalog vẫn giữ địa chỉ cũ, trang chủ có thể trả HTTP 200 trong khi khách không xem được sản phẩm nào. Quy trình triển khai vì thế phải ghi rõ thành phần nào thay đổi và cần kiểm tra những dịch vụ nào đi kèm.

#### Mục tiêu và tiêu chí đánh giá

| Mục tiêu | Cách thực hiện | Tiêu chí kiểm tra |
| --- | --- | --- |
| Dựng lại môi trường nhất quán | Quản lý mạng, EKS và các dịch vụ dữ liệu bằng Terraform. | So sánh kế hoạch triển khai với cấu hình và kiểm tra các đầu ra cần thiết. |
| Cập nhật từng dịch vụ | Tách Deployment và Service cho từng microservice. | Thử cập nhật UI và kiểm tra bốn dịch vụ còn lại vẫn giữ nguyên phiên bản. |
| Xác minh hệ thống sau triển khai | Kiểm tra Pod, kết nối nội bộ và giao dịch mẫu. | Năm Deployment sẵn sàng, UI gọi được bốn API và Orders trả về đúng mã đơn thử. |

#### Phạm vi dự án

Nhóm dùng Terraform để tạo VPC, cụm Amazon EKS và các dịch vụ dữ liệu tại `us-east-1`. Năm dịch vụ của Retail Store chạy bằng image có sẵn phiên bản `1.3.0` trên Amazon ECR Public, nên dự án không gồm phần tự build image và CI/CD.

Phần kiểm thử gồm truy cập qua Application Load Balancer, kết nối giữa các dịch vụ và một lượt mua hàng từ lúc chọn sản phẩm đến khi có mã đơn.

### 3. Kiến trúc giải pháp

Application Load Balancer (ALB) đặt trong các subnet public. Khi khách mở cửa hàng, ALB chuyển yêu cầu đến IP của Pod UI. UI và bốn dịch vụ phía sau chạy trên các node Amazon EKS trong subnet private. Các nhánh bên phải sơ đồ cho biết mỗi dịch vụ đọc và ghi dữ liệu ở đâu.

[![Kiến trúc Retail Store trong VPC trải trên ba Availability Zone. ALB chuyển yêu cầu đến UI trên EKS. Carts truy cập DynamoDB qua Gateway Endpoint, Catalog dùng MySQL, Checkout dùng Redis và gọi Orders. Orders ghi đơn vào PostgreSQL và gửi sự kiện đến SQS.](/images/2-Proposal/retail-store-overview.svg)](/images/2-Proposal/retail-store-overview.svg "Mở sơ đồ ở kích thước đầy đủ")

*Khi khách đặt hàng, Checkout gọi Orders. Orders ghi đơn vào PostgreSQL rồi gửi sự kiện đến Amazon SQS theo mũi tên đỏ nét đứt.*

#### 3.1. Kiến trúc ứng dụng

Mỗi dịch vụ có một Deployment để quản lý Pod và một Service để giữ địa chỉ nội bộ cố định. UI gọi bốn API qua tên Service. Khi Kubernetes thay Pod, IP của Pod có thể đổi nhưng tên Service vẫn như cũ.

| Dịch vụ | Công nghệ | Trách nhiệm và dữ liệu |
| --- | --- | --- |
| UI | Java, Spring Boot | Hiển thị cửa hàng và gọi bốn API nội bộ qua Kubernetes Service. |
| Catalog | Go, RDS for MySQL | Tra cứu sản phẩm trong cơ sở dữ liệu `catalogdb`. |
| Carts | Java, Spring Boot, DynamoDB | Cập nhật số lượng trong bảng `Items` và tìm giỏ theo mã khách. |
| Checkout | Node.js, NestJS, ElastiCache for Redis OSS | Giữ thông tin phiên giữa các màn hình giao hàng và xác nhận. |
| Orders | Java, Spring Boot, RDS for PostgreSQL, Amazon SQS | Ghi đơn vào `ordersdb`, hỗ trợ tra cứu theo mã và gửi sự kiện để xử lý tiếp. |

Lấy Catalog làm ví dụ. Khi cần cập nhật, nhóm đổi phiên bản image trong Deployment của Catalog và theo dõi Pod mới. UI vẫn gọi `http://catalog`. Khi Pod sẵn sàng, nhóm mở lại danh sách sản phẩm để biết kết nối đến MySQL còn hoạt động.

#### 3.2. Hạ tầng và luồng hoạt động trên AWS

VPC trải trên ba Availability Zone tại Bắc Virginia. Cấu hình thử nghiệm dùng một máy EC2 On-Demand và ba máy Spot. Hai cơ sở dữ liệu RDS đều chạy Single-AZ.

1. Trình duyệt gửi HTTP đến ALB ở cổng 80. AWS Load Balancer Controller đọc Ingress và cấu hình để ALB chuyển thẳng yêu cầu đến IP của Pod UI ở cổng 8080.
2. UI lấy thông tin sản phẩm từ Catalog. Khi khách thêm hàng, Carts ghi vào DynamoDB qua Gateway Endpoint của VPC.
3. Checkout lưu phiên trong Redis trong lúc khách đi qua bước giao hàng và bước thanh toán mô phỏng.
4. Khi khách đặt hàng, Checkout gọi Orders. Orders ghi đơn vào PostgreSQL và gửi sự kiện đến Amazon SQS. UI hiện mã đơn.
5. Người vận hành dùng mã đơn đó để đối chiếu với Orders API, sau đó xem lại giỏ hàng và hàng đợi.

Các node dùng chung một NAT Gateway tại `us-east-1a` để gọi API công khai của SQS và Secrets Manager. Lưu lượng đến DynamoDB và S3 cùng Region đi qua hai Gateway Endpoint, không qua NAT. Nếu NAT gặp sự cố, việc gửi sự kiện hoặc lấy thông tin đăng nhập mới có thể bị gián đoạn.

#### 3.3. Quyền truy cập và bảo vệ dữ liệu

EKS Pod Identity gắn mỗi ServiceAccount cần gọi AWS với một IAM Role. Carts được thao tác trên bảng giỏ hàng. Catalog và Orders được đọc thông tin đăng nhập cơ sở dữ liệu, riêng Orders có thêm quyền gửi tin đến SQS.

Terraform dùng `password_wo` khi tạo RDS nên mật khẩu không nằm trong state. Khi Pod khởi động, AWS Secrets and Configuration Provider (ASCP) và Secrets Store CSI Driver đọc một secret dùng chung của môi trường thử, rồi đồng bộ thành `catalog-db` và `orders-db`.

Security Group của từng kho dữ liệu chỉ nhận kết nối từ Security Group của EKS. MySQL mở cổng 3306, PostgreSQL mở cổng 5432 và Redis mở cổng 6379.

### 4. Phương án triển khai

Nhóm chia mã Terraform thành bốn phần: nơi lưu state, mạng VPC, cụm EKS và các dịch vụ dữ liệu. Mỗi phần có một tệp state riêng trên Amazon S3. Trước mỗi lần áp dụng, nhóm đọc lại `terraform plan`.

Cụm EKS có hai nhóm máy EC2 chạy trong subnet private. AWS Load Balancer Controller quản lý ALB theo Ingress. Pod Identity Agent và Secrets Store CSI Driver lo phần cấp quyền và thông tin đăng nhập cho ứng dụng.

Đến bước ứng dụng, nhóm đối chiếu địa chỉ cơ sở dữ liệu với output của Terraform, sửa ConfigMap rồi dùng `kubectl` để áp dụng manifest. Mỗi dịch vụ có manifest riêng nên cập nhật riêng được.

Sau khi triển khai, nhóm kiểm tra trạng thái Deployment, target của ALB và kết nối đến các dịch vụ dữ liệu. Các bước dựng, chạy thử một giao dịch và dọn tài nguyên được ghi lại trong phần [Workshop](../5-workshop/).

### 5. Lộ trình và mốc nghiệm thu

| Thời gian | Giai đoạn | Kết quả cần có |
| --- | --- | --- |
| 01/10 - 01/11/2026 | Chuẩn bị | Xác định quyền truy cập AWS, cấu trúc mạng và nơi lưu trạng thái hạ tầng. |
| 02/11 - 06/12 | Thiết kế | Xác định cách năm dịch vụ kết nối với nhau, quyền truy cập và nhu cầu lưu trữ. |
| 07/12 - 13/12 | Xây dựng hạ tầng | Hoàn thành S3, VPC và các subnet cho ứng dụng. |
| 14/12 - 19/12 | Tích hợp | Dựng EKS, kết nối dịch vụ dữ liệu và triển khai UI. |
| 20/12 | Đánh giá | Kiểm tra cả năm Deployment, xác nhận kết nối qua ALB và thử đặt hàng. |

### 6. Dự toán chi phí

Nhóm chỉ mở môi trường trong lúc thử nghiệm. Bảng này so sánh một phiên bốn giờ với phương án chạy liên tục 730 giờ tại `us-east-1`. Đây là số dự toán theo cấu hình mẫu, chưa phải hóa đơn thực tế.

| Hạng mục | Cơ sở tính | 4 giờ (USD) | 730 giờ (USD) |
| --- | --- | ---: | ---: |
| EKS | Một cụm còn thời hạn hỗ trợ tiêu chuẩn | 0,40 | 73,00 |
| EC2 | Một `t3.small` On-Demand và ba máy Spot | 0,20 | 37,08 |
| EBS | Bốn ổ gốc 20 GiB, giả định gp3 | 0,04 | 6,40 |
| RDS | MySQL `db.t3.micro`, PostgreSQL `db.t4g.micro`, mỗi máy 20 GiB gp3, Single-AZ | 0,16 | 28,69 |
| ElastiCache | Một node Redis OSS `cache.t3.micro` | 0,07 | 12,41 |
| ALB | Một ALB, tải trung bình 0,1 LCU | 0,09 | 17,01 |
| NAT Gateway | Một gateway, xử lý lần lượt 1 GB và 20 GB | 0,23 | 33,75 |
| IPv4 công khai | Giả định ba địa chỉ cho ALB và một cho NAT | 0,08 | 14,60 |
| S3, DynamoDB, SQS, Secrets Manager | Một secret, 0,1 GB trên S3 và 0,1 GB trên DynamoDB, cộng phí yêu cầu | < 0,01 | 0,53 |
| **Tổng ước tính** | **Làm tròn sau khi cộng** | **1,27** | **223,48** |

EKS và NAT Gateway chiếm khoảng 48% dự toán 730 giờ. Giảm số máy EC2 không làm giảm hai khoản này. Vì vậy sau khi lưu bằng chứng và chọn dữ liệu cần giữ, nhóm dọn tài nguyên theo thứ tự phụ thuộc.

[Giá Spot](https://aws.amazon.com/ec2/spot/pricing/) giả định là 0,010 USD/máy/giờ. Nếu giá tăng 0,005 USD/máy/giờ, ba máy chạy 730 giờ tốn thêm 10,95 USD. Dự toán chưa tính thuế, ưu đãi, CPU credit vượt mức, truyền dữ liệu giữa các Availability Zone, lưu lượng Internet đi ra và snapshot giữ lại.

### 7. Rủi ro và phương án giảm thiểu

| Rủi ro | Tác động | Phương án xử lý |
| --- | --- | --- |
| Cấu hình cũ sau khi tạo lại EKS hoặc RDS | Công cụ quản trị có thể trỏ sai cụm, hoặc ứng dụng mất kết nối dữ liệu. | Cập nhật kubeconfig, kiểm tra Pod Identity và đối chiếu ConfigMap với đầu ra Terraform. |
| Máy Spot bị thu hồi khi cụm hết chỗ cho Pod | Mỗi dịch vụ chỉ có một bản sao. Pod thay thế có thể phải chờ. | Dự phòng dung lượng, tăng số bản sao và thử thay thế một node trước khi tăng tải. |
| RDS Single-AZ hoặc Redis một node gặp sự cố | Khách có thể mất phiên hoặc tạm thời không tra được đơn. | Thử khôi phục RDS từ bản sao lưu. Đánh giá RDS Multi-AZ và bản sao Redis. |
| HTTP công khai và hai dịch vụ dùng chung một secret | Dữ liệu thật có thể bị lộ nếu sử dụng cấu hình thử nghiệm. | Chỉ dùng dữ liệu giả. Bổ sung HTTPS và tách tài khoản, secret trước khi mở cho khách hàng. |

### 8. Kết quả triển khai và việc tiếp theo

Ngày 20/12/2026, nhóm chạy năm microservice trên Amazon EKS với một máy EC2 On-Demand và ba máy Spot, rồi đặt một đơn thử để kiểm tra các dịch vụ phối hợp với nhau.

| Tiêu chí | Kết quả ghi nhận |
| --- | --- |
| Khả năng chạy ứng dụng | Cả năm Deployment đều có 1/1 Pod sẵn sàng. Cụm đã đạt giới hạn 35 Pod, gồm 30 Pod hệ thống và 5 Pod ứng dụng. |
| Kết nối qua ALB | Trang chủ trả HTTP 200. Trang `/topology` cho thấy UI kết nối được cả bốn API nội bộ. |
| Tích hợp dữ liệu | Khi truy cập UI qua `kubectl port-forward`, nhóm thêm một sản phẩm vào giỏ. DynamoDB và phiên Checkout trên Redis cùng ghi nhận số lượng 1. Orders API trả đúng một đơn trùng mã xác nhận. |
| Gửi sự kiện | Số tin khả dụng ước tính trên SQS tăng từ 0 lên 1. Nhóm chưa kiểm tra nội dung tin. |

Nhóm chưa thử dựng lại toàn bộ môi trường từ mã cấu hình và chưa thử cập nhật riêng UI. Muốn làm hai việc này, cụm phải còn chỗ cho Pod mới. Lần tới nhóm sẽ chạy lại giao dịch qua ALB trong lúc cập nhật UI, theo dõi lỗi HTTP và đối chiếu phiên bản của bốn dịch vụ còn lại.

### Thành viên nhóm

| Họ và tên | Email |
| --- | --- |
| Võ Đàm Thành Luân | thanhluanvodam7@gmail.com |
| Cao Cự Giang | tigiang2004@gmail.com |
