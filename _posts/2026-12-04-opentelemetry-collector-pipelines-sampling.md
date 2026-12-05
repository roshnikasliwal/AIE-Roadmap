---
title: "The OpenTelemetry Collector: Pipelines, Processors, and Sampling"
date: 2026-12-04 14:00:00 +0530
categories: [AI, Observability]
tags: [opentelemetry, observability, observability-series, collector, sampling]
mermaid: true
---

Sending spans straight from your app to a backend works for a demo. In production you want a Collector in between: a separate process that receives telemetry, changes it, and forwards it. That keeps credentials, retries, redaction, and sampling out of application code.

```mermaid
flowchart LR
    A[Receivers: otlp] --> B[Processors: memory_limiter, attributes, batch]
    B --> C[Exporters: otlphttp, debug]
```

## A Working Configuration

```yaml
receivers:
  otlp:
    protocols:
      grpc:
        endpoint: 0.0.0.0:4317
      http:
        endpoint: 0.0.0.0:4318

processors:
  memory_limiter:
    check_interval: 1s
    limit_mib: 512
  attributes/redact:
    actions:
      - key: user.email
        action: delete
      - key: gen_ai.prompt
        action: delete
  batch:
    timeout: 5s

exporters:
  otlphttp:
    endpoint: https://tracing.example.com
    headers:
      authorization: "Bearer ${env:TRACING_API_KEY}"
  debug:
    verbosity: basic

service:
  pipelines:
    traces:
      receivers: [otlp]
      processors: [memory_limiter, attributes/redact, batch]
      exporters: [otlphttp]
    metrics:
      receivers: [otlp]
      processors: [memory_limiter, batch]
      exporters: [otlphttp]
```

Processor order matters. Put `memory_limiter` first and `batch` last. Run it with the contrib distribution if you need processors beyond the core set:

```bash
docker run -p 4317:4317 -p 4318:4318 -e TRACING_API_KEY \
  -v $(pwd)/otel-config.yaml:/etc/otelcol-contrib/config.yaml \
  otel/opentelemetry-collector-contrib:latest
```

Pin a specific version tag instead of `latest` outside experiments.

## Redaction in the Pipeline

The `attributes/redact` processor above removes sensitive keys centrally, so one misconfigured service cannot leak prompts. It is a backstop, not a replacement for not capturing the data in the first place.

## Sampling

LLM traces are large, and storing every one gets expensive. There are two places to sample.

**Head sampling** decides when the trace starts, in the SDK, and is cheap but blind to the outcome:

```python
from opentelemetry.sdk.trace.sampling import ParentBased, TraceIdRatioBased

provider = TracerProvider(sampler=ParentBased(TraceIdRatioBased(0.1)))
```

**Tail sampling** decides after the trace completes, in the Collector, so it can keep what matters. It is in the contrib distribution:

```yaml
processors:
  tail_sampling:
    decision_wait: 30s
    policies:
      - name: keep-errors
        type: status_code
        status_code: { status_codes: [ERROR] }
      - name: keep-slow
        type: latency
        latency: { threshold_ms: 10000 }
      - name: sample-rest
        type: probabilistic
        probabilistic: { sampling_percentage: 5 }
```

This keeps every error, every request slower than 10 seconds, and 5% of the rest. Add `tail_sampling` after `memory_limiter` and before `batch`.

Tail sampling needs all spans of a trace to reach the same Collector instance. With multiple replicas, put a load-balancing exporter tier in front that routes by trace ID. Agent runs that take minutes also need a larger `decision_wait`, at the cost of more memory.

---

*Part of the [Observability series]({{ site.baseurl }}/tags/observability-series/) - next: [metrics for token, cost, and latency monitoring]({{ site.baseurl }}/posts/opentelemetry-metrics-token-cost-latency/).*
