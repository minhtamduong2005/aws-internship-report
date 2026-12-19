---
title: "Worklog Tuần 2"
date: 2024-01-01
weight: 2
chapter: false
pre: " <b> 1.2. </b> "
---

### Mục tiêu tuần 2:

* Hiểu cách hoạt động của Amazon VPC, dải địa chỉ CIDR, Public/Private Subnet và Route Table.
* Cấu hình Internet Gateway, NAT Gateway, Security Group và Network ACL.
* Thực hành xây dựng kiến trúc VPC nhiều tầng và kết nối giữa các VPC bằng VPC Peering.

### Các công việc cần triển khai trong tuần này:
| Ngày | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| ---- | --------- | ------------ | --------------- | -------------- |
| 1 | - Cài đặt & cấu hình AWS CLI (Access Key, Secret Key, Region mặc định) <br> - Tìm hiểu Amazon VPC: CIDR, Subnet Public & Private, Availability Zones | 05/10/2026 | 05/10/2026 | <https://cloudjourney.awsfcaj.com/> |
| 2 | - Tìm hiểu Route Table, Internet Gateway (IGW) và NAT Gateway <br> - **Thực hành:** Tạo VPC tùy chỉnh gồm Public/Private Subnet và cấu hình định tuyến | 06/10/2026 | 06/10/2026 | <https://cloudjourney.awsfcaj.com/> |
| 3 | - So sánh Security Group (stateful) và Network ACL (stateless) <br> - **Thực hành:** Cấu hình rule tường lửa cho tầng web và tầng database | 07/10/2026 | 07/10/2026 | <https://cloudjourney.awsfcaj.com/> |

> **Ghi chú:** Tuần này mình hoàn thành 3 ngày đầu (AWS CLI, kiến thức nền tảng VPC, định tuyến, Security Group và NACL). Phần VPC Peering, Transit Gateway, VPC Endpoints và VPC Flow Logs được chuyển sang tuần 3.

### Kết quả đạt được tuần 2:

* Cài đặt và cấu hình AWS CLI để dùng song song với AWS Management Console.
* Hiểu các khái niệm VPC và tạo được VPC tùy chỉnh với Public/Private Subnet, cấu hình định tuyến với Internet Gateway và NAT Gateway.
* Phân biệt được Security Group (stateful) và NACL (stateless), cấu hình rule tường lửa cho tầng web và tầng database.
