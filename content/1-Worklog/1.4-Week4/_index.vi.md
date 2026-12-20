---
title: "Worklog Tuần 4"
date: 2026-10-25
weight: 4
chapter: false
pre: " <b> 1.4. </b> "
---

### Mục tiêu tuần 4:

- Thực hành bảo mật Amazon S3, triển khai trang web tĩnh hỗ trợ SSL/HTTPS và phân phối nội dung toàn cầu bằng Amazon CloudFront.
- Triển khai website tĩnh bằng Hugo trên GitHub Pages phục vụ lưu trữ báo cáo workshop.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --------- | ------------ | --------------- | -------------- |
| 2 | - Thực hành bảo mật S3 | 19/10/2026 | 19/10/2026 | <https://000069.awsfcaj.com/vi/> <br> <https://docs.aws.amazon.com/AmazonS3/latest/userguide/security-best-practices.html> |
| 3 | - Serverless - Thiết lập trang web SSL S3 Static | 20/10/2026 | 20/10/2026 | <https://000082.awsfcaj.com/vi/> <br> <https://docs.aws.amazon.com/AmazonS3/latest/userguide/WebsiteHosting.html> |
| 4 | - CLOUDFRONT VỚI S3 | 21/10/2026 | 21/10/2026 | <https://000094.awsfcaj.com/vi/> <br> <https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-restricting-access-to-s3.html> |
| 5 | - AWS CloudFront Workshop | 22/10/2026 | 22/10/2026 | <https://000130.awsfcaj.com/vi/> <br> <https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/Introduction.html> |
| 6 | - Triển khai Hugo Website với Github Pages | 23/10/2026 | 23/10/2026 | <https://000128.awsfcaj.com/vi/> <br> <https://docs.aws.amazon.com/amplify/latest/userguide/welcome.html> |

### Kết quả đạt được tuần 4:

- Cấu hình chặn truy cập công khai trên S3, mã hóa SSE-S3 và dùng CloudFront OAC để phân phối giao diện web qua HTTPS an toàn.
- Hiểu cơ chế caching, invalidation của CloudFront và triển khai thành công trang báo cáo Hugo lên GitHub Pages.