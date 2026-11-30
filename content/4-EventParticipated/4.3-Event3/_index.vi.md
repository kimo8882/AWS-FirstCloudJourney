---
title: "Event 3"
date: 2026-10-24
weight: 3
chapter: false
pre: " <b> 4.3. </b> "
---

# Bài thu hoạch: Buổi MEET UP tháng 10

### Thông tin sự kiện

| Mục          | Thông tin                                         |
| ------------ | ------------------------------------------------- |
| Ngày tổ chức | 24/10/2026                                        |
| Thời gian    | 09:00–12:00 (UTC+7)                               |
| Địa điểm     | Tầng 26, Bitexco Financial Tower, TP. Hồ Chí Minh |
| Vai trò      | Người tham dự                                     |

### Mục tiêu

Tìm hiểu về AI agent, cách chia sẻ tài nguyên giữa nhiều account và cách kiểm tra bảo mật trên AWS.

### Diễn giả tiêu biểu

- **Kiệt Trần** – AI Engineer, Revve AI.
- **Long Huỳnh** – DevSecOps, Styl Solution.
- **Thịnh Nguyễn** – Styl Solution.
- **Xuân An** – Leader AWS Student Builder Group HCMUTE.
- **Khoa Kiều** – Tech Lead ACB.
- **Nghi Danh** – AWS Community Builder.

### Nội dung chính

#### Session 1: Hear, Think, Speak – Voice AI nói tiếng Việt

- Bản demo cho AI gọi điện phỏng vấn một ứng viên Cloud Engineer bằng tiếng Việt trong khoảng 3 phút, xong thì tự xuất transcript, bản tóm tắt và điểm đánh giá.
- Cuộc gọi đi theo trình tự: chào hỏi → hỏi kinh nghiệm → hai câu hỏi kỹ thuật → ứng viên đặt câu hỏi → chào kết thúc.
- Chuỗi xử lý STT → LLM → TTS phải nghe hiểu tốt tiếng Việt, xử lý được lúc người nói chen ngang, giữ độ trễ thấp và kiểm tra nội dung trước khi đọc thành tiếng.

#### Session 2: AWS Resource Access Manager

- Cho phép nhiều account dùng chung subnet, Transit Gateway và Resolver rules thay vì mỗi account tự dựng một bộ hạ tầng.
- Account sở hữu vẫn quản lý tài nguyên; quyền sử dụng được kiểm soát bằng RAM permissions, IAM và SCP.
- Rất hợp với doanh nghiệp có nhiều team, nhiều account và muốn quản lý mạng ở một chỗ.

#### Session 3: AWS Continuum / Security Agent

- Agent review thiết kế, mã Terraform và PR/MR trên GitHub/GitLab, để lại bình luận ngay dòng có lỗi và đề xuất cách sửa.
- Có thể pentest môi trường SIT/UAT bằng tài khoản thử, dò chuỗi lỗ hổng nối nhau rồi trả về attack graph kèm bằng chứng. Sửa xong thì phải chạy kiểm tra lại.
- Khi chạy cần để ý luồng đăng nhập, ngữ cảnh nghiệp vụ và số task-hours tiêu tốn.

#### Session 4: Amazon Bedrock AgentCore

- Runtime chạy agent trong MicroVM tách riêng cho từng session, có quản lý phiên bản và endpoint riêng cho DEV/PROD.
- Memory lưu lịch sử trao đổi ngắn hạn (STM) và tự rút ra thông tin dài hạn (LTM) ở chế độ nền để dùng lại ở các lần sau.
- Có các strategy: Summary (tóm tắt), User Preferences (sở thích người dùng), Semantic (kiến thức) và Episodic (cách đã xử lý một nhiệm vụ).

#### Session 5: Kiro Crew

- Agent giúp review code và theo dõi hệ thống suốt ngày đêm. Demo cho agent thu thập dữ liệu tuyển dụng rồi vẽ biểu đồ dạng Artifacts ngay trong khung chat.
- Auto Compact rút gọn context; Break down context cho biết từng phần đang ăn bao nhiêu token. Memory cũ nên được dọn để không tốn thêm.
- Phải giới hạn quyền để agent không tự xóa hạ tầng hay vô tình làm lộ secret, credential.

### Bài học rút ra

- **Voice AI không chỉ cần model giỏi:** cả chuỗi STT → LLM → TTS phải xử lý tốt tiếng Việt, chuyện chen ngang và độ trễ, đồng thời kiểm tra nội dung trước khi phát ra.
- **Dùng chung hạ tầng nhưng phải kiểm soát:** AWS RAM giúp nhiều account dùng chung subnet, Transit Gateway mà không phải tạo lại, nhưng quyền vẫn phải quản lý chặt bằng RAM permissions, IAM và SCP.
- **Bảo mật nên đi song song với phát triển:** review code, PR và pentest sớm ở SIT/UAT; sửa lỗi xong phải kiểm tra lại chứ không coi như đã xong.
- **Quản lý tốt context và memory:** tách bộ nhớ ngắn hạn và dài hạn, rút gọn context, dọn memory cũ để agent nhớ đúng thứ cần nhớ và không phí token.
- **Giới hạn quyền của agent:** chỉ cấp đúng quyền cần dùng, kiểm tra kết quả đầu ra và không để agent tự ý xóa hạ tầng hay làm lộ secret, credential.

### Cảm nhận

Em thấy buổi MEET UP lần này rất thú vị vì nội dung trải rộng từ AI, mạng cho tới bảo mật, giúp em thấy được nhiều mảng khác nhau của AWS. Em bất ngờ nhất với demo AI phỏng vấn bằng tiếng Việt, không nghĩ AI lại nói chuyện tự nhiên và chấm điểm ứng viên được như vậy. Phần em thích nhất là Q&A của Kiro Crew, vì các anh chị nói thẳng vào những chuyện rất thực tế như token, memory và quyền của agent, đúng những gì em đang thắc mắc khi làm tính năng AI cho dự án của nhóm. Sau buổi này em hiểu ra làm agent không chỉ là cho nó chạy được, mà còn phải tính tới chi phí và an toàn. Em cảm ơn các anh chị diễn giả đã dành thời gian chia sẻ những kiến thức hữu ích này.

---

![Check-in tại sự kiện](/images/4-EventParticipated/4.3-Event3/check-in.png)

_Check-in tại sự kiện_
