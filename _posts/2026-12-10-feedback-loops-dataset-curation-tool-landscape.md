---
title: "Feedback Loops, Dataset Curation from Traces, and the Observability Tool Landscape"
date: 2026-12-10 14:00:00 +0530
categories: [AI, Observability]
tags: [ai-observability, observability, observability-series, feedback, datasets, tooling]
mermaid: true
---

Observability data is most valuable when it feeds back into the system. Production traces are the best source of realistic test cases, and user feedback tells you which of them matter. This post closes the series with that loop and a practical comparison of tools.

```mermaid
flowchart LR
    A[Production traces] --> B[Feedback and judge scores]
    B --> C[Triage queue]
    C --> D[Labeled examples]
    D --> E[Evaluation dataset]
    E --> F[Prompt, retrieval, model changes]
    F --> G[Deploy with regression check]
    G --> A
```

## Collect Feedback You Can Join to Traces

Thumbs up/down is cheap but sparse. Implicit signals are more plentiful: copying the answer, regenerating, rephrasing the same question, abandoning the session, or escalating to a human. Whatever you collect, store it with the trace ID.

```python
from datetime import datetime, timezone

def record_feedback(db, trace_id: str, kind: str, value: str | None = None) -> None:
    db.execute(
        "INSERT INTO feedback (trace_id, kind, value, created_at) VALUES (?, ?, ?, ?)",
        (trace_id, kind, value, datetime.now(timezone.utc).isoformat()),
    )
```

Treat feedback as biased. Unhappy users respond more than satisfied ones, and thumbs-down may reflect the product, not the model.

## Choose What Becomes a Test Case

Not every trace belongs in a dataset. Good candidates:

- Negative feedback or low judge scores, after human review.
- Guardrail hits and safety near-misses.
- Novel queries flagged by drift detection.
- A random sample of ordinary traffic, to keep the dataset representative.

```python
def select_for_review(traces: list[dict], sample_rate: float = 0.02) -> list[dict]:
    import random
    picked = []
    for t in traces:
        flagged = t.get("thumbs_down") or (t.get("judge_score") or 5) <= 2 or t.get("guardrail_flags")
        if flagged or random.random() < sample_rate:
            picked.append(t)
    return picked
```

A reviewer then writes the expected behavior: a reference answer, required sources, or a pass/fail rubric. Redact personal data before the example enters a shared dataset, and record where each example came from.

Version the dataset and split off a held-out set that you never tune against. Otherwise prompt changes will overfit to your own test cases.

## Tool Landscape

The tools overlap, and most accept OpenTelemetry data, so you can switch later with limited rework.

| Tool | Hosting | Strengths | Consider if |
|---|---|---|---|
| Langfuse | Open source, self-host or cloud | Tracing, prompt management, datasets, evals | You want control over data and a full feature set |
| LangSmith | Cloud (self-host on enterprise plans) | Deep LangChain/LangGraph integration, datasets, annotation | You already build on LangChain |
| Arize Phoenix | Open source, local or hosted | Embedding analysis, drift, notebook workflow | You do heavy retrieval and drift analysis |
| General APM (Grafana, Datadog, etc.) | Varies | Existing alerting, on-call, infra correlation | You want AI signals next to service metrics |
| Build your own | Yours | Full control | Needs are narrow and you have the people |

Check current pricing, licensing, and feature sets before deciding, since these products change quickly.

## How to Choose

1. List requirements: data residency, retention, volume, who needs access, and which frameworks you use.
2. Prefer tools that ingest OpenTelemetry, so instrumentation is not locked in.
3. Run a two-week trial on one real feature with real traffic.
4. Compare on the work you do weekly: finding a bad trace, building a dataset from it, and checking a fix.

The tool matters less than the habit. A modest setup with sampled judges, feedback joined to traces, and a dataset that grows from incidents will outperform an elaborate platform nobody reviews.

---

*This closes the AI observability posts in the [Observability series]({{ site.baseurl }}/tags/observability-series/). Earlier related reading: [Langfuse for open-source observability]({{ site.baseurl }}/posts/langfuse-open-source-observability/), [LangSmith tracing and evaluation]({{ site.baseurl }}/posts/langsmith-tracing-evaluation/), and [the complete observability stack]({{ site.baseurl }}/posts/complete-observability-stack-llm/).*
