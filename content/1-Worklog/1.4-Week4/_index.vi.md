---
title: "Worklog Tuần 4"
date: 2026-11-02
weight: 4
chapter: false
pre: " <b> 1.4. </b> "
---

### Mục tiêu tuần 4:

* Chuyển thiết kế messaging từ LocalStack lên AWS bằng một stack CloudFormation: SNS topic, ba SQS queue, ba DLQ, subscription và filter policy.
* Tích hợp phía publish vào các service: phát sự kiện lên SNS chỉ sau khi transaction đã commit.
* Tích hợp phía consume: đọc SQS bằng long polling, chỉ xóa message sau khi xử lý thành công, để message lỗi tự chuyển sang DLQ.
* Đảm bảo các consumer xử lý idempotent, vì SQS có thể giao một message nhiều lần.
* Viết test cho luồng SNS → SQS và kiểm tra end-to-end trên AWS.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| :-: | :--- | :----------: | :-------------: | :--- |
| 2 | - Viết template CloudFormation `05-messaging.yaml`: <br>&emsp; + SNS topic `ridenow-prod-events` <br>&emsp; + Ba queue `matching`, `payment`, `notifications`, mỗi queue một DLQ <br>&emsp; + Bật mã hóa SSE-SQS, visibility timeout 60 giây, DLQ giữ message 14 ngày <br>&emsp; + Redrive policy với `maxReceiveCount` là tham số của stack <br> - **Thực hành:** <br>&emsp; + Deploy stack lên tài khoản AWS của nhóm và kiểm tra tài nguyên trên console | 02/11/2026 | 02/11/2026 | - [AWS::SNS::Topic](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-resource-sns-topic.html) <br> - [AWS::SQS::Queue](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-resource-sqs-queue.html) |
| 3 | - Hoàn thiện phần subscription trong template: <br>&emsp; + Ba subscription SNS → SQS với raw message delivery <br>&emsp; + Filter policy theo trường `type` trong nội dung message (`FilterPolicyScope: MessageBody`) <br>&emsp; + SQS queue policy chỉ cho phép đúng topic gửi message vào queue <br> - Xuất ARN của topic và URL của các queue qua Outputs để các stack và service khác dùng. <br> - **Thực hành:** <br>&emsp; + Publish thử từng loại sự kiện bằng AWS CLI và kiểm tra message vào đúng queue | 03/11/2026 | 03/11/2026 | - [SNS subscription filter policies](https://docs.aws.amazon.com/sns/latest/dg/sns-subscription-filter-policies.html) <br> - [SQS access policy](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-basic-examples-of-sqs-policies.html) |
| 4 | - Tích hợp phía publish vào trip-service, payment-service và matching-service: <br>&emsp; + Interface `DomainEventPublisher` với hai bản cài đặt: ghi log khi chạy local và gửi lên SNS khi bật profile `sns` <br>&emsp; + Phát sự kiện bằng `@TransactionalEventListener(phase = AFTER_COMMIT)` để không gửi sự kiện của transaction bị rollback <br>&emsp; + Cấu hình ARN topic và endpoint qua biến môi trường để cùng một code chạy được trên LocalStack và AWS | 04/11/2026 | 04/11/2026 | - [AWS SDK for Java 2.x - SNS](https://docs.aws.amazon.com/sdk-for-java/latest/developer-guide/examples-simple-notification-service.html) <br> - [Spring Transaction-bound Events](https://docs.spring.io/spring-framework/reference/data-access/transaction/event.html) |
| 5 | - Tích hợp phía consume vào payment-service, matching-service và notification-worker: <br>&emsp; + Đọc SQS bằng long polling theo lịch <br>&emsp; + Chỉ xóa message sau khi handler xử lý xong, nếu lỗi thì để message quay lại queue và sau 5 lần sẽ vào DLQ <br>&emsp; + Bỏ qua message không đọc được hoặc không đúng loại sự kiện <br>&emsp; + Xử lý idempotent: payment không capture hai lần, notification không gửi trùng | 05/11/2026 | 05/11/2026 | - [AWS SDK for Java 2.x - SQS](https://docs.aws.amazon.com/sdk-for-java/latest/developer-guide/examples-sqs.html) <br> - [SQS long polling](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-short-and-long-polling.html) |
| 6 | - Viết test: <br>&emsp; + Unit test cho consumer và handler <br>&emsp; + Integration test SNS → SQS với LocalStack <br> - **Thực hành:** <br>&emsp; + Chạy luồng end-to-end: đặt chuyến, hoàn thành chuyến và kiểm tra sự kiện tới đúng các service <br>&emsp; + Cố tình làm handler lỗi để kiểm tra message vào DLQ, sau đó redrive về queue gốc <br> - Báo cáo tiến độ trong buổi họp nhóm cuối tuần. | 06/11/2026 | 06/11/2026 | - [Testcontainers LocalStack](https://java.testcontainers.org/modules/localstack/) |

### Kết quả đạt được tuần 4:

* Hoàn thành stack CloudFormation `05-messaging.yaml` và deploy thành công lên AWS:
  * Một SNS topic, ba SQS queue (`matching`, `payment`, `notifications`) và ba DLQ
  * Mã hóa SSE-SQS cho mọi queue, DLQ giữ message 14 ngày để có thời gian điều tra lỗi
  * Filter policy theo trường `type`, mỗi queue chỉ nhận đúng loại sự kiện cần xử lý
  * Queue policy chỉ cho phép topic của dự án gửi message vào queue
* Cùng một code chạy được trên cả LocalStack và AWS, chỉ cần thay biến môi trường.
* Tích hợp thành công phía publish:
  * Sự kiện chỉ được phát sau khi transaction commit, tránh gửi sự kiện cho dữ liệu không tồn tại
  * Có bản cài đặt ghi log để các bạn chạy service ở local mà không cần SNS
* Tích hợp thành công phía consume:
  * Long polling giúp giảm số lần gọi API rỗng
  * Message chỉ bị xóa khi xử lý thành công, message lỗi tự chuyển sang DLQ sau 5 lần thử
  * Các handler xử lý idempotent nên nhận trùng message cũng không gây sai dữ liệu
* Có bộ unit test và integration test cho luồng SNS → SQS.
* Kiểm tra end-to-end thành công trên AWS: sự kiện `trip.requested` tới matching-service, `trip.completed` và `trip.cancelled` tới payment-service, mọi sự kiện tới notification-worker. Kịch bản lỗi chuyển message vào DLQ và redrive về queue gốc đúng như thiết kế.
