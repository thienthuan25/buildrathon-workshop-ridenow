---
title: "Worklog Tuần 7"
date: 2026-11-23
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---

### Mục tiêu tuần 7:

* Họp nhóm thống nhất cấu trúc workshop, thứ tự các module và quy ước viết chung cho cả nhóm.
* Làm quen với Hugo và theme của workshop để viết và xem trước nội dung ở local.
* Viết module **5.7 Messaging & Cache: SNS, SQS và Valkey** bằng tiếng Việt và tiếng Anh, theo dạng hướng dẫn từng bước có ảnh chụp màn hình.
* Bắt đầu viết module **5.12 Tracing với X-Ray**: dựng khung nội dung và viết phần triển khai tracing.
* Tự làm lại các bước trong workshop trên tài khoản AWS để đảm bảo người đọc làm theo được.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| :-: | :--- | :----------: | :-------------: | :--- |
| 2 | - Họp nhóm lên kế hoạch viết workshop: <br>&emsp; + Thống nhất danh sách module từ 5.1 đến 5.13 và người phụ trách từng module <br>&emsp; + Thống nhất quy ước: cấu trúc mỗi trang (Tổng quan, các bước, Giá trị cần ghi lại, Kiểm tra kết quả), cách đặt tên ảnh, cách đặt tên tài nguyên `ridenow-prod-...` <br>&emsp; + Mình nhận module 5.7 Messaging và 5.12 Tracing <br> - Cài Hugo, clone repository workshop và chạy `hugo server` để xem trước ở local. | 23/11/2026 | 23/11/2026 | - [Hugo Documentation](https://gohugo.io/documentation/) <br> - [Hugo Theme Learn](https://learn.netlify.app/en/) |
| 3 | - Dựng khung module 5.7: <br>&emsp; + Phần tổng quan: luồng sự kiện SNS → SQS, vai trò của DLQ và Valkey <br>&emsp; + Liệt kê các bước: SNS topic, ba DLQ, ba work queue, ba subscription, subnet group, security group, Valkey replication group <br> - **Thực hành:** <br>&emsp; + Làm lại từng bước trên console và chụp ảnh màn hình cho mỗi bước | 24/11/2026 | 24/11/2026 | - [Amazon SNS](https://docs.aws.amazon.com/sns/latest/dg/welcome.html) <br> - [Amazon SQS](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/welcome.html) <br> - [Amazon ElastiCache](https://docs.aws.amazon.com/AmazonElastiCache/latest/dg/WhatIs.html) |
| 4 | - Viết nội dung module 5.7 bản tiếng Việt: <br>&emsp; + Hướng dẫn từng bước kèm ảnh chụp màn hình <br>&emsp; + Bước kiểm tra luồng sự kiện: publish thử và xem message vào đúng queue <br>&emsp; + Phần "Giá trị cần ghi lại" (ARN topic, URL queue, endpoint Valkey) để dùng cho các module sau <br>&emsp; + Phần "Kiểm tra kết quả" | 25/11/2026 | 25/11/2026 | |
| 5 | - Dịch module 5.7 sang tiếng Anh, giữ nguyên cấu trúc và ảnh. <br> - Cùng nhóm đổi tên các module sang thuật ngữ chung và đánh số lại các module. <br> - Sửa đường dẫn ảnh cho khớp với tên module mới. | 26/11/2026 | 26/11/2026 | |
| 6 | - Bắt đầu module 5.12 Tracing với X-Ray: <br>&emsp; + Dựng khung hai phần: Phần A triển khai tracing, Phần B sử dụng X-Ray trên console <br>&emsp; + Viết Phần A: tạo IAM policy và IAM role cho ADOT Collector, triển khai collector, gửi request và tìm trace đầu tiên <br> - Gửi module 5.7 cho nhóm review. | 27/11/2026 | 27/11/2026 | - [AWS X-Ray Developer Guide](https://docs.aws.amazon.com/xray/latest/devguide/aws-xray.html) <br> - [AWS Distro for OpenTelemetry](https://aws-otel.github.io/docs/introduction) |

### Kết quả đạt được tuần 7:

* Cả nhóm thống nhất được cấu trúc workshop, người phụ trách từng module và quy ước viết chung, giúp các trang có cùng cách trình bày.
* Chạy được workshop ở local bằng Hugo để xem trước nội dung trước khi đẩy lên.
* Hoàn thành module **5.7 Messaging & Cache: SNS, SQS và Valkey** bằng cả tiếng Việt và tiếng Anh:
  * Hướng dẫn từng bước tạo SNS topic, ba DLQ, ba work queue, ba subscription và Valkey replication group
  * Có ảnh chụp màn hình cho mỗi bước, tên ảnh theo quy ước chung
  * Có bước kiểm tra luồng sự kiện và danh sách giá trị cần ghi lại cho các module sau
* Tự làm lại toàn bộ module trên tài khoản AWS, phát hiện và sửa những bước mô tả chưa rõ.
* Hoàn thành khung module **5.12 Tracing với X-Ray** và viết xong Phần A: IAM policy, IAM role cho ADOT Collector, triển khai collector và tìm trace đầu tiên.
* Gửi module 5.7 cho nhóm review để chỉnh sửa trong tuần tiếp theo.
