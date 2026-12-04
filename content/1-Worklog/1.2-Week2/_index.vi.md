---
title: "Worklog Tuần 2"
date: 2026-10-19
weight: 2
chapter: false
pre: " <b> 1.2. </b> "
---

### Mục tiêu tuần 2:

* Cùng nhóm biến ý tưởng RideNow thành danh sách yêu cầu cụ thể cho hành khách, tài xế và admin, rồi cắt gọn về phạm vi làm kịp trong 8 tuần.
* Hiểu kiến trúc microservices của RideNow: bảy service, mỗi service sở hữu một database riêng, cùng ranh giới dữ liệu giữa các service.
* Nắm được cách các service giao tiếp với nhau: khi nào gọi HTTP đồng bộ, khi nào phát sự kiện bất đồng bộ.
* Tìm hiểu tech stack của dự án (Java, Spring Boot, PostgreSQL, Valkey, Docker, Kubernetes/EKS) và kiến trúc triển khai dự kiến trên AWS.
* Họp nhóm phân chia công việc và nhận phần **Messaging** (Amazon SNS, Amazon SQS) và **Tracing** (AWS X-Ray).

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| :-: | :--- | :----------: | :-------------: | :--- |
| 2 | - Họp nhóm xác định yêu cầu: <br>&emsp; + Liệt kê những gì hành khách, tài xế và admin cần làm được <br>&emsp; + Cắt gọn tính năng về phiên bản có thể hoàn thành trong 8 tuần <br> - Ghi lại các luồng nghiệp vụ chính: đặt chuyến, ghép tài xế, theo dõi chuyến đi, thanh toán, thông báo. | 19/10/2026 | 19/10/2026 | |
| 3 | - Tìm hiểu kiến trúc microservices của RideNow: <br>&emsp; + Bảy service: user, driver, trip, payment, matching, notification-worker và realtime-gateway <br>&emsp; + Mỗi service sở hữu một database PostgreSQL riêng, không đọc database của service khác <br>&emsp; + Vai trò của Valkey cho vị trí tài xế, Redis GEO và cache <br> - **Thực hành:** <br>&emsp; + Clone repository, đọc tài liệu `ARCHITECTURE.md` và `SERVICES.md` <br>&emsp; + Chạy thử toàn bộ hệ thống ở local bằng Docker Compose | 20/10/2026 | 20/10/2026 | - [Microservices on AWS](https://docs.aws.amazon.com/whitepapers/latest/microservices-on-aws/microservices-on-aws.html) <br> - [Docker Compose](https://docs.docker.com/compose/) |
| 4 | - Tìm hiểu cách các service giao tiếp: <br>&emsp; + Gọi HTTP đồng bộ khi bên gọi cần câu trả lời để đi tiếp (ví dụ trip-service xin authorize thanh toán) <br>&emsp; + Phát sự kiện bất đồng bộ khi chỉ cần báo một việc đã xảy ra (`trip.requested`, `trip.completed`, `payment.*`) <br> - Liệt kê các sự kiện trong hệ thống, service phát ra và service tiêu thụ từng sự kiện. | 21/10/2026 | 21/10/2026 | - [Event-driven architecture](https://aws.amazon.com/event-driven-architecture/) |
| 5 | - Tìm hiểu kiến trúc triển khai dự kiến trên AWS: <br>&emsp; + VPC với public và private subnet <br>&emsp; + Amazon EKS để chạy các service, Amazon ECR để lưu image <br>&emsp; + Amazon RDS for PostgreSQL, Amazon ElastiCache (Valkey) <br>&emsp; + Amazon SNS, Amazon SQS cho luồng sự kiện <br>&emsp; + Application Load Balancer, Amazon CloudWatch <br> - Xem sơ đồ kiến trúc nhóm đã vẽ và đặt câu hỏi về những phần chưa rõ. | 22/10/2026 | 22/10/2026 | - [Amazon EKS User Guide](https://docs.aws.amazon.com/eks/latest/userguide/what-is-eks.html) |
| 6 | - Họp nhóm phân chia công việc: <br>&emsp; + Mỗi thành viên nhận một mảng phụ trách <br>&emsp; + Mình nhận phần **Messaging** (SNS, SQS, DLQ) và **Tracing** với AWS X-Ray <br> - Lập kế hoạch cá nhân cho các tuần tiếp theo: tuần 3 tìm hiểu SNS/SQS, tuần 4 xây dựng messaging, tuần 5–6 tracing, tuần 7–8 viết workshop. | 23/10/2026 | 23/10/2026 | - [Amazon SNS](https://docs.aws.amazon.com/sns/latest/dg/welcome.html) <br> - [Amazon SQS](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/welcome.html) <br> - [AWS X-Ray](https://docs.aws.amazon.com/xray/latest/devguide/aws-xray.html) |

### Kết quả đạt được tuần 2:

* Cùng nhóm hoàn thành danh sách yêu cầu và cắt gọn phạm vi RideNow về mức hoàn thành được trong 8 tuần, với các luồng chính: đặt chuyến, ghép tài xế, theo dõi chuyến đi theo thời gian thực, thanh toán và thông báo.
* Hiểu kiến trúc microservices của RideNow:
  * Bảy service: user-service, driver-service, trip-service, payment-service, matching-service, notification-worker và realtime-gateway
  * Mỗi service có database PostgreSQL riêng, chỉ lưu ID của service khác dưới dạng UUID
  * Valkey dùng cho trạng thái trực tiếp của tài xế, tìm tài xế gần nhất bằng Redis GEO và cache
* Chạy thành công toàn bộ hệ thống ở local bằng Docker Compose.
* Phân biệt được hai kiểu giao tiếp giữa các service:
  * HTTP đồng bộ khi cần câu trả lời ngay
  * Sự kiện bất đồng bộ khi chỉ cần thông báo một việc đã xảy ra, giúp các service không phụ thuộc trực tiếp vào nhau
* Nắm được kiến trúc triển khai dự kiến trên AWS: VPC, EKS, ECR, RDS, ElastiCache, SNS, SQS, ALB và CloudWatch.
* Nhận phần việc **Messaging** (SNS, SQS, DLQ) và **Tracing** với AWS X-Ray, có kế hoạch cá nhân rõ ràng cho các tuần còn lại.
