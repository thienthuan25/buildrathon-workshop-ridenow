---
title: "Worklog Tuần 5"
date: 2026-11-09
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---

### Mục tiêu tuần 5:

* Hiểu distributed tracing là gì và vì sao một hệ thống microservices như RideNow cần nó bên cạnh log và metric.
* Nắm các khái niệm cốt lõi: trace, span, parent/child span, span attribute, trace context và context propagation.
* Hiểu OpenTelemetry: API, SDK, Java agent tự động instrument, giao thức OTLP, propagator và sampler.
* Hiểu AWS X-Ray: segment, subsegment, trace ID theo định dạng X-Ray, annotation và metadata, service map, filter expression, group.
* Hiểu vai trò của AWS Distro for OpenTelemetry (ADOT) Collector: receiver, processor, exporter và cách chạy trên EKS Fargate.
* Thiết kế cách tracing cho RideNow, đặc biệt là cách nối trace xuyên qua SNS và SQS.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| :-: | :--- | :----------: | :-------------: | :--- |
| 2 | - Tìm hiểu distributed tracing: <br>&emsp; + Ba trụ cột observability: log, metric, trace <br>&emsp; + Trace, span, quan hệ parent/child giữa các span <br>&emsp; + Span kind: server, client, producer, consumer <br>&emsp; + Trace context và context propagation qua HTTP header (W3C `traceparent`) <br> - Xem lại các luồng của RideNow và đánh dấu những chỗ một request đi qua nhiều service. | 09/11/2026 | 09/11/2026 | - [OpenTelemetry - Observability primer](https://opentelemetry.io/docs/concepts/observability-primer/) <br> - [W3C Trace Context](https://www.w3.org/TR/trace-context/) |
| 3 | - Tìm hiểu OpenTelemetry: <br>&emsp; + API, SDK và Collector <br>&emsp; + OpenTelemetry Java agent tự động instrument Spring Boot, JDBC, HTTP client và AWS SDK <br>&emsp; + Cấu hình agent bằng biến môi trường (`OTEL_SERVICE_NAME`, `OTEL_EXPORTER_OTLP_ENDPOINT`, `OTEL_PROPAGATORS`) <br>&emsp; + Sampler `parentbased_traceidratio` <br> - **Thực hành:** <br>&emsp; + Gắn Java agent vào một service ở local qua `JAVA_TOOL_OPTIONS` và xem span in ra console | 10/11/2026 | 10/11/2026 | - [OpenTelemetry Java agent](https://opentelemetry.io/docs/zero-code/java/agent/) <br> - [SDK configuration](https://opentelemetry.io/docs/languages/java/configuration/) |
| 4 | - Tìm hiểu AWS X-Ray: <br>&emsp; + Segment, subsegment và trace ID của X-Ray <br>&emsp; + Annotation (lọc được) và metadata (không lọc được) <br>&emsp; + Service map, trace list, trace timeline <br>&emsp; + Filter expression và X-Ray group <br>&emsp; + Propagator `xray` và header `X-Amzn-Trace-Id` <br> - **Thực hành:** <br>&emsp; + Chạy ứng dụng mẫu gửi trace lên X-Ray và đọc service map, timeline trên console | 11/11/2026 | 11/11/2026 | - [AWS X-Ray Developer Guide](https://docs.aws.amazon.com/xray/latest/devguide/aws-xray.html) <br> - [X-Ray filter expressions](https://docs.aws.amazon.com/xray/latest/devguide/xray-console-filters.html) |
| 5 | - Tìm hiểu AWS Distro for OpenTelemetry (ADOT) Collector: <br>&emsp; + Pipeline receiver (OTLP gRPC/HTTP) → processor (batch, filter) → exporter (`awsxray`) <br>&emsp; + `indexed_attributes` để biến span attribute thành annotation X-Ray <br>&emsp; + Cách chạy trên EKS Fargate: không có DaemonSet nên dùng Deployment và Service <br>&emsp; + Cấp quyền ghi X-Ray qua IRSA, không dùng access key <br> - **Thực hành:** <br>&emsp; + Chạy ADOT Collector bằng Docker ở local, cho service gửi OTLP tới collector và xuất trace lên X-Ray | 12/11/2026 | 12/11/2026 | - [AWS Distro for OpenTelemetry](https://aws-otel.github.io/docs/introduction) <br> - [ADOT - AWS X-Ray exporter](https://aws-otel.github.io/docs/getting-started/x-ray) <br> - [IAM roles for service accounts](https://docs.aws.amazon.com/eks/latest/userguide/iam-roles-for-service-accounts.html) |
| 6 | - Tìm hiểu vấn đề trace bị đứt khi đi qua SNS và SQS: <br>&emsp; + Agent tự nối trace qua HTTP nhưng không tự nối qua message bất đồng bộ <br>&emsp; + Cách mang trace context trong message và khôi phục ở phía consumer <br> - Thiết kế tracing cho RideNow: <br>&emsp; + Mọi service gửi OTLP về một ADOT Collector trung tâm <br>&emsp; + Propagator `xray,tracecontext,baggage` <br>&emsp; + Annotation `ridenow.event.type` và `messaging.destination.name` để lọc trace theo sự kiện <br>&emsp; + Lọc bớt span nhiễu như SQS `ReceiveMessage` rỗng và health check <br> - Trình bày thiết kế trong buổi họp nhóm cuối tuần. | 13/11/2026 | 13/11/2026 | - [OpenTelemetry - Messaging spans](https://opentelemetry.io/docs/specs/semconv/messaging/messaging-spans/) |

### Kết quả đạt được tuần 5:

* Hiểu vì sao microservices cần distributed tracing: log và metric cho biết có lỗi, còn trace cho biết lỗi nằm ở service nào và request mất thời gian ở đâu.
* Nắm vững các khái niệm cốt lõi của tracing:
  * Trace, span, quan hệ parent/child và các loại span
  * Trace context và cách nó được truyền giữa các service
* Hiểu và thực hành với OpenTelemetry:
  * Java agent tự động instrument mà không cần sửa code nghiệp vụ
  * Cấu hình toàn bộ bằng biến môi trường, phù hợp để đưa vào manifest Kubernetes
  * Propagator và sampler
* Hiểu và thực hành với AWS X-Ray:
  * Segment, subsegment, annotation và metadata
  * Đọc được service map, trace list và trace timeline trên console
  * Lọc trace bằng filter expression và gom trace bằng group
* Hiểu ADOT Collector và chạy thành công ở local: nhận OTLP từ service, xử lý theo batch và xuất trace lên X-Ray.
* Nắm cách chạy collector trên EKS Fargate bằng Deployment và cấp quyền qua IRSA.
* Xác định được thách thức lớn nhất: trace bị đứt khi đi qua SNS và SQS, nên cần tự mang trace context trong message.
* Hoàn thành thiết kế tracing cho RideNow và được nhóm thống nhất trong buổi họp cuối tuần.
