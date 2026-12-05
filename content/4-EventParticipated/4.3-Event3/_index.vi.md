---
title: "Prove It Day 03: Prove It Arena"
date: 2026-09-19
weight: 3
chapter: false
pre: " <b> 4.3. </b> "
---

# Bài thu hoạch "Prove It Day 03: Prove It Arena"

- Thời gian: ngày 19/09/2026, thời lượng khoảng 150 phút.
- Địa điểm: tổ chức trực tiếp tại Tầng 26, Tòa nhà Bitexco, đường Hải Triều, Phường Sài Gòn, TP. Hồ Chí Minh (Hà Nội và Đà Nẵng tham gia online).
- Đơn vị tổ chức: **CloudThinker** phối hợp cùng **First Cloud AI Journey (FCAJ)**.
- Kết quả của đội: **2nd Runner-up**.

### Mục Đích Của Sự Kiện

Ngày 3 là ngày cuối cùng và cũng là vòng thi chính thức của chuỗi **Prove It**. Các đội được giao hai môi trường cloud hoàn toàn xa lạ, một đồng hồ đếm ngược và một **AI judge** chỉ nhìn thấy những gì đội viết ra. Cuộc thi gồm hai vòng có tính điểm:

- **Vòng 1 - Find the Gaps:** rà soát môi trường ở chế độ chỉ đọc theo các trụ cột của AWS Well-Architected.
- **Vòng 2 - Find the Cause:** điều tra một sự cố và truy ra nguyên nhân gốc.

Mỗi vòng, mỗi đội nộp một báo cáo Markdown để AI judge chấm điểm. Đây là dịp để áp dụng toàn bộ những gì đã học ở ngày 1 (đặt ranh giới, gắn nhãn bằng chứng) và ngày 2 (giả thuyết, nguyên nhân gốc) trong điều kiện áp lực thời gian thật sự.

### Vai Trò Tham Gia

Mình tham gia với vai trò là **thí sinh**, thi đấu cùng đội ở cả hai vòng. Mình cùng đội làm việc với agent của CloudThinker để rà soát môi trường, kiểm chứng các phát hiện, điều tra sự cố và viết báo cáo nộp cho AI judge.

### Danh Sách Diễn Giả

- **Nguyễn Anh Thư** - Account Manager tại CloudThinker, MC của chương trình, phụ trách mở đầu và dẫn dắt buổi thi.
- **Nguyễn Gia Hưng** - Head of Solutions Architect - Vietnam & Cambodia | Champion Authorized Instructor, đại diện FCAJ. Anh có phần chia sẻ và truyền cảm hứng, cổ vũ tinh thần cho các đội trước khi bước vào thi.
- **Henry (Đức Bùi)** - Head of Engineering tại CloudThinker, diễn giả của cả ba ngày. Ở ngày 3, anh trình bày tổng quan thể lệ, nội quy và cách chấm điểm của cuộc thi trước khi các đội bắt đầu.

### Nội Dung

#### Phần 1: Mở đầu chương trình

Chị Thư làm MC mở đầu chương trình. Tiếp theo là phần chia sẻ của anh **Nguyễn Gia Hưng**: anh chia sẻ với mọi người và cổ vũ tinh thần cho các đội trước khi bước vào vòng thi chính thức.

#### Phần 2: Chia sẻ bài làm ngày 2

Đội có thành tích cao và ấn tượng nhất của ngày 2 lên trình bày bài làm của mình: cách đội đặt câu hỏi sự cố, các giả thuyết đã đưa ra, truy vấn đã dùng để loại bỏ giả thuyết sai và cách xác định nguyên nhân gốc. Đây là phần mà ngày 1 và ngày 2 không có do bị cháy timeline, nên rất hữu ích để các đội so sánh cách làm của mình trước khi thi.

#### Phần 3: Phổ biến thể lệ cuộc thi

Anh Henry trình bày tổng quan thể lệ và nội quy:

- **Read-only:** agent được xem tài nguyên, cấu hình, telemetry và log, nhưng không được thay đổi gì và không được đọc Secret.
- **Không dùng credentials:** các đội tham gia bằng **team code**, môi trường do ban tổ chức vận hành.
- **Không thực thi gì:** mọi thay đổi trong báo cáo chỉ là đề xuất, kèm người chịu trách nhiệm phê duyệt.
- **Mỗi đội từ 1 đến 5 người**, chỉ cần một laptop.
- **Mỗi vòng một báo cáo Markdown**, được **Save version** thoải mái, nhưng chỉ bản bấm **Mark final & grade** mới được chấm.
- **Ba lượt chấm mỗi vòng**, giữa hai lượt có **cooldown 3 phút**, điểm cao nhất trong vòng được tính. Không nộp bản final thì vòng đó được 0 điểm. Nếu bằng điểm, đội đánh dấu final sớm hơn thắng.
- **AI judge** chấm mỗi bản final ba lần và lấy trung vị, trả về điểm kèm một ghi chú ngắn để đội cải thiện ở lượt sau, nhưng không bao giờ tiết lộ đáp án. Ở vòng 2, đội không được xem điểm của mình cho tới phần công bố kết quả.

Một số nguyên tắc chấm điểm được nhấn mạnh: *"Một phát hiện được chứng minh có giá trị hơn năm phát hiện đoán mò"*, báo cáo tự ghi rõ lỗ hổng của mình được đánh giá cao hơn báo cáo che giấu nó, và một câu trả lời chỉ nêu triệu chứng sẽ bị xem như phỏng đoán.

#### Phần 4: Bắt đầu thi - và sự cố ngoài kịch bản

Các đội vào **arena.cloudthinker.io**, nhập mã đội để vào **Team console**. Ngay khi cuộc thi bắt đầu, trang **cloudthinker.io bị sập**, ban tổ chức phải khẩn trương khắc phục sự cố. Vì vậy thời gian làm bài vốn đã ít lại càng trở nên gay cấn. Đây cũng là một tình huống "sự cố thật" khá thú vị, đúng với tinh thần điều tra sự cố của chương trình.

#### Vòng 1: Find the Gaps

- **Nhiệm vụ:** rà soát môi trường ở chế độ chỉ đọc, dùng các trụ cột **Cost Optimization, Security, Performance Efficiency, Reliability, Operational Excellence** làm khung, không phải chỉ tiêu bắt buộc.
- **Cách làm:** hỏi agent môi trường này có gì bất thường so với mặc định, yêu cầu phân biệt rủi ro thật có bằng chứng với những thứ chỉ trông đáng lo, sau đó gắn nhãn **Verified / Inferred / Assumed / Blocked** cho từng phát hiện.
- **Báo cáo:** ba phần gồm *What we looked at*, *What we would fix* (xếp theo mức độ ảnh hưởng) và *What needs a person*.
- **Kết quả của đội:** **3/10**. Đây là kết quả chưa tốt. Thời gian vòng 1 ngắn, lại bị ảnh hưởng bởi sự cố của trang web, nên đội chưa kịp củng cố bằng chứng cho các phát hiện trước khi hết giờ.

#### Vòng 2: Find the Cause

- **Nhiệm vụ:** truy vết một sự cố tới nguyên nhân gốc.
- **Cách làm:** đọc triệu chứng theo cách khách hàng mô tả trước khi nhìn vào dashboard, viết câu hỏi sự cố (cái gì hỏng, với ai, từ khi nào), đưa ra ít nhất hai giả thuyết cùng truy vấn có thể loại bỏ từng giả thuyết, rồi xác định tài nguyên có thay đổi được ghi nhận thời điểm.
- **Báo cáo:** năm phần gồm *Question and scope*, *Hypotheses, one ruled out*, *Evidence*, *Mechanism* và *Root cause and response*.
- **Kết quả của đội:** sau vòng 1, đội rút kinh nghiệm, nộp bản final sớm để tận dụng ghi chú của AI judge và tập trung vào bằng chứng thay vì số lượng phát hiện. Đội đã bứt phá và đạt **63/70** điểm.

#### Phần 5: Công bố kết quả

Điểm của cả hai vòng được công bố cùng lúc, sau đó ban tổ chức giải thích đáp án của từng vòng. Nhờ màn bứt phá ở vòng 2, đội mình đạt giải **2nd Runner-up**.

### Những Gì Học Được

- Áp dụng trọn vẹn quy trình của ngày 1 và ngày 2 trong điều kiện thi đấu: đặt phạm vi, gắn nhãn bằng chứng, giữ nhiều giả thuyết và tìm truy vấn phân biệt chúng.
- Hiểu rõ hơn về khung **AWS Well-Architected** khi dùng các trụ cột làm khung để rà soát một môi trường lạ.
- Nhận ra giá trị của việc **nộp sớm để lấy phản hồi**: ghi chú của AI judge ở lượt đầu giúp đội biết cần cải thiện ở đâu, có giá trị hơn nhiều so với vài phút viết thêm.
- Hiểu rằng **chất lượng bằng chứng quan trọng hơn số lượng phát hiện**, và việc ghi rõ phần không kiểm chứng được là điểm cộng chứ không phải điểm trừ.
- Rèn kỹ năng làm việc nhóm và giữ bình tĩnh khi có sự cố ngoài dự kiến và áp lực thời gian.

### Ứng Dụng Vào Công Việc

- Dùng các trụ cột của AWS Well-Architected làm checklist để tự rà soát hạ tầng RideNow, đặc biệt là Security, Reliability và Cost Optimization.
- Khi điều tra sự cố trong luồng SNS/SQS hoặc trên EKS, luôn bắt đầu từ triệu chứng phía người dùng, dùng trace trên X-Ray để chứng minh đường nối từ thay đổi đến tác động.
- Áp dụng tư duy "phản hồi sớm": đưa bản nháp cho nhóm review sớm thay vì cố hoàn thiện một mình rồi mới gửi.
- Mỗi đề xuất thay đổi trong báo cáo kỹ thuật đều ghi rõ người phê duyệt và cách kiểm tra sau khi thay đổi.

### Trải Nghiệm Trong Sự Kiện

Ngày 3 là ngày đáng nhớ nhất của chuỗi Prove It. Phần chia sẻ của anh Hưng giúp mọi người có thêm tinh thần trước khi thi, và phần trình bày của đội xuất sắc ngày 2 cho mình thấy cách một bài làm tốt được trình bày như thế nào.

Cuộc thi diễn ra rất gay cấn, nhất là khi trang cloudthinker.io bị sập ngay lúc bắt đầu. Vòng 1 đội chỉ đạt 3/10, khiến cả đội khá áp lực. Nhưng chính kết quả đó giúp đội nhìn lại cách làm: thay vì liệt kê nhiều phát hiện, đội tập trung chứng minh từng điểm bằng output thô và nộp sớm để nhận phản hồi. Nhờ vậy đội bứt phá ở vòng 2 với 63/70 điểm và giành giải **2nd Runner-up**. Đây là bài học rất thực tế về việc rút kinh nghiệm nhanh và không bỏ cuộc khi bắt đầu không thuận lợi.

### Hình Ảnh Minh Chứng Tham Gia Sự Kiện

![Prove It Day 03](/buildrathon-workshop-ridenow/images/4-EventParticipated/4.3-Event3/day3.1.png)

![Prove It Day 03](/buildrathon-workshop-ridenow/images/4-EventParticipated/4.3-Event3/day3.2.png)

![Prove It Day 03](/buildrathon-workshop-ridenow/images/4-EventParticipated/4.3-Event3/day3.3.png)

![Prove It Day 03](/buildrathon-workshop-ridenow/images/4-EventParticipated/4.3-Event3/day3.4.png)

![Prove It Day 03](/buildrathon-workshop-ridenow/images/4-EventParticipated/4.3-Event3/day3.5.png)
