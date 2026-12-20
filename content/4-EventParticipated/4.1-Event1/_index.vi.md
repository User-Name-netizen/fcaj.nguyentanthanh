---
title: "Event 1"
date: 2026-10-24
weight: 1
chapter: false
pre: " <b> 4.1. </b> "
---

# Bài thu hoạch “First Cloud AI Journey: Weekly Meet Up”

- **Tên sự kiện:** First Cloud AI Journey: Weekly Meet Up
- **Thời gian:** 09:00 - 12:00, Thứ Bảy, ngày 24/10/2026
- **Địa điểm:** Tầng 26, tòa nhà Bitexco, số 02 đường Hải Triều, phường Sài Gòn, thành phố Hồ Chí Minh
- **Vai trò trong sự kiện:** Người tham dự

### Mục Đích Của Sự Kiện

- Tìm hiểu các bài toán và kinh nghiệm triển khai **Cloud, Voice AI và AI Agent** trong môi trường doanh nghiệp
- Khám phá cách tối ưu trải nghiệm hội thoại bằng giọng nói tiếng Việt trên AWS
- Tìm hiểu cách chia sẻ tài nguyên AWS giữa nhiều tài khoản và đưa hoạt động đánh giá bảo mật vào quy trình phát triển
- Làm quen với **Amazon Bedrock AgentCore** và các cách ứng dụng trợ lý AI vào công việc hằng ngày

### Danh Sách Diễn Giả

- **Kiet Tran** - AI Engineer, Revve AI
- **Long Huynh** - DevSecOps, Styl Solution
- **Thinh Nguyen** - Styl Solution
- **Xuan An** - Leader, AWS Student Builder Group HCMUTE
- **Khoa Kieu** - Technical Lead và **Nghi Danh** - AWS Community Builder

### Nội Dung Nổi Bật

#### Session 1: Vietnamese Voice-AI Contact Center on AWS

- **Các kiến trúc hội thoại:** So sánh mô hình cascade gồm STT/ASR, xử lý ngôn ngữ và TTS với speech-to-speech và full-duplex; mỗi cách có mức độ trễ và khả năng xử lý tác vụ khác nhau.
- **Thiết kế hệ thống:** Tìm hiểu luồng cuộc gọi qua SIP, WebRTC, khử nhiễu, nhận diện thời điểm người dùng kết thúc câu nói, rồi chuyển nội dung qua mô hình AI để tạo phản hồi bằng giọng nói.
- **Tối ưu độ trễ và tiếng Việt:** Diễn giả chia sẻ kết quả cho một lượt hỏi đáp trong giải pháp được trình bày, cùng các thách thức về giọng địa phương, tiếng ồn và cách phát âm từ viết tắt.
- **Live demo:** AI gọi điện phỏng vấn sơ tuyển vị trí Cloud; phần chia sẻ cũng nhấn mạnh cần lưu lại nội dung cuộc gọi, kiểm tra chất lượng và có con người đánh giá kết quả.

#### Session 2: AWS Resource Access Manager (RAM)

- **Chia sẻ tài nguyên đa tài khoản:** Dùng RAM để chia sẻ tài nguyên AWS, chẳng hạn subnet hoặc VPC, giữa các tài khoản trong AWS Organization; một số tình huống cũng hỗ trợ chia sẻ liên vùng hoặc ngoài tổ chức.
- **Quản lý quyền:** Kết hợp quyền được cấp với IAM policy và Service Control Policies (SCP) để giới hạn những hành động tài khoản nhận tài nguyên có thể thực hiện.
- **Theo dõi và triển khai:** Dùng CloudTrail để truy vết hoạt động chia sẻ, đồng thời quản lý cấu hình chia sẻ bằng CloudFormation hoặc Terraform.

#### Session 3: AWS Security Agent

- **Rà soát thiết kế hạ tầng:** Phân tích cấu hình IaC để phát hiện rủi ro thiết kế, ví dụ đưa máy chủ ra public subnet mà không phù hợp với yêu cầu bảo mật.
- **Rà soát mã nguồn:** Tích hợp kiểm tra bảo mật vào pull request hoặc CI/CD để phát hiện vấn đề và gợi ý hướng khắc phục sớm.
- **Kiểm thử ứng dụng:** Security Agent có thể mô phỏng thao tác của người dùng để kiểm thử ứng dụng; diễn giả lưu ý nên chạy pentest trong môi trường **SIT/UAT**, không chạy trên production, và cần tự xác minh các phát hiện.

#### Session 4: Amazon Bedrock AgentCore - Runtime và Memory

- **AgentCore Runtime:** Tìm hiểu môi trường quản lý việc chạy agent, endpoint và phiên làm việc; nội dung trình bày giới thiệu MicroVM trên EC2 Spot như một lựa chọn để tối ưu chi phí.
- **Quy trình triển khai:** Đóng gói agent, đưa container lên ECR hoặc tệp lên S3, sau đó triển khai qua runtime. Diễn giả cũng chia sẻ một số giới hạn quota có thể ảnh hưởng đến việc chạy thử.
- **Phân tầng bộ nhớ:** Short-term memory lưu các lượt trao đổi của phiên; long-term memory trích xuất thông tin như tóm tắt, sở thích và kiến thức để hỗ trợ các phiên sau. Việc ghi nhớ dài hạn được xử lý bất đồng bộ.
- **Cô lập ngữ cảnh:** Gắn dữ liệu hội thoại với session và định danh phù hợp giúp hạn chế lẫn ngữ cảnh giữa các cuộc trò chuyện.

#### Session 5: Kiro Crew

- **Làm việc từ xa và theo lịch:** Demo chạy Kiro trên EC2, kết nối Telegram để gửi yêu cầu, đồng thời lên lịch kiểm tra dịch vụ AWS và gửi bản tin tổng hợp.
- **Hỗ trợ code review:** Tạo ứng dụng review pull request dựa trên system prompt, skill và tài liệu tiêu chuẩn; AI có thể nhận xét trên GitHub để lập trình viên xem và xử lý.
- **Tạo báo cáo trực quan:** Trình diễn khả năng tổng hợp thông tin việc làm từ nhiều nguồn và tạo dashboard/artifact.
- **Quản lý ngữ cảnh và an toàn:** Trao đổi về auto-compact, xem thành phần sử dụng context, dọn dẹp memory không cần thiết, kiểm soát các thao tác quan trọng và hạn chế hiển thị secret.

### Những Gì Học Được

#### Kiến Trúc AI Và Voice AI

- Độ trễ, chất lượng nhận diện tiếng Việt và cách xử lý tiếng ồn đều ảnh hưởng trực tiếp đến trải nghiệm hội thoại.
- Không nên chỉ dựa vào benchmark tiếng Anh; cần kiểm thử mô hình với dữ liệu và tình huống thực tế của bài toán.
- AI có thể hỗ trợ phỏng vấn sơ tuyển, nhưng con người vẫn cần kiểm tra kết quả và chịu trách nhiệm cho quyết định cuối cùng.

#### Quản Trị Và Bảo Mật AWS

- AWS RAM giúp tổ chức việc chia sẻ tài nguyên; cần kết hợp phân quyền tối thiểu, SCP và CloudTrail để quản lý, kiểm toán.
- Kiểm tra IaC, mã nguồn và ứng dụng từ sớm giúp phát hiện rủi ro trước khi triển khai; kết quả tự động cần được xác minh.
- Pentest nên được thực hiện trong môi trường thử nghiệm phù hợp, không chạy trực tiếp trên production.

#### Xây Dựng Và Vận Hành AI Agent

- Runtime và memory là những phần quan trọng khi chuyển agent từ thử nghiệm sang vận hành.
- Cần quản lý session và ngữ cảnh có chủ đích để tránh lẫn dữ liệu, tiêu thụ context không cần thiết hoặc tạo chi phí ngoài dự kiến.
- Khi cho agent chạy tự động, cần giới hạn quyền, yêu cầu phê duyệt với thao tác rủi ro và bảo vệ thông tin bí mật.

### Ứng Dụng Vào Công Việc

- Khi thiết kế môi trường AWS đa tài khoản, cân nhắc dùng **AWS RAM** cùng IAM policy, SCP và CloudTrail để chia sẻ tài nguyên có kiểm soát.
- Tích hợp rà soát IaC và mã nguồn vào pull request/CI/CD; chạy kiểm thử bảo mật ở môi trường SIT/UAT và xác minh kết quả trước khi khắc phục.
- Khi xây dựng agent, thiết kế rõ session, short-term/long-term memory và lựa chọn runtime phù hợp với yêu cầu chi phí, khả năng mở rộng.
- Với công cụ AI hỗ trợ lập trình, giới hạn quyền truy cập, rà soát memory/context và yêu cầu xác nhận trước các thao tác có thể ảnh hưởng đến hạ tầng.

### Trải nghiệm trong event

Buổi meetup **“First Cloud AI Journey: Weekly Meet Up”** là dịp để em nghe các diễn giả chia sẻ những tình huống thực tế về Cloud và AI. Năm phiên trình bày đi từ kiến trúc Voice AI, quản trị tài nguyên đa tài khoản và bảo mật, đến vận hành agent và ứng dụng AI vào quy trình phát triển phần mềm.

#### Trải nghiệm kỹ thuật và demo thực tế

- Phần phỏng vấn qua điện thoại bằng Voice AI giúp em hình dung rõ hơn cách một hệ thống kết hợp nhận diện giọng nói, mô hình ngôn ngữ và tổng hợp tiếng nói.
- Demo AWS Security Agent cho thấy việc đánh giá thiết kế hạ tầng, mã nguồn và ứng dụng có thể được đưa vào các bước sớm của quy trình phát triển.
- Phần demo Kiro gây ấn tượng với khả năng kết nối qua Telegram, chạy tác vụ theo lịch, kiểm tra pull request và tạo báo cáo trực quan.

#### Phiên hỏi đáp và bài học rút ra

- Các câu hỏi về giọng địa phương, tiếng ồn, quyền truy cập GitLab và chi phí vận hành cho thấy khi triển khai thực tế cần cân nhắc cả chất lượng, bảo mật lẫn chi phí.
- AI Agent có thể tự động hóa nhiều công việc, nhưng cần thiết kế giới hạn quyền và quy trình phê duyệt thay vì để agent tự do thao tác trên hệ thống.
- Em cũng nhận ra việc học hỏi từ cộng đồng và chủ động đặt câu hỏi giúp kết nối kiến thức nền tảng với các bài toán đang được giải quyết trong doanh nghiệp.

#### Một số hình ảnh khi tham gia sự kiện

![Ảnh check in event 1](/images/event1.jpg)

> Buổi meetup **First Cloud AI Journey: Weekly Meet Up** giúp em có thêm góc nhìn thực tế về việc xây dựng và vận hành Cloud, bảo mật và AI Agent. Điều em ghi nhớ nhất là cần cân bằng giữa trải nghiệm người dùng, chi phí và an toàn khi đưa các giải pháp AI vào sử dụng.
