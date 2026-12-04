---
title: "Worklog Tuần 3"
date: 2026-10-26
weight: 3
chapter: false
pre: " <b> 1.3. </b> "
---

### Mục tiêu tuần 3:

* Hiểu sâu về Amazon SNS: topic, subscription, các giao thức nhận tin, raw message delivery và subscription filter policy.
* Hiểu sâu về Amazon SQS: standard queue và FIFO queue, visibility timeout, long polling, cơ chế xóa message sau khi xử lý.
* Nắm vững mô hình fan-out SNS → SQS và cách lọc sự kiện để mỗi queue chỉ nhận đúng loại sự kiện cần xử lý.
* Hiểu dead-letter queue (DLQ), redrive policy, `maxReceiveCount` và vì sao consumer phải idempotent.
* Dựng được luồng sự kiện của RideNow ở local bằng LocalStack trước khi triển khai lên AWS.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| :-: | :--- | :----------: | :-------------: | :--- |
| 2 | - Tìm hiểu Amazon SNS: <br>&emsp; + Topic, publisher, subscriber <br>&emsp; + Các giao thức subscription: SQS, Lambda, HTTP/S, email <br>&emsp; + Message attributes và raw message delivery <br>&emsp; + Subscription filter policy, phạm vi lọc theo `MessageAttributes` và `MessageBody` <br> - **Thực hành:** <br>&emsp; + Tạo SNS topic, đăng ký email subscription và publish thử message trên console | 26/10/2026 | 26/10/2026 | - [Amazon SNS Developer Guide](https://docs.aws.amazon.com/sns/latest/dg/welcome.html) <br> - [SNS message filtering](https://docs.aws.amazon.com/sns/latest/dg/sns-message-filtering.html) |
| 3 | - Tìm hiểu Amazon SQS: <br>&emsp; + Standard queue và FIFO queue <br>&emsp; + Visibility timeout, message retention <br>&emsp; + Short polling và long polling <br>&emsp; + Vòng đời message: nhận, xử lý, xóa <br> - **Thực hành:** <br>&emsp; + Tạo SQS queue, gửi, nhận và xóa message bằng AWS CLI <br>&emsp; + Thử để message hết visibility timeout và quan sát message quay lại queue | 27/10/2026 | 27/10/2026 | - [Amazon SQS Developer Guide](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/welcome.html) |
| 4 | - Tìm hiểu mô hình fan-out SNS → SQS: <br>&emsp; + Một topic gửi sự kiện tới nhiều queue <br>&emsp; + SQS access policy cho phép SNS gửi message vào queue <br>&emsp; + Dùng filter policy để mỗi queue chỉ nhận sự kiện cần thiết <br> - Tìm hiểu dead-letter queue: <br>&emsp; + Redrive policy và `maxReceiveCount` <br>&emsp; + Redrive message từ DLQ về queue gốc <br>&emsp; + At-least-once delivery và vì sao consumer phải idempotent <br> - **Thực hành:** <br>&emsp; + Dựng một topic và hai queue có filter policy, kèm DLQ cho mỗi queue trên console | 28/10/2026 | 28/10/2026 | - [Fanout to Amazon SQS queues](https://docs.aws.amazon.com/sns/latest/dg/sns-sqs-as-subscriber.html) <br> - [Amazon SQS dead-letter queues](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-dead-letter-queues.html) |
| 5 | - Thiết kế luồng sự kiện cho RideNow: <br>&emsp; + Một SNS topic chung cho mọi sự kiện <br>&emsp; + Queue `matching` chỉ nhận `trip.requested` <br>&emsp; + Queue `payment` chỉ nhận `trip.completed` và `trip.cancelled` <br>&emsp; + Queue `notifications` nhận tất cả sự kiện <br>&emsp; + Mỗi queue có một DLQ, `maxReceiveCount` = 5 <br> - Trao đổi với các bạn phụ trách trip-service, payment-service, matching-service và notification-worker để thống nhất tên và dữ liệu của từng sự kiện. | 29/10/2026 | 29/10/2026 | |
| 6 | - Tìm hiểu LocalStack để giả lập SNS và SQS ở local. <br> - **Thực hành:** <br>&emsp; + Viết script khởi tạo trong `localstack/init/ready.d`: tạo topic, ba queue, ba DLQ, subscription và filter policy <br>&emsp; + Thêm healthcheck trong Docker Compose để các service chỉ khởi động khi đủ 3 subscription <br>&emsp; + Publish thử sự kiện bằng `awslocal` và kiểm tra message vào đúng queue | 30/10/2026 | 30/10/2026 | - [LocalStack Docs](https://docs.localstack.cloud/) <br> - [LocalStack Init Hooks](https://docs.localstack.cloud/references/init-hooks/) |

### Kết quả đạt được tuần 3:

* Hiểu rõ các khái niệm cốt lõi của Amazon SNS:
  * Topic, publisher, subscriber và các giao thức subscription
  * Raw message delivery giúp SQS nhận đúng nội dung sự kiện, không bị bọc thêm lớp JSON của SNS
  * Subscription filter policy để lọc sự kiện theo thuộc tính hoặc theo nội dung message
* Hiểu rõ các khái niệm cốt lõi của Amazon SQS:
  * Khác biệt giữa standard queue và FIFO queue
  * Visibility timeout, long polling và vòng đời của một message
* Nắm vững mô hình fan-out SNS → SQS: một sự kiện được phát một lần và được nhiều service nhận độc lập, các service không cần biết đến nhau.
* Hiểu cơ chế dead-letter queue và redrive policy:
  * Message lỗi quá `maxReceiveCount` lần sẽ được chuyển sang DLQ thay vì chặn queue
  * SQS đảm bảo at-least-once delivery nên consumer phải xử lý idempotent để không bị trùng
* Hoàn thành thiết kế luồng sự kiện cho RideNow gồm một SNS topic, ba SQS queue (`matching`, `payment`, `notifications`) có filter policy và ba DLQ, được các bạn phụ trách service liên quan thống nhất.
* Dựng thành công luồng sự kiện ở local bằng LocalStack:
  * Script khởi tạo tự động tạo đủ topic, queue, DLQ, subscription và filter policy mỗi khi LocalStack khởi động
  * Healthcheck trong Docker Compose đảm bảo hạ tầng messaging sẵn sàng trước khi các service chạy
  * Kiểm tra được sự kiện được định tuyến đúng queue mà không tốn chi phí AWS
