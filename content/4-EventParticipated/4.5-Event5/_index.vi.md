---
title: "Event 5"
date: 2026-11-14
weight: 5
chapter: false
pre: " <b> 4.5. </b> "
---

# Bài thu hoạch: Buổi MEET UP tháng 11

### Thông tin sự kiện

| Mục          | Thông tin                                         |
| ------------ | ------------------------------------------------- |
| Ngày tổ chức | 14/11/2026                                        |
| Thời gian    | 09:00–12:00 (UTC+7)                               |
| Địa điểm     | Tầng 26, Bitexco Financial Tower, TP. Hồ Chí Minh |
| Vai trò      | Người tham dự                                     |

### Mục tiêu

Tìm hiểu cần chuẩn bị những gì để một prototype AI có thể lên production, và Amazon Bedrock AgentCore giúp chạy agent an toàn, dễ mở rộng ra sao.

### Diễn giả tiêu biểu

- **Trần Phương Huyền** – AI Engineer Fresher, FPT Software.
- **Nguyễn Lâm Anh** – AI Engineer, FCAJ.
- **Huỳnh An Khương** – AI Engineer, FPT Software.
- **Nguyễn Quốc Bảo** – Cloud Engineer, AWS First Cloud AI Journey.
- **Khang Dương** – FCAJ member.

### Nội dung chính

#### Session 1: From Prototype to Production – Đưa AI doanh nghiệp lên cloud an toàn, ổn định và mở rộng được (Khang Dương)

- Cả bài được kể qua hình ảnh nhà hàng: prototype giống căn bếp ở nhà, AI trong doanh nghiệp giống cả chuỗi nhà hàng, còn cloud là bếp trung tâm.
- AI làm ở trường lớp chỉ cần đúng trên một bộ dữ liệu sạch, cố định; còn AI trong doanh nghiệp phải tạo ra giá trị kinh doanh với dữ liệu thật, thay đổi liên tục, phục vụ hàng triệu người dùng suốt 24/7.
- Một hệ thống AI thật cần nhiều hơn một model: có data pipeline, có giám sát và đứng vững trên bốn trụ cột: bảo mật (KMS, IAM, Guardrails), mở rộng linh hoạt (Lambda, Auto Scaling, Load Balancer), ổn định (health check, retry, failover, alarm) và chi phí (trả theo mức dùng, chọn đúng cấu hình, caching).
- Dùng AI cho khéo: để model lớn điều phối, giao việc đơn giản cho model nhỏ và rẻ, và cache lại những câu hỏi lặp đi lặp lại.

#### Session 2: Thách thức của doanh nghiệp và Amazon Bedrock AgentCore (Nguyễn Lâm Anh)

- Prototype khó lên production vì team nào cũng tự dựng lại cùng một bộ hạ tầng cho agent; câu chuyện của Duolingo cho thấy một nền tảng agent dùng chung đáng giá thế nào.
- Strands Agents SDK dùng để xây agent ngay trong ứng dụng (model + công cụ, ví dụ công cụ tra đơn hàng); AgentCore Runtime lo phần chạy agent với compute được quản lý, mỗi session tách biệt và tự mở rộng.
- AgentCore gánh phần runtime, còn team vẫn phải tự lo business rules, dữ liệu, công cụ và kiểm thử.
- Bức tranh AgentCore gồm: Runtime, Identity, Gateway, Memory và Observability.

#### Session 3: From Prototype to Production – Những case study thực tế (Trần Phương Huyền)

- Ba thách thức lớn khi đưa agent lên production: bảo mật và mở rộng, tích hợp và ngữ cảnh, quan sát và đánh giá.
- Cox Automotive chuẩn hóa nền tảng bằng AgentCore (Runtime, Identity, Guardrails, Memory, Observability): đưa 17 giải pháp agent lên production từ 57 ý tưởng, rút thời gian ước tính sửa chữa đội xe từ 8–48 giờ xuống còn khoảng 30 phút.
- Mobileye chọn thiết kế hybrid: ticket vẫn nằm on-premises, còn agent hỗ trợ chạy trên cloud và lấy dữ liệu trực tiếp qua MCP, tự động xử lý được 66% ticket với tỷ lệ thành công 98%.
- Agent sai thì không báo lỗi như code bình thường, nên phải trace và chấm điểm từng lần chạy (kiểm tra bằng code, LLM-as-a-judge, red teaming), và đặt mục tiêu trước khi bắt tay vào làm.

#### Session 4: The Core of Agent – Các thành phần bên trong AgentCore (Nguyễn Quốc Bảo & Huỳnh An Khương)

- **Identity:** inbound auth kiểm tra người dùng nào đang gọi agent, outbound auth kiểm tra agent được truy cập tài nguyên thay mặt người dùng hay không; Workload Access Token mang theo cả danh tính agent lẫn người dùng.
- **Gateway:** biến API và công cụ sẵn có thành MCP tool, hỗ trợ tìm công cụ, phân quyền chi tiết và kết nối riêng tư, nên agent không phải tích hợp từng công cụ một.
- **Memory:** bộ nhớ ngắn hạn lưu nguyên các lượt trao đổi; bộ nhớ dài hạn rút ra sở thích, bản tóm tắt và các tình huống đã gặp rồi lưu vào vector store, chia theo namespace và được mã hóa.
- **Observability:** trace chuẩn OpenTelemetry cho token, lần gọi công cụ và lần gọi LLM, tích hợp với CloudWatch.
- Áp vào ứng dụng thật: các mô hình multi-agent với Strands (routing, sequential, parallel, evaluator–optimizer), vòng lặp ReAct, RAG, bước duyệt có con người tham gia và Langfuse để trace.

### Bài học rút ra

- Demo chạy được mới chỉ là khởi đầu; bảo mật, khả năng mở rộng, độ ổn định và chi phí phải được tính ngay từ ngày đầu.
- Agent chỉ thật sự hữu ích khi kết nối được với hệ thống và dữ liệu thật, đi kèm phân quyền rõ ràng cho những gì nó được phép đụng tới.
- Phải ghi log và đánh giá mọi lần agent chạy, đặt mục tiêu trước khi làm, vì agent có thể sai mà không hề báo lỗi.

### Cảm nhận

Em thấy rất vui và trân trọng khi các anh chị dành thời gian, công sức để chia sẻ những kiến thức bổ ích cho chặng đường sau này. Nhờ được nghe trước, nếu có dịp làm việc ở các tập đoàn, doanh nghiệp và bắt tay vào những dự án lớn, em sẽ đỡ bỡ ngỡ hơn nhiều. Khối kiến thức lần này vừa đồ sộ vừa mới mẻ, nhưng rất cuốn và giải đáp được nhiều thắc mắc của một người mới chập chững làm quen với Cloud và AWS như em.

---

![Check-in tại sự kiện](/images/4-EventParticipated/4.5-Event5/check-in.webp)

_Check-in tại sự kiện_
