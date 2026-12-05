---
title: "OpenTelemetry Fundamentals for AI Engineers"
date: 2026-12-01 14:00:00 +0530
categories: [AI, Observability]
tags: [opentelemetry, observability, observability-series, tracing, python]
mermaid: true
---

Earlier posts used OpenTelemetry spans as a means to an end. This five-part series treats it as the subject: what it is, how to instrument LLM applications with it, and how to run it in production. This first post covers the vocabulary.

## What OpenTelemetry Is

OpenTelemetry (OTel) is a vendor-neutral standard for producing telemetry: APIs and SDKs for your code, a wire protocol (OTLP), and a Collector for routing data. It does not store or display anything. Backends such as Jaeger, Grafana Tempo, Phoenix, or a commercial vendor do that. The value for an AI engineer is that you instrument once and can change backends without touching application code.

```mermaid
flowchart LR
    A[Your app + OTel SDK] -->|OTLP| B[Collector]
    B --> C[Trace backend]
    B --> D[Metrics backend]
    B --> E[Log backend]
```

## The Three Signals

| Signal | What it records | LLM example |
|---|---|---|
| Traces | A tree of timed operations (spans) for one request | One user question, its retrieval step, and the model call |
| Metrics | Aggregated numbers over time | Tokens per minute, p95 latency |
| Logs | Timestamped events | A guardrail rejection message |

Traces answer "what happened in this request". Metrics answer "is the system healthy overall". Logs carry detail neither captures. OTel links them by attaching the trace ID to logs and exemplars to metrics.

## Core Concepts

- **Span**: one timed operation with a name, start and end time, status, and attributes.
- **Attributes**: key-value pairs on a span, such as `gen_ai.request.model`.
- **Resource**: describes the process producing data, such as `service.name`.
- **Context propagation**: carrying the trace ID across function calls, threads, and services (the W3C `traceparent` header).

## Minimal Setup in Python

```bash
pip install opentelemetry-sdk opentelemetry-exporter-otlp-proto-http
```

```python
from opentelemetry import trace
from opentelemetry.sdk.resources import Resource
from opentelemetry.sdk.trace import TracerProvider
from opentelemetry.sdk.trace.export import BatchSpanProcessor
from opentelemetry.exporter.otlp.proto.http.trace_exporter import OTLPSpanExporter

resource = Resource.create({"service.name": "support-assistant", "service.version": "1.4.0"})
provider = TracerProvider(resource=resource)
provider.add_span_processor(
    BatchSpanProcessor(OTLPSpanExporter(endpoint="http://localhost:4318/v1/traces"))
)
trace.set_tracer_provider(provider)

tracer = trace.get_tracer("support_assistant")

with tracer.start_as_current_span("answer_question") as span:
    span.set_attribute("app.user_tier", "pro")
    answer = run_pipeline("How do I reset my password?")
```

`BatchSpanProcessor` exports spans in the background so tracing does not add network latency to each request. Use it in production instead of the synchronous processor.

## Why This Matters for LLM Apps

LLM systems are non-deterministic and multi-step. A wrong answer can come from retrieval, the prompt, the model, or a tool. Spans give each step its own timing and inputs, so you can see which one failed instead of guessing.

---

*Part of the [Observability series]({{ site.baseurl }}/tags/observability-series/) - next: [instrumenting LLM calls with the GenAI semantic conventions]({{ site.baseurl }}/posts/instrumenting-llm-calls-genai-semantic-conventions/).*
