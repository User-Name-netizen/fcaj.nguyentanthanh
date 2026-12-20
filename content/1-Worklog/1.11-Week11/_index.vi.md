---
title: "Worklog Tuần 11"
date: 2026-12-13
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---

### Mục tiêu tuần 11:

- Xây dựng kịch bản kiểm thử toàn trình (End-to-End Test Cases) và bộ dữ liệu mẫu cho các chủ đề hội thoại.
- Lập mô hình giả định lưu lượng (`Giả định lưu lượng.docx`) cho quy mô 100 MAU và ước tính chi phí chi tiết trên **AWS Pricing Calculator**.
- Phối hợp với nhóm cài đặt cập nhật ngưỡng cảnh báo ngân sách trên AWS Budgets và kiểm thử nghiệm thu toàn hệ thống (UAT).
- Hoàn thiện nội dung tổng quan kiến trúc, phân tích chi phí trên website báo cáo Hugo và rà soát bài nộp.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --------- | ------------ | --------------- | -------------- |
| 2 | - Thiết kế kịch bản kiểm thử toàn trình (End-to-End Test Cases) bao gồm cả luồng chính (đăng nhập, xin phiên thoại, hội thoại, phân tích lỗi) và luồng ngoại lệ (vượt giới hạn 429 trên WAF/Voice Broker, đẩy message lỗi vào DLQ). <br> - Xây dựng bộ dữ liệu mẫu cho bảng `Topics` (chủ đề và kịch bản nhập vai AI). | 07/12/2026 | 07/12/2026 | <https://docs.aws.amazon.com/waf/latest/developerguide/waf-chapter.html> <br> <https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-dead-letter-queues.html> |
| 3 | - Xây dựng mô hình **Giả định lưu lượng (Traffic Assumptions)** cho quy mô 100 MAU (8 buổi/tháng/user, 5 phút/phiên, tổng 800 phiên/tháng, ~12.000 API requests, ~4 GB file ghi âm/tháng). <br> - Quy đổi lượng token âm thanh (~25 tokens/giây) và token văn bản để phục vụ tính toán chi phí Bedrock. | 08/12/2026 | 08/12/2026 | <https://aws.amazon.com/bedrock/pricing/> <br> <https://docs.aws.amazon.com/nova/latest/userguide/speech.html> |
| 4 | - Thực hiện ước tính chi phí chi tiết trên **AWS Pricing Calculator** tại Region Tokyo (`ap-northeast-1`) và N. Virginia cho CloudFront WAF; xử lý quy đổi giá model Nova 2.5 Sonic (Speech và Text). <br> - Hoàn thiện bảng dự toán chi phí hàng tháng (~66,91 - 76,50 USD/tháng khi bổ sung CloudFront Web ACL) và xuất báo cáo PDF. | 09/12/2026 | 09/12/2026 | https://calculator.aws/#/estimate?id=77dce1f3537fc0b300520069348b2ce48b5f00ff <br> Báo cáo AWS Pricing Calculator (PDF) |
| 5 | - Bàn giao bảng dự toán chi phí cho nhóm cài đặt để cập nhật ngưỡng cảnh báo trên **AWS Budgets** (điều chỉnh lên 80 USD). <br> - Tích hợp toàn bộ nội dung tổng quan kiến trúc, sơ đồ hệ thống và phân tích chi phí vào website báo cáo **Hugo** của nhóm. | 10/12/2026 | 10/12/2026 | <https://gohugo.io/documentation/> <br> <https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-managing-costs.html> |
| 6 | - Tham gia kiểm thử nghiệm thu toàn hệ thống (UAT) cùng nhóm cài đặt trên môi trường CloudFront; đối chiếu giao diện và luồng dữ liệu thực tế với thiết kế ban đầu. <br> - Rà soát toàn bộ tài liệu, hình ảnh minh chứng, worklog của cả nhóm trước khi dọn dẹp tài nguyên và hoàn tất báo cáo. | 11/12/2026 | 11/12/2026 | <https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/WhatIsCloudWatchLogs.html> <br> <https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html> |

### Kết quả đạt được tuần 11:

- Hoàn thiện bộ Test Cases kiểm thử toàn trình và dữ liệu mẫu cho hệ thống.
- Xây dựng xong bảng giả định lưu lượng (`Giả định lưu lượng.docx`) và báo cáo dự toán chi phí chi tiết trên AWS Pricing Calculator (76,50 USD/tháng, nằm trong ngưỡng ngân sách 80 USD).
- Tham gia kiểm thử UAT thành công cùng nhóm cài đặt, xác nhận hệ thống vận hành đúng với kiến trúc thiết kế.
- Hoàn tất phần nội dung Tổng quan & Dự toán chi phí trên Hugo, đồng bộ toàn bộ worklog và tài liệu của nhóm.
