---
title: "Week 6 Worklog"
date: 2026-11-16
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---

### Week 6 Objectives:

* Package the OpenTelemetry Java agent into every service image and configure tracing entirely through environment variables.
* Connect traces across SNS and SQS: create a PRODUCER span when publishing, a CONSUMER span when processing a message, and carry the trace context in message attributes.
* Deploy the ADOT Collector on EKS Fargate, grant X-Ray write access through IRSA and filter out noisy spans.
* Attach the trace ID to responses and logs so the trace of a specific request is easy to find.
* Verify on AWS that one trip produces one continuous trace across all the services.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| :-: | :--- | :----------: | :-------------: | :--- |
| 2 | - Add the OpenTelemetry Java agent to the images: <br>&emsp; + Add a stage in the Dockerfile that downloads the agent and checks its SHA-256 so the file cannot be tampered with <br>&emsp; + Copy the agent to `/opt/otel/` in the final image <br> - Add the OpenTelemetry environment variables to the manifests of the seven services: <br>&emsp; + `JAVA_TOOL_OPTIONS` to attach the agent, `OTEL_SERVICE_NAME` set to the service name <br>&emsp; + OTLP endpoint pointing to the ADOT Collector, propagators `xray,tracecontext,baggage` <br>&emsp; + Turn off the metrics and logs exporters, and turn off the Spring Scheduling, Spring Data and Hibernate instrumentation to keep the service map clean | 16/11/2026 | 16/11/2026 | - [OpenTelemetry Java agent](https://opentelemetry.io/docs/zero-code/java/agent/) <br> - [Agent configuration](https://opentelemetry.io/docs/zero-code/java/agent/configuration/) |
| 3 | - Write the code that connects traces across messaging: <br>&emsp; + `TraceContextCarrier`: write `traceparent` and `X-Amzn-Trace-Id` into message attributes and read them back on the consumer side <br>&emsp; + `MessagingTracer`: a PRODUCER span around the SNS publish call and a CONSUMER span around SQS message processing <br>&emsp; + Set the attributes `messaging.system`, `messaging.destination.name`, `ridenow.event.type` <br>&emsp; + Use only the OpenTelemetry API, so everything is a no-op when running without the agent <br> - Integrate it into the publishers and consumers written in week 4. | 17/11/2026 | 17/11/2026 | - [OpenTelemetry Java API](https://opentelemetry.io/docs/languages/java/api/) <br> - [Messaging semantic conventions](https://opentelemetry.io/docs/specs/semconv/messaging/messaging-spans/) |
| 4 | - Attach the trace ID for lookups: <br>&emsp; + `TraceIdResponseFilter` returns an `X-Trace-Id` header in X-Ray format on every response <br>&emsp; + Add the trace ID to the log pattern to find a trace's logs in CloudWatch Logs <br> - Write tests: <br>&emsp; + Property tests for the carrier and the filter with many kinds of input <br>&emsp; + Test that a failed publish still records the error on the span and rethrows the exception | 18/11/2026 | 18/11/2026 | - [AWS X-Ray trace ID format](https://docs.aws.amazon.com/xray/latest/devguide/xray-api-sendingdata.html#xray-api-traceids) <br> - [jqwik](https://jqwik.net/) |
| 5 | - Deploy the ADOT Collector on EKS: <br>&emsp; + Add the IAM role `ridenow-prod-adot-collector` to the `07-eks-addons.yaml` stack, with X-Ray write permissions only, attached through IRSA <br>&emsp; + Write the manifest `15-adot-collector.yaml`: ServiceAccount, ConfigMap, Deployment, Service, PodDisruptionBudget <br>&emsp; + Pipeline: OTLP receiver → `filter/noise` processor (drops empty SQS `ReceiveMessage` calls and health checks) and `batch` → `awsxray` exporter <br>&emsp; + `indexed_attributes` for `ridenow.event.type` and `messaging.destination.name` <br> - Write the scripts `check-otel-env.sh` and `check-adot-manifest.sh` to check the manifests before applying them. | 19/11/2026 | 19/11/2026 | - [ADOT on Amazon EKS](https://aws-otel.github.io/docs/getting-started/adot-eks-add-on) <br> - [IAM roles for service accounts](https://docs.aws.amazon.com/eks/latest/userguide/iam-roles-for-service-accounts.html) |
| 6 | - **Hands-on:** <br>&emsp; + Apply the collector, rebuild the images and redeploy the services to EKS <br>&emsp; + Book a trip, take the `X-Trace-Id` from the response and open the trace in the X-Ray console <br>&emsp; + Check the service map and the trace going through trip-service → SNS → SQS → payment-service <br>&emsp; + Filter traces by the `ridenow.event.type` annotation <br>&emsp; + Stop payment-service to observe the error and latency in the trace <br> - Report the results at the end-of-week team meeting. | 20/11/2026 | 20/11/2026 | - [Viewing traces in the X-Ray console](https://docs.aws.amazon.com/xray/latest/devguide/xray-console.html) |

### Week 6 Achievements:

* Packaged the OpenTelemetry Java agent into the images of all seven services, with a checksum check at build time.
* Configured tracing entirely through environment variables in the manifests, with no changes to business code needed to get HTTP, JDBC and AWS SDK spans.
* Connected traces across SNS and SQS:
  * The trace context is carried in message attributes (`traceparent`, `X-Amzn-Trace-Id`)
  * The PRODUCER and CONSUMER spans carry the full set of attributes from the OpenTelemetry messaging conventions
  * Without the agent the tracing code is a no-op, so teammates can still run their services locally as usual
* Every response has an `X-Trace-Id` header and the logs carry the trace ID, so from one request you can find both the trace and its related logs.
* Deployed the ADOT Collector on EKS Fargate:
  * X-Ray write access is granted through IRSA, with no access keys
  * Noisy spans from SQS polling and health checks are filtered out, keeping the trace list clean
  * The `ridenow.event.type` and `messaging.destination.name` annotations can be used in filter expressions
* Have scripts that check the manifests automatically before deployment.
* Verified on AWS: one trip produces one continuous trace from trip-service through SNS and SQS to payment-service and notification-worker. With payment-service stopped, the trace clearly shows where the failure is.
