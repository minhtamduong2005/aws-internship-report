---
title: "Worklog Tuần 11"
date: 2024-01-01
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---

### Mục tiêu tuần 11:

* Xây dựng giám sát (CloudWatch dashboard) và CI cho dự án nhóm.
* Viết integration test, security test và failure test cho S3 Data Lifecycle Advisor.
* Chuẩn bị quy trình dọn dẹp an toàn cho toàn bộ tài nguyên dự án.

### Các công việc cần triển khai trong tuần này:
| Ngày | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| ---- | --------- | ------------ | --------------- | -------------- |
| 1 | Xây dựng CloudWatch Dashboard `S3DataLifecycleAdvisor` (ObservabilityStack) và các custom metric cho các hàm Lambda | 07/12/2026 | 07/12/2026 | Dự án nhóm (S3 Data Lifecycle Advisor) |
| 2 | Viết `buildspec.yml` cho AWS CodeBuild: kiểm tra biên dịch, kiểm tra JSON, `pytest`, `cdk synth` | 08/12/2026 | 08/12/2026 | Dự án nhóm (S3 Data Lifecycle Advisor) |
| 3 | Viết integration test: dữ liệu fixture → Rule Engine → Bedrock (mock) → schema validator → báo cáo | 09/12/2026 | 09/12/2026 | Dự án nhóm (S3 Data Lifecycle Advisor) |
| 4 | Viết security test (prompt injection, các lệnh ghi bị cấm) và failure test (inventory cũ, Athena timeout, Bedrock bị throttle) | 10/12/2026 | 10/12/2026 | Dự án nhóm (S3 Data Lifecycle Advisor) |
| 5 | Viết script dọn dẹp `cleanup.py` (mặc định chạy thử) và kiểm thử | 11/12/2026 | 11/12/2026 | Dự án nhóm (S3 Data Lifecycle Advisor) |

### Kết quả đạt được tuần 11:

* Hoàn thành CloudWatch dashboard cùng custom metric để theo dõi lượt quét, inventory cũ và các đề xuất.
* Thiết lập định nghĩa CI (`buildspec.yml`) tự động kiểm tra code, schema và template CDK.
* Viết các bộ test tích hợp, bảo mật và xử lý lỗi, bao gồm prompt injection, dữ liệu cũ và lỗi dịch vụ.
* Tạo script dọn dẹp ưu tiên chạy thử (dry-run), xoá được tài nguyên dự án kể cả object có version.
