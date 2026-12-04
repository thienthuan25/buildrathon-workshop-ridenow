---
title: "Worklog Tuần 6"
date: 2026-11-16
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---

### Mục tiêu tuần 6:

* Đóng gói OpenTelemetry Java agent vào image của mọi service và cấu hình tracing hoàn toàn bằng biến môi trường.
* Nối trace xuyên qua SNS và SQS: tạo span PRODUCER khi publish, span CONSUMER khi xử lý message, mang trace context trong message attribute.
* Triển khai ADOT Collector trên EKS Fargate, cấp quyền ghi X-Ray qua IRSA và lọc bớt span nhiễu.
* Gắn trace ID vào response và log để dễ tìm trace của một request cụ thể.
* Kiểm tra trên AWS rằng một chuyến đi tạo ra một trace liền mạch qua tất cả các service.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| :-: | :--- | :----------: | :-------------: | :--- |
| 2 | - Đưa OpenTelemetry Java agent vào image: <br>&emsp; + Thêm stage tải agent trong Dockerfile, kiểm tra SHA-256 để đảm bảo file không bị thay đổi <br>&emsp; + Copy agent vào `/opt/otel/` trong image cuối <br> - Thêm biến môi trường OpenTelemetry vào manifest của bảy service: <br>&emsp; + `JAVA_TOOL_OPTIONS` để gắn agent, `OTEL_SERVICE_NAME` theo tên service <br>&emsp; + Endpoint OTLP trỏ tới ADOT Collector, propagator `xray,tracecontext,baggage` <br>&emsp; + Tắt metric và log exporter, tắt instrument Spring Scheduling, Spring Data, Hibernate để service map gọn | 16/11/2026 | 16/11/2026 | - [OpenTelemetry Java agent](https://opentelemetry.io/docs/zero-code/java/agent/) <br> - [Agent configuration](https://opentelemetry.io/docs/zero-code/java/agent/configuration/) |
| 3 | - Viết phần nối trace qua messaging: <br>&emsp; + `TraceContextCarrier`: ghi `traceparent` và `X-Amzn-Trace-Id` vào message attribute, đọc lại ở phía consumer <br>&emsp; + `MessagingTracer`: span PRODUCER quanh lệnh publish SNS, span CONSUMER quanh việc xử lý message SQS <br>&emsp; + Gắn attribute `messaging.system`, `messaging.destination.name`, `ridenow.event.type` <br>&emsp; + Chỉ dùng OpenTelemetry API nên khi chạy không có agent mọi thứ là no-op <br> - Tích hợp vào các publisher và consumer đã viết ở tuần 4. | 17/11/2026 | 17/11/2026 | - [OpenTelemetry Java API](https://opentelemetry.io/docs/languages/java/api/) <br> - [Messaging semantic conventions](https://opentelemetry.io/docs/specs/semconv/messaging/messaging-spans/) |
| 4 | - Gắn trace ID cho việc tra cứu: <br>&emsp; + `TraceIdResponseFilter` trả header `X-Trace-Id` theo định dạng X-Ray trong mọi response <br>&emsp; + Thêm trace ID vào log pattern để tìm log của một trace trên CloudWatch Logs <br> - Viết test: <br>&emsp; + Property test cho carrier và filter với nhiều dạng đầu vào <br>&emsp; + Test publish lỗi vẫn ghi nhận lỗi trên span và ném lại exception | 18/11/2026 | 18/11/2026 | - [AWS X-Ray trace ID format](https://docs.aws.amazon.com/xray/latest/devguide/xray-api-sendingdata.html#xray-api-traceids) <br> - [jqwik](https://jqwik.net/) |
| 5 | - Triển khai ADOT Collector trên EKS: <br>&emsp; + Thêm IAM role `ridenow-prod-adot-collector` vào stack `07-eks-addons.yaml`, chỉ có quyền ghi X-Ray, gắn qua IRSA <br>&emsp; + Viết manifest `15-adot-collector.yaml`: ServiceAccount, ConfigMap, Deployment, Service, PodDisruptionBudget <br>&emsp; + Pipeline: receiver OTLP → processor `filter/noise` (bỏ SQS `ReceiveMessage` rỗng và health check) và `batch` → exporter `awsxray` <br>&emsp; + `indexed_attributes` cho `ridenow.event.type` và `messaging.destination.name` <br> - Viết script `check-otel-env.sh` và `check-adot-manifest.sh` để kiểm tra manifest trước khi apply. | 19/11/2026 | 19/11/2026 | - [ADOT on Amazon EKS](https://aws-otel.github.io/docs/getting-started/adot-eks-add-on) <br> - [IAM roles for service accounts](https://docs.aws.amazon.com/eks/latest/userguide/iam-roles-for-service-accounts.html) |
| 6 | - **Thực hành:** <br>&emsp; + Apply collector, build lại image và triển khai lại các service lên EKS <br>&emsp; + Đặt một chuyến đi, lấy `X-Trace-Id` từ response và mở trace trên X-Ray console <br>&emsp; + Kiểm tra service map và trace đi qua trip-service → SNS → SQS → payment-service <br>&emsp; + Lọc trace bằng annotation `ridenow.event.type` <br>&emsp; + Tắt payment-service để quan sát lỗi và độ trễ trên trace <br> - Báo cáo kết quả trong buổi họp nhóm cuối tuần. | 20/11/2026 | 20/11/2026 | - [Viewing traces in the X-Ray console](https://docs.aws.amazon.com/xray/latest/devguide/xray-console.html) |

### Kết quả đạt được tuần 6:

* Đóng gói thành công OpenTelemetry Java agent vào image của cả bảy service, có kiểm tra checksum khi build.
* Cấu hình tracing hoàn toàn bằng biến môi trường trong manifest, không sửa code nghiệp vụ để có span HTTP, JDBC và AWS SDK.
* Nối được trace xuyên qua SNS và SQS:
  * Trace context được mang trong message attribute (`traceparent`, `X-Amzn-Trace-Id`)
  * Span PRODUCER và CONSUMER có đầy đủ attribute theo chuẩn messaging của OpenTelemetry
  * Khi không có agent, code tracing là no-op nên các bạn vẫn chạy service ở local bình thường
* Mọi response có header `X-Trace-Id`, và log có trace ID, nên từ một request có thể tìm được cả trace lẫn log liên quan.
* Triển khai thành công ADOT Collector trên EKS Fargate:
  * Quyền ghi X-Ray cấp qua IRSA, không dùng access key
  * Lọc bỏ span nhiễu từ SQS polling và health check, giúp trace list gọn gàng
  * Annotation `ridenow.event.type` và `messaging.destination.name` dùng được trong filter expression
* Có script kiểm tra manifest tự động trước khi triển khai.
* Kiểm tra trên AWS thành công: một chuyến đi cho ra một trace liền mạch từ trip-service qua SNS, SQS tới payment-service và notification-worker. Khi tắt payment-service, trace thể hiện rõ chỗ lỗi.
