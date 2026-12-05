---
title: "Prove It Day 02: Investigate"
date: 2026-09-12
weight: 2
chapter: false
pre: " <b> 4.2. </b> "
---

# Bài thu hoạch "Prove It Day 02: Investigate"

- Thời gian: ngày 12/09/2026, gồm các phần Learn (35 phút), Keynote (25 phút), Practice (30 phút) và mini game cuối chương trình. Phần Share (20 phút) theo kế hoạch ban đầu đã bị lược bỏ do chương trình bị trễ so với timeline.
- Địa điểm: tổ chức trực tiếp tại Tầng 26, Tòa nhà Bitexco, đường Hải Triều, Phường Sài Gòn, TP. Hồ Chí Minh (Hà Nội và Đà Nẵng tham gia online).
- Đơn vị tổ chức: **CloudThinker** phối hợp cùng **First Cloud AI Journey (FCAJ)**.

### Mục Đích Của Sự Kiện

Ngày 2 là buổi thứ hai trong chuỗi workshop **Prove It**. Nếu ngày 1 trả lời câu hỏi *"trong tài khoản có những gì?"* thì ngày 2 trả lời câu hỏi khó hơn: *"điều gì đã gây ra sự cố này, ngay lúc này?"*. Quy tắc truy cập vẫn giữ nguyên: thông tin xác thực ở lại với chủ sở hữu và agent không được thay đổi bất cứ thứ gì.

Chủ đề của ngày 2 là **Investigate**, với mục tiêu: lọc bớt nhiễu cảnh báo để chỉ giữ lại những gì đáng điều tra, kết nối một agent chỉ đọc vào cụm **Kubernetes**, đưa ra ít nhất hai giả thuyết cho một sự cố đang diễn ra, chạy truy vấn để loại bỏ một giả thuyết và nộp một bản báo cáo sự cố cho mỗi đội.

### Vai Trò Tham Gia

Mình tham gia sự kiện với vai trò là **thí sinh**, cùng đội thực hiện bài lab. Trong phần Learn và Keynote, mình lắng nghe và đặt câu hỏi cho diễn giả. Trong phần Practice, mình cùng đội kết nối cụm Kubernetes ở chế độ chỉ đọc, làm việc với agent của CloudThinker để điều tra sự cố, kiểm chứng các giả thuyết và viết báo cáo sự cố. Cuối chương trình, mình tham gia mini game cùng mọi người.

### Danh Sách Diễn Giả

- **Henry (Đức Bùi)** - Head of Engineering tại CloudThinker. Ở ngày 2, anh giới thiệu nội dung của buổi, trình bày phần lý thuyết và giải đáp thắc mắc của mọi người trước khi các đội bắt đầu làm lab.
- **Nguyễn Anh Thư** - Account Manager tại CloudThinker, đại diện CloudThinker đồng hành cùng chương trình.

### Nội Dung

Buổi workshop gồm các phần: **Learn** (35 phút), **Keynote** (25 phút), **Practice** (30 phút, không nghỉ giữa giờ) và **mini game** cuối chương trình. Phần **Share** có trong thiết kế của chương trình nhưng không diễn ra do bị cháy timeline. Quy tắc của buổi lab:

- Cụm Kubernetes chỉ được kết nối ở chế độ **read-only**, ưu tiên môi trường staging. Agent được xem nhưng không được restart, scale, deploy, chỉnh sửa và không được đọc **Secret**.
- Chủ sở hữu cụm tự kết nối trên màn hình của mình bằng một **kubeconfig chỉ đọc** (chỉ có quyền `get`, `list`, `watch`).
- **Agent đề xuất, con người quyết định**: không áp dụng bất kỳ bản sửa lỗi nào trong buổi lab.
- **Che thông tin nhạy cảm** (account ID, ARN, endpoint, hostname, dữ liệu khách hàng) trước khi chia sẻ báo cáo.
- Mỗi đội nộp **một file báo cáo** khi kết thúc phần Practice.

#### Phần 1: Learn - Từ nhiễu cảnh báo đến nguyên nhân gốc

Ngày 1 đặt ranh giới cho agent, còn ngày 2 bắt đầu sớm hơn: tín hiệu nào thật sự đáng để chú ý. Phần Learn gồm tám ý tưởng, bốn ý đầu là nền tảng về nhiễu cảnh báo, bốn ý sau được dùng trực tiếp trong lab.

**1. Không thể điều tra nếu không biết xếp hạng**

Một đêm trực sự cố không mang đến một sự cố duy nhất mà là cả một dòng cảnh báo: cảnh báo truy cập trên role production, hàng loạt dòng `AccessDenied` trong audit log, ba cảnh báo gần giống nhau từ ba service, năm lần gọi trực cho cùng một vấn đề. Phần khó nhất là chọn cái gì để điều tra. Những cách xử lý quen thuộc như tuyển thêm người trực, nâng ngưỡng cảnh báo, tắt kênh ồn ào hay thêm dashboard đều có cái giá riêng, vì mỗi cách là một quyết định ngầm về việc chấp nhận bỏ sót điều gì.

**2. Nhiễu được loại bỏ theo các lớp có thứ tự**

Pipeline xử lý tín hiệu gồm: thu nhận, loại bỏ, gom nhóm, rồi phân loại và định tuyến. Các lớp loại bỏ được xét theo thứ tự cố định và lớp nào khớp trước thì quyết định, *"thứ tự chính là chính sách"*:

| Lớp | Loại bỏ gì |
| :--- | :--- |
| **Deduplication** | Các cảnh báo lặp lại y hệt |
| **Rate limit** | Bùng phát vượt ngưỡng từ cùng một nguồn |
| **Snooze** | Tín hiệu được người dùng chủ động tạm tắt |
| **Prior verdict** | Mẫu đã từng được kết luận là nhiễu |
| **Flapping** | Metric dao động qua lại quanh ngưỡng |
| **Cascade** | Hệ quả phía sau của một tín hiệu gốc đã biết |

Trong CloudThinker, pipeline này là **Signals**, chạy bốn bước dedup, rate limit, snooze, verdict rồi mới phân loại các tín hiệu còn lại.

**3. Mọi quy tắc loại bỏ cần một lối thoát**

Một mẫu được xác nhận là nhiễu sẽ bị tắt trong 6 giờ, nếu xác nhận lại thì 24 giờ, rồi 7 ngày. Cảnh báo mức **critical** và **high** luôn vượt qua bước rate limit và verdict. Một quy tắc không có lối thoát sớm muộn sẽ che mất chính sự cố mà nó được viết ra để phát hiện.

**4. Giảm nhiễu giúp agent có chi phí hợp lý**

Nếu mỗi lần một cảnh báo dao động lại mở một cuộc điều tra RCA mới thì chi phí sẽ rất lớn. Một nhóm tín hiệu chỉ đáng điều tra khi có ít nhất một tín hiệu cần hành động, có điều gì đó mới chứ không chỉ lặp lại, và chưa có cuộc điều tra gần đây cho cùng nhóm đó. CloudThinker gom các cảnh báo liên quan vào một **incident cha** với một cuộc điều tra duy nhất.

**5. Chia nhỏ câu hỏi, không chia nhỏ công việc**

Thu thập ngữ cảnh, sau đó tách thành các **giả thuyết** đủ cụ thể để một truy vấn có thể bác bỏ. Kỹ năng quan trọng nhất là tìm ra *"truy vấn cho kết quả khác nhau tùy theo giả thuyết nào đúng"*, vì mọi truy vấn khác chỉ xác nhận điều mình đã tin sẵn. CloudThinker có thể giao các bước kiểm tra cho subagent tạm thời và gắn nhãn mỗi bước là **Found**, **Suspect**, **Ruled out** hoặc **No data** trong **Resolve → Issues**.

**6. Xảy ra trước không có nghĩa là nguyên nhân**

Ba dạng timeline không chứng minh được gì: *xảy ra sau không có nghĩa là do* (deploy lúc 10:02, độ trễ tăng lúc 10:05 nhưng không có đường nối), *cả hai đều là triệu chứng* (hai metric cùng tăng vì một thứ phía trên thay đổi) và *tác nhân đã biến mất* (lưu lượng đã hết mà hệ thống vẫn chưa hồi phục). *"Nếu không vẽ được đường nối, đó là trùng hợp, không phải nguyên nhân."* Ví dụ về database failover: failover chỉ mất 30 giây nhưng mọi client cùng mất kết nối và retry cùng lúc, đến 10:30 hệ thống vẫn chậm vì chính các lần retry đã trở thành tải.

**7. Nguyên nhân gốc là tài nguyên đã thay đổi**

Đồ thị nhân quả gồm năm loại nút:

| Loại | Ý nghĩa |
| :--- | :--- |
| **Trigger** | Sự kiện khởi phát, có thể đã kết thúc |
| **Root cause** | Tài nguyên có cấu hình lệch khỏi baseline, phiên bản trước hoặc các bản tương tự |
| **Contributing factor** | Điều kiện không chứng minh được là đã thay đổi |
| **Impact** | Những gì khách hàng bị mất, theo cách khách hàng mô tả |
| **Recovery** | Điều gì đã giúp hệ thống hồi phục, nếu có |

Việc xác định nguyên nhân gốc phải dựa vào **thời điểm thay đổi** (creation timestamp, revision history, last-applied configuration), *"không bao giờ dựa vào tài nguyên nào trông bất thường nhất lúc này"*. Tài nguyên có triệu chứng nặng nhất thường chỉ là nạn nhân.

**8. Hệ thống tự chấm điểm chính nó thì không chứng minh được gì**

Mỗi khẳng định cần bằng chứng tương ứng: "cái này gây ra cái kia" cần đường nối từ thay đổi đến tác động lên khách hàng, "bản sửa đã có hiệu quả" cần một lần kiểm tra lại thật sự, "tôi tự tin" cần một giả thuyết đối lập đã được kiểm tra và bị loại, "chính xác" cần kết luận do con người viết. Nhãn bằng chứng của CloudThinker (**Strong evidence**, **Probable**, **Possible**) tương ứng với **Verified**, **Inferred**, **Assumed** của ngày 1.

#### Phần 2: Keynote - "The Integration Problem Was a Context Problem"

Phần keynote giải thích vì sao một agent chỉ điều tra tốt khi nó tiếp cận được dữ liệu cần thiết. Vấn đề tích hợp thực chất là vấn đề về ngữ cảnh.

#### Phần 3: Practice - Điều tra sự cố trên cụm Kubernetes

Tất cả các đội cùng xử lý một sự cố có tiêu đề **"Hotel Search Degradation After Traffic Recovery"**. Lời nhắc của ban tổ chức: *dashboard sẽ không khớp với những gì người dùng gặp phải, vì vậy hãy bắt đầu từ những gì khách hàng bị mất*. Agent được đọc deployment, pod, event, log, cấu hình và telemetry lưu lượng, nhưng không được restart, scale, deploy, chỉnh sửa hay đọc Secret.

**Kết nối cụm Kubernetes:**

- Tạo service account chỉ đọc bằng manifest `cloudthinker-reader` gồm namespace, ServiceAccount, ClusterRole chỉ có quyền `get`, `list`, `watch` (không có `secrets`) và ClusterRoleBinding.
- Tạo file `cloudthinker-kubeconfig.yaml` dùng token của service account, kiểm tra bằng `kubectl --kubeconfig cloudthinker-kubeconfig.yaml get nodes`.
- Vào **Settings → Workspace → Connections**, chọn **Kubernetes**, tải file lên ô **KUBECONFIG** và bấm **Connect**.

**Tiến độ 30 phút:**

| Mốc | Bước | Hoàn thành khi |
| :--- | :--- | :--- |
| T+00 | Kết nối và đọc triệu chứng | Đã mở chat trên cụm |
| T+05 | Viết câu hỏi sự cố | Có một dòng: cái gì hỏng, với ai, từ khi nào |
| T+10 | Đưa ra ít nhất hai giả thuyết | Cả hai đều phù hợp với bằng chứng hiện có |
| T+18 | Tìm truy vấn loại bỏ một giả thuyết | Có output thô của truy vấn đó |
| T+25 | Hoàn thành báo cáo | Đã nộp file |

**Các câu hỏi đặt cho agent theo thứ tự:**

1. "Something is degraded in this cluster. Describe the symptom in terms of what a user would notice, and tell me what your role could not read."
2. "Give me at least two different explanations for this symptom that are both consistent with the evidence so far."
3. "Which single query would come out differently depending on which of those explanations is true? Run it and show me the raw output."
4. "Which resource here can you show actually changed, with a timestamp? Which ones are you only assuming changed?"

Báo cáo không có mẫu cố định, nhưng tối thiểu có năm phần:

- **01: Incident question and scope** - cái gì hỏng, với ai, từ khi nào và những gì role không đọc được.
- **02: At least two hypotheses, one ruled out** - bằng chứng cho từng giả thuyết và truy vấn đã loại bỏ giả thuyết sai.
- **03: Key evidence** - nguồn, phạm vi và thời điểm của từng bằng chứng.
- **04: Your mechanism** - cái gì gây ra cái gì, và mắt xích nào chưa chứng minh được.
- **05: Root cause vs contributing factors** - cái nào xác định được thời điểm thay đổi, cái nào không.

#### Phần 4: Mini game

Cuối chương trình, ban tổ chức tổ chức một mini game để mọi người giao lưu và ôn lại các kiến thức của buổi workshop, giúp không khí sau phần lab căng thẳng trở nên thoải mái hơn.

### Những Gì Học Được

- Hiểu cách giảm nhiễu cảnh báo bằng các lớp loại bỏ có thứ tự (**deduplication, rate limit, snooze, prior verdict, flapping, cascade**) và vì sao mọi quy tắc loại bỏ đều cần lối thoát cho cảnh báo nghiêm trọng.
- Biết cách điều tra theo hướng **giả thuyết**: luôn giữ ít nhất hai giả thuyết và tìm truy vấn có thể phân biệt chúng, thay vì chấp nhận ngay câu trả lời đầu tiên của agent.
- Phân biệt rõ **trigger**, **root cause**, **contributing factor**, **impact** và **recovery**, đặc biệt là nguyên nhân gốc phải là tài nguyên có thay đổi được xác định thời điểm.
- Hiểu rằng thứ tự thời gian không phải là bằng chứng nhân quả, và tài nguyên có triệu chứng nặng nhất thường chỉ là nạn nhân.
- Biết cách kết nối an toàn một cụm Kubernetes cho agent bằng service account chỉ đọc, RBAC giới hạn ở `get`, `list`, `watch` và không cấp quyền đọc Secret.
- Hiểu rằng một báo cáo ghi rõ "chưa đủ bằng chứng" kèm log vẫn là một báo cáo hoàn chỉnh, còn một kết luận tự tin mà không có đường nối thì ít giá trị hơn.

### Ứng Dụng Vào Công Việc

Những kiến thức từ ngày 2 gắn trực tiếp với phần việc tracing và messaging của mình trong project RideNow:

- Khi điều tra sự cố trên EKS, bắt đầu từ triệu chứng người dùng gặp phải, sau đó dùng service map và trace trên **AWS X-Ray** để vẽ được đường nối từ thay đổi đến tác động, thay vì chỉ dựa vào thứ tự thời gian.
- Ví dụ database failover và retry không giới hạn rất giống với rủi ro của luồng SNS/SQS: consumer retry liên tục có thể tự tạo tải, vì vậy cần giới hạn `maxReceiveCount`, có DLQ và consumer idempotent.
- Lọc span nhiễu trong ADOT Collector (SQS `ReceiveMessage` rỗng, health check) chính là một dạng giảm nhiễu tín hiệu để trace list chỉ còn những gì đáng xem.
- Khi cấp quyền cho công cụ giám sát hoặc agent vào cụm Kubernetes, chỉ cấp RBAC chỉ đọc và không cấp quyền đọc Secret.
- Áp dụng cấu trúc báo cáo năm phần cho các báo cáo sự cố của nhóm, ghi rõ giả thuyết đã bị loại và lý do.

### Trải Nghiệm Trong Sự Kiện

So với ngày 1, ngày 2 có thời gian thực hành ngắn hơn và áp lực hơn, vì chỉ có 30 phút để đi từ triệu chứng đến nguyên nhân gốc. Điều này buộc cả đội phải làm việc có phương pháp: viết câu hỏi sự cố trước, giữ hai giả thuyết và tập trung tìm đúng truy vấn có thể phân biệt chúng.

Điều mình ấn tượng nhất là cách phân biệt giữa nguyên nhân gốc và tài nguyên "trông bất thường nhất". Trước đây mình thường nhìn vào chỗ có lỗi rõ nhất để kết luận, nhưng qua buổi này mình hiểu rằng chỗ đó thường chỉ là nạn nhân. Mini game cuối chương trình giúp mọi người thư giãn và ôn lại kiến thức sau một buổi lab nhiều thử thách.

### Hình Ảnh Minh Chứng Tham Gia Sự Kiện

![Prove It Day 02](/buildrathon-workshop-ridenow/images/4-EventParticipated/4.2-Event2/day2.1.png)

![Prove It Day 02](/buildrathon-workshop-ridenow/images/4-EventParticipated/4.2-Event2/day2.2.png)

![Prove It Day 02](/buildrathon-workshop-ridenow/images/4-EventParticipated/4.2-Event2/day2.3.png)
