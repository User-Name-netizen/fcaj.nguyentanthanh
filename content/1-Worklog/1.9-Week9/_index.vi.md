---
title: "Worklog Tuần 9"
date: 2026-11-29
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---

### Mục tiêu tuần 9:

- Chốt đề tài **AI SpeakApp**, phân công vai trò giữa nhóm Thiết kế và nhóm Triển khai cài đặt, thống nhất phạm vi dự án.
- Thực hành các bài lab khá đến nâng cao phục vụ trực tiếp cho kiến trúc AI SpeakApp: phân quyền IAM Role & Condition, bảo mật biên với AWS WAF, kiến trúc hướng sự kiện với Amazon SQS/SNS.
- Nắm vững giám sát ứng dụng serverless với Amazon CloudWatch và AWS X-Ray, quy trình yêu cầu tăng hạn mức dịch vụ (Service Quotas) và làm quen các dịch vụ Amazon AI.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --------- | ------------ | --------------- | -------------- |
| 2 | - Họp nhóm chốt đề tài **AI SpeakApp**, phân công vai trò giữa nhóm Thiết kế kiến trúc/Tài liệu và nhóm Triển khai cài đặt. <br> - Xác định phạm vi dự án: tập trung vào kiến trúc serverless cốt lõi, lược bỏ chấm điểm phát âm chi tiết theo từng âm và pipeline CI/CD. | 23/11/2026 | 23/11/2026 |  |
| 3 | - Cấp quyền cho ứng dụng truy cập dịch vụ AWS với IAM Role <br> - IAM Role & Condition <br> - AWS Web Application Firewall | 24/11/2026 | 24/11/2026 | <https://000048.awsfcaj.com/vi/> <br> <https://000044.awsfcaj.com/vi/> <br> <https://000026.awsfcaj.com/vi/> <br> <https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles.html> <br> <https://docs.aws.amazon.com/waf/latest/developerguide/waf-chapter.html> |
| 4 | - Làm việc với SNS <br> - Xây dựng Kiến trúc Hướng Sự kiện với Amazon SNS và SQS <br> - Serverless - Xử lý đơn hàng với SQS-SNS | 25/11/2026 | 25/11/2026 | <https://000059.awsfcaj.com/vi/> <br> <https://000077.awsfcaj.com/vi/> <br> <https://000083.awsfcaj.com/vi/> <br> <https://docs.aws.amazon.com/sns/latest/dg/welcome.html> <br> <https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/welcome.html> |
| 5 | - Thực hành Amazon CloudWatch <br> - Serverless - Giám sát ứng dụng Serverless với CloudWatch và X-Ray | 26/11/2026 | 26/11/2026 | <https://000008.awsfcaj.com/vi/> <br> <https://000085.awsfcaj.com/vi/> <br> <https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/WhatIsCloudWatch.html> <br> <https://docs.aws.amazon.com/xray/latest/devguide/aws-xray.html> |
| 6 | - Yêu cầu tăng mức giới hạn <br> - Trải nghiệm các dịch vụ Amazon AI | 27/11/2026 | 27/11/2026 | <https://000063.awsfcaj.com/vi/> <br> <https://000056.awsfcaj.com/vi/> <br> <https://docs.aws.amazon.com/servicequotas/latest/userguide/intro.html> <br> <https://docs.aws.amazon.com/bedrock/latest/userguide/what-is-bedrock.html> |

### Kết quả đạt được tuần 9:

- Chốt xong đề tài AI SpeakApp, phạm vi workshop và phân công nhiệm vụ rõ ràng giữa các thành viên.
- Nắm vững cách thiết kế IAM Role theo nguyên tắc quyền tối thiểu kết hợp Condition và triển khai AWS WAF để bảo vệ biên và API.
- Thực hành tách luồng xử lý bất đồng bộ bằng Amazon SQS/SNS, làm nền tảng cho luồng phân tích lỗi transcript và cảnh báo hệ thống trong AI SpeakApp.
- Biết cách thu thập log, đặt alarm trên Amazon CloudWatch, truy vết Lambda bằng X-Ray, hiểu quy trình xin tăng hạn mức AWS và làm quen các dịch vụ AI trên AWS.