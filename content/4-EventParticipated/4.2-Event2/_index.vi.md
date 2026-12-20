---
title: "Event 2"
date: 2026-12-12
weight: 2
chapter: false
pre: " <b> 4.2. </b> "
---

# Bài thu hoạch “FCAJ x FPTU: Cloud Mastery”

- **Tên sự kiện:** FCAJ x FPTU: Cloud Mastery - CloudOps Enterprise in Action
- **Thời gian:** 09:00 - 12:00, Thứ Bảy, ngày 12/12/2026
- **Địa điểm:** Tầng 26, tòa nhà Bitexco Financial Tower, số 02 đường Hải Triều, phường Sài Gòn, TP. Hồ Chí Minh
- **Vai trò:** Người tham dự

### Mục Đích Của Sự Kiện

- Tìm hiểu vai trò của **CloudOps** trong việc vận hành hạ tầng doanh nghiệp ổn định, an toàn và tiết kiệm chi phí
- Khám phá cách tích hợp bảo mật vào quy trình phát triển, lựa chọn chiến lược triển khai và kiểm soát thời điểm phát hành tính năng
- Tìm hiểu cách tự động hóa việc xây dựng, kiểm thử khả năng chịu lỗi và khôi phục hệ thống trên AWS
- Nắm được các phương án kết nối mạng nhiều tài khoản AWS cũng như những nguyên tắc thiết kế **High Availability (HA)** cho hệ thống doanh nghiệp

### Danh Sách Diễn Giả

- **Duy Khanh** - SCJ Admin
- **Phuc Khang** - FCAJ Member
- **Le Tan Luc** - Cloud Native Engineer, LBC Corporation
- **Nguyen Van Duy Khiem** - DevSecOps Engineer, STYL Solutions
- **Do Hoang Hieu** - CloudOps tại một doanh nghiệp

### Nội Dung Nổi Bật

#### Session 1: From Secure Code to Safe Release

- **CloudOps trong doanh nghiệp:** Tổng quan về các hoạt động quản lý hạ tầng, quyền truy cập, chi phí, monitoring, security và networking để hỗ trợ nhiều nhóm phát triển.
- **Tích hợp bảo mật với Snyk:** Rà soát mã nguồn, dependency và CVE, container image, cũng như Infrastructure as Code (IaC); đưa kiểm tra bảo mật sớm vào quy trình CI/CD theo hướng **Shift Left**.
- **Chiến lược triển khai:** So sánh **Rolling**, **Blue-Green** và **Canary** về cách chuyển traffic, tốc độ triển khai, khả năng rollback và chi phí hạ tầng; đồng thời nhận diện rủi ro của cách triển khai Big Bang.
- **Tách biệt deploy và release:** Dùng **Feature Flag** với LaunchDarkly để kiểm soát người dùng được tiếp cận tính năng mới, tăng dần phạm vi phát hành hoặc tắt nhanh tính năng khi có sự cố.

#### Session 2: Beyond Traditional CloudOps on AWS

- **Bài toán CloudOps truyền thống:** Khi nhiều nhóm phải chờ đội vận hành cấp môi trường, quy trình thủ công dễ tạo nút thắt và làm chậm việc phát triển.
- **Build - chuẩn hóa hạ tầng:** Biến hạ tầng thành các mẫu và quy trình self-service để nhóm phát triển có thể yêu cầu môi trường nhất quán, thay vì xử lý từng yêu cầu thủ công.
- **Break - chủ động kiểm chứng:** Thử nghiệm sự cố có kiểm soát bằng AWS Fault Injection Service (FIS) để quan sát cách hệ thống phản ứng trước khi gặp lỗi thật.
- **Heal - phát hiện và khôi phục:** Kết hợp CloudWatch, EventBridge, Step Functions và Lambda hoặc Systems Manager Automation để phát hiện bất thường, quyết định hành động, rollback khi phù hợp và xác minh kết quả.
- **Từng bước ứng dụng AI:** Phân biệt automation theo luật định sẵn, AI Ops phân tích metrics/log và đề xuất nguyên nhân, với Agentic Ops có thể thực hiện một số hành động trong giới hạn quyền. Thao tác rủi ro vẫn cần người phê duyệt và mọi hành động phải được ghi nhận.

#### Session 3: VPC Peering & Transit Gateway: Connecting the Sky

- **Ôn tập nền tảng mạng:** Nhắc lại VPC, CIDR, subnet, Availability Zone và route table thông qua ví dụ các hệ thống như mobile app, payment và fraud trong một ngân hàng.
- **VPC Peering:** Tạo kết nối trực tiếp giữa hai VPC, phù hợp với kiến trúc nhỏ; khi số lượng VPC tăng, số kết nối và công sức quản lý cũng tăng theo.
- **AWS Transit Gateway:** Dùng mô hình hub để tập trung kết nối nhiều VPC và tài khoản; quản lý luồng mạng bằng attachment, route table, association và propagation.
- **Phân tách và chia sẻ kết nối:** Sử dụng AWS RAM để chia sẻ Transit Gateway trong organization, đồng thời tách luồng dev và production bằng các route table phù hợp.
- **Kết nối mạng doanh nghiệp:** Trao đổi về mô hình tập trung NAT Gateway và firewall, inspection VPC, kết nối on-premises bằng Site-to-Site VPN hoặc Direct Connect, cùng một số lưu ý về chi phí và định tuyến đối xứng.

#### Session 4: High Availability nâng cao trên AWS

- **Kiểm tra tình huống lỗi:** Thảo luận các kịch bản mất instance hoặc Availability Zone, lỗi NAT Gateway và health check không phản ánh đúng tình trạng ứng dụng; thiết kế nhiều AZ không tự động bảo đảm hệ thống luôn sẵn sàng.
- **Các chỉ số phục hồi:** Làm rõ **RTO** (thời gian mục tiêu để khôi phục), **RPO** (mức dữ liệu có thể chấp nhận mất) và **SLO** (mục tiêu mức độ dịch vụ).
- **Capacity và static stability:** Chuẩn bị đủ năng lực dự phòng để phần còn lại tiếp tục xử lý tải khi một AZ gặp sự cố, thay vì phụ thuộc hoàn toàn vào việc cấp thêm tài nguyên đúng lúc khẩn cấp.
- **Health check và recovery:** Cấu hình kiểm tra sức khỏe phù hợp để tránh thay thế nhầm tài nguyên khi thành phần phụ thuộc như database gặp vấn đề; lưu ý thời gian khởi động và loại bỏ target khỏi load balancer.
- **Kiểm thử khả năng chịu lỗi:** Giới thiệu các phương án như AWS Fault Injection Service và zonal shift để kiểm tra giả định về kiến trúc, phát hiện phụ thuộc ẩn và đánh giá khả năng phục hồi.

### Những Gì Học Được

#### Bảo Mật Và Phát Hành Phần Mềm

- Phát hiện lỗ hổng sớm trong mã nguồn, dependency, container và IaC giúp giảm chi phí sửa lỗi về sau.
- Triển khai và phát hành là hai việc khác nhau: code có thể đã được deploy nhưng Feature Flag quyết định người dùng nào được sử dụng tính năng.
- Rolling, Blue-Green và Canary có các đánh đổi khác nhau về thời gian, tài nguyên và khả năng rollback; nên chọn theo mức độ rủi ro của hệ thống.

#### Tự Động Hóa CloudOps

- Chuẩn hóa hạ tầng và cung cấp self-service giúp giảm thời gian chờ giữa các nhóm phát triển và vận hành.
- Cần kiểm chứng khả năng chịu lỗi bằng các thử nghiệm có kiểm soát, không chỉ dựa vào sơ đồ kiến trúc hoặc giả định.
- Tự động khôi phục nên có bước xác minh; AI hỗ trợ vận hành cần được giới hạn quyền, có cơ chế phê duyệt phù hợp và lưu lại nhật ký.

#### Kết Nối Mạng Và High Availability

- VPC Peering phù hợp với số lượng kết nối nhỏ; Transit Gateway giúp quản lý tập trung khi kiến trúc mở rộng nhiều VPC và tài khoản.
- Route table và chính sách kết nối cần được thiết kế rõ ràng để phân tách môi trường, giới hạn luồng truy cập và tránh kết nối ngoài ý muốn.
- HA cần được đo lường bằng RTO, RPO và SLO, đồng thời tính đến capacity, dependency, health check và cách hệ thống khôi phục khi mất một AZ.

### Ứng Dụng Vào Công Việc

- Tích hợp quét mã nguồn, dependency, container và IaC vào pull request/CI để phát hiện vấn đề bảo mật sớm.
- Chọn chiến lược deploy phù hợp với ứng dụng; cân nhắc Canary hoặc Blue-Green cùng Feature Flag để kiểm soát rủi ro khi phát hành.
- Chuẩn hóa template hạ tầng và quy trình self-service; thiết kế luồng cảnh báo, rollback và xác minh sau khôi phục.
- Với hệ thống nhiều VPC, đánh giá Transit Gateway, route table riêng cho từng môi trường và mô hình kết nối on-premises phù hợp.
- Khi thiết kế HA, xác định RTO/RPO/SLO, dự trù tải khi mất một AZ và kiểm thử các tình huống lỗi trong môi trường an toàn.

### Trải nghiệm trong event

Workshop **“FCAJ x FPTU: Cloud Mastery”** mang đến cho em góc nhìn thực tế về các công việc phía sau việc đưa một ứng dụng lên cloud và vận hành trong môi trường doanh nghiệp. Nội dung trải dài từ bảo mật code và phát hành phần mềm đến tự động hóa CloudOps, kết nối mạng AWS và thiết kế hệ thống sẵn sàng cao.

#### Nội Dung Thực Tế Và Dễ Hình Dung

- Các ví dụ về nhiều nhóm phát triển cùng sử dụng hạ tầng giúp em hiểu rõ hơn vì sao doanh nghiệp cần chuẩn hóa quy trình CloudOps thay vì xử lý từng yêu cầu riêng lẻ.
- Phần so sánh Rolling, Blue-Green, Canary và Feature Flag giúp phân biệt rõ việc triển khai code với việc đưa tính năng đến người dùng.
- Ví dụ mô phỏng hệ thống ngân hàng với các VPC riêng cho mobile app, payment và fraud giúp hình dung cách Transit Gateway hỗ trợ kết nối đa tài khoản.

#### Bài Học Qua Demo Và Thảo Luận

- Phần Build - Break - Heal cho thấy tự động hóa không chỉ là triển khai nhanh, mà còn cần kiểm thử có kiểm soát và xác minh hệ thống sau khi khôi phục.
- Các tình huống mất AZ và health check nhầm nhấn mạnh rằng một kiến trúc trông có vẻ dự phòng vẫn có thể gặp điểm lỗi đơn hoặc phụ thuộc chưa được nhận diện.
- Những câu hỏi tương tác và ví dụ thực tế giúp kết nối kiến thức AWS đã học với các yêu cầu về bảo mật, vận hành và độ tin cậy trong doanh nghiệp.

#### Một Số Hình Ảnh Khi Tham Gia Sự Kiện

![Ảnh check in event 2](/images/event2.jpg)

> Buổi Cloud Mastery giúp em nhìn rõ hơn toàn bộ hành trình từ viết code an toàn, triển khai có kiểm soát đến vận hành và phục hồi hệ thống. Điều em ghi nhớ là cần chuẩn bị cho sự cố từ sớm, đo lường khả năng sẵn sàng và chỉ tự động hóa trong những giới hạn đã được kiểm soát.
