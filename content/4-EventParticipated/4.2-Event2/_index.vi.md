---
title: "Event 2"
date: 2026-09-29
weight: 2
chapter: false
pre: " <b> 4.2. </b> "
---

# Bài thu hoạch: AWS Cloud Day and AI

AWS Cloud Day and AI là sự kiện kéo dài cả ngày, nói về kiến trúc cloud, hiện đại hóa dữ liệu và Agentic AI qua những bài toán thật của doanh nghiệp. Bài thu hoạch này tóm lại cách tư duy kỹ thuật từ phần keynote và các phiên nổi bật, tập trung vào câu hỏi: cần những gì để một hệ thống có AI chạy ổn định, kiểm soát được và mang lại giá trị thật.

### Thông tin sự kiện

| Mục          | Thông tin                                         |
| ------------ | ------------------------------------------------- |
| Ngày tổ chức | 29/09/2026                                        |
| Thời gian    | 09:00–17:00 (UTC+7)                               |
| Địa điểm     | Tầng 26, Bitexco Financial Tower, TP. Hồ Chí Minh |
| Vai trò      | Người tham dự                                     |

### Mục tiêu sự kiện

- Hiểu vì sao đặc điểm của workload, tư duy hệ thống và năng lực vận hành phải đi cùng nhau.
- Thấy được nền tảng dữ liệu, kiến trúc agent và việc phát triển phần mềm có AI hỗ trợ ghép lại với nhau ra sao trong suốt vòng đời ứng dụng.
- Liên hệ các case doanh nghiệp với những quyết định về độ tin cậy, bảo mật, chi phí và trách nhiệm của con người.

### Diễn giả tiêu biểu

Danh sách diễn giả của phần keynote và 39 phiên trong chương trình, gom theo đơn vị.

| Đơn vị / Nhóm | Diễn giả và vai trò |
| --- | --- |
| Amazon / Keynote | **Dr. Werner Vogels** – Chief Technology Officer and Vice President, Amazon (Keynote) |
| AWS – Solutions Architects | **Phuc Nguyen**, **Diep Nguyen Hoang**, **Dzung Ha**, **Khoi Phan**, **Quan Phuong**, **Trung Nguyen**, **Thanh Dang**, **Taiki Dang**, **Hien** |
| AWS – Senior / Specialist Solutions Architects | **Thi Nguyen**, **Lai Trung Hieu**, **Huy Tran** – Senior Solutions Architect; **Trung Tri Nguyen** – Analytics Specialist Solutions Architect; **Toan Huynh** – Specialist Solutions Architect |
| AWS – Customer / Account Management | **Hung Hoang**, **Linh Pham** – Senior Customer Solutions Manager; **Luu Thuy Linh** – Account Manager; **Tan Huynh**, **Trung Nguyen** – Technical Account Manager |
| AWS Professional Services | **Thanh Nguyen** – Senior Delivery Consultant |
| VPBank | **Thai Hong Pham** – Head of Enterprise Data Architect; **Yen Trinh** – Application Platform Engineer |
| Techcom Securities (TCBS) | **Đoàn Thế Long** – Senior Manager, Software Engineering |
| Vietnam International Bank (VIB) | **Tuan Le** – Head of AI Center; **Hoang Nguyen** – AWS Cloud Engineer |
| TechX Corporation | **Ngô Mạnh Hà** – CEO |
| Techcom Life | **Pham Tan Anh Khoa** – Head of Technology Governance & Delivery; **Vu Quang Tam** – Project Manager, AI Initiatives |
| G-AsiaPacific Vietnam | **Vo Xuan Minh Tuan** – Senior Solutions Architect; **Phạm Thị Hồng Hạnh** – Cloud Consultant |
| FCAJ | **Phuong Nguyen Huu** – Cloud Engineering; **Bui Huy Hoang** – Data Engineer |
| VinUni | **Nguyen Duc Manh** – AI Researcher |
| Canon Vietnam | **Dinh Ngoc Hieu** – System Administrator |
| SoftwareOne Việt Nam | **Nguyen Huu Toan** – Solution Architect |
| eCloudvalley | **Vu Gia Khanh** – Solution Architect Lead |
| Cloud Kinetics | **Dung Luong Tien** – Cloud Engineer |
| Katalon | **Vu Bui** – Technical Director |
| NTQ Solution | **Phạm Minh Quang** – DevOps Engineer |
| Renova Cloud | **Nguyễn Thái Bình** – Head of DevOps |
| Datadog | **Bang Truong** – Sales Engineer |
| Vingroup | **Kha Văn** – Cloud Infrastructure Security Specialist |
| GoTymeX | **Nguyễn Trung Trực** – Senior Platform Engineer; **Huỳnh Văn Toán** – Platform Lead |

### Keynote: Tư duy hệ thống và hình mẫu Renaissance Developer

#### 1. Chọn kiến trúc dựa trên cách hệ thống thực sự được dùng

- Câu chuyện về một sự cố cơ sở dữ liệu lớn ở Amazon cho thấy không thể dùng một công nghệ cho mọi kiểu truy cập. Tra cứu key-value đơn giản và nghiệp vụ cần quan hệ dữ liệu là hai nhu cầu khác nhau, và chính việc phân tích chúng đã góp phần định hình Dynamo.
- Điều rút ra là chọn nơi lưu dữ liệu theo kiểu truy vấn, yêu cầu nhất quán, quy mô và cách hệ thống phản ứng khi gặp lỗi.

#### 2. Thiết kế và đo lường như thể sự cố chắc chắn sẽ xảy ra

- Tail latency cho thấy những request chậm mà số trung bình hay trung vị dễ che mất. P99.9 là mức độ trễ bao phủ khoảng 99,9% request đo được, không phải tỷ lệ sẵn sàng của dịch vụ.
- Cô lập lỗi, thử failover, có quy trình khôi phục và diễn tập GameDay là cách biến lời hứa "hệ thống chịu lỗi tốt" thành thứ kiểm chứng được. Sẵn sàng vận hành còn nghĩa là hiểu các thành phần phụ thuộc sẽ phản ứng thế nào khi có chuyện.

#### 3. Phát triển bản thân, không chỉ dừng ở việc sinh code

- Renaissance Developer là người vừa tò mò, vừa có tư duy hệ thống, dám nhận trách nhiệm, có kiến thức hình chữ T và giao tiếp tốt. Dù AI giúp làm nhanh hơn, mình vẫn phải hiểu mục tiêu nghiệp vụ và giải thích được vì sao chọn kiến trúc này mà không chọn cái khác.
- Code do AI viết vẫn phải kiểm tra lại về tính đúng, bảo mật và các trường hợp biên. Người kỹ sư là người chịu trách nhiệm khi đưa thay đổi lên production, nên phải nhìn được ảnh hưởng trên toàn hệ thống.

### Nội dung nổi bật

#### 1. Nền tảng dữ liệu sẵn sàng cho AI và phân tích

- Case VPBank kể về việc gom hơn 600 TB từ nhiều kho dữ liệu cũ lên nền tảng phân tích Redshift, kết hợp lakehouse và chia sẻ dữ liệu giữa các team. Cái khó là cho nhiều team cùng phân tích nhưng vẫn kiểm soát được việc sao chép dữ liệu, hiệu năng và quản trị.
- Các phiên khác nói về Amazon S3, Apache Iceberg, open catalog và quản trị thống nhất. Dữ liệu có mới không, đến từ đâu, chất lượng thế nào và ai được truy cập sẽ quyết định agent có nên dựa vào nó để trả lời hay hành động hay không.

#### 2. Phát triển phần mềm với AI và kiểm chứng chất lượng độc lập

- TCBS chia sẻ việc dùng Kiro và AI-DLC, giúp giảm 26% thời gian phát triển trong dự án của họ. Ý chính là đưa AI vào cả khâu yêu cầu, thiết kế, kiểm thử, tài liệu và bàn giao, chứ không chỉ đo bằng số dòng code AI viết ra.
- Spec-driven development giúp yêu cầu và tiêu chí nghiệm thu rõ ràng hơn. Ví dụ của Katalon nhấn mạnh phải kiểm tra độc lập với phần AI làm, và lưu lại bằng chứng kiểm tra cùng các quyết định để sau này còn truy vết được.

#### 3. Kiến trúc agent, framework và dịch vụ vận hành

- Các phiên về agent harness, Strands, LangGraph và Bedrock AgentCore phân tích chuyện điều phối, gọi công cụ, lưu trạng thái, bộ nhớ và quan sát hệ thống. Framework lo phần luồng xử lý, còn dịch vụ vận hành được quản lý lo những phần khác của hệ thống.
- Vòng lặp ReAct, công cụ MCP, truy xuất tri thức và chia việc cho nhiều agent giúp nối suy luận với hành động và ngữ cảnh bên ngoài. Nhưng thêm agent hay thêm công cụ cũng có cái giá về phối hợp và độ trễ, nên chỉ thêm khi nhiệm vụ thật sự cần.
- MCP và Knowledge Server trên codebase cung cấp thêm hướng dẫn của AWS và đồ thị phụ thuộc cho trợ lý lập trình, giúp biết một thay đổi sẽ ảnh hưởng tới đâu.

#### 4. GitOps, Platform Engineering và hiện đại hóa

- Ví dụ của Vinamilk kết hợp AI hỗ trợ hạ tầng với GitOps, EKS, Argo CD, bước duyệt của con người và quyền truy cập tạm thời. Các phiên IaC dùng pull request để review mã Terraform/OpenTofu được sinh ra và xử lý tình trạng cấu hình bị lệch.
- Case chuyển ứng dụng NestJS/Angular từ EC2/PM2 sang EKS với FluxCD cho thấy Git là nơi giữ cấu hình chuẩn, muốn rollback chỉ cần revert. IDP trên EKS dùng Backstage, Crossplane, Terragrunt để chuẩn hóa việc cấp tài nguyên cho nhiều account, giảm cảnh "mở ticket rồi chờ".
- Các phiên về EKS Hybrid Nodes và AWS Transform nói tới container hóa, hiện đại hóa SQL Server/.NET và chia migration thành từng đợt; dù vậy vẫn phải kiểm tra phụ thuộc, tính tương thích và kế hoạch chuyển đổi.

#### 5. Bảo mật, danh tính cho workload và quyền tự chủ có kiểm soát

- Các phiên về workload identity nối IAM, STS, phiên ngắn hạn và ngữ cảnh danh tính với nguyên tắc quyền tối thiểu giữa các dịch vụ và account. Bỏ được static key mới chỉ là một phần; quan trọng là xác định rõ workload nào được làm gì.
- Phòng thủ nhiều lớp và quản trị là sự kết hợp giữa bảo vệ dữ liệu, đánh giá, chính sách và sự phê duyệt của con người. Quyền của agent chỉ nên mở rộng khi đã có bằng chứng kiểm chứng, đúng thẩm quyền nghiệp vụ và có người chịu trách nhiệm rõ ràng.
- Landing Zone cho DevOps Agent đặt ra vấn đề quyền đọc hạ tầng, tuân thủ và chi phí ẩn. AWS Security Agent thêm phần review bảo mật theo yêu cầu riêng của tổ chức và pentest ứng dụng khi cần.

#### 6. Kiểm soát chi phí và quan sát hệ thống GenAI

- Các phiên về chi phí Bedrock và chọn model nói tới prompt quá dài, agent lặp vòng, lưu lượng tăng đột ngột và việc chọn model theo độ khó của việc. Theo dõi mức dùng phải đi kèm giới hạn và "nút tắt khẩn cấp" gần thời gian thực; model mạnh nhất chưa chắc đã hợp nhất cho mọi request.
- Phần monitoring thêm các chỉ số về chi phí, an toàn và chất lượng câu trả lời bên cạnh latency, errors, traffic, saturation. Phiên về phân tầng lưu trữ S3 cũng nêu đánh đổi tương tự: lớp rẻ hơn vẫn phải đáp ứng tốc độ lấy dữ liệu, tần suất truy cập và yêu cầu khôi phục.

#### 7. Ứng dụng nghiệp vụ và vận hành dựa trên bằng chứng

- TechcomLife là ví dụ bảo hiểm cloud-native. Amazon Quick Suite và Enterprise Knowledge Hub nối dữ liệu rời rạc với hành động có kiểm soát; workshop Quick hướng dẫn tạo agent, knowledge base, prompt, skills và nghiên cứu chuyên sâu.
- Phát hiện gian lận kết hợp Iceberg/Athena, đồ thị Neptune, XGBoost và GraphRAG để lần ra các liên kết đáng ngờ. Mảng sản xuất nối dữ liệu SCADA, Historian, MES thành Industrial Data Fabric để phân tích có ngữ cảnh.
- Quy trình điều tra sự cố của GoTymeX dùng AWS DevOps Agent để liên kết APM trace, metric của Datadog và tín hiệu hạ tầng giữa các service, account; còn Xora của TechX nối ngữ cảnh sự cố với việc khôi phục do con người kiểm soát và xác minh kết quả. Một giả thuyết nghe hợp lý vẫn cần bằng chứng và kiểm tra lại sau khi khôi phục.

### Bài học rút ra

- **Bắt đầu từ workload:** Hiểu rõ kiểu truy cập, chất lượng mong muốn và ràng buộc nghiệp vụ trước khi chọn database, model hay kiến trúc agent.
- **Kỹ sư vẫn phải làm chủ:** Xem lại yêu cầu, thay đổi được đề xuất, bằng chứng kiểm thử và phương án rollback, kể cả khi AI làm phần lớn công việc.
- **Sẵn sàng production là chuyện của cả hệ thống:** Quản trị dữ liệu, danh tính, khả năng chịu lỗi, quan sát và kiểm soát chi phí phải đi cùng nhau.
- **Đo bằng kết quả nghiệp vụ:** Nhìn vào số việc hoàn thành, khả năng khôi phục, chất lượng bàn giao và chi phí cho mỗi kết quả có ích, chứ không chỉ tốc độ viết code.

### Cảm nhận

Lần đầu đi một sự kiện cả ngày với quy mô lớn như AWS Cloud Day nên em vừa thấy choáng ngợp vừa rất háo hức. Ấn tượng nhất với em là phần keynote của Dr. Werner Vogels, nhất là câu chuyện về sự cố cơ sở dữ liệu ở Amazon. Nó giúp em hiểu chọn công nghệ phải xuất phát từ cách hệ thống được dùng thật, chứ không phải lấy một thứ áp cho mọi bài toán. Các phiên của doanh nghiệp như VPBank hay TCBS cho em thấy họ đưa AI vào vận hành thật sự ra sao, với rất nhiều yêu cầu về bảo mật, độ tin cậy và chi phí mà trước đây em chưa từng nghĩ tới. Em cảm ơn các anh chị diễn giả đã chia sẻ; sau buổi này em nhìn Cloud và AI rộng hơn và có thêm động lực để học tiếp.

---

![Check-in tại sự kiện](/images/4-EventParticipated/4.2-Event2/check-in.png)

_Check-in tại sự kiện_
