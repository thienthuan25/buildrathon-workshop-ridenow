---
title: "Week 5 Worklog"
date: 2026-11-09
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---

### Week 5 Objectives:

* Understand what distributed tracing is and why a microservices system like RideNow needs it alongside logs and metrics.
* Learn the core concepts: trace, span, parent/child span, span attributes, trace context and context propagation.
* Understand OpenTelemetry: the API, the SDK, the auto-instrumenting Java agent, the OTLP protocol, propagators and samplers.
* Understand AWS X-Ray: segments, subsegments, the X-Ray trace ID format, annotations and metadata, the service map, filter expressions and groups.
* Understand the role of the AWS Distro for OpenTelemetry (ADOT) Collector: receivers, processors, exporters, and how to run it on EKS Fargate.
* Design tracing for RideNow, especially how to keep a trace connected across SNS and SQS.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| :-: | :--- | :----------: | :-------------: | :--- |
| 2 | - Learn distributed tracing: <br>&emsp; + The three pillars of observability: logs, metrics, traces <br>&emsp; + Traces, spans and the parent/child relationship between spans <br>&emsp; + Span kinds: server, client, producer, consumer <br>&emsp; + Trace context and context propagation through HTTP headers (W3C `traceparent`) <br> - Review the RideNow flows and mark the places where one request goes through several services. | 09/11/2026 | 09/11/2026 | - [OpenTelemetry - Observability primer](https://opentelemetry.io/docs/concepts/observability-primer/) <br> - [W3C Trace Context](https://www.w3.org/TR/trace-context/) |
| 3 | - Learn OpenTelemetry: <br>&emsp; + API, SDK and Collector <br>&emsp; + The OpenTelemetry Java agent auto-instruments Spring Boot, JDBC, HTTP clients and the AWS SDK <br>&emsp; + Configure the agent with environment variables (`OTEL_SERVICE_NAME`, `OTEL_EXPORTER_OTLP_ENDPOINT`, `OTEL_PROPAGATORS`) <br>&emsp; + The `parentbased_traceidratio` sampler <br> - **Hands-on:** <br>&emsp; + Attach the Java agent to a local service through `JAVA_TOOL_OPTIONS` and print the spans to the console | 10/11/2026 | 10/11/2026 | - [OpenTelemetry Java agent](https://opentelemetry.io/docs/zero-code/java/agent/) <br> - [SDK configuration](https://opentelemetry.io/docs/languages/java/configuration/) |
| 4 | - Learn AWS X-Ray: <br>&emsp; + Segments, subsegments and the X-Ray trace ID <br>&emsp; + Annotations (filterable) and metadata (not filterable) <br>&emsp; + Service map, trace list, trace timeline <br>&emsp; + Filter expressions and X-Ray groups <br>&emsp; + The `xray` propagator and the `X-Amzn-Trace-Id` header <br> - **Hands-on:** <br>&emsp; + Run a sample application that sends traces to X-Ray and read the service map and timeline in the console | 11/11/2026 | 11/11/2026 | - [AWS X-Ray Developer Guide](https://docs.aws.amazon.com/xray/latest/devguide/aws-xray.html) <br> - [X-Ray filter expressions](https://docs.aws.amazon.com/xray/latest/devguide/xray-console-filters.html) |
| 5 | - Learn the AWS Distro for OpenTelemetry (ADOT) Collector: <br>&emsp; + The pipeline receiver (OTLP gRPC/HTTP) → processor (batch, filter) → exporter (`awsxray`) <br>&emsp; + `indexed_attributes` to turn span attributes into X-Ray annotations <br>&emsp; + Running it on EKS Fargate: there is no DaemonSet, so use a Deployment and a Service <br>&emsp; + Grant X-Ray write access through IRSA, with no access keys <br> - **Hands-on:** <br>&emsp; + Run the ADOT Collector locally with Docker, have a service send OTLP to it and export the traces to X-Ray | 12/11/2026 | 12/11/2026 | - [AWS Distro for OpenTelemetry](https://aws-otel.github.io/docs/introduction) <br> - [ADOT - AWS X-Ray exporter](https://aws-otel.github.io/docs/getting-started/x-ray) <br> - [IAM roles for service accounts](https://docs.aws.amazon.com/eks/latest/userguide/iam-roles-for-service-accounts.html) |
| 6 | - Study the problem of traces breaking across SNS and SQS: <br>&emsp; + The agent connects traces over HTTP automatically, but not across asynchronous messages <br>&emsp; + How to carry the trace context inside the message and restore it on the consumer side <br> - Design tracing for RideNow: <br>&emsp; + Every service sends OTLP to one central ADOT Collector <br>&emsp; + Propagators `xray,tracecontext,baggage` <br>&emsp; + Annotations `ridenow.event.type` and `messaging.destination.name` to filter traces by event <br>&emsp; + Drop noisy spans such as empty SQS `ReceiveMessage` calls and health checks <br> - Present the design at the end-of-week team meeting. | 13/11/2026 | 13/11/2026 | - [OpenTelemetry - Messaging spans](https://opentelemetry.io/docs/specs/semconv/messaging/messaging-spans/) |

### Week 5 Achievements:

* Understood why microservices need distributed tracing: logs and metrics tell you something is wrong, while a trace tells you which service the error is in and where the request spends its time.
* Mastered the core concepts of tracing:
  * Traces, spans, the parent/child relationship and span kinds
  * Trace context and how it is passed between services
* Understood and practiced OpenTelemetry:
  * The Java agent instruments automatically without changing business code
  * Everything is configured with environment variables, which fits well into Kubernetes manifests
  * Propagators and samplers
* Understood and practiced AWS X-Ray:
  * Segments, subsegments, annotations and metadata
  * Reading the service map, trace list and trace timeline in the console
  * Filtering traces with filter expressions and grouping them with groups
* Understood the ADOT Collector and ran it locally: it receives OTLP from the services, batches it and exports the traces to X-Ray.
* Learned how to run the collector on EKS Fargate as a Deployment with permissions granted through IRSA.
* Identified the biggest challenge: traces break across SNS and SQS, so the trace context has to be carried inside the message by hand.
* Finished the tracing design for RideNow, which the team agreed on at the end-of-week meeting.
