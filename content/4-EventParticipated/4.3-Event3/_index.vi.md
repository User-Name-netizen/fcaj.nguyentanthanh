---
title: "Event 3"
date: 2026-12-19
weight: 3
chapter: false
pre: " <b> 4.3. </b> "
---

# Bài thu hoạch “AWS FCAJ & DurrowJones: The Software Factory”

- **Tên sự kiện:** AWS FCAJ & DurrowJones - The Software Factory
- **Thời gian:** 09:00 - 12:00, Thứ Bảy, ngày 19/12/2026
- **Địa điểm:** Tầng 26, tòa nhà Bitexco Financial Tower, số 02 đường Hải Triều, phường Sài Gòn, TP. Hồ Chí Minh
- **Vai trò:** Người tham dự

### Mục Đích Của Sự Kiện

- Tìm hiểu sự chuyển dịch từ việc dùng Coding Agent đơn lẻ sang mô hình **Software Factory** có hạ tầng bảo mật, kiểm chứng tự động và khả năng mở rộng
- Phân tích cấu trúc 3 lớp của một Coding Agent, vai trò của ngữ cảnh (Context) và các rủi ro thực tế trong Agentic Software Engineering
- Thảo luận 5 sự đánh đổi (tensions) chính giữa tốc độ, chất lượng, mức độ tự chủ, an toàn và khả năng học hỏi của kỹ sư trẻ
- Tìm hiểu mô hình Software Factory thực tế tại **DurrowJones** và 3 năng lực quan trọng cần thiết cho thế hệ kỹ sư phần mềm tiếp theo

### Danh Sách Diễn Giả

- **Anurag (Anu)** - CEO, DurrowJones
- **Nguyen Hoai Nhan** - AI Engineering Lead, DurrowJones

### Nội Dung Nổi Bật

#### Session 1: From Coding Agents towards the Software Factory

- **Sự chuyển dịch trong phát triển phần mềm:** Phần mềm đang dịch chuyển từ việc do các đội ngũ kỹ sư tự viết sang được tạo ra phần lớn bởi hệ thống AI, đặt lại câu hỏi về vai trò viết và review code của con người.
- **Vai trò của Context:** Agent cần đủ 4 nhóm ngữ cảnh để hiểu đúng bài toán thay vì chỉ nhận prompt: **Codebase** (kiến trúc, tech stack), **Documents** (specs, ADR, API contracts, runbooks), **Business Rules** (ràng buộc nghiệp vụ, compliance) và **History** (quyết định cũ, các lần thất bại trước đó).
- **Cấu trúc 3 lớp của Coding Agent (Claude Code):** Gồm **Foundation Model** (suy luận, lập kế hoạch, tool-call), **Inner Harness** (vòng lặp agentic, thực thi công cụ, quyền, context compaction, subagents) và **Outer Harness** do đội ngũ tự xây dựng (`CLAUDE.md`, Skills, MCP, Hooks, Governance).
- **Bước tiến Benchmarks:** Khả năng tự giải quyết issue tăng từ 33,4% (Claude 3 Opus) lên 80,9% (Opus 4.5) và tiệm cận 95,0% trên SWE-bench Verified (được archive tháng 9/2026 để chuyển sang FrontierCode 2.0 và FrontierSWE v2).
- **6 thách thức của Agentic Software Engineering:** Gồm *Speed Gap* (nút thắt chuyển sang kiểm chứng), *Security Gap* (prompt injection), *Compliance Gap* (data residency), *Cost Gap* (chi phí token), *Comprehension Debt* (code chạy được nhưng không ai hiểu sâu) và *Intent Debt* (code không giải thích lý do thiết kế).

#### Session 2: 5 Tensions in AI-Led Software Engineering

- **Speed vs. Quality:** Code tạo ra nhanh không có ý nghĩa nếu sản phẩm liên tục phát sinh lỗi trên thực tế.
- **Autonomy vs. Control:** AI càng tự chủ thì khả năng quan sát của con người càng giảm (từ *AI gợi ý, người viết* đến *AI tự chạy*). Kịch bản 3 giờ sáng AI tự đẩy tính năng nhạy cảm về bảo mật mà không có người review đặt ra yêu cầu xác định rõ ranh giới kiểm soát.
- **Generation vs. Verification:** AI tạo ra mã nguồn không nên là bên duy nhất kiểm chứng mã nguồn đó.
- **Power vs. Safety:** Cần giới hạn quyền hạn của Agent để giảm thiểu các kết quả bất định.
- **Productivity vs. Learning:** Kỹ sư trưởng thành qua việc tự viết code, sửa bug và thấy tác động thực tế; khi AI làm thay phần việc junior, cần cách học mới để kỹ sư trẻ vẫn rèn được năng lực phán đoán (*Good judgment*).

#### Session 3: Software Factory - Concepts & Learnings

- **Chuyển thao tác thủ công thành hạ tầng:** Software Factory chuẩn hóa 4 thành phần: **Intake rules** (quy tắc chọn issue), **Workspaces** (môi trường dựng sẵn), **Verification** (kiểm chứng tự động trước khi con người xem) và **The engineer** (ra quyết định chịu trách nhiệm).
- **Kiểm chứng tự động trước khi con người review:** Khi hàng chục đến 100 AI Agent viết code song song, lớp **Auto verification** lọc các bản lỗi để AI tự sửa trước; con người chỉ tập trung review và duyệt các thay đổi đã vượt qua kiểm tra tự động.
- **Mô hình Software Factory tại DurrowJones (5 cổng kiểm duyệt G1-G5):** Quy trình đi qua `Interview -> Triage -> G1 (Product Owner chọn việc) -> Plan -> Tests Driven -> G2 (Architect duyệt plan & test) -> Build -> Review -> G3 (Developer duyệt PR) -> UAT -> G4 (Product Owner nghiệm thu) -> G5 (Release Manager duyệt go-live) -> Production`.
- **Cân chỉnh mức độ tự chủ:** Ứng dụng đặc thù ngành, nghiệp vụ phức tạp, rủi ro/tuân thủ cao và ngân sách đủ cần giữ nhiều cổng kiểm duyệt. Nguyên tắc chung: *"Bắt đầu với nhiều cổng hơn; chỉ gỡ bỏ một cổng khi đã thực sự tin tưởng vào kết quả."*

#### Session 4: The Next Generation of Engineers

- **Systems Thinking:** Hiểu cách model, dữ liệu, hạ tầng và nghiệp vụ tương tác trên production. Với ví dụ tính năng hoàn tiền (*Refund*), cần tính đủ tác động tới thanh toán, tồn kho, sổ cái (*Ledger*) và thông báo, ghi lại thành **ADR** (*"Hoàn tiền là bản ghi sổ cái mới, không sửa đè bản ghi cũ"*) và đưa vào `CLAUDE.md`.
- **Engineering Judgement:** Khả năng viết acceptance criteria rõ ràng, đọc báo cáo kiểm chứng và chủ động chặn các bản phát hành chưa đạt chuẩn.
- **System Ownership:** Chịu trách nhiệm về độ tin cậy khi vận hành; kịch bản 2 giờ sáng xử lý lỗi refund đòi hỏi hệ thống có đủ **As-built note**, **Decision log** và **Runbook** để tự giải thích ngay cả khi tác giả không có mặt.
- **Cách học mới cho kỹ sư trẻ:** Dịch chuyển từ gõ code nhanh hơn sang làm chủ quyết định: viết acceptance criteria, soạn ADR kèm lý do, đọc validation report, sở hữu runbook và duy trì **Knowledge Hub** (`CLAUDE.md`, `decisions.md`, `checklist.md`).

### Những Gì Học Được

#### Kiến Trúc Và Ngữ Cảnh Của Coding Agent

- Giá trị khác biệt của đội ngũ phát triển không nằm ở việc chỉ gọi model mà ở việc xây dựng **Outer Harness** (quy ước, ngữ cảnh, công cụ và chính sách quản trị).
- Thiếu ngữ cảnh và ghi chép quyết định sẽ nhanh chóng tạo ra **Comprehension Debt** và **Intent Debt**, gây rủi ro lớn khi bảo trì hệ thống.
- Mọi lựa chọn dùng AI đều có đánh đổi giữa tốc độ, chất lượng, mức độ tự chủ và an toàn; không có một công thức cố định cho mọi dự án.

#### Vận Hành Software Factory

- Kiểm chứng tự động là điều kiện bắt buộc để mở rộng số lượng AI Agent mà không làm quá tải khâu review của con người.
- Mô hình **5 cổng kiểm duyệt (G1-G5)** cho thấy con người vẫn giữ vai trò quyết định ở các mốc quan trọng về phạm vi, kiến trúc, chất lượng mã nguồn, nghiệm thu và phát hành.
- Nguyên tắc an toàn khi áp dụng AI vào quy trình là bắt đầu với nhiều lớp kiểm soát và chỉ nới lỏng khi kết quả đã ổn định.

#### Phát Triển Năng Lực Kỹ Sư Thế Hệ Mới

- Giá trị của kỹ sư đang chuyển từ *viết ra mã nguồn* sang *tạo ra kết quả hệ thống đáng tin cậy*.
- **Systems Thinking**, **Engineering Judgement** và **System Ownership** là ba kỹ năng quan trọng giúp kỹ sư làm chủ công cụ AI thay vì phụ thuộc thụ động.
- Duy trì **Knowledge Hub** (`CLAUDE.md`, `decisions.md`, `checklist.md`) giúp cả người mới lẫn AI Agent hiểu đúng bối cảnh dự án.

### Ứng Dụng Vào Công Việc

- Xây dựng và duy trì **Knowledge Hub** (`CLAUDE.md`, `decisions.md`, `checklist.md`) trong các kho mã nguồn dự án để chuẩn hóa quy ước và ghi lại lý do cho các quyết định kiến trúc (ADR).
- Kết hợp viết test trước (TDD) và kiểm tra tự động (lint, schema, unit test) trước bước review thủ công khi dùng Coding Agent hỗ trợ phát triển.
- Bổ sung đầy đủ *decision log* và *runbook* xử lý sự cố (như xử lý DLQ, throttling, cảnh báo chi phí) cho các hệ thống cloud/serverless đang thực hiện.
- Áp dụng nguyên tắc phân tách vai trò giữa bên tạo mã nguồn và bên kiểm chứng, đồng thời đặt rõ các cổng phê duyệt cho các thay đổi ảnh hưởng đến bảo mật và production.

### Trải nghiệm trong event

Tham gia buổi hội thảo **“The Software Factory”** do **AWS FCAJ** và **DurrowJones** tổ chức vào sáng Thứ Bảy (19/12/2026) tại văn phòng AWS Việt Nam mang lại góc nhìn rất thực tế và thẳng thắn về tương lai ngành kỹ thuật phần mềm.

#### Góc nhìn thực tế từ lãnh đạo và kỹ thuật
- Hai diễn giả **Anurag (Anu)** và **Nguyen Hoai Nhan** phân tích trực diện cả cơ hội lẫn rủi ro như *Comprehension Debt*, *Intent Debt* và cách DurrowJones vận hành 5 cổng kiểm duyệt cho khách hàng châu Âu.

#### Thảo luận tình huống sôi nổi
- Các kịch bản thực tế (3 giờ sáng AI tự ship tính năng bảo mật, 2 giờ sáng xử lý lỗi hoàn tiền) giúp người tham dự hình dung rõ ranh giới giữa tự động hóa và trách nhiệm làm chủ hệ thống của kỹ sư.

#### Một số hình ảnh khi tham gia sự kiện
![Ảnh check in event 3](/images/event3.jpg)

> Tổng thể, sự kiện giúp em hiểu rõ hơn về Agentic Software Engineering và xác định được các kỹ năng, thói quen cần rèn luyện trong giai đoạn tới.
