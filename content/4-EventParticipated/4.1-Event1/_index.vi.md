---
title: "Event 1"
date: 2026-10-24
weight: 1
chapter: false
pre: " <b> 4.1. </b> "
---

# First Cloud AI Journey meetup (24/10/2026)

Buổi meet up diễn ra vào sáng thứ Bảy, từ 9 giờ đến 12 giờ, ở tầng 26 tòa nhà Bitexco. Có 5 phần trình bày về Cloud và AI Agent, phần lớn do các anh đang đi làm ở doanh nghiệp chia sẻ. Em đi với vai trò người tham dự.

### Diễn giả

- Anh Kiệt Trần, Revve AI
- Anh Long Huỳnh, Styl Solution
- Anh Thịnh Nguyễn, Styl Solution
- Anh Xuân An, Leader AWS Student Builder Group HCMUTE, từng làm backend và hiện làm freelance
- Anh Khoa Kiều, Technical Lead mảng chuyển đổi số tại ACB
- Anh Nghị Danh, AI Engineer tại Renova Cloud, AWS Community Builder

### Nội dung các phần trình bày

#### 1. Hear, Think, Speak: Building a Vietnamese voice-AI contact center on AWS

Anh Kiệt Trần kể về cách Revve AI dựng một tổng đài Voice AI nói tiếng Việt. Cái khó là độ trễ, vì người gọi nói xong mà phải chờ lâu thì cuộc nói chuyện rất gượng. Trên slide, hệ thống chờ 0,3-1,8 giây để chắc là người gọi đã nói xong, rồi LLM mất thêm khoảng 0,47 giây để trả ra token đầu tiên. Người gọi có thể ngắt lời AI. Riêng mấy tiếng đệm như "vâng", "dạ" thì hệ thống biết để bỏ qua.

![Đường đi của một cuộc gọi trong hệ thống của Revve AI](/images/4-Event/event1-voice-ai.jpg)

*Đường đi của một cuộc gọi trong hệ thống của Revve AI*

Phần demo được chạy trực tiếp tại chỗ. AI gọi điện phỏng vấn sơ tuyển cho vị trí Cloud Engineer bằng tiếng Việt, giọng nói rất tự nhiên.

Hiện có những model nghe và nói thẳng bằng âm thanh, nhưng Revve AI vẫn đi đường vòng: chuyển giọng nói thành chữ, đưa cho LLM, rồi đọc câu trả lời lên. Làm vậy thì kiểm tra được câu chữ trước khi AI nói ra, và chọn được model hợp với tiếng Việt. Tiếng Việt cũng có cái khó riêng. Model nhận biết người nói đã dứt lời hay chưa đạt 94% với tiếng Anh mà chỉ 79% với tiếng Việt. Còn chữ như "500K" thì phải viết lại thành lời trước, nếu không AI sẽ đọc sai.

#### 2. AWS Resource Access Manager

Phần của anh Long Huỳnh nói về AWS Resource Access Manager (RAM). Dịch vụ này cho phép các tài khoản trong cùng một AWS Organization dùng chung tài nguyên. Anh lấy ví dụ một tài khoản chuyên quản lý mạng: tài khoản này tạo subnet hoặc transit gateway rồi chia sẻ ra, các tài khoản khác dùng luôn mà khỏi dựng lại. Công ty đỡ tốn tiền và chỉ phải quản lý mạng ở một chỗ. RAM không tính thêm phí, và có thể chia sẻ cho cả một OU mà không cần nhập từng account ID.

![Tài khoản quản lý mạng chia sẻ subnet cho tài khoản A và B qua AWS RAM](/images/4-Event/event1-ram-shared-vpc.jpg)

*Tài khoản quản lý mạng chia sẻ subnet cho tài khoản A và B qua AWS RAM*

Anh cũng nhắc lại quan hệ giữa IAM policy và SCP. IAM policy cấp quyền cho từng người dùng và role, còn SCP là mức trần của cả tài khoản, nên IAM policy có cấp rộng đến đâu cũng không vượt qua được. Một chi tiết dễ nhầm là tên AZ: cùng một tên nhưng ở hai tài khoản có thể là hai nơi khác nhau, vì vậy khi chia sẻ subnet phải nhìn vào AZ ID.

#### 3. AWS Pentest with AWS Continuum / Security Agent

Theo slide của anh Thịnh Nguyễn, một đợt pentest thủ công mất vài tuần, còn thuê bên ngoài thì tốn khoảng 5.000-20.000 USD mỗi lần. Vì vậy anh giới thiệu cách kiểm tra bảo mật sớm hơn bằng AWS Security Agent. Agent này xem được bản thiết kế, review code Terraform và để lại nhận xét ngay trên pull request ở GitHub hoặc GitLab. Đến khi ứng dụng lên môi trường SIT/UAT, nó đóng vai một người dùng thật để pentest.

![Slide về review bảo mật ngay trên pull request](/images/4-Event/event1-code-security-review.jpg)

*Slide về review bảo mật ngay trên pull request*

Security Agent không qua được MFA, sinh trắc học hay mTLS. Nó cũng khó tìm ra lỗi logic nghiệp vụ nếu không được cung cấp đủ ngữ cảnh.

Security Agent hiện nằm trong AWS Continuum, dịch vụ ra mắt tháng 6/2026. [Tài liệu của AWS](https://docs.aws.amazon.com/securityagent/latest/userguide/cicd-pentest.html) hướng dẫn đặt bước pentest vào pipeline CI/CD ngay sau khi deploy. Mình chọn trước một mức nghiêm trọng, agent tìm thấy lỗi từ mức đó trở lên thì bản phát hành bị chặn.

#### 4. Amazon Bedrock AgentCore

AgentCore có rất nhiều thành phần, anh Xuân An chọn hai thành phần để nói kỹ là Runtime và Memory.

Runtime là nơi chạy agent. Mỗi phiên trò chuyện có một microVM riêng, [hết phiên thì microVM bị xóa](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/runtime-sessions.html), nên dữ liệu của người này không lẫn sang người kia. Theo [bảng giá](https://aws.amazon.com/bedrock/agentcore/pricing/), lúc agent ngồi chờ I/O thì không bị tính tiền CPU. Anh Xuân An nói các microVM này chạy trên EC2 Spot, loại instance rẻ nhưng có thể bị thu hồi. Chi tiết này em ghi theo lời anh, tài liệu của AWS không nhắc đến.

![Mỗi session_id được đưa vào một microVM riêng, có ổ đĩa và bộ nhớ riêng](/images/4-Event/event1-agentcore-microvm.jpg)

*Mỗi session_id được đưa vào một microVM riêng, có ổ đĩa và bộ nhớ riêng*

Muốn đưa agent lên Runtime thì đóng gói code thành Docker image rồi đẩy lên ECR, hoặc nén thành file zip rồi đẩy lên S3. Anh có demo bước này nhưng không tạo được runtime vì tài khoản bị giới hạn. Anh nói tài khoản mới hoặc ít dùng hay bị như vậy, phải gửi yêu cầu cho AWS để được mở thêm.

Về Memory, short-term memory giữ nguyên văn cuộc trò chuyện đang diễn ra. Long-term memory chạy phía sau, lọc ra những điều đáng nhớ như sở thích của người dùng để lần sau dùng lại. Anh lấy ví dụ một agent điều phối giao việc cho hai agent khác, một đặt vé máy bay và một đặt khách sạn. Mỗi agent có một nhánh memory riêng nên không bị lẫn chuyện của nhau.

Cuối phần này anh kể hồi năm ba anh chưa biết gì về Cloud và cũng chưa biết mình sẽ theo mảng nào. Anh khuyên tụi em chịu khó tự học, vì những gì học ở trường chỉ là một phần rất nhỏ, và nên tìm đến AWS Student Builder Group ở trường để có người học cùng.

#### 5. Kiro Crew

Đây là phần em thích nhất. Kiro Crew là công cụ mã nguồn mở AWS ra mắt tháng 8/2026, dùng để chạy AI Agent 24/7 trên máy chủ của mình. Mình tắt máy đi ngủ thì [bot và các tác vụ đã hẹn giờ vẫn chạy](https://kiro.dev/docs/crew/running-24-7/).

Anh Khoa Kiều và anh Nghị Danh cùng trình bày phần này. Anh Nghị chủ yếu nói về chuyện làm sao để yên tâm giao việc cho agent. Agent được tự viết file, nhưng trước khi deploy CloudFormation thì phải dừng lại chờ người duyệt. Lệnh xóa bị chặn từ tầng công cụ, secret thì bị che đi. Khi làm sai, nó ghi lại vào memory hoặc lưu thành skill để lần sau không lặp lại.

![Các lớp kiểm tra một yêu cầu phải đi qua trước khi tool được chạy](/images/4-Event/event1-kiro-crew-guardrails.jpg)

*Các lớp kiểm tra một yêu cầu phải đi qua trước khi tool được chạy*

Phần hỏi đáp cuối giờ xoay quanh chuyện ngữ cảnh bị đầy. Khi ngữ cảnh lên đến khoảng 70-90%, Auto Compact sẽ tóm tắt phần cũ lại. Muốn biết token đang tốn vào đâu thì xem Break down context. Memory cũ cũng phải dọn, để lâu agent hay lôi chuyện cũ ra và tốn thêm tiền.

### Những điều em ghi lại sau buổi này

Nghe các anh nói chuyện, em mới thấy kiến thức ngoài thực tế rộng hơn mình biết nhiều. Một tổng đài AI nói được tiếng Việt rồi vẫn còn phải lo từng phần mười giây độ trễ, hay một agent làm được việc rồi vẫn phải tính xem nó được phép xóa cái gì.

Em cũng thấy mình cần tự tin giao lưu và chủ động làm quen hơn ở những buổi như vậy. Em cảm ơn các anh speaker và ban tổ chức đã dành thời gian cho sinh viên tụi em.

![Em tại buổi meet up ngày 24/10/2026](/images/4-Event/event1-selfie.jpg)

*Em tại buổi meet up ngày 24/10/2026*
