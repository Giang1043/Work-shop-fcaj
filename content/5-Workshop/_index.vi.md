---
title: "Workshop"
date: 2026-12-20T00:00:00+07:00
weight: 5
chapter: false
pre: " <b> 5. </b> "
---

## Triển khai ứng dụng theo kiến trúc microservices trên Amazon EKS

Workshop này do Cao Cự Giang và Võ Đàm Thành Luân làm chung, dựa trên [Proposal](../2-proposal/) của nhóm. Bạn sẽ dùng Terraform để tạo hạ tầng AWS, đưa năm dịch vụ của Retail Store lên Amazon EKS rồi đặt một đơn thử để xem các dịch vụ có nối được với nhau không. Bạn cần biết dùng Terminal và có quyền tạo tài nguyên trong một tài khoản AWS thực hành.

| Phần | Việc cần hoàn thành |
| --- | --- |
| [5.1: Tổng quan](5.1-overview/) | Xác định đường đi của yêu cầu và năm dịch vụ. |
| [5.2: Chuẩn bị](5.2-setup/) | Xác nhận tài khoản, công cụ và dự toán buổi học. |
| [5.3: S3 và VPC](5.3-network/) | Tách bốn state và kiểm tra route cho các subnet. |
| [5.4: EKS](5.4-eks/) | Kết nối đúng cụm và đếm chỗ cho Pod. |
| [5.5: Dữ liệu](5.5-data/) | Liên kết cơ sở dữ liệu, cache, bảng và hàng đợi. |
| [5.6: Ứng dụng](5.6-app/) | Đưa năm ứng dụng lên cụm và kiểm tra ALB. |
| [5.7: Kiểm thử](5.7-verify/) | Đối chiếu một đơn thử qua Orders và giỏ hàng. |
| [5.8: Dọn lab](5.8-cleanup/) | Giải phóng tài nguyên theo thứ tự phụ thuộc. |

Nên đọc phần 5.8 trước khi tạo tài nguyên, vì EKS, NAT, ALB, EC2 và các kho dữ liệu đều tính phí. Nếu chỉ muốn xem kết quả nhóm đã có, đọc phần 5.7. Cửa hàng chạy bằng HTTP nên chỉ nhập dữ liệu giả.

![Trang chủ Retail Store](/images/5-Workshop/retail-store/home.png)

*Trang chủ chụp trong lần kiểm tra ngày 20/12/2026. Sản phẩm Aqua Ace GT được dùng cho đơn thử ở phần 5.7.*

#### Tài liệu tham khảo

- [Retail Store Sample App](https://github.com/aws-containers/retail-store-sample-app), ứng dụng mẫu của AWS.
- [Ultimate DevOps Real-World Project Implementation AWS Cloud](https://ifg.udemy.com/course/aws-eks-kubernetes-karpenter-devops-production/), khóa học trên Udemy mà nhóm tham khảo bài mẫu Terraform.
