---
title: "Worklog Tuần 10"
date: 2026-12-06
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

### Mục tiêu tuần 10:

- Thiết kế giao diện người dùng (UI/UX) và chuẩn hóa hợp đồng giao tiếp API (API Contract) giữa Frontend và Backend.
- Biên soạn hoàn chỉnh tài liệu **Tổng quan Workshop** (`workshop-overview.md`) mô tả chi tiết kiến trúc 6 lớp và luồng xử lý request.
- Đặc tả ma trận phân quyền bảo mật IAM theo nguyên tắc quyền tối thiểu (Least Privilege) và luồng upload bản ghi âm qua Presigned URL.
- Phối hợp rà soát, cập nhật tài liệu kiến trúc khớp với hạ tầng thực tế mà nhóm cài đặt đã triển khai.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --------- | ------------ | --------------- | -------------- |
| 2 | - Thiết kế wireframe và luồng trải nghiệm người dùng (UI/UX) cho 4 màn hình chính: Đăng nhập (Cognito), Chọn chủ đề hội thoại, Phòng luyện nói realtime (đếm ngược theo `maxSeconds`), và Lịch sử lỗi sai. <br> - Thống nhất cấu trúc payload JSON và biến môi trường giữa Frontend và Backend. | 30/11/2026 | 30/11/2026 | <https://vite.dev/guide/> <br> <https://docs.aws.amazon.com/apigateway/latest/developerguide/welcome.html> |
| 3 | - Biên soạn phần 1 tài liệu **Tổng quan Workshop** (`workshop-overview.md`): mô tả mục tiêu hệ thống và chi tiết chức năng từng dịch vụ trong 6 lớp kiến trúc. <br> - Đặc tả cấu hình bảo mật tầng giao diện: HTTPS bắt buộc trên CloudFront để cấp quyền micro, chặn truy cập công khai S3 qua OAC. | 01/12/2026 | 01/12/2026 | <https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html> <br> <https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/Introduction.html> |
| 4 | - Đặc tả ma trận phân quyền IAM theo nguyên tắc quyền tối thiểu cho 3 role: `Lambda API`, `Lambda Worker` và `IAM Role (Sonic)` (kèm session policy và session tag `userId`). <br> - Thiết kế luồng tải file ghi âm an toàn lên S3 Audio thông qua Presigned URL có thời hạn ngắn và chính sách vòng đời (Lifecycle) xóa sau 30 ngày. | 02/12/2026 | 02/12/2026 | <https://docs.aws.amazon.com/IAM/latest/UserGuide/introduction.html> <br> <https://docs.aws.amazon.com/AmazonS3/latest/userguide/UsingPresignedUrl.html> |
| 5 | - Biên soạn phần 2 tài liệu `workshop-overview.md`: giải thích chi tiết luồng request 13 bước và các lưu ý kỹ thuật quan trọng (cách gọi `InvokeModelWithBidirectionalStream` cho text events, giới hạn concurrency tránh throttling). <br> - Thiết kế cấu trúc system prompt và JSON schema đầu ra cho Lambda Worker phân tích lỗi sai. | 03/12/2026 | 03/12/2026 | <https://docs.aws.amazon.com/bedrock/latest/userguide/what-is-bedrock.html> <br> <https://docs.aws.amazon.com/lambda/latest/dg/welcome.html> |
| 6 | - Phối hợp với nhóm cài đặt rà soát sự khớp nối giữa thiết kế kiến trúc và hạ tầng thực tế đã dựng trong tuần (S3, CloudFront, IAM, SQS/DLQ, CloudWatch Alarm). <br> - Cập nhật lại sơ đồ kiến trúc và tài liệu theo các điều chỉnh thực tế khi triển khai. | 04/12/2026 | 04/12/2026 | <https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/WhatIsCloudWatch.html> |

### Kết quả đạt được tuần 10:

- Hoàn thiện thiết kế UI/UX cho 4 màn hình chức năng chính và chuẩn hóa API Contract cho nhóm phát triển.
- Hoàn thành tài liệu tổng quan kiến trúc (`workshop-overview.md`) với đầy đủ giải thích kỹ thuật về Voice Broker, Bedrock stream và cơ chế bảo mật.
- Xây dựng xong đặc tả phân quyền IAM tối thiểu và quy trình upload file âm thanh an toàn qua Presigned URL.
- Đảm bảo tài liệu thiết kế đồng bộ 100% với cấu hình hạ tầng thực tế của nhóm cài đặt.
