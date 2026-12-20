---
title: "Event 2"
date: 2026-10-02
weight: 2
chapter: false
pre: " <b> 4.2. </b> "
---

# Chat with Dr. Werner (02/10/2026)

Sáng thứ Sáu 02/10, ba ngày sau AWS Cloud and AI Day Hanoi, Dr. Werner Vogels có buổi nói chuyện ở văn phòng AWS thành phố Hồ Chí Minh, tầng 26 tòa nhà Bitexco. Buổi này bắt đầu lúc 9 giờ, kéo dài khoảng một tiếng và nói hoàn toàn bằng tiếng Anh. Một người dẫn đặt câu hỏi, ông trả lời bằng chuyện đã trải qua ở Amazon. Em đi với vai trò người tham dự, trong phòng còn có các AWS Hero và Community Builder.

### Diễn giả

- Dr. Werner Vogels, CTO của Amazon, làm ở đây được 22 năm

![Dr. Werner Vogels trả lời câu hỏi ở văn phòng AWS](/images/4-Event/event2-werner.jpg)

*Dr. Werner Vogels trả lời câu hỏi ở văn phòng AWS*

### Nội dung buổi trò chuyện

#### 1. Từ phòng nghiên cứu sang Amazon

Trước khi vào Amazon, Werner Vogels làm nghiên cứu ở Đại học Cornell. Khi Amazon mời đến nói chuyện, ông nghĩ đó chỉ là một hiệu sách, có một web server và một database là đủ. Đến nơi ông mới thấy họ tự xây mọi thứ, vì phần mềm bán sẵn không chịu nổi quy mô đó.

Ông kể về ngày 12/12, hồi đó là ngày bận nhất năm vì ai đặt trễ hơn thì khó nhận hàng trước Giáng Sinh. Đúng ngày đó cụm database quan hệ dính một lỗi chỉ xuất hiện khi tải rất cao. Hệ thống dừng cả ngày và Amazon mất hàng triệu USD. Nhà cung cấp đến và nói: đáng lẽ các anh phải test kỹ hơn.

Sau đó nhóm của ông xem lại mình dùng database để làm gì. Khoảng 70% chỉ là lấy dữ liệu theo khóa, như giỏ hàng: có mã khách thì lấy ra giỏ của khách đó. 20% nữa nằm gọn trong một bảng. Chỉ 10% thật sự cần quan hệ giữa các bảng. Vì vậy họ tự viết Dynamo, về sau có DynamoDB. Người ông hỏi chuyện này là Swami, khi đó còn là thực tập sinh, nay là phó chủ tịch phụ trách AI của AWS.

#### 2. Chuẩn bị cho lúc hỏng

Ông kể có năm cả nhóm chỉ lo đo lường. Nếu thời gian phản hồi trung vị là 1,5 giây thì con số đó không cho biết gì nhiều, vì một nửa số khách đang phải chờ lâu hơn. Amazon nhìn vào mức 99,9%.

Năm sau họ loại bỏ các điểm mà hỏng một chỗ là dừng cả hệ thống. Họ tổ chức game day, cắt mạng một data center như thể nó biến mất. Lần đầu đã báo trước cho mọi nhóm, nhóm nào cũng nói sẵn sàng, vậy mà vẫn trục trặc vì nhiều bước còn phải có người làm tay. Họ còn quên một chuyện: khi data center cũ chạy lại thì dữ liệu hai bên gộp với nhau thế nào.

Đoạn này gần với bài đo failover Route 53 em làm ở [tuần 11](../../1-worklog/1.11-week11/). Trong bài đó em cũng đo cả hai chiều, lúc chuyển sang Region dự phòng và lúc quay về.

#### 3. Chỉ trả tiền cho phần đã dùng

Làm CTO, ông ghét việc phải làm với các nhà cung cấp phần mềm. Muốn giá rẻ thì phải ký hợp đồng 5-10 năm và trả trước hàng triệu USD, trong khi không biết vài năm nữa cần bao nhiêu. Trả xong rồi thì họ không còn quan tâm đến mình.

Khi làm AWS, ông muốn đảo lại. Khách dùng bao nhiêu trả bấy nhiêu và muốn bỏ lúc nào cũng được, nên AWS ngày nào cũng phải phục vụ cho tốt. Ông so với đi ăn nhà hàng: không ai chịu đặt một khoản tiền lớn lên bàn rồi mới được vào. Ông nói mình tự hào về cách tính tiền này còn hơn cả công nghệ.

#### 4. Renaissance Developer

Người dẫn hỏi về năm phẩm chất của Renaissance Developer mà ông nêu ở [keynote re:Invent 2025](https://siliconangle.com/2025/12/05/amazon-cto-werner-vogels-foresees-rise-renaissance-developer-final-keynote-aws-reinvent/): tò mò, nghĩ theo hệ thống, biết giao tiếp, chịu trách nhiệm với thứ mình làm ra và hiểu biết rộng.

Về việc học, ông bắt đầu với Pascal, COBOL và assembly, những thứ giờ ít ai còn dùng. Ngôn ngữ và công cụ sẽ còn đổi tiếp, ai không muốn học cả đời thì nghề này không hợp. Về trách nhiệm, AI viết code sinh ra lỗi thì đó là lỗi của người dùng nó. Cơ quan quản lý hỏi đến thì không thể trả lời là do AI.

Phẩm chất bị xem nhẹ nhất theo ông là giao tiếp. Khách thường đến với một giải pháp có sẵn, kiểu "chúng tôi cần dùng AI", và việc của kỹ sư là hỏi ra vấn đề thật phía sau. Ông lấy ví dụ trang Amazon. Hỏi bên kinh doanh thì phần nào họ cũng muốn chạy được 99,99% thời gian. Nói rõ chi phí ra thì chỉ có tìm kiếm, duyệt hàng, giỏ hàng, thanh toán và đánh giá sản phẩm là phải luôn chạy. Phần gợi ý mua hàng có thể thấp hơn một chút, còn danh sách bán chạy mất hai tiếng cũng không ảnh hưởng gì.

Hiểu biết rộng không có nghĩa là bỏ chuyên môn. Người làm database vẫn phải giỏi database, nhưng nếu biết dữ liệu được dùng ra sao thì sẽ thiết kế bảng tốt hơn và chỉ cho đồng nghiệp được câu truy vấn nào đang quét cả bảng.

#### 5. AI và việc làm prototype

Amazon có quy trình làm ngược từ khách hàng: viết thông cáo báo chí, danh sách câu hỏi thường gặp và hướng dẫn sử dụng trước khi viết dòng code nào. Giờ AI giúp làm bản thử rất nhanh, nên ông nghĩ có thể làm thử trước cho rõ ý rồi mới viết các tài liệu đó. Theo ông, Kiro ra đời theo kiểu này, bắt đầu từ công cụ một nhóm nội bộ làm ra để tự dùng.

Ông cũng so AI với trình biên dịch. Không ai đọc lại mã máy, vì trình biên dịch nhận vào ngôn ngữ lập trình có quy tắc rõ ràng. AI thì nhận câu nói thường ngày, đảo hai từ là kết quả đã khác. Nó cũng không biết nói "tôi không biết". Vì vậy vẫn phải đọc code AI viết. Đọc hết thì lại chậm như cũ, nên phải chọn theo mức rủi ro: bản tóm tắt cuộc họp thì lướt qua, nội dung gửi cho khách thì phải có người duyệt.

#### 6. Tự hào về việc mình làm

Cuối buổi ông nói những việc tốt nhất của kỹ sư thường không ai thấy. Khách bấm nút mua rồi nhận hàng, không ai nghĩ đến hệ thống dự báo phía sau. Vì vậy mình phải tự có lòng tự hào với việc mình làm.

Ông cũng nhắc rằng công nghệ là làm cho con người. Con người giỏi phán đoán, sáng tạo và biết đồng cảm, AI nên hỗ trợ cho những việc đó.

### Những điều em ghi lại sau buổi này

Câu chuyện về trang Amazon dùng được cả cho dự án của sinh viên. Trước khi chọn số Region hay số bản sao, nên hỏi phần nào bắt buộc phải chạy và chạy thêm thì tốn bao nhiêu.

Em cũng ghi lại lời ông nói về kỹ sư mới: phải làm và vấp đủ lỗi ở vị trí junior rồi mới thành senior được.

![Em tại buổi Chat with Dr. Werner ngày 02/10/2026](/images/4-Event/event2-selfie.jpg)

*Em tại buổi Chat with Dr. Werner ngày 02/10/2026*
