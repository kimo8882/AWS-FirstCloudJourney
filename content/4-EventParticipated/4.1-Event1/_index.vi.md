---
title: "Event 1"
date: 2026-09-26
weight: 1
chapter: false
pre: " <b> 4.1. </b> "
---

# Bài thu hoạch: The Thinking Behind Building the Bot

Buổi talkshow **The Thinking Behind Building the Bot** là chương trình do **CMC Global và VietAWS** cùng tổ chức. Nội dung xoay quanh cách suy nghĩ khi xây dựng một AI Agent: bắt đầu từ bài toán lập trình, đi tới ứng dụng trong doanh nghiệp và câu hỏi nên để con bot tự quyết đến mức nào.

### Thông tin sự kiện

| Mục            | Thông tin                                                                      |
| -------------- | ------------------------------------------------------------------------------ |
| Ngày tổ chức   | Thứ Bảy, 26/09/2026                                                            |
| Thời gian      | 09:00–12:00 (UTC+7)                                                            |
| Địa điểm       | Tầng 26, Bitexco Financial Tower, 2 Hải Triều, phường Sài Gòn, TP. Hồ Chí Minh |
| Đơn vị tổ chức | CMC Global × VietAWS                                                           |
| Vai trò        | Người tham dự                                                                  |

### Mục tiêu sự kiện

- Hiểu được AI Agent khác chatbot ở chỗ nào: không chỉ trả lời mà còn biết chọn công cụ và làm từng bước để đạt mục tiêu.
- Thấy được agent có thể giúp hai team business và dev làm việc ở hai múi giờ khác nhau: giữ ngữ cảnh ticket, ghi lại tiến độ, báo vấn đề và chỉ tự làm trong giới hạn cho phép.
- Làm quen với AI Agent Challenge và nghe chia sẻ về kỹ năng Cloud & AI, dự án thực tế và con đường nghề nghiệp.

### Diễn giả tiêu biểu

- **Bùi Nhật Trường** – Technical Leader, CMC Global.
- **Nguyễn Gia Hưng** – Head of Solutions Architect, AWS.

### Điểm nhấn chính

#### 1. Lịch trình buổi sự kiện

| Thời gian (UTC+7) | Hoạt động                                 | Nội dung                                                                         |
| ----------------- | ----------------------------------------- | -------------------------------------------------------------------------------- |
| 09:00–09:30       | Buildathon Kickoff                        | Giới thiệu thử thách, mục tiêu, cách chấm điểm và tổng quan về AWS Cloud, GenAI. |
| 09:30–09:45       | Ice-breaking                              | Làm quen và chuẩn bị làm việc nhóm.                                              |
| 09:45–10:30       | Talkshow: Building a Career in Cloud & AI | Góc nhìn về ngành, dự án thực tế và cơ hội việc làm.                             |
| 10:30–10:45       | Q&A                                       | Hỏi đáp về AWS, GenAI, nghề nghiệp, chứng chỉ và thử thách.                      |
| 10:45–11:15       | AI Agent Challenge                        | Prompt engineering, RAG, knowledge base và các khái niệm về agent.               |
| 11:15–11:20       | Closing Remarks                           | Tổng kết, giới thiệu tài liệu học và hoạt động cộng đồng.                        |

#### 2. Tư duy đằng sau một con agent

Phần chính của buổi nói về việc một AI Agent hiểu ngữ cảnh, dùng bộ nhớ, tự chọn bước tiếp theo và hỗ trợ developer giống như một người đồng đội. Từ đó, câu hỏi được đặt ra là việc gì nên giao cho agent, và hệ thống được phép tự quyết tới đâu.

Các anh chị chia sẻ từ nhiều góc: phát triển phần mềm, ứng dụng trong doanh nghiệp và thử thách tìm hiểu cách bot vận hành. Ngoài phần kỹ thuật, buổi còn có hoạt động gặp gỡ doanh nghiệp, trao đổi và phỏng vấn.

#### 3. Demo: business và dev làm việc khác múi giờ, kèm QA

- Tình huống demo là team business và team dev ở hai múi giờ khác nhau. Lúc dev đã hết giờ làm, business vẫn gửi ticket, và AI Agent là bên nhận xử lý.
- Agent làm yêu cầu, ghi chú lại việc đã làm và vấn đề phát sinh, rồi báo cho dev để sáng hôm sau dev vào xem lại. Qua đó thấy rõ agent giúp các team làm việc không cần trực cùng lúc mà vẫn không mất ngữ cảnh.

### Kết luận và bài học rút ra

#### 1. Đặt mục tiêu rõ và thiết kế vòng lặp xử lý

- Cần nói rõ nhiệm vụ là gì, thế nào là xong, agent được dùng công cụ nào và khi nào thì dừng. Với agent dùng LLM, model chỉ đề xuất bước tiếp theo; phần code của ứng dụng mới là nơi gọi công cụ được phép rồi đưa kết quả quay lại cho model. Có thể xem thêm [cách AWS mô tả cơ chế điều phối agent](https://docs.aws.amazon.com/bedrock/latest/userguide/agents-how.html).
- Từ demo ticket, em thấy ghi chú tiến độ nên tách rõ: việc nào xong rồi, chỗ nào đang vướng và dev cần làm gì tiếp. Với việc liên quan tới QA, báo "đã xong" phải đi kèm kết quả kiểm tra, hoặc ghi rõ phần nào còn cần xác nhận.

#### 2. Ngữ cảnh, bộ nhớ và RAG là ba thứ khác nhau

- Lịch sử hội thoại giữ ngữ cảnh trong lúc đang trao đổi; bộ nhớ thì cần cách lưu và lấy lại thông tin rõ ràng. RAG là đi tìm tài liệu liên quan để làm căn cứ trả lời, không giống với việc nhớ người dùng đã yêu cầu gì trước đó. Tham khảo [AgentCore Memory](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/memory.html) và [Bedrock Knowledge Bases](https://docs.aws.amazon.com/bedrock/latest/userguide/knowledge-base.html).
- Khi bàn giao qua múi giờ, dev cần thấy yêu cầu gốc, những gì agent đã làm và câu hỏi còn bỏ ngỏ. Lưu trạng thái ticket là một việc, tra cứu tài liệu là một việc khác; nguồn tài liệu tốt hay không và ai được xem vẫn phải kiểm tra riêng.

#### 3. Cho agent quyền tương xứng với rủi ro

- Chỉ cấp những công cụ cần thiết và luôn kiểm tra tham số. Thao tác nào đụng tới dữ liệu hay hệ thống quan trọng thì phải có bước duyệt và cách khôi phục; model quyết định không thay được việc phân quyền. AWS có [cơ chế xác nhận trước khi agent hành động](https://docs.aws.amazon.com/bedrock/latest/userguide/agents-userconfirmation.html) là một ví dụ.
- Theo dõi tỷ lệ hoàn thành, các trường hợp lỗi, độ trễ và chi phí; khi agent làm khác dự kiến thì xem lại trace. Có những bước kiểm tra này thì một bản demo đẹp mới có thể trở thành ứng dụng chạy được lâu dài. Tham khảo [AgentCore Observability](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/observability.html).

### Cảm nhận

Đây là sự kiện đầu tiên em đi trong kỳ thực tập nên lúc đầu khá hồi hộp, nhưng càng nghe càng thấy vui và hào hứng. Phần làm em nhớ nhất là demo hai team làm việc khác múi giờ: lần đầu em thấy một AI Agent tự nhận ticket, ghi chú rồi báo lại cho dev y như một thành viên trong nhóm. Phần talkshow về nghề Cloud & AI và phần hỏi đáp cũng giúp em biết mình nên học thêm những kỹ năng gì. Em cảm ơn các anh chị bên CMC Global và VietAWS đã dành thời gian chia sẻ, nhờ buổi này mà em bớt bỡ ngỡ hơn khi bắt đầu tìm hiểu AI Agent và AWS.

### Nguồn tham khảo

- [Chương trình và poster sự kiện](https://luma.com/8fe9vvps)
- [CMC Global Careers: bài recap sự kiện](https://vn.linkedin.com/company/cmc-global-careers)
- [AWS: AI Agent là gì](https://aws.amazon.com/what-is/ai-agents/)
- [AWS: AgentCore Memory](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/memory.html)
- [AWS: Amazon Bedrock Knowledge Bases](https://docs.aws.amazon.com/bedrock/latest/userguide/knowledge-base.html)
- [AWS: xác nhận trước khi agent hành động](https://docs.aws.amazon.com/bedrock/latest/userguide/agents-userconfirmation.html)
- [AWS: AgentCore Observability](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/observability.html)

---

![Check-in tại sự kiện](/images/4-EventParticipated/4.1-Event1/check-in.png)

_Check-in tại sự kiện_
