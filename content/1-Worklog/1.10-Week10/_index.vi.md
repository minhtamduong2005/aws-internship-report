---
title: "Worklog Tuần 10"
date: 2024-01-01
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

### Mục tiêu tuần 10:

* Đóng gói ứng dụng web bằng Docker và lưu trữ image trên Amazon ECR.
* Triển khai và mở rộng container không cần quản lý server với Amazon ECS trên AWS Fargate.
* Tự động hóa quy trình build và deploy với AWS CodeBuild / CodePipeline và GitHub Actions.

### Các công việc cần triển khai trong tuần này:
| Ngày | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| ---- | --------- | ------------ | --------------- | -------------- |
| 1 | - Tìm hiểu Docker cơ bản (Dockerfile, Image, Container, Multi-stage build) <br> - **Thực hành:** Đóng gói một ứng dụng web mẫu bằng Docker và chạy thử local | 30/11/2026 | 30/11/2026 | <https://cloudjourney.awsfcaj.com/> |
| 2 | - Tìm hiểu Amazon ECR (Elastic Container Registry) <br> - **Thực hành:** Tạo repository trên ECR, đăng nhập qua AWS CLI và push Docker image | 01/12/2026 | 01/12/2026 | <https://cloudjourney.awsfcaj.com/> |
| 3 | - Tìm hiểu Amazon ECS (Cluster, Task Definition, Service) & AWS Fargate <br> - **Thực hành:** Triển khai container lên ECS Fargate phía sau Application Load Balancer | 02/12/2026 | 02/12/2026 | <https://cloudjourney.awsfcaj.com/> |
| 4 | - Tìm hiểu quy trình CI/CD với AWS CodeBuild, CodeDeploy và CodePipeline <br> - **Thực hành:** Thiết lập pipeline tự động build và deploy từ GitHub lên ECR/ECS | 03/12/2026 | 03/12/2026 | <https://cloudjourney.awsfcaj.com/> |
| 5 | - Tìm hiểu GitHub Actions cho triển khai web tĩnh và container <br> - Tìm hiểu tổng quan về Amazon EKS (Kubernetes trên AWS) | 04/12/2026 | 04/12/2026 | <https://cloudjourney.awsfcaj.com/> |

### Kết quả đạt được tuần 10:

* Đóng gói được Docker image tối ưu và đẩy lên Amazon ECR.
* Triển khai ứng dụng container lên Amazon ECS Fargate mà không cần quản lý máy chủ EC2.
* Thiết lập thành công quy trình CI/CD tự động hóa việc build và triển khai.
