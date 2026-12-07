---
title: "Agent Failure Analysis, Alerting, and SLOs for AI Systems"
date: 2026-12-09 14:00:00 +0530
categories: [AI, Observability]
tags: [ai-observability, observability, observability-series, agents, slo, incident-response]
mermaid: true
---

Monitoring only helps if it leads to action. This post covers how to classify agent failures, define service level objectives (SLOs) that fit probabilistic systems, and run incidents when the failure is bad output rather than an outage.

## Classify Failures First

Group failed agent runs into a small taxonomy. Counting by category shows where to invest.

| Category | Example | Typical signal |
|---|---|---|
| Tool error | API timeout, bad arguments | Tool span error status |
| Wrong tool or plan | Calls search when it should calculate | Judge on trajectory, review |
| Loop or runaway | Repeats the same call | Step count above limit |
| Bad final answer | Ignores tool results | Groundedness judge |
| Safety violation | Leaks data, follows injected text | Guardrail flag |
| Budget exceeded | Tokens or time over cap | Cost and duration metrics |

Tag each failed run with one primary category and keep the trace ID. A weekly count by category is a better roadmap than anecdotes.

```python
from collections import Counter

def classify(run: dict) -> str:
    if run["safety_flags"]:
        return "safety_violation"
    if run["steps"] >= run["max_steps"]:
        return "loop_or_runaway"
    if any(s["status"] == "error" for s in run["tool_spans"]):
        return "tool_error"
    if run["groundedness"] is not None and run["groundedness"] <= 2:
        return "bad_final_answer"
    return "other"

def weekly_breakdown(failed_runs: list[dict]) -> Counter:
    return Counter(classify(r) for r in failed_runs)
```

## SLOs That Fit AI Systems

An SLO is a target for a service level indicator (SLI) over a window. Use a mix of classic and AI-specific indicators:

| SLI | Example SLO |
|---|---|
| Availability: non-error responses | 99.5% over 30 days |
| Latency: p95 time to final answer | under 6 s for 95% of days |
| Task success: judged or user-confirmed | at least 85% over 7 days |
| Groundedness: judge score of 4 or more | at least 92% of sampled answers |
| Safety: guardrail violations reaching users | under 0.1% of requests |

Set quality SLOs from measured baselines, not aspiration. Sampled, judge-based SLIs carry measurement error, so use wide enough windows and enough samples that the number is stable.

## Alert on Burn Rate

An error budget is the allowed shortfall (for a 99.5% SLO, 0.5%). Burn rate is how fast you consume it. Alerting on burn rate pages you for fast, severe problems and opens tickets for slow ones.

```python
def burn_rate(bad: int, total: int, slo: float) -> float:
    if total == 0:
        return 0.0
    return (bad / total) / (1 - slo)

# Example policy
# page:   burn_rate over 1h > 14 and over 5m > 14
# ticket: burn_rate over 6h > 3
```

For quality SLIs, add a rolling-score alert against baseline, as in the online evaluation post.

## Incident Response for Bad Output

When quality degrades without errors, the first question is what changed. Check in this order:

1. Recent deploys: prompt version, model version, index version, tool changes.
2. Provider status and model alias changes.
3. Traffic mix: a new customer or feature sending different queries.
4. Upstream data: a tool or knowledge source returning different content.

Mitigations, from fastest to slowest: roll back the prompt or config, switch to a fallback model, tighten guardrails or disable a tool, route risky queries to a human, then fix forward. Keep these as switches you can flip without a full deploy.

## Write the Postmortem

Record the failure category, how it was detected, time to detect, and what new check would have caught it earlier. Add the failing traces to your evaluation dataset so the same regression is blocked in future.

---

*Part of the [Observability series]({{ site.baseurl }}/tags/observability-series/). Related: [guardrails and safety for agents]({{ site.baseurl }}/posts/agent-guardrails-safety/) and [debugging agents by tracing tool calls]({{ site.baseurl }}/posts/debugging-agents-tracing-tool-calls/).*
