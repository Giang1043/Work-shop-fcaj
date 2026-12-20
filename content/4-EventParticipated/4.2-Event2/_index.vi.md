---
title: "Event 2"
date: 2026-11-14
weight: 2
chapter: false
pre: " <b> 4.2. </b> "
---

# First Cloud AI Journey meetup (14/11/2026)

Buổi thứ hai cũng diễn ra vào sáng thứ Bảy, từ 9 giờ đến 12 giờ, ở tầng 26 tòa nhà Bitexco. Khác với lần trước, 3 phần của buổi này nối tiếp nhau và cùng trả lời một câu hỏi: làm sao đưa một bản AI thử nghiệm lên chạy thật trong doanh nghiệp. Em đi với vai trò người tham dự.

### Diễn giả

- Khang Duong, thành viên FCAJ (phần 1)
- Phương Huyền, từng OJT tại FCAJ (phần 2)
- Lâm Anh, AI Engineer (phần 2)
- Một diễn giả nữa ở phần 2 mà em không nhớ tên
- Khuong Huynh và Bao Nguyen (phần 3)

### Nội dung các phần trình bày

#### 1. From Prototype to Production: Secure, Reliable, Scalable Enterprise AI on the Cloud

Khang Duong so sánh AI trong học tập với bếp ở nhà, còn AI trong doanh nghiệp là một chuỗi nhà hàng. Cách ví này rất dễ hình dung. Nấu ở nhà thì ít người ăn, nguyên liệu sạch, chỉ cần ngon. Mở chuỗi nhà hàng thì model chỉ là công thức nấu ăn, còn phải lo đủ thứ khác để ngày nào cũng phục vụ được khách. Khẩu vị của khách cũng đổi dần, giữ mãi công thức cũ thì không còn hợp. Trong AI, chuyện đó gọi là data drift.

Những thứ phải lo được gom lại thành bảo mật, khả năng mở rộng, độ tin cậy và chi phí. Về bảo mật, dữ liệu được mã hóa bằng KMS, IAM chỉ cấp quyền vừa đủ, giống như thu ngân thì chỉ mở két tiền, còn Guardrails chặn những kiểu tấn công riêng của AI như prompt injection. Giờ cao điểm khách đông thì có Auto Scaling và load balancer. Một cái lò hỏng thì phải có lò khác thay ngay. Cam kết chạy ổn định 99,9% nghe rất cao, nhưng tính ra hệ thống vẫn được phép ngừng khoảng 8,8 giờ mỗi năm.

Tiền thì phần lớn tốn ở inference, tức là mỗi lần model trả lời. Lời khuyên là dùng model lớn làm bếp trưởng để chia việc, món nào đơn giản thì giao cho model nhỏ và rẻ hơn. Nhưng việc đã nhỏ sẵn mà còn chia cho nhiều agent thì lại tốn hơn để một agent làm.

![Model lớn làm bếp trưởng, các model nhỏ và rẻ lo từng món](/images/4-Event/event2-use-ai-wisely.jpg)

*Model lớn làm bếp trưởng, các model nhỏ và rẻ lo từng món*

Trên AWS, Amazon Bedrock có sẵn model để dùng, còn AgentCore được ví như người quản lý nhà hàng.

#### 2. Đưa AI Agent lên quy mô doanh nghiệp với Amazon Bedrock AgentCore

##### Cox Automotive và Mobileye

Phương Huyền mở đầu phần này bằng chuyện của hai công ty.

Cox Automotive có hơn 29.000 nhân viên và nhiều thương hiệu xe như Autotrader, Kelley Blue Book. Agent của họ phải đọc dữ liệu nhạy cảm của nhiều thương hiệu cùng lúc, trong khi công ty chưa có môi trường chung để chạy agent. [AWS cho biết](https://aws.amazon.com/solutions/case-studies/cox-auto-case-study) sau khi chuyển sang AgentCore Runtime, họ đưa một giải pháp lên production trong vài ngày, trước đó mất vài tháng. Đến nay đã có 17 giải pháp chạy thật.

Mobileye làm công nghệ cho xe tự lái. 66% ticket gửi đến đội kỹ thuật của họ chỉ để hỏi một phiên xử lý dữ liệu đã chạy đến đâu, mà muốn trả lời thì kỹ sư phải mở qua nhiều hệ thống. Cái khó là hệ thống ticket nằm trong mạng nội bộ, AWS không vào được. Họ đặt một chương trình ở bên trong để lấy ticket gửi lên agent trên cloud rồi ghi câu trả lời về, nhờ vậy không phải mở cổng cho bên ngoài đi vào. Theo [blog của AWS](https://aws.amazon.com/blogs/machine-learning/how-mobileye-transformed-support-operations-using-amazon-bedrock-agentcore/), agent giờ tự xử lý được 66% số ticket và trả lời trong khoảng 1 phút, trước đây phải chờ hàng giờ. Tỷ lệ thành công là 98%, cao hơn mục tiêu 95% họ đặt ra lúc đầu.

Sau đó là chuyện kiểm tra agent. Agent làm sai thường không báo lỗi, nên phải xem lại từng bước nó đã đi, từ lúc nhận request, gọi tool đến lúc trả lời. Khi chấm thì chấm trên kết quả thật nó làm ra, ví dụ được đưa ra là Duolingo. Có thể viết code để kiểm tra, nhờ một LLM khác chấm, hoặc thử tấn công nó.

![Theo dõi từng bước của agent, sau đó mới chấm kết quả](/images/4-Event/event2-observe-evaluate.jpg)

*Theo dõi từng bước của agent, sau đó mới chấm kết quả*

Câu em ghi lại từ phần của Phương Huyền là không đo được thì không thể tin. Vì vậy phải ghi log và đặt mục tiêu ngay từ trước khi làm.

##### Strands và Runtime

Lâm Anh nói tiếp về lý do các công ty cần một nền tảng chung. Nhóm chăm sóc khách hàng có agent, nhóm hỗ trợ nội bộ cũng có agent, nếu mỗi nhóm tự dựng hạ tầng thì làm đi làm lại cùng một việc, có lỗi cũng phải sửa từng nơi.

Trong code, developer dùng Strands Agents SDK, một thư viện mã nguồn mở của AWS. Strands lo phần hỏi model, gọi tool, đưa kết quả lại cho model, lặp đến khi đủ dữ liệu để trả lời. Chạy thử trên máy mình thì được, còn cho khách dùng qua internet thì đưa lên AgentCore Runtime. AWS lo máy chủ, tách riêng từng phiên và tự co giãn. Những thứ còn lại như quy tắc nghiệp vụ, agent được đọc dữ liệu nào, gọi tool nào và việc kiểm thử thì mình vẫn phải tự lo.

##### Identity, Gateway, Memory và Observability

Diễn giả thứ ba nói về bốn thành phần khác của AgentCore. Phần này khá dài nên em chỉ ghi lại những ý chính.

Identity lo chuyện ai được làm gì. Người dùng đăng nhập xong, hệ thống không đưa thẳng token của họ cho agent mà đổi sang một Workload Access Token. Token này ghi cả danh tính của agent lẫn của người dùng, nên lúc nào cũng biết agent đang làm thay cho ai.

Gateway nằm giữa agent và các tool. Công ty lớn có thể có cả trăm agent và hàng nghìn tool, nối tay từng cái một thì không xuể. Ở bước này cũng chèn được con người vào. Chẳng hạn quy định chỉ cho tự động hoàn tiền đơn dưới 100 USD, gặp đơn 200 USD bị hỏng khi vận chuyển thì agent chuyển cho nhân viên quyết định.

Memory giống phần em đã nghe ở buổi trước, có short-term và long-term. Điểm mới là dữ liệu phải được cập nhật: sáng người dùng bảo thích màu đen, chiều đổi sang màu vàng thì hỏi lại agent phải trả lời màu vàng.

![Short-term memory ghi đồng bộ, long-term memory được trích xuất bất đồng bộ](/images/4-Event/event2-agentcore-memory.jpg)

*Short-term memory ghi đồng bộ, long-term memory được trích xuất bất đồng bộ*

Observability cho xem agent đã gọi tool nào, tốn bao nhiêu token, chậm ở đâu. Có thể cài để hệ thống nhắn về điện thoại khi tải vượt ngưỡng. Agent trả lời chậm thường là do prompt quá dài, vừa thêm tool mới hoặc máy chủ đã chạy trên 80%.

#### 3. Từ AgentCore đến ứng dụng thực tế và Langfuse

Khuong Huynh và Bao Nguyen mở đầu bằng một câu hỏi cho cả phòng: agent dùng trong doanh nghiệp có bắt buộc phải chạy trên AgentCore không? Câu trả lời là không. Đạt đủ bảo mật, khả năng mở rộng, độ tin cậy và chi phí thì tự dựng cũng được, và hệ thống trong phần demo được dựng theo cách đó.

Demo là một trợ lý nội bộ của công ty. Hỏi về quy định đặt mật khẩu thì nó tìm trong tài liệu rồi trả lời. Báo không vào được VPN thì nó soạn sẵn phiếu hỗ trợ, mình bấm duyệt rồi nó mới gửi sang Slack. Nó cũng tìm được thông tin trên web.

Bên trong, một router đọc câu hỏi rồi chuyển cho một trong ba agent là `qa_agent`, `ticket_agent` và `research_agent`. `qa_agent` dùng RAG: tài liệu được cắt thành đoạn nhỏ, chuyển thành vector rồi tìm đoạn gần với câu hỏi nhất bằng FAISS. Câu trả lời có ghi nguồn để người dùng kiểm tra lại. `research_agent` thì tìm trên web bằng Tavily. Cả hệ thống chạy trên FastAPI.

Ngoài kiểu dùng router, hai diễn giả còn so sánh vài cách cho nhiều agent làm việc chung. Làm lần lượt thì một bước sai là các bước sau sai theo. Làm song song thì nhanh, nhưng mỗi agent có thể trả về một kiểu. Cho một agent làm, một agent chấm thì kỹ hơn, đổi lại lâu hơn và phải giới hạn số vòng để chúng không lặp mãi.

Langfuse được gắn vào để xem mỗi câu hỏi đã đi qua những bước nào, hết bao nhiêu tiền và mất bao lâu.

![Kiến trúc AWS của hệ thống minh họa](/images/4-Event/event2-aws-architecture.jpg)

*Kiến trúc AWS của hệ thống minh họa*

Khi đưa lên AWS, ứng dụng được đóng thành image trên ECR và chạy bằng ECS/Fargate ở hai AZ, phía trước có ALB chia tải. Model lấy từ Bedrock, dữ liệu lưu ở DynamoDB, secret để trong Secrets Manager. Hệ thống hiện đã có bước duyệt, health check và tracing. Nhóm còn định làm thêm phần quản lý danh tính, giám sát và ngân sách.

### Những điều em ghi lại sau buổi này

Phần tổng kết chia công việc thành ba lớp Build, Control và Operate. Build là dựng agent cho chạy được. Control là giữ cho nó không làm quá quyền, ví dụ bước duyệt phiếu trong demo. Operate là những chuyện vận hành như bảo mật và chi phí. Một bản prototype thường mới xong lớp Build, nên từ đó lên production vẫn còn nhiều việc.

![Em tại buổi meet up ngày 14/11/2026](/images/4-Event/event2-selfie.jpg)

*Em tại buổi meet up ngày 14/11/2026*
