---
title: "Event 1"
date: 2026-10-24
weight: 1
chapter: false
pre: " <b> 4.1. </b> "
---

# Meet up First Cloud AI Journey (24/10/2026)

Buổi meet up diễn ra từ 9 giờ đến 12 giờ sáng thứ Bảy tại tầng 26, Bitexco Financial Tower. Trong ba tiếng có 5 phần trình bày về Cloud và AI Agent, phần lớn do các anh đang làm ở doanh nghiệp chia sẻ. Em tham gia với vai trò người tham dự.

### Diễn giả

- Anh Kiệt Trần, Revve AI
- Anh Long Huỳnh, Styl Solution
- Anh Thịnh Nguyễn, Styl Solution
- Anh Xuân An, Leader AWS Student Builder Group HCMUTE
- Anh Khoa Kiều, Tech Lead tại ACB
- Anh Nghị Danh, AI Engineer tại Renova Cloud, AWS Community Builder

### Nội dung các phần trình bày

#### 1. Hear, Think, Speak: Building a Vietnamese voice-AI contact center on AWS

Anh Kiệt Trần trình bày kiến trúc một tổng đài Voice AI nói tiếng Việt. Bài toán chính là độ trễ: người gọi nói xong mà phải chờ lâu thì cuộc nói chuyện bị gượng. Theo slide, hệ thống chờ 0.3-1.8 giây để chắc là người gọi đã nói xong, sau đó LLM trả token đầu tiên sau khoảng 0.47 giây. Người gọi cũng ngắt lời AI được, còn những tiếng đệm như "vâng", "dạ" thì không bị tính là ngắt lời.

![Đường đi của một cuộc gọi trong hệ thống của Revve AI](/images/4-Event/event1-voice-ai.jpg)

*Đường đi của một cuộc gọi trong hệ thống của Revve AI*

Phần demo chạy trực tiếp tại chỗ. AI gọi điện phỏng vấn sơ tuyển vị trí Cloud Engineer bằng tiếng Việt, giọng nói rất tự nhiên.

#### 2. AWS Resource Access Manager

Anh Long Huỳnh giới thiệu AWS Resource Access Manager (RAM), dịch vụ dùng để chia sẻ tài nguyên giữa các tài khoản trong cùng một AWS Organization. Ví dụ, một tài khoản quản lý mạng có thể tạo subnet hoặc transit gateway rồi chia sẻ cho các tài khoản khác, nên mỗi tài khoản không phải dựng lại một bộ riêng. Cách này tiết kiệm chi phí và gom việc quản trị mạng về một nơi.

Về phân quyền, IAM policy cấp quyền cho từng người dùng và role, còn SCP đặt mức trần cho cả tài khoản. IAM policy có cấp rộng đến đâu thì quyền thực tế cũng không vượt được mức trần đó.

![Tài khoản quản lý mạng chia sẻ subnet cho tài khoản A và B qua AWS RAM](/images/4-Event/event1-ram-shared-vpc.jpg)

*Tài khoản quản lý mạng chia sẻ subnet cho tài khoản A và B qua AWS RAM*

#### 3. AWS Pentest with AWS Continuum / Security Agent

Anh Thịnh Nguyễn nói về việc kiểm tra bảo mật từ sớm, trước khi deploy. Công cụ review code Terraform và gắn vào pull request trên GitHub hoặc GitLab để báo lỗi ngay lúc review. Khi ứng dụng đã lên môi trường SIT/UAT, Security Agent đóng vai một người dùng thật để pentest tự động.

![Slide về review bảo mật ngay trên pull request](/images/4-Event/event1-code-security-review.jpg)

*Slide về review bảo mật ngay trên pull request*

Công cụ này cũng có giới hạn. Agent bị chặn lại khi gặp MFA, sinh trắc học hoặc mTLS, và khó tìm ra lỗi logic nghiệp vụ nếu không có đủ ngữ cảnh.

AWS ra mắt Continuum vào tháng 6/2026 và Security Agent hiện là một phần của dịch vụ này. Theo [tài liệu của AWS](https://docs.aws.amazon.com/securityagent/latest/userguide/cicd-pentest.html), bước pentest có thể đặt trong pipeline CI/CD ngay sau khi deploy và chặn bản phát hành lên production nếu tìm thấy lỗi từ mức nghiêm trọng đã đặt trở lên.

#### 4. Amazon Bedrock AgentCore

Anh Xuân An tập trung vào hai thành phần cần có khi đưa agent lên production.

Agent Runtime là nơi chạy agent. Mỗi phiên làm việc nằm trong một microVM riêng, [kết thúc phiên thì microVM bị xóa](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/runtime-sessions.html) nên dữ liệu của người dùng này không lẫn sang người dùng khác. Về [chi phí](https://aws.amazon.com/bedrock/agentcore/pricing/), CPU chỉ bị tính tiền khi agent đang xử lý, thời gian chờ I/O thì không. Bộ nhớ tính theo mức dùng cao nhất.

![Mỗi session_id được đưa vào một microVM riêng, có ổ đĩa và bộ nhớ riêng](/images/4-Event/event1-agentcore-microvm.jpg)

*Mỗi session_id được đưa vào một microVM riêng, có ổ đĩa và bộ nhớ riêng*

Memory được chia làm hai tầng. Short-term memory lưu đồng bộ nội dung cuộc trò chuyện đang diễn ra. Long-term memory chạy bất đồng bộ phía sau, rút ra những điều cần nhớ lâu như sở thích của người dùng để dùng lại ở các phiên sau.

#### 5. Kiro Crew

Đây là phần em thích nhất. Anh Khoa Kiều và anh Nghị Danh trình bày cách để AI Agent chạy 24/7, hỗ trợ review code và kiểm tra hệ thống. Kiro Crew là công cụ mã nguồn mở AWS ra mắt tháng 8/2026, cài trên máy chủ của mình để [bot Slack và các tác vụ định kỳ tiếp tục chạy](https://kiro.dev/docs/crew/running-24-7/) khi mình không ngồi trước máy.

Phần hỏi đáp cuối giờ đi vào ba chuyện khá thực tế:

- Kiro Crew tạo được artifact ngay trong khung chat. Ví dụ được đưa ra là tự thu thập dữ liệu việc làm rồi vẽ biểu đồ thống kê.
- Khi ngữ cảnh đầy khoảng 70-90%, cơ chế Auto Compact sẽ tóm tắt phần cũ để lấy lại chỗ. Tính năng Break down context cho xem từng thành phần đang dùng bao nhiêu token.
- Memory cũ cần được dọn định kỳ, nếu không chi phí sẽ tăng dần. Agent cũng cần có guardrail để không tự ý xóa hạ tầng hay làm lộ secret và credential của máy chủ.

![Các lớp kiểm tra một yêu cầu phải đi qua trước khi tool được chạy](/images/4-Event/event1-kiro-crew-guardrails.jpg)

*Các lớp kiểm tra một yêu cầu phải đi qua trước khi tool được chạy*

### Những điều em ghi lại sau buổi này

Kiến thức dùng ngoài thực tế rộng hơn nhiều so với những gì em đã biết. Bên cạnh tính năng, các phần trình bày còn nói đến những thứ phải lo khi chạy thật như độ trễ, chi phí, phân quyền và giới hạn cho AI.

Em cũng thấy mình cần tự tin giao lưu và chủ động kết nối hơn ở những buổi như vậy. Em cảm ơn các anh speaker và ban tổ chức đã dành thời gian chia sẻ với sinh viên.

![Em tại buổi meet up ngày 24/10/2026](/images/4-Event/event1-selfie.jpg)

*Em tại buổi meet up ngày 24/10/2026*
