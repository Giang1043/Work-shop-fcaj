---
title: "Worklog Tuần 8"
date: 2026-11-23
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---

Thời gian: 23/11/2026 - 29/11/2026

### Mục tiêu tuần 8

Nhóm thống nhất cách chia mã Terraform trước khi tạo tài nguyên thật.

### Công việc thực hiện trong tuần

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| :--: | :-- | :--: | :--: | :-- |
| 2 - CN | **Khởi tạo Terraform**<br>Nhóm xem `terraform init` chuẩn bị những gì cho provider và backend. | 23/11/2026 | 29/11/2026 | [terraform init](https://developer.hashicorp.com/terraform/cli/commands/init) |
| 2 - CN | **Biến của môi trường**<br>Nhóm tách giá trị riêng của môi trường lab ra tệp `lab.tfvars`. | 23/11/2026 | 29/11/2026 | [Input variables](https://developer.hashicorp.com/terraform/language/values/variables) |
| 2 - CN | **Đọc plan**<br>Nhóm đọc kết quả `terraform plan` để nhận ra tài nguyên bị thay thế hoặc bị xóa. | 23/11/2026 | 29/11/2026 | [terraform plan](https://developer.hashicorp.com/terraform/cli/commands/plan) |
| 2 - CN | **Remote state**<br>Nhóm xem cách một phần hạ tầng đọc output từ state của phần khác. | 23/11/2026 | 29/11/2026 | [Remote state](https://developer.hashicorp.com/terraform/language/state/remote-state-data) |

### Kết quả đạt được tuần 8

Nhóm tách cấu hình môi trường khỏi phần mã dùng lại. Các tài nguyên tốn phí được bật tắt bằng cờ trong `lab.tfvars`.

### Kiến thức và kinh nghiệm chính

- State là nơi Terraform ghi lại tài nguyên thật ứng với từng khối mã. Mất state thì Terraform không biết tài nguyên nào là của nó.
- Retail Store lưu state trên S3 và khóa bằng `use_lockfile = true`, để hai người trong nhóm không ghi đè state của nhau.
- Mạng, EKS và dữ liệu có state riêng. Phần EKS đọc ID của VPC và subnet từ output của phần mạng, nên thứ tự dựng là mạng, EKS, dữ liệu và thứ tự xóa đi ngược lại.
- `terraform plan` ghi `+` cho thêm, `~` cho sửa, `-` cho xóa và `-/+` cho thay thế. Với cơ sở dữ liệu, `-/+` nghĩa là máy cũ bị xóa nên phải đọc kỹ trước khi nhập `yes`.
- Tắt một cờ như `enable_eks_addons` làm Terraform lên kế hoạch gỡ phần đó. Vì vậy phải giữ nguyên các cờ khác mỗi lần đổi `lab.tfvars`.
- State có thể chứa dữ liệu nhạy cảm. Nhóm dùng `password_wo` khi tạo RDS nên mật khẩu không ghi vào state.

Các bước thực hành nằm ở [phần 5.3](../../5-workshop/5.3-network/) và [phần 5.4](../../5-workshop/5.4-eks/) của Workshop.
