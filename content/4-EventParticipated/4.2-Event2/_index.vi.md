---
title: "Event 2"
date: 2026-11-14
weight: 2
chapter: false
pre: " <b> 4.2. </b> "
---

# Meet up First Cloud AI Journey: Đưa AI từ prototype lên production (14/11/2026)

Buổi meet up diễn ra từ 9 giờ đến 12 giờ sáng thứ Bảy tại tầng 26, Bitexco Financial Tower, gồm 3 phần nối tiếp nhau. Phần đầu giải thích vì sao một bản thử nghiệm chạy tốt vẫn chưa dùng được trong doanh nghiệp, phần hai giới thiệu Amazon Bedrock AgentCore, phần cuối ghép lại thành một ứng dụng cụ thể. Em tham gia với vai trò người tham dự.

### Diễn giả

- Khang Duong, thành viên FCAJ (phần 1)
- Phần 2 không nhớ
- Khuong Huynh và Bao Nguyen (phần 3)

### Nội dung các phần trình bày

#### 1. From Prototype to Production: Secure, Reliable, Scalable Enterprise AI on the Cloud

Khang Duong so sánh AI trong học tập với bếp nhà, còn AI trong doanh nghiệp là một chuỗi nhà hàng. Ở bếp nhà, dữ liệu sạch, ít người dùng và mục tiêu chính là độ chính xác. Ở chuỗi nhà hàng, model chỉ là công thức nấu ăn. Muốn phục vụ khách mỗi ngày còn cần data pipeline, monitoring và bốn trụ cột:

- Security dùng KMS để bảo vệ dữ liệu, IAM để phân quyền và Guardrails cho các rủi ro riêng của AI.
- Scalability dựa vào Lambda, Auto Scaling và load balancer để tăng giảm theo lượng khách.
- Reliability cần health check, retry, failover và alarm. Một cái lò hỏng thì phải có lò dự phòng.
- Cost là trả tiền theo mức dùng, chọn đúng kích cỡ tài nguyên và dùng cache.

AWS lo phần hạ tầng: co giãn theo nhu cầu, có vùng dự phòng và trả tiền theo mức dùng. Amazon Bedrock cung cấp model dựng sẵn. AgentCore được ví như quản lý nhà hàng, lo Runtime, Memory và Identity.

Lời khuyên về chi phí cũng dùng hình ảnh nhà bếp. Model lớn làm bếp trưởng (orchestrator) để chia việc, các việc lặp lại hoặc chuyên biệt giao cho model nhỏ và rẻ hơn.

![Model lớn làm bếp trưởng, các model nhỏ và rẻ lo từng món](/images/4-Event/event2-use-ai-wisely.jpg)

*Model lớn làm bếp trưởng, các model nhỏ và rẻ lo từng món*

#### 2. Đưa AI Agent lên quy mô doanh nghiệp với Amazon Bedrock AgentCore

Phần này bắt đầu bằng ba thách thức khi mở rộng agent: bảo mật và khả năng mở rộng, kết nối với hệ thống thật và giữ ngữ cảnh, theo dõi và đánh giá. Ba doanh nghiệp được lấy làm ví dụ.

Cox Automotive có nhiều thương hiệu như Autotrader và Kelley Blue Book. Agent của họ truy cập dữ liệu nhạy cảm của nhiều thương hiệu nên phải phân quyền tối thiểu, trong khi công ty chưa có môi trường chạy và kiến trúc chuẩn để mở rộng. Theo [case study của AWS](https://aws.amazon.com/solutions/case-studies/cox-auto-case-study), sau khi dùng AgentCore Runtime làm môi trường chung, thời gian triển khai một giải pháp giảm từ vài tháng xuống vài ngày.

Mobileye có hệ thống ticket hỗ trợ nằm on-premises, AWS không truy cập vào được. Họ đặt một local orchestrator trong mạng nội bộ để lấy ticket gửi lên agent trên cloud rồi ghi câu trả lời ngược lại, nên không phải mở đường vào từ bên ngoài. Agent lấy dữ liệu của pipeline qua MCP và mọi lời gọi MCP tool đều được trace. [Bài viết trên blog AWS](https://aws.amazon.com/blogs/machine-learning/how-mobileye-transformed-support-operations-using-amazon-bedrock-agentcore/) cho biết hệ thống tự xử lý 66% số ticket và thời gian phản hồi giảm từ hàng giờ xuống khoảng 1 phút. Họ đặt mục tiêu 95% trước khi làm và kết quả đạt 98%.

Duolingo là ví dụ về cách đánh giá agent: chấm trên kết quả thật mà agent tạo ra (diff), không chấm câu chữ chung chung.

Agent khó kiểm tra vì khi làm sai nó thường không báo lỗi rõ ràng. Muốn biết sai ở đâu phải theo dõi từng bước, từ request, tool call đến câu trả lời. Các cách kiểm thử được nhắc đến là code check, dùng LLM làm giám khảo (LLM-as-a-judge) và red teaming.

![Theo dõi từng bước của agent, sau đó mới chấm kết quả](/images/4-Event/event2-observe-evaluate.jpg)

*Theo dõi từng bước của agent, sau đó mới chấm kết quả*

Diễn giả dặn ba điều. Bảo mật và khả năng mở rộng phải làm từ đầu. Agent chỉ có giá trị khi được nối với hệ thống và dữ liệu thật. Cuối cùng, không đo được thì không thể tin, nên phải ghi log mọi thứ và đặt mục tiêu trước khi làm.

##### Runtime và phạm vi trách nhiệm

Chạy agent trên máy cá nhân chỉ đủ cho lúc thử nghiệm. Khi phục vụ khách hàng qua internet thì cần AgentCore Runtime, kết hợp với Strands Agents SDK để phối hợp model và tool. AWS quản lý compute, cách ly phiên và scaling. Business rule, dữ liệu, tool và việc kiểm thử vẫn là trách nhiệm của mình.

##### Bốn chức năng của AgentCore

- Identity tách xác thực chiều vào (Inbound Auth) và chiều ra (Outbound Auth). Workload Access Token gắn cùng lúc hai danh tính là agent và người dùng cuối, nên hệ thống biết agent nào đang làm việc thay cho ai.
- Gateway đứng giữa agent và API bên ngoài. Nó đổi OAuth2 token chiều vào (từ Amazon Cognito) sang workload token, rồi đổi tiếp sang token chiều ra. Token được cất trong vault và có cache.
- Memory có short-term lưu đồng bộ đoạn chat và trạng thái phiên. Long-term được trích xuất bất đồng bộ theo các chiến lược semantic, user preferences, summarization, episodic hoặc tự định nghĩa.
- Observability theo chuẩn OpenTelemetry, cho xem token, độ trễ, tool call và LLM call trong cùng một trace. Dữ liệu này nối sang AgentCore Evaluations để chấm chất lượng agent.

![Short-term memory ghi đồng bộ, long-term memory được trích xuất bất đồng bộ](/images/4-Event/event2-agentcore-memory.jpg)

*Short-term memory ghi đồng bộ, long-term memory được trích xuất bất đồng bộ*

#### 3. Từ AgentCore đến ứng dụng thực tế và Langfuse

Khuong Huynh và Bao Nguyen đưa lý thuyết ở hai phần trước vào một hệ thống chạy được. Agent hoạt động theo vòng lặp ReAct: suy luận, gọi tool, đọc kết quả rồi suy luận tiếp. Có bốn mẫu phối hợp nhiều agent được giới thiệu là Routing/Supervisor, Sequential, Parallel và Evaluator-Optimizer.

Hệ thống minh họa dùng FastAPI và một router chia yêu cầu về ba agent:

- `qa_agent` trả lời câu hỏi bằng RAG, tìm tài liệu với FAISS.
- `ticket_agent` xử lý ticket và có cổng duyệt. Agent chỉ đưa ra đề xuất, con người duyệt thì mới thực hiện.
- `research_agent` tìm thông tin trên web bằng Tavily.

Langfuse ghi lại workflow và từng tool call để xem lại khi cần.

Kiến trúc trên AWS được thiết kế multi-AZ với ALB, NAT Gateway và ECS/Fargate, image lưu ở ECR. Bedrock cung cấp model, DynamoDB lưu dữ liệu, Secrets Manager và IAM lo phần bảo mật, CloudWatch theo dõi hệ thống, Cost Explorer và Budgets theo dõi chi phí. ![Kiến trúc AWS của hệ thống minh họa](/images/4-Event/event2-aws-architecture.jpg)

*Kiến trúc AWS của hệ thống minh họa*

Lộ trình Now/Next cho biết phần nào đã có, phần nào sẽ làm. Hệ thống hiện đã giới hạn tool, có cổng duyệt, health check và tracing. Các bước tiếp theo gồm quản lý danh tính và secret, giám sát hệ thống và lập ngân sách.

### Những điều em ghi lại sau buổi này

Phần cuối gom toàn bộ nội dung thành ba lớp:

- Build là phần dựng agent với Strands, RAG và tool calling.
- Control là phần giữ agent trong giới hạn bằng con người duyệt, kiểm tra dữ liệu và phân quyền tối thiểu.
- Operate là phần vận hành, gồm bảo mật, khả năng mở rộng, độ tin cậy và chi phí.

Một bản prototype thường mới có lớp Build. Hai lớp còn lại là phần việc phải làm thêm để đưa nó lên production.

![Em tại buổi meet up ngày 14/11/2026](/images/4-Event/event2-selfie.jpg)

*Em tại buổi meet up ngày 14/11/2026*
