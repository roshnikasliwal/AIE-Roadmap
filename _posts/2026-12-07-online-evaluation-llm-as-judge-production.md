---
title: "Online Evaluation and LLM-as-Judge Monitoring in Production"
date: 2026-12-07 14:00:00 +0530
categories: [AI, Observability]
tags: [ai-observability, observability, observability-series, evaluation, llm-as-judge, python]
mermaid: true
---

Offline evaluation on a golden dataset tells you whether a change is safe to ship. It cannot tell you how real traffic behaves after launch, because users ask things your dataset never imagined. Online evaluation scores live (or near-live) production outputs and tracks the scores over time.

```mermaid
flowchart LR
    A[Production traffic] --> B[Sampler]
    B --> C[Judge queue]
    C --> D[LLM judge]
    D --> E[Scores stored with trace ID]
    E --> F[Dashboards and alerts]
    E --> G[Low scores to review queue]
```

## Run Judges Asynchronously

Do not put a judge call on the user's request path. It adds latency and cost, and a judge failure should never break an answer. Push a record to a queue and score it in a worker.

```python
import json, random
from pydantic import BaseModel, Field

class Verdict(BaseModel):
    score: int = Field(ge=1, le=5)
    reason: str

JUDGE_PROMPT = """You are grading an assistant answer for groundedness.
Context:
{context}

Answer:
{answer}

Score 1-5 where 5 means every claim is supported by the context.
Reply as JSON: {{"score": int, "reason": str}}"""

def should_score(record: dict, rate: float = 0.05) -> bool:
    return record.get("guardrail_flags") or random.random() < rate

def score_record(client, record: dict) -> Verdict:
    resp = client.chat.completions.create(
        model="judge-model",
        temperature=0,
        response_format={"type": "json_object"},
        messages=[{"role": "user", "content": JUDGE_PROMPT.format(
            context=record["context"], answer=record["answer"])}],
    )
    return Verdict(**json.loads(resp.choices[0].message.content))
```

Sampling keeps cost bounded. Always score flagged requests, and score a random slice of everything else.

## Keep the Judge Trustworthy

A judge is a model with its own failure modes. Treat it like any other component:

- **Calibrate against humans.** Label 100 to 200 examples by hand and measure agreement with the judge. If agreement is low, fix the rubric before trusting trends.
- **Use narrow rubrics.** One judge per criterion (groundedness, relevance, tone) beats one judge scoring "quality".
- **Pin the judge model and prompt.** Changing either shifts the score scale. Version them like application prompts, and re-baseline when you change them.
- **Watch known biases.** Judges tend to favor longer answers and outputs from their own model family.

## What to Alert On

Single scores are noisy. Alert on aggregates:

```python
def rolling_mean(scores: list[int], window: int = 200) -> float:
    recent = scores[-window:]
    return sum(recent) / len(recent)

def should_alert(scores: list[int], baseline: float, drop: float = 0.3) -> bool:
    return len(scores) >= 200 and rolling_mean(scores) < baseline - drop
```

Compare against a baseline measured after the last stable release, and segment by feature, model, and prompt version so a regression in one area is not averaged away.

## Close the Loop

Send low-scoring traces to a review queue. A human decides whether the answer was bad, the judge was wrong, or the question was out of scope. Each decision improves either the system or the judge, which is covered further in a later post on feedback loops.

---

*Part of the [Observability series]({{ site.baseurl }}/tags/observability-series/). Related: [continuous evaluation on every deploy]({{ site.baseurl }}/posts/continuous-evaluation-every-deploy/) and [statistical significance in LLM evaluation]({{ site.baseurl }}/posts/statistical-significance-llm-evaluation/).*
