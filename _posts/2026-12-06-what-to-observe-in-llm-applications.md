---
title: "What to Observe in an LLM Application: Quality, Cost, Latency, and Safety"
date: 2026-12-06 14:00:00 +0530
categories: [AI, Observability]
tags: [ai-observability, observability, observability-series, monitoring, python]
mermaid: true
---

Traditional monitoring asks whether the service is up and fast. An LLM application can return HTTP 200 in 800 ms and still give a wrong, unsafe, or expensive answer. AI observability adds signals that describe the content and behavior of the model, not just the health of the process.

```mermaid
flowchart LR
    A[Request] --> B[LLM app]
    B --> C[Latency and errors]
    B --> D[Tokens and cost]
    B --> E[Quality signals]
    B --> F[Safety signals]
    C & D & E & F --> G[Dashboards and alerts]
```

## Four Signal Families

| Family | Example signals | Typical source |
|---|---|---|
| Latency and reliability | p50/p95 latency, time to first token, error and retry rate, timeouts | Spans, metrics |
| Cost and usage | Input/output tokens, cost per request, cache hit rate | Provider usage fields |
| Quality | Groundedness, answer relevance, task success, format validity | Evaluators, user feedback |
| Safety | Prompt injection hits, PII in outputs, refusal rate, policy violations | Guardrails, classifiers |

Latency for LLMs has two parts worth separating: time to first token (what the user feels when streaming) and total generation time (which scales with output length).

## Log Structured Events, Not Strings

Capture one structured record per model call, with enough context to slice later by feature, model, and prompt version.

```python
import json, time, logging
from dataclasses import dataclass, asdict

log = logging.getLogger("llm_events")

@dataclass
class LLMEvent:
    trace_id: str
    feature: str
    model: str
    prompt_version: str
    input_tokens: int
    output_tokens: int
    latency_s: float
    finish_reason: str
    format_valid: bool
    guardrail_flags: list[str]

def call_llm(client, *, trace_id, feature, model, prompt_version, messages, validate):
    start = time.perf_counter()
    resp = client.chat.completions.create(model=model, messages=messages)
    text = resp.choices[0].message.content
    event = LLMEvent(
        trace_id=trace_id, feature=feature, model=model, prompt_version=prompt_version,
        input_tokens=resp.usage.prompt_tokens, output_tokens=resp.usage.completion_tokens,
        latency_s=time.perf_counter() - start,
        finish_reason=resp.choices[0].finish_reason,
        format_valid=validate(text), guardrail_flags=[],
    )
    log.info(json.dumps(asdict(event)))
    return text
```

Two fields pay off quickly. `prompt_version` lets you connect a quality change to a deploy. `finish_reason == "length"` flags truncated answers, a common silent failure.

## Cheap Quality Proxies

Full evaluation is expensive, so start with proxies that cost nothing per request:

- Format validity rate (JSON parses, schema validates).
- Empty or very short answer rate.
- Refusal rate ("I can't help with that" patterns).
- Retry or regenerate rate from the UI.
- Citation present rate, for RAG features.

A sudden move in any of these after a prompt or model change is a prompt to look at examples.

## Decide What Not to Store

Prompts and completions often contain personal data. Decide up front which fields you log in full, which you redact, and how long you keep them. Sampling full payloads (for example 5% of traffic plus all flagged requests) keeps cost and risk down while preserving examples for debugging.

## Start Small

Pick one dashboard per feature with: p95 latency, error rate, cost per request, format-valid rate, and one quality proxy. Add more only when an incident shows you what was missing.

---

*Part of the [Observability series]({{ site.baseurl }}/tags/observability-series/). Related: [structuring traces for multi-step debugging]({{ site.baseurl }}/posts/structuring-traces-multi-step-debugging/) and [cost monitoring and budget alerts]({{ site.baseurl }}/posts/cost-monitoring-budget-alerts-llm/). Next: online evaluation with LLM-as-judge.*
