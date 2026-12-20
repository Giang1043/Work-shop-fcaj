---
title: "Event 1"
date: 2026-09-29
weight: 1
chapter: false
pre: " <b> 4.1. </b> "
---

# AWS Cloud and AI Day Hanoi 2026 (29/09/2026)

Sự kiện chính tổ chức ở khách sạn JW Marriott Hà Nội. Em dự từ xa, tại điểm xem trực tiếp ở văn phòng AWS thành phố Hồ Chí Minh, tầng 26 tòa nhà Bitexco. Chương trình kéo dài cả ngày thứ Ba, từ 9 giờ đến 17 giờ: buổi sáng là keynote, sau đó đến các phần nói về AI trong phát triển phần mềm.

Trang này ghi những phần em có ảnh hoặc ghi âm, nên không đủ hết các phần trong ngày.

![Phòng xem trực tiếp ở văn phòng AWS, lúc giải lao buổi sáng](/images/4-Event/event1-room.jpg)

*Phòng xem trực tiếp ở văn phòng AWS, lúc giải lao buổi sáng*

### Diễn giả

Keynote, theo [trang của sự kiện](https://aws.amazon.com/events/cloud-day-hanoi/):

- Dr. Werner Vogels, CTO của Amazon
- Eric Yeo, Country General Manager Malaysia, Vietnam, Indochina của AWS
- Dr. Jens Lottner, CEO của Techcombank
- Mai Le, Director of Product Management tại Katalon

Các phần sau keynote:

- Tuan Vo, Senior Solutions Architect tại G-AsiaPacific Vietnam
- Hải Bằng, kỹ sư giải pháp tại Datadog
- Lại Trung Hiếu, Senior Solutions Architect tại AWS
- Đại diện của TCBS và GoTyme

### Nội dung các phần trình bày

#### 1. Keynote: Techcombank và Katalon

Techcombank cho xem kết quả dùng Kiro, công cụ lập trình bằng AI của AWS. Theo slide, năng suất tăng khoảng 30% sau 3 tháng và tỷ lệ "agentic completion" khoảng 70%. Vai trò trong nhóm cũng đổi. Trước đây solution architect, lập trình viên và business analyst mỗi người lo một khâu, nay một người theo việc từ đầu đến cuối.

Ngân hàng còn thử AI Frontline từ tháng 5 đến tháng 7/2026. Đây là trợ lý cho nhân viên bán hàng: xem thông tin khách, chuẩn bị cuộc hẹn và gợi ý lời thoại.

![Slide của Techcombank về kết quả dùng Kiro](/images/4-Event/event1-techcombank.jpg)

*Slide của Techcombank về kết quả dùng Kiro*

Katalon làm công cụ kiểm thử phần mềm. Họ gọi các model của OpenAI, Claude và Amazon Nova qua một cổng chung là Amazon Bedrock, và dùng thêm AgentCore Runtime.

#### 2. Building software like never before with agentic AI

Diễn giả nhắc lại ba năm gần đây: năm 2024 AI chủ yếu gợi ý từng dòng code, đến 2025 thì agent nhận được cả một việc như thêm endpoint, viết unit test hay cập nhật tài liệu. Dùng trong nhóm thì cần một quy trình chung, và quy trình được giới thiệu là AI-DLC (AI-Driven Development Lifecycle).

Con người và AI cùng viết bản mô tả yêu cầu trước. Bản này được coi như một hợp đồng về cách phần mềm phải chạy, code và test đều làm theo nó. Test cũng viết khác đi với property-based testing. Ví dụ đầu vào là một số thực từ 0 đến 5, mình chỉ cần khai báo khoảng đó, công cụ tự sinh nhiều giá trị ngẫu nhiên để thử.

#### 3. Adopt Agentic AI Without Losing Control

Phần của G-AsiaPacific nói về chuyện công ty đã mua công cụ AI cho nhân viên nhưng không biết họ dùng ra sao. Nhân viên chép dữ liệu nội bộ sang AI thì có thể lộ thông tin. Bộ phận IT thì không biết token tốn vào đâu. Tuan Vo ví việc đó như đưa xe cho mọi người, mỗi người lái một kiểu.

Cách làm được đề xuất là theo dõi trước, đặt giới hạn sau, rồi mới chuẩn hóa quy trình. Hai công cụ được giới thiệu là Amazon Quick cho khối nghiệp vụ và Kiro cho kỹ sư. Cả hai đều có số liệu sử dụng và xem lại được prompt. Về quy trình, Tuan Vo khuyên dự án nhỏ làm một mình thì dùng spec-driven development cho gọn, còn AI-DLC hợp với nhóm nhiều người.

![Lộ trình ba giai đoạn: đánh giá 2-4 tuần, chuyển đổi 1-3 tháng, rồi mở rộng](/images/4-Event/event1-roadmap.jpg)

*Lộ trình ba giai đoạn: đánh giá 2-4 tuần, chuyển đổi 1-3 tháng, rồi mở rộng*

#### 4. From Sprints to AI-Native Delivery: TCBS' Transformation of SDLC

TCBS là công ty chứng khoán. Theo [thông cáo báo chí cùng ngày](https://press.aboutamazon.com/aws/2026/9/tcbs-goes-all-in-with-kiro-amazon-web-services-agentic-coding-environment), hơn 460 nhân viên của họ đang dùng Kiro, thời gian từ lúc lên kế hoạch đến lúc phát hành giảm gần 25%.

Slide đi qua ví dụ đăng ký mua cổ phiếu IPO trên TCInvest. User story được chia thành các task nhỏ. Task tính số tiền dự kiến ghi rõ mục tiêu, phần không được đụng tới như thanh toán và phân bổ, cách kiểm tra, và khi nào phải dừng. Nếu giá IPO hay mức phí không rõ thì agent dừng lại, không được tự đổi.

Kiến thức của nhóm thường nằm rải rác trên Confluence, trong repo hoặc trong đầu từng người. Họ gom lại thành một gói đi kèm task để agent làm đúng cách của nhóm. Code viết xong phải qua build, unit test (mức 80% coverage), test tự động, kiểm tra chất lượng và quét bảo mật. Hỏng ở bước nào thì kết quả trả về cho agent tự sửa và chạy lại. Đến lượt người review thì chỉ còn xem logic nghiệp vụ, thiết kế và rủi ro.

![Code phải qua các bước kiểm tra tự động rồi mới đến người review](/images/4-Event/event1-tcbs-gates.jpg)

*Code phải qua các bước kiểm tra tự động rồi mới đến người review*

#### 5. Giám sát ứng dụng AI, phần của Datadog

Hải Bằng kể câu chuyện một chatbot tên Bruce. Làm xong trong một cuối tuần, sếp thấy hay nên cho lên production luôn. Các chỉ số đều đẹp: một nửa số request trả lời dưới 1 giây, không có lỗi, CPU ổn định. Vậy mà người dùng vẫn bực, và câu họ gõ nhiều nhất là xin được nói chuyện với người thật.

Bốn chỉ số quen thuộc (latency, errors, traffic, saturation) vẫn phải có, nhưng chúng chỉ cho biết hệ thống đang chạy. Với AI cần đo thêm ba thứ là chi phí, an toàn và chất lượng câu trả lời.

Chi phí dễ phình mà không ai để ý. Tăng context từ 4k lên 32k token thì tiền cũng tăng khoảng 8 lần. Đổi sang model xịn hơn hoặc quên cache những câu hỏi trùng nhau cũng vậy, và Hải Bằng khuyên làm cache trước vì giảm tiền nhanh nhất. Về an toàn thì có prompt injection, jailbreak, lộ thông tin cá nhân. Về chất lượng, một câu trả lời sai vẫn có thể trả về mã 200, nên cần dùng một LLM khác để chấm.

![Các rủi ro bảo mật của ứng dụng GenAI](/images/4-Event/event1-genai-threats.jpg)

*Các rủi ro bảo mật của ứng dụng GenAI*

#### 6. Tackling Anti-patterns with AI-Driven Development Lifecycle (AI-DLC)

Phần này nói về những thói quen dùng AI hay gây hỏng việc.

Đầu tiên là giao một việc quá lớn rồi ngồi chờ. Nên chia nhỏ đến từng hàm, từng file, từng luồng để việc nào cũng chắc làm được. Với hệ thống cũ đã có nhiều code, đừng đưa cả codebase vào một lần, hãy dựng phần mô tả hệ thống trước rồi mới sửa.

Vibe coding không bị chê hoàn toàn. Việc đơn giản và đủ ngữ cảnh thì làm vậy cho nhanh, còn việc phức tạp thì dễ gặp cảnh hỏng mà không biết sửa từ đâu. Diễn giả nói nên hiểu code AI viết ra đến mức dám nhận đó là code của mình.

#### 7. Supercharging AI Coding with MCP Servers and Your Knowledge Servers

Lại Trung Hiếu ví AI như một tài xế mình vừa gọi. Đường đi trông lạ thì mình bắt đầu lo. AI viết code cũng vậy, nó không biết quy định và hệ thống của công ty mình.

MCP là chuẩn chung để AI gọi công cụ và lấy dữ liệu. AWS đã có MCP server riêng, và [Agent Toolkit for AWS](https://docs.aws.amazon.com/agent-toolkit/latest/userguide/what-is-agent-toolkit.html) gói thêm plugin, skill và rules file. Đi kèm là chuyện quyền hạn. IAM có condition key để phân biệt lệnh do agent gọi với lệnh do người gọi, nên có thể cấm riêng agent xóa database. Lệnh gọi API được ghi vào CloudTrail.

![Bốn phần của Agent Toolkit for AWS](/images/4-Event/event1-agent-toolkit.jpg)

*Bốn phần của Agent Toolkit for AWS*

Trong demo, Kiro được hỏi cách làm một chatbot trả lời từ tài liệu. Nó đưa ra ba phương án kèm chi phí ước tính: bản thử nghiệm, bản cỡ vừa và bản production.

Phần cuối nói về cách tự làm MCP server cho tài liệu nội bộ. Tài liệu để trên S3, đưa vào Bedrock Knowledge Bases rồi nối với Kiro. Phiên làm việc càng dài thì AI càng hay quên, nên thông tin quan trọng để ở ngoài, cần phần nào thì lấy phần đó. Lời khuyên của diễn giả là đừng cố làm thật nhiều agent, nên đầu tư vào MCP server cho tốt.

#### 8. From Symptom to Source: AI-Driven Root Cause Analysis in Minutes

GoTyme là ngân hàng số có hơn 22 triệu khách hàng ở Nam Phi, Philippines, Indonesia và Hồng Kông. Một lần đăng nhập đi qua CDN, API gateway, mạng dùng chung rồi đến các microservice và cả hệ thống của bên thứ ba. Khi có sự cố, lỗi có thể nằm ở bất kỳ lớp nào, mà không có ai quản hết các lớp đó.

![Kiến trúc hạ tầng của GoTyme, nhìn từ trái sang phải theo đường đi của một request](/images/4-Event/event1-gotyme.jpg)

*Kiến trúc hạ tầng của GoTyme, nhìn từ trái sang phải theo đường đi của một request*

Họ nối AWS DevOps Agent với Datadog, log, trace và sơ đồ mạng. Có cảnh báo là agent tự điều tra nhiều nguồn cùng lúc, đưa ra nguyên nhân kèm bằng chứng và cách khắc phục. Theo [thông cáo của Amazon](https://press.aboutamazon.com/aws/2026/9/gotyme-cuts-customer-disruption-time-by-reducing-incident-diagnosis-3-5-times-faster-with-ai-powered-operations-solution-built-on-amazon-web-services), thời gian tìm ra nguyên nhân giảm từ 34,5 phút xuống 10 phút, tính theo trung vị trên các sự cố mẫu trong 6 tháng. Kỹ sư vẫn phải xem và duyệt rồi mới được sửa hệ thống.

### Những điều em ghi lại sau buổi này

Các công ty trong ngày hôm đó làm việc khác nhau nhưng đều giữ một bước cho con người. Ở TCBS là người review cuối pipeline, ở GoTyme là kỹ sư duyệt cách khắc phục. Phần MCP thì chặn luôn từ IAM, agent có muốn xóa cũng không xóa được.

Điểm chung thứ hai là ngữ cảnh. TCBS gói tài liệu theo từng task, GoTyme đưa sơ đồ mạng cho agent, phần của Lại Trung Hiếu thì đưa tài liệu vào knowledge base. AgentCore em gặp lại ở cả hai buổi meetup [tháng 10](../4.3-event3/) và [tháng 11](../4.4-event4/).

![Em tại điểm xem trực tiếp AWS Cloud and AI Day Hanoi ngày 29/09/2026](/images/4-Event/event1-selfie.jpg)

*Em tại điểm xem trực tiếp AWS Cloud and AI Day Hanoi ngày 29/09/2026*
