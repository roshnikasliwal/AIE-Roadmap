---
title: "OpenTelemetry Metrics for Token, Cost, and Latency Monitoring"
date: 2026-12-05 14:00:00 +0530
categories: [AI, Observability]
tags: [opentelemetry, observability, observability-series, metrics, cost-optimization, python]
mermaid: false
---

Traces explain one request. Metrics tell you whether the whole system is drifting: latency creeping up, token use doubling after a prompt change, or spend outrunning budget. This final post in the series adds metrics and wires everything to a backend.

## Instrument Types

- **Counter**: only goes up. Requests, errors, tokens.
- **Histogram**: records a distribution. Latency, tokens per request.
- **UpDownCounter / Gauge**: values that rise and fall, such as in-flight requests.

The GenAI conventions define `gen_ai.client.token.usage` (histogram, unit `{token}`) and `gen_ai.client.operation.duration` (histogram, unit `s`). Using these names lets prebuilt dashboards work. Cost is not part of the spec, so define it yourself.

## Setup and Recording

```python
import time
from opentelemetry import metrics
from opentelemetry.sdk.metrics import MeterProvider
from opentelemetry.sdk.metrics.export import PeriodicExportingMetricReader
from opentelemetry.sdk.resources import Resource
from opentelemetry.exporter.otlp.proto.http.metric_exporter import OTLPMetricExporter

reader = PeriodicExportingMetricReader(
    OTLPMetricExporter(endpoint="http://localhost:4318/v1/metrics"),
    export_interval_millis=15000,
)
metrics.set_meter_provider(
    MeterProvider(resource=Resource.create({"service.name": "support-assistant"}), metric_readers=[reader])
)
meter = metrics.get_meter("llm_client")

token_usage = meter.create_histogram("gen_ai.client.token.usage", unit="{token}")
duration = meter.create_histogram("gen_ai.client.operation.duration", unit="s")
cost = meter.create_counter("app.llm.cost", unit="USD", description="Estimated spend")

PRICE_PER_M = {"gpt-4o": (2.50, 10.00)}  # (input, output) USD per million tokens, check current pricing

def record(model: str, resp, started: float) -> None:
    attrs = {"gen_ai.request.model": model, "gen_ai.operation.name": "chat"}
    duration.record(time.perf_counter() - started, attrs)
    token_usage.record(resp.usage.prompt_tokens, {**attrs, "gen_ai.token.type": "input"})
    token_usage.record(resp.usage.completion_tokens, {**attrs, "gen_ai.token.type": "output"})
    p_in, p_out = PRICE_PER_M[model]
    cost.add(
        resp.usage.prompt_tokens / 1e6 * p_in + resp.usage.completion_tokens / 1e6 * p_out,
        attrs,
    )
```

Call `record` right after each model response, passing `time.perf_counter()` taken before the request.

## Keep Attribute Cardinality Low

Every unique combination of attribute values creates a new time series. Model name, operation, and feature name are fine. User IDs, request IDs, and prompt text are not, and will inflate your backend bill and slow queries. Put high-cardinality detail on spans instead.

## Queries Worth Alerting On

Assuming a Prometheus-compatible backend (names are normalized, so check what your backend shows):

```promql
# p95 model latency by model
histogram_quantile(0.95,
  sum by (le, gen_ai_request_model) (rate(gen_ai_client_operation_duration_seconds_bucket[5m])))

# Spend per hour
sum(increase(app_llm_cost_USD_total[1h]))
```

Useful alerts: p95 latency above your SLO, hourly spend above a budget threshold, and an error-rate rise on `chat` operations.

## Exporting to a Backend

The app only needs to speak OTLP. Point the Collector's `otlphttp` exporter at any compatible backend, or use environment variables with no code changes:

```bash
export OTEL_SERVICE_NAME=support-assistant
export OTEL_EXPORTER_OTLP_ENDPOINT=http://otel-collector:4318
export OTEL_EXPORTER_OTLP_PROTOCOL=http/protobuf
export OTEL_METRIC_EXPORT_INTERVAL=15000
```

Grafana, Jaeger and Tempo, Phoenix, Langfuse, and most commercial vendors accept OTLP, so switching backends means changing a config file.

---

*This closes the [Observability series]({{ site.baseurl }}/tags/observability-series/). Earlier related reading: [structuring traces for multi-step agent debugging]({{ site.baseurl }}/posts/structuring-traces-multi-step-debugging/).*
