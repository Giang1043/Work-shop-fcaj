---
title: "Worklog Tuần 7"
date: 2026-11-16
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---

Thời gian: 16/11/2026 - 22/11/2026

### Mục tiêu tuần 7

Nhóm chọn cấu hình cụm Amazon EKS cho dự án Retail Store.

### Công việc thực hiện trong tuần

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| :--: | :-- | :--: | :--: | :-- |
| 2 - CN | **Cụm EKS**<br>Nhóm xem phần nào của cụm do AWS quản lý, phần nào phải tự cấu hình. | 16/11/2026 | 22/11/2026 | [Amazon EKS](https://docs.aws.amazon.com/eks/latest/userguide/what-is-eks.html)<br>[Lab 126](https://000126.awsfcaj.com) |
| 2 - CN | **Nhóm máy EC2**<br>Nhóm so sánh chạy toàn bộ bằng On-Demand với kết hợp On-Demand và Spot. | 16/11/2026 | 22/11/2026 | [Managed node groups](https://docs.aws.amazon.com/eks/latest/userguide/managed-node-groups.html) |
| 2 - CN | **Chỗ cho Pod**<br>Nhóm tính chỗ cho Pod trên mỗi node, gồm cả Pod hệ thống. | 16/11/2026 | 22/11/2026 | [Chọn loại máy cho EKS](https://docs.aws.amazon.com/eks/latest/userguide/choosing-instance-type.html) |
| 2 - CN | **Quyền của ứng dụng**<br>Nhóm tìm hiểu cách cấp quyền AWS cho ứng dụng qua ServiceAccount. | 16/11/2026 | 22/11/2026 | [EKS Pod Identity](https://docs.aws.amazon.com/eks/latest/userguide/pod-identities.html) |

### Kết quả đạt được tuần 7

Nhóm chọn kết hợp On-Demand và Spot, đặt worker node trong subnet private và dùng EKS Pod Identity để cấp quyền. Cấu hình này được ghi ở mục 3 của [Proposal](../../2-proposal/).

### Kiến thức và kinh nghiệm chính

#### Các đối tượng Kubernetes trong workshop

- Image là gói chứa ứng dụng, container là bản đang chạy của image. Retail Store dùng image có sẵn trên Amazon ECR Public.
- Pod chạy container. Deployment giữ đủ số Pod đã khai báo và tạo Pod mới khi Pod cũ mất.
- Service giữ một tên cố định cho nhóm Pod. UI gọi `http://catalog`, nên IP của Pod Catalog có đổi thì UI không phải sửa.
- Ingress khai báo đường vào từ bên ngoài. AWS Load Balancer Controller đọc Ingress rồi tạo ALB.
- Readiness probe cho biết Pod đã nhận yêu cầu được chưa. Pod đang chạy mà chưa sẵn sàng thì chưa được nhận lưu lượng.

#### Cụm và node

AWS quản lý control plane. Phần còn lại là việc của nhóm: node, add-on, quyền và mạng. Máy Spot rẻ hơn nhưng AWS có thể thu hồi và chỉ báo trước hai phút, vì thế cụm giữ một máy On-Demand.

Mỗi loại máy có giới hạn số Pod theo số card mạng và số địa chỉ IP, ví dụ `t3.small` chạy tối đa 11 Pod. Pod hệ thống cũng chiếm chỗ. Ở lần chạy ngày 20/12, 30 Pod hệ thống và 5 Pod ứng dụng dùng hết 35 chỗ của cụm, nên nhóm chưa thử được việc cập nhật UI trong lúc chạy.
