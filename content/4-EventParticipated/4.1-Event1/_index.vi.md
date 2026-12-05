---
title: "Prove It Day 01: Govern"
date: 2026-09-05
weight: 1
chapter: false
pre: " <b> 4.1. </b> "
---

# Bài thu hoạch "Prove It Day 01: Govern"

- Thời gian: ngày 05/09/2026, gồm hai phần Learn (35 phút) và Practice (95 phút). Phần Share (20 phút) theo kế hoạch ban đầu đã bị lược bỏ do chương trình bị trễ so với timeline.
- Địa điểm: tổ chức trực tiếp tại Tầng 26, Tòa nhà Bitexco, đường Hải Triều, Phường Sài Gòn, TP. Hồ Chí Minh (Hà Nội và Đà Nẵng tham gia online).
- Đơn vị tổ chức: **CloudThinker** phối hợp cùng **First Cloud AI Journey (FCAJ)**.

### Mục Đích Của Sự Kiện

**Prove It** là chuỗi workshop thực hành gồm ba ngày do CloudThinker và FCAJ cùng tổ chức. Ở mỗi ngày, người tham gia cấp cho một AI agent quyền **chỉ đọc (read-only)** vào môi trường cloud, dùng agent để điều tra, rồi tự kiểm chứng từng nhận định trước khi ký tên vào báo cáo. Ba ngày của chuỗi gồm:

- **Day 01: Govern** - đặt ranh giới cho agent trước khi nó chạm vào tài khoản cloud, sau đó rà soát một tài khoản AWS ở chế độ chỉ đọc.
- **Day 02: Investigate** - điều tra một sự cố đang diễn ra trên cụm Kubernetes và tìm ra nguyên nhân gốc thật sự.
- **Day 03: Prove It Arena** - vòng thi chính thức, rà soát một môi trường lạ và truy vết sự cố, báo cáo được chấm bởi AI judge.

Ngày 1 có chủ đề **Govern**, với mục tiêu: kết nối một agent chỉ đọc vào tài khoản AWS, hỏi agent nên tối ưu những gì, gắn nhãn mọi nhận định theo mức độ có bằng chứng, và nộp một bản báo cáo tối ưu hóa cho mỗi đội. Thông điệp chính của ngày là: một repository code là thư mục có thể hoàn tác, còn tài khoản cloud là một hệ thống đang chạy thật. Agent có thể vượt qua mọi bài test trong repo mà vẫn sai về tài khoản của bạn, vì vậy phải đặt kiểm soát và đòi hỏi bằng chứng trước.

### Vai Trò Tham Gia

Mình tham gia sự kiện với vai trò là **thí sinh**, cùng đội thực hiện bài lab. Trong phần Learn, mình lắng nghe phần giới thiệu và đặt câu hỏi cho diễn giả. Trong phần Practice, mình cùng đội kết nối tài khoản AWS, làm việc với agent của CloudThinker, gắn nhãn các nhận định và viết báo cáo tối ưu hóa để nộp khi hết giờ làm bài.

### Danh Sách Diễn Giả

- **Henry (Đức Bùi)** - Head of Engineering tại CloudThinker. Anh là diễn giả của cả ba ngày. Ở ngày 1, anh giới thiệu nội dung của cả chuỗi Prove It, trình bày phần lý thuyết và giải đáp thắc mắc của mọi người trước khi các đội bắt đầu làm lab.
- **Nguyễn Anh Thư** - Account Manager tại CloudThinker, đại diện CloudThinker đồng hành cùng chương trình.

### Nội Dung

Buổi workshop gồm hai phần: **Learn** (35 phút) và **Practice** (95 phút). Phần **Share** (trình bày và bình chọn) có trong thiết kế của chương trình nhưng không diễn ra do bị cháy timeline. Trước khi bắt đầu, ban tổ chức nêu rõ các quy tắc của buổi lab:

- Tài khoản AWS chỉ được kết nối ở chế độ **read-only**, ưu tiên tài khoản staging hoặc sandbox.
- **Thông tin xác thực ở lại với chủ tài khoản**: chủ tài khoản tự kết nối trên màn hình của mình bằng IAM role chỉ đọc và tắt **Allow writes**.
- **Agent đề xuất, con người quyết định**: không áp dụng bất kỳ thay đổi nào trong buổi lab.
- **Che thông tin nhạy cảm** (account ID, ARN, endpoint, hostname, dữ liệu khách hàng) trước khi chia sẻ báo cáo.
- Mỗi đội nộp **một file báo cáo** khi kết thúc phần Practice.

#### Phần 1: Learn - Năm ý tưởng trở thành năm quy tắc trong lab

**1. Agent = model + môi trường**

Một agent gồm mục tiêu, ngữ cảnh, model, công cụ và môi trường, hoạt động theo vòng lặp: hành động, quan sát, hành động tiếp, kiểm tra, dừng. Model quyết định gọi công cụ nào và đọc kết quả ra sao, còn môi trường quyết định có những công cụ nào, mỗi lệnh gọi được làm gì và có hoàn tác được không. *"Một model tốt hơn đưa ra lựa chọn tốt hơn, nhưng không thể làm điều mà bạn không cho phép."*

**2. Cloud không có một ranh giới workspace duy nhất**

Khác với repo (một thư mục, sai thì dễ phát hiện và hoàn tác), cloud gồm nhiều account, region và role, sai thì ảnh hưởng ngay tới người dùng thật và có khi không hoàn tác được. Điểm dễ bị bỏ qua là **khả năng nhìn thấy**: agent không nhắc đến một tài nguyên không có nghĩa là tài nguyên đó không tồn tại, có thể role không được phép xem. Trong CloudThinker, ranh giới nằm ngoài agent ở hai chỗ: **IAM role** của kết nối AWS và thiết lập **Approvals**.

**3. Auto-approve cần một ý định được viết ra**

Khi không có ai đang ra lệnh (ví dụ một cảnh báo kích hoạt agent lúc 3 giờ sáng), bộ duyệt tự động chỉ có các mặc định của nó. Vì vậy ý định phải được viết thành văn bản, gồm: **Runbook** (làm gì), **Boundary** (đến đâu), **Permission** (điều gì khả thi), **Human approval** (ai ký duyệt trước bước không thể hoàn tác) và **Audit log** (điều gì đã xảy ra). Trong CloudThinker, việc này do **Approvals** đảm nhận: các Rule được xét trước, sau đó chế độ **Manual** hoặc **Auto** của workspace quyết định hành động nào vẫn cần người duyệt.

**4. Một lệnh gọi công cụ đi qua nhiều lớp**

Một lệnh gọi đi qua các lớp: agent → sandbox → permission mode (Approvals) → IAM role → tài nguyên AWS. Mỗi lớp chỉ chặn được một số thứ và không nhìn thấy những thứ khác. Câu chốt của phần này: *"Sandbox bảo vệ laptop. Chỉ IAM mới bảo vệ được tài khoản của bạn."* Đó là lý do role trong lab là chỉ đọc ở tầng IAM, không chỉ dặn bằng lời trong prompt.

**5. Mọi nhận định về cloud cần nguồn, phạm vi và thời điểm**

Với mỗi dòng agent trả về, cần hỏi ba câu: **Source** (lệnh gọi nào tạo ra nó?), **Scope** (account, region, role nào?) và **Time** (đúng vào lúc nào?). Sau đó gắn một trong bốn nhãn:

| Nhãn | Ý nghĩa | Cách xử lý |
| :--- | :--- | :--- |
| **Verified** | Output thô chứng minh được | Hành động dựa trên nó |
| **Inferred** | Suy luận từ một sự thật đã kiểm chứng | Kiểm tra lại trước khi dùng |
| **Assumed** | Chưa có gì chứng minh | Kiểm chứng hoặc bỏ ra |
| **Blocked** | Role không có quyền xem | Ghi lại, đây vẫn là một kết quả hợp lệ |

*"Một phát hiện chỉ mạnh bằng bước yếu nhất của nó"*, và "không đủ bằng chứng" cũng là một câu trả lời hợp lệ.

#### Phần 2: Practice - Rà soát tài khoản AWS cùng agent chỉ đọc

Đề bài: **"Bạn sẽ tối ưu những gì trong tài khoản AWS này?"** Mỗi đội dùng một agent chỉ đọc và nộp một báo cáo. Các bước thực hiện:

- **Thiết lập workspace và phạm vi (10 phút):** đăng nhập CloudThinker, mời các thành viên vào cùng workspace qua **Settings → Workspace → Members**, viết câu hỏi và điểm dừng của agent ở đầu báo cáo.
- **Kết nối tài khoản AWS (10 phút):** vào **Settings → Workspace → Connections**, chọn **Amazon Web Services** theo phương thức **Role-Based**, chạy script trong **AWS CloudShell** để tạo role `CloudThinkerAccessRole` chỉ gắn policy `ReadOnlyAccess` (trust policy có điều kiện `sts:ExternalId`), dán Role ARN và bấm **Connect**. Sau đó tắt **Allow writes** để CloudThinker từ chối mọi thay đổi ngay cả trước khi tới AWS.
- **Khám phá cùng agent (25 phút):** đặt câu hỏi và yêu cầu agent đưa ra bằng chứng thay vì danh sách best practice chung chung, ví dụ:
  - "Give me an overview of this AWS account: regions in use, main services, and what your role could not read."
  - "What would you optimize in this account for cost? For each item, show the call you made and the raw output."
  - "Which of these findings can you prove from the output you already have, and which are inferences?"
- **Gắn nhãn và viết báo cáo (40 phút):** mở từng lệnh gọi trong khung chat để lấy output thô, gắn nhãn cho từng nhận định và đưa output vào phụ lục kèm thời điểm sao chép.

Báo cáo không có mẫu cố định, nhưng tối thiểu có ba phần:

- **01: What you looked at** - account, region, role và những gì role không xem được.
- **02: What you'd optimize** - từng phát hiện kèm nguồn, phạm vi, thời điểm và nhãn, sắp xếp theo mức độ ảnh hưởng.
- **03: What happens next** - thay đổi nào cần người duyệt, phát hiện nào đã bị loại bỏ và vì sao.

### Những Gì Học Được

- Hiểu rõ cấu trúc của một AI agent và sự khác biệt giữa **model** (đưa ra lựa chọn) và **môi trường** (giới hạn những gì có thể làm).
- Hiểu vì sao ranh giới an toàn phải nằm ở môi trường, cụ thể là **IAM role** và **Approvals**, chứ không chỉ nằm trong prompt.
- Biết cách tạo kết nối AWS an toàn cho agent bằng IAM role chỉ đọc, **External ID** và policy `ReadOnlyAccess`, đồng thời mọi lệnh gọi của agent đều được ghi lại trong **CloudTrail**.
- Nắm được nguyên tắc **least privilege** và khái niệm **bounded task** (mục tiêu, phạm vi, công cụ được phép và điểm dừng).
- Biết cách đánh giá nhận định của agent bằng ba câu hỏi **Source - Scope - Time** và bốn nhãn **Verified, Inferred, Assumed, Blocked**.
- Hiểu rằng phát hiện bị loại bỏ và kiểm tra bị chặn đều là kết quả hợp lệ; thất bại thật sự là giữ lại một nhận định không có bằng chứng như thể nó đúng.
- Rèn kỹ năng viết báo cáo ngắn gọn dựa trên bằng chứng: *"Một báo cáo ngắn với bằng chứng mạnh tốt hơn một danh sách dài các best practice."*

### Ứng Dụng Vào Công Việc

Những kiến thức từ ngày 1 có thể áp dụng trực tiếp vào project RideNow và công việc sau này:

- Khi dùng AI agent hoặc công cụ tự động với tài khoản AWS của dự án, luôn cấp quyền qua IAM role chỉ đọc và chỉ mở rộng quyền khi thật sự cần.
- Áp dụng nguyên tắc least privilege cho các IAM role của service, như các role IRSA cho từng service và role chỉ có quyền ghi X-Ray của ADOT Collector trong RideNow.
- Khi rà soát chi phí và bảo mật, ghi rõ nguồn, phạm vi và thời điểm của mỗi phát hiện, thay vì đưa ra danh sách khuyến nghị chung chung.
- Mọi thay đổi có thể gây mất dữ liệu phải có người phê duyệt trước, và giữ lại audit trail để kiểm tra về sau.
- Áp dụng cách viết báo cáo ba phần (đã xem gì, nên tối ưu gì, bước tiếp theo) cho các báo cáo kỹ thuật của nhóm.

### Trải Nghiệm Trong Sự Kiện

Buổi workshop được tổ chức theo hướng thực hành, phần lý thuyết ngắn gọn và mỗi ý tưởng đều được chuyển thành một quy tắc áp dụng ngay trong lab. Phần giới thiệu và giải đáp của anh Henry giúp mình hiểu rõ mục tiêu của cả chuỗi Prove It trước khi bắt tay vào làm.

Điều mình ấn tượng nhất là cách tiếp cận "đòi bằng chứng" khi làm việc với AI agent. Thay vì tin ngay vào câu trả lời của agent, mình phải mở từng lệnh gọi, đọc output thô và tự gắn nhãn cho từng nhận định. Việc này giúp mình nhận ra nhiều câu trả lời nghe rất hợp lý nhưng thực chất chỉ là suy luận hoặc giả định. Đây là một buổi workshop hữu ích, giúp mình có cách nhìn cẩn trọng và có trách nhiệm hơn khi đưa AI vào vận hành hệ thống cloud.

### Hình Ảnh Minh Chứng Tham Gia Sự Kiện

![Prove It Day 01](/buildrathon-workshop-ridenow/images/4-EventParticipated/4.1-Event1/day1.png)

![Prove It Day 01](/buildrathon-workshop-ridenow/images/4-EventParticipated/4.1-Event1/day1.1.png)
