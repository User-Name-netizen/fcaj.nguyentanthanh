---
title: "Tự đánh giá"
date: 2026-12-14
weight: 6
chapter: false
pre: " <b> 6. </b> "
---

Trong 12 tuần tham gia chương trình **First Cloud AI Journey - AWS Workforce Bootcamp**, em có cơ hội hệ thống lại kiến thức điện toán đám mây và áp dụng trực tiếp vào dự án nhóm **"AI SpeakApp"**, ứng dụng luyện nói tiếng Anh thời gian thực trên AWS. Nhóm đã thiết kế và triển khai hoàn chỉnh kiến trúc serverless, luồng hội thoại giọng nói với Amazon Bedrock Nova 2.5 Sonic cùng quy trình lưu và phân tích bản ghi chữ (transcript) sau mỗi buổi nói. Trong dự án, em phụ trách tìm hiểu các dịch vụ liên quan, ghép nối luồng xử lý đầu cuối, rà soát các bài toán về phân quyền, hạn mức phiên, chi phí vận hành và tham gia kiểm thử end-to-end trên giao diện web.

## 1. Kiến thức và kỹ năng đạt được

### 1.1 Kiến thức chuyên môn

- Nắm được cách 6 lớp kiến trúc phối hợp với nhau: CloudFront và S3 phục vụ giao diện; Cognito và API Gateway xác thực request; Lambda xử lý nghiệp vụ; Bedrock chạy hội thoại giọng nói; DynamoDB lưu dữ liệu; SQS/DLQ tách tác vụ nền; CloudWatch, SNS và AWS Budgets dùng cho giám sát.
- Hiểu rõ luồng stream hai chiều với Nova 2.5 Sonic và cách Lambda (Worker) gửi transcript qua event `TEXT` để phân tích bất đồng bộ, kiểm tra JSON rồi lưu lỗi vào DynamoDB.
- Biết cách dùng Voice Broker và AWS STS để cấp credentials tạm thời có session policy giới hạn, cũng như lý do phải tách quyền giữa trình duyệt, Lambda (API) và Lambda (Worker).
- Nắm cơ chế kiểm soát hạn mức trong bảng `VoiceSessions` (khóa phiên đang hoạt động, thời gian sử dụng, heartbeat, `expiresAt`) kết hợp với công tắc `voice_enabled`, retry và giới hạn concurrency.
- Hiểu rõ AWS Budgets chỉ đóng vai trò cảnh báo chi phí; mức dự toán 76,50 USD/tháng cho 100 MAU phụ thuộc nhiều vào giả định lưu lượng thực tế và cần tiếp tục theo dõi khi có nhiều người dùng hơn.

### 1.2 Kỹ năng thực hành

Trong quá trình thực hiện dự án, em đã áp dụng các kỹ năng sau:

- Phân rã yêu cầu thành các thành phần kiến trúc và mô tả luồng từ lúc người dùng đăng nhập, xin phiên, hội thoại đến khi transcript được phân tích.
- Xem xét ranh giới quyền giữa Cognito, STS, các hàm Lambda và hai bucket S3; xác định vai trò của WAF, session policy và Presigned URL trong thiết kế bảo mật.
- Kết nối yêu cầu nghiệp vụ với dữ liệu cần lưu trong DynamoDB, hàng đợi SQS, cơ chế DLQ và cảnh báo vận hành.
- Tổng hợp giả định chi phí, kiểm thử các kịch bản sử dụng thực tế trên giao diện web và ghi lại các giới hạn cần cải thiện vào tài liệu dự án.

### 1.3 Kỹ năng làm việc

Trong quá trình làm việc nhóm, em đã cải thiện các kỹ năng làm việc sau:

- Tra cứu tài liệu gốc của AWS khi có vấn đề phát sinh.
- Đối chiếu ràng buộc giữa các dịch vụ và ghi lại lý do cho từng lựa chọn kiến trúc.
- Trao đổi tiến độ thường xuyên và thống nhất thông số giữa hai nhóm Thiết kế và Triển khai.
- Tiếp nhận góp ý và trình bày luồng kỹ thuật theo thứ tự để các thành viên cùng rà soát.

## 2. Bảng tự đánh giá

| STT | Tiêu chí                              | Nhận xét                                                                                                                                                | Tốt | Khá | Trung bình |
| --: | ------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------- | :-: | :-: | :--------: |
|   1 | Ý thức kỷ luật và tác phong làm việc  | Tham gia đầy đủ các buổi sinh hoạt, hướng dẫn của chương trình; cập nhật Worklog và hoàn thành đầu việc nhóm đúng tiến độ.                              | ✅  |  ☐  |     ☐      |
|   2 | Kiến thức AWS và kiến trúc serverless | Nắm rõ vai trò các dịch vụ chính và cách phối hợp sau khi triển khai thực tế; vẫn cần tìm hiểu sâu hơn về tự động hóa hạ tầng (IaC).                    |  ☐  | ✅  |     ☐      |
|   3 | Tinh thần học hỏi                     | Tự đọc hiểu tài liệu của AWS về các cơ chế mới và kịp thời điều chỉnh thiết kế khi phát hiện điểm chưa hợp lý.                                          | ✅  |  ☐  |     ☐      |
|   4 | Tinh thần trách nhiệm                 | Hoàn thành đúng hạn các phần việc được phân công trong nhóm, luôn rà soát để đảm bảo số liệu giữa phần kiến trúc, bảo mật và dự toán chi phí khớp nhau. | ✅  |  ☐  |     ☐      |
|   5 | Giải quyết vấn đề                     | Nhận diện sớm các lỗi tiềm ẩn và kiểm thử được các kịch bản chính; cần rèn thêm kỹ năng test tải và các trường hợp biên phức tạp.                       |  ☐  | ✅  |     ☐      |
|   6 | Làm việc nhóm                         | Tham gia xây dựng nội dung, trao đổi tiến độ, kiểm thử chéo và cùng rà soát các quyết định kỹ thuật.                                                    | ✅  |  ☐  |     ☐      |
|   7 | Quản lý thời gian                     | Có theo dõi tiến độ bằng Worklog; lần sau nên dành nhiều thời gian sớm hơn cho khâu kiểm thử và rà soát tài liệu song ngữ.                              |  ☐  | ✅  |     ☐      |
|   8 | Kết quả chung                         | Nhóm đã hoàn thiện thiết kế, triển khai và kiểm thử end-to-end thành công; một số hạng mục vận hành nâng cao (IaC, CI/CD, dashboard) để làm tiếp.       |  ☐  | ✅  |     ☐      |

## 3. Điểm mạnh

### 3.1 Nhìn hệ thống theo luồng từ đầu đến cuối

Khi tìm hiểu giải pháp, em thường lần theo đường đi của một request từ lúc người dùng đăng nhập cho tới khi bản ghi chữ được lưu và phân tích xong. Cách làm này giúp em phát hiện các điểm phụ thuộc chéo dễ bị bỏ qua, chẳng hạn việc Lambda Worker cũng dùng chung hạn mức 20 phiên stream đồng thời với người dùng trên Bedrock nên bắt buộc phải giới hạn concurrency.

### 3.2 Chú trọng ranh giới bảo mật và vận hành

Em thường không chỉ kiểm tra xem luồng chính đã chạy được chưa mà còn đặt câu hỏi về quyền tối thiểu của từng thành phần, cách chặn mở nhiều phiên cùng lúc và hướng xử lý khi tác vụ nền bị lỗi. Nhờ vậy, các cơ chế như DLQ, cảnh báo qua CloudWatch/SNS và AWS Budgets được đưa vào thiết kế ngay từ đầu thay vì bổ sung chắp vá về sau.

### 3.3 Ghi chép và hệ thống hóa quyết định kỹ thuật

Trong quá trình trao đổi nhóm, em thường ghi lại rõ vai trò từng dịch vụ kèm các giả định đi kèm vào tài liệu chung. Việc này giúp cả nhóm có cơ sở để phản biện từng lựa chọn kiến trúc và con số chi phí, thay vì chỉ nhìn trên sơ đồ tổng quan.

## 4. Những điểm cần cải thiện

### 4.1 Đo lường hiệu năng và chi phí ở quy mô lớn hơn

Hệ thống đã chạy và kiểm thử end-to-end trên các kịch bản chức năng chính, nhưng em mới test ở quy mô nhỏ. Cần thêm bước đo độ trễ phản hồi và lượng token tiêu thụ thực tế khi nhiều người dùng truy cập cùng lúc để đối chiếu sát hơn với mức dự toán 76,50 USD/tháng.

### 4.2 Đánh giá chất lượng phân tích lỗi trên tập dữ liệu đa dạng hơn

Luồng phân tích transcript đã hoạt động và trả JSON đúng schema, nhưng vẫn nên chuẩn bị thêm bộ câu nói mẫu ở nhiều trình độ khác nhau (A2 đến C1) để đánh giá độ chính xác khi nhận diện lỗi và tinh chỉnh prompt cho ổn định hơn.

### 4.3 Kiểm thử sâu hơn các kịch bản biên về bảo mật và tải

Ngoài các test case đã chạy (TC01-TC08), vẫn còn một số tình huống chưa test trực tiếp như rule rate-limit 429 của AWS WAF, throttling trên Bedrock/DynamoDB hay trường hợp mất mạng giữa phiên khi đang gửi heartbeat.

### 4.4 Tự động hóa hạ tầng và cách trao đổi lỗi trong nhóm

Hiện tại phần lớn tài nguyên AWS vẫn được dựng thủ công trên Console. Em muốn học thêm về Infrastructure as Code (CDK/Terraform), pipeline CI/CD và CloudWatch Dashboard để gom các chỉ số về một chỗ. Ngoài ra, khi báo lỗi cho đồng đội, em cần đính kèm sẵn log và các bước đã thử để xử lý nhanh hơn.

## 5. Kế hoạch cải thiện

Trong giai đoạn tiếp theo và các dự án sau, em đặt mục tiêu thực hiện 5 việc cụ thể:

1. Thực hiện kiểm thử tải nhẹ cho cả luồng thoại và luồng phân tích Worker, ghi lại số liệu độ trễ và token thực tế để cập nhật lại bảng dự toán trên AWS Pricing Calculator.
2. Bổ sung kiểm thử cho rule rate-limit 429 của AWS WAF, cảnh báo throttling cho Lambda/Bedrock/DynamoDB và các tình huống rớt mạng giữa phiên.
3. Xây dựng tập transcript mẫu đa dạng trình độ để tinh chỉnh prompt chấm lỗi của Nova 2.5 Sonic.
4. Chuyển dần phần hạ tầng dựng tay sang AWS CDK hoặc Terraform, kết hợp CI/CD và tạo CloudWatch Dashboard theo dõi tập trung.
5. Duy trì thói quen cập nhật tiến độ và kết quả kiểm thử hằng tuần để mọi đánh giá kỹ thuật đều có số liệu rõ ràng.

## 6. Kết luận tự đánh giá

Qua 12 tuần thực hiện dự án AI SpeakApp, em hiểu rõ hơn cách ghép nhiều dịch vụ serverless trên AWS thành một ứng dụng AI chạy thực tế, có kiểm soát chặt về quyền truy cập, thời lượng phiên và xử lý bất đồng bộ. Nhóm đã hoàn thành từ khâu thiết kế, triển khai đến kiểm thử end-to-end; mục tiêu tiếp theo của em là tự động hóa hạ tầng bằng IaC, bổ sung kiểm thử tải và theo dõi thêm số liệu vận hành thực tế.
