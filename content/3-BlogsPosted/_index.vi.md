---
title: "Bài blogs đã đăng"
date: 2026-12-15
weight: 3
chapter: false
pre: " <b> 3. </b> "
---

# Retry là chưa đủ: Thiết kế Self-Healing Data Reconciliation Pipeline trên AWS Serverless

Chào mọi người,

Trong lúc thiết kế một luồng upload file audio trên AWS Serverless, mình gặp một bài toán khá thực tế: người dùng upload file lên Amazon S3 thành công, nhưng trên ứng dụng phiên làm việc vẫn cứ kẹt mãi ở trạng thái “đang xử lý”. Nguyên nhân là Lambda gặp lỗi khi cập nhật session vào Amazon DynamoDB; sau vài lần retry không thành công, message bị đẩy sang Dead-Letter Queue (DLQ). Kết quả là file đã nằm trên S3, còn metadata trong DynamoDB thì không được cập nhật.

Tình huống này cho thấy cơ chế retry chỉ giải quyết được lỗi tạm thời chứ không tự đảm bảo dữ liệu giữa các dịch vụ luôn khớp nhau. Trong bài viết này, mình chia sẻ cách bổ sung một **Self-Healing Data Reconciliation Pipeline** để chủ động phát hiện, phân loại và xử lý các sai lệch đó.

## Kiến trúc tổng quan

Thiết kế này kết hợp giữa luồng xử lý event-driven thông thường với một luồng đối soát chạy định kỳ và một luồng audit theo lô:

- **Amazon S3:** lưu trữ file audio người dùng tải lên.
- **Amazon DynamoDB:** lưu metadata, thông tin session và trạng thái xử lý.
- **Amazon EventBridge:** nhận sự kiện từ S3 và định tuyến sang hàng đợi.
- **Amazon SQS và DLQ:** đệm message, thực hiện retry và tách riêng các message xử lý thất bại.
- **AWS Lambda:** xử lý event chính, quét tìm sai lệch và chạy logic khôi phục.
- **EventBridge Scheduler:** kích hoạt luồng reconciliation theo lịch.
- **Amazon CloudWatch và Amazon SNS:** giám sát hệ thống và gửi cảnh báo khi có bất thường.
- **S3 Inventory, DynamoDB Export to S3, AWS Glue và Amazon Athena:** phục vụ đối soát dữ liệu quy mô lớn theo lô; có thể nối thêm **Amazon QuickSight** nếu cần trực quan hóa báo cáo.

### Hình 1. Kiến trúc Self-Healing Data Reconciliation Pipeline

![Kiến trúc Self-Healing Data Reconciliation Pipeline cho AWS Serverless](/images/3-BlogsPosted/architecture.jpg)

## Bài toán thực tế

Một luồng upload file audio thường đi qua các bước sau:

1. Người dùng upload file audio lên Amazon S3 thành công.
2. S3 phát sinh event khi có object mới và đẩy qua EventBridge vào Amazon SQS.
3. Lambda đọc message từ SQS để cập nhật metadata tương ứng trong DynamoDB.
4. Quá trình ghi vào DynamoDB gặp lỗi (ví dụ timeout, throttling hoặc lỗi logic).
5. SQS tự động retry message theo số lần cấu hình sẵn.
6. Khi vượt quá số lần retry mà vẫn lỗi, message bị chuyển sang DLQ.

Lúc này, trạng thái giữa các thành phần bắt đầu lệch nhau:

| Thành phần | Trạng thái sau sự cố |
| --- | --- |
| Amazon S3 | File audio đã tồn tại |
| Amazon DynamoDB | Session vẫn đang là `UPLOADING` |
| Ứng dụng | Hiển thị sai trạng thái (vẫn báo đang xử lý) |

Nếu hệ thống chỉ dựa vào retry, message sẽ nằm yên trong DLQ và dữ liệu giữa S3 với DynamoDB cứ thế lệch nhau cho đến khi có người vào xử lý thủ công.

## Tại sao retry không giải quyết triệt để?

Trong kiến trúc event-driven, mỗi dịch vụ hoạt động độc lập và giao tiếp qua event/message thay vì nằm chung trong một transaction duy nhất. Một bước thành công ở S3 không đồng nghĩa bước ghi vào DynamoDB cũng sẽ thành công.

Retry chỉ đơn giản là chạy lại thao tác vừa lỗi, hữu ích với các sự cố mạng hoặc throttling thoáng qua. Nó không tự đi kiểm tra xem file có thực sự nằm trên S3 hay không, cũng không so sánh ngược lại với bảng DynamoDB để sửa trạng thái. Đó là lý do cần thêm một lớp **Data Reconciliation**.

## Cách xây dựng Self-Healing Data Reconciliation Pipeline

Thay vì cứ thấy lệch là ghi đè mù quáng, mình tách quy trình thành 4 bước rõ ràng:

### 1. Detection - Phát hiện sai lệch

EventBridge Scheduler sẽ định kỳ gọi một Lambda function đi quét các session đang ở trạng thái `UPLOADING` quá thời gian cho phép, sau đó gọi `HeadObject` lên S3 để kiểm tra xem file thực tế đã có chưa.

Để query nhanh các bản ghi nghi ngờ bị kẹt, có thể dùng một Global Secondary Index (GSI) trên DynamoDB. Tuy nhiên, cần lưu ý là GSI chỉ hỗ trợ *eventual consistency*. Vì vậy, kết quả từ GSI chỉ nên dùng để lấy danh sách cần kiểm tra; trước khi quyết định sửa dữ liệu, bắt buộc phải đọc lại bản ghi mới nhất từ bảng chính với **Strongly Consistent Read (`ConsistentRead=true`)**.

### 2. Classification - Phân loại sai lệch

Sau khi đối chiếu dữ liệu thực tế, các trường hợp lệch được chia làm 3 nhóm chính:

| Tình huống | Hướng xử lý |
| --- | --- |
| S3 đã có file, nhưng DynamoDB vẫn là `UPLOADING` | Kiểm tra lại thông tin file và trạng thái session hiện tại, sau đó chuyển sang bước xử lý tiếp theo |
| S3 không có file, nhưng DynamoDB lại ghi nhận đã có | Kiểm tra lại thời gian chờ và trạng thái upload trước khi đánh dấu lỗi hoặc đẩy sang nhánh xử lý khác |
| S3 có file, nhưng không tìm thấy metadata nào trong DynamoDB | Thử đối chiếu xem file thuộc về session nào; nếu thiếu thông tin để ghép nối thì đẩy ra kiểm tra thủ công |

### 3. Recovery - Khôi phục dữ liệu

Các trường hợp đã xác định rõ nguyên nhân sẽ được đẩy vào **Recovery Queue**. Một Recovery Worker (Lambda) sẽ lấy message ra và thực hiện theo trình tự:

1. Đọc lại trạng thái mới nhất của session từ bảng chính DynamoDB (`ConsistentRead=true`).
2. Kiểm tra lại sự tồn tại của object trên S3 bằng `HeadObject`.
3. Chọn hành động tương ứng với loại sai lệch.
4. Cập nhật DynamoDB bằng **Conditional Write**.

Ví dụ, nếu file đã có trên S3 nhưng session vẫn kẹt ở `UPLOADING`, worker sẽ cập nhật trạng thái kèm điều kiện `ConditionExpression` (chẳng hạn `#status = :uploading`). Cách này giúp tránh ghi đè nếu luồng chính vô tình đã xử lý xong ngay trước đó vài mili-giây.

### 4. Idempotency và Grace Period

Trong hệ thống phân tán, chuyện một message bị gửi hoặc chạy lại nhiều lần là hoàn toàn bình thường. Do đó, Recovery Worker bắt buộc phải đảm bảo tính **idempotent**:

- Luôn đọc và xác minh lại trạng thái mới nhất trước khi ghi.
- Chỉ cập nhật khi điều kiện nghiệp vụ còn đúng.
- Nhận lại cùng một message cũng không gây ra xử lý trùng (side effect).
- Với các ca không đủ dữ liệu để tự sửa, đẩy thẳng vào DLQ hoặc gửi cảnh báo để con người kiểm tra.

Ngoài ra, nên cấu hình một khoảng **Grace Period** (ví dụ 5-10 phút) trước khi bắt đầu đối soát. Nếu quét quá sớm, pipeline rất dễ can thiệp nhầm vào những file đang trong quá trình upload hoặc đang được Lambda chính xử lý bình thường.

## Bổ sung Audit dữ liệu theo lô

Bên cạnh luồng reconciliation chạy định kỳ, với các hệ thống có lượng dữ liệu lớn, có thể thêm một luồng audit theo lô để rà soát toàn bộ:

1. **S3 Inventory** xuất danh sách object trong bucket theo lịch (hàng ngày hoặc hàng tuần).
2. **DynamoDB Export to S3** xuất dữ liệu bảng ra S3 (lưu ý: tính năng này yêu cầu bật sẵn Point-in-Time Recovery (PITR)).
3. **AWS Glue** tạo catalog và chuẩn hóa dữ liệu từ hai nguồn trên.
4. **Amazon Athena** chạy truy vấn SQL để đối chiếu chéo tìm các bản ghi lệch.
5. **Amazon QuickSight** (tùy chọn) vẽ dashboard theo dõi tỷ lệ sai lệch theo thời gian.

Luồng dữ liệu đi qua các dịch vụ như sau:

![Luồng audit theo lô](/images/3-BlogsPosted/optional.png)

Cách làm này giúp phát hiện những ca lệch âm thầm mà luồng realtime có thể bỏ sót: file mồ côi trên S3 không có metadata, metadata trỏ tới file không tồn tại, hoặc các session bị treo quá lâu. Cần nhớ rằng **S3 Inventory sinh ra để audit định kỳ chứ không phải để phát hiện realtime**, nên nó chỉ đóng vai trò bổ trợ cho luồng event-driven.

## Bài học rút ra

Trong quá trình thiết kế kiến trúc này, có mấy điểm mình thấy rất đáng lưu ý:

- **Retry và reconciliation giải quyết hai việc khác nhau:** retry giúp vượt qua lỗi tạm thời, còn reconciliation mới là thứ sửa lại sự sai lệch dữ liệu giữa các dịch vụ.
- **Đừng tin tuyệt đối vào dữ liệu từ GSI:** luôn đọc lại từ bảng chính với `ConsistentRead=true` và kiểm tra trực tiếp trên S3 trước khi ghi đè.
- **Luôn thiết kế theo hướng idempotent:** chấp nhận việc event hoặc message có thể bị lặp, dùng `ConditionExpression` để bảo vệ dữ liệu.
- **Không phải ca nào cũng nên tự sửa:** tự động hóa chỉ nên áp dụng cho các trường hợp đủ chắc chắn; những ca mơ hồ vẫn cần DLQ và cảnh báo cho đội vận hành.

## Kết luận

Khi làm việc với kiến trúc Serverless và event-driven trên AWS, dữ liệu nằm rải rác ở nhiều dịch vụ như S3 hay DynamoDB rất dễ rơi vào trạng thái không đồng bộ nếu chỉ dựa vào retry. Việc kết hợp giữa luồng xử lý event nhanh, một pipeline reconciliation chạy định kỳ có kiểm soát, và lớp batch audit phía sau giúp hệ thống vừa tự phục hồi tốt, vừa giữ được sự an toàn cho dữ liệu về lâu dài.

## Tài liệu tham khảo

**Tài liệu AWS liên quan:**

1. Amazon S3 Event Notifications: https://docs.aws.amazon.com/AmazonS3/latest/userguide/EventNotifications.html
2. Amazon SQS Dead-Letter Queues: https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-dead-letter-queues.html
3. DynamoDB Read Consistency: https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/HowItWorks.ReadConsistency.html
4. DynamoDB Condition Expressions: https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Expressions.ConditionExpressions.html
5. Amazon S3 Inventory: https://docs.aws.amazon.com/AmazonS3/latest/userguide/storage-inventory.html
6. Exporting DynamoDB Table Data to Amazon S3: https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/S3DataExport.HowItWorks.html

## Link bài viết

https://www.facebook.com/groups/awsstudygroupfcj/permalink/2371631426935149
