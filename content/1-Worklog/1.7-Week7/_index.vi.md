---
title: "Worklog Tuần 7"
date: 2026-11-15
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---

### Mục tiêu tuần 7:

- Tìm hiểu đóng gói container với Docker, triển khai trên Amazon ECS và thiết lập CI/CD cho container.
- Thực hành điều phối luồng xử lý bằng AWS Step Functions và tự động hóa CI/CD với GitHub Actions.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --------- | ------------ | --------------- | -------------- |
| 2 | - Triển khai ứng dụng trên Docker với AWS | 09/11/2026 | 09/11/2026 | <https://000015.awsfcaj.com/vi/> <br> <https://docs.aws.amazon.com/AmazonECR/latest/userguide/what-is-ecr.html> |
| 3 | - Triển khai ứng dụng trên Amazon Elastic Container Service | 10/11/2026 | 10/11/2026 | <https://000016.awsfcaj.com/vi/> <br> <https://docs.aws.amazon.com/AmazonECS/latest/developerguide/Welcome.html> |
| 4 | - Triển khai CI/CD với ECS Container | 11/11/2026 | 11/11/2026 | <https://000017.awsfcaj.com/vi/> <br> <https://docs.aws.amazon.com/codepipeline/latest/userguide/welcome.html> |
| 5 | - Điều phối workflow với AWS Step Functions | 12/11/2026 | 12/11/2026 | <https://000047.awsfcaj.com/vi/> <br> <https://docs.aws.amazon.com/step-functions/latest/dg/welcome.html> |
| 6 | - CI/CD với Github Actions | 13/11/2026 | 13/11/2026 | <https://000129.awsfcaj.com/vi/> <br> <https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_providers_create_oidc.html> |

### Kết quả đạt được tuần 7:

- Đóng gói ứng dụng thành Docker image, đẩy lên ECR, chạy service trên Amazon ECS và tự động cập nhật qua CodePipeline.
- Xây dựng state machine điều phối đa bước trên AWS Step Functions và cấu hình workflow CI/CD bằng GitHub Actions.