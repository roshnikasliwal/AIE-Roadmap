---
title: "Monitoring RAG Quality and Retrieval Drift in Production"
date: 2026-12-08 14:00:00 +0530
categories: [AI, Observability]
tags: [ai-observability, observability, observability-series, rag, drift, python]
mermaid: true
---

A RAG system can degrade without any code change. Documents are added or go stale, users shift to new topics, or an index rebuild changes embeddings. Monitoring needs to separate retrieval problems from generation problems, because the fixes are different.

```mermaid
flowchart TD
    A[User query] --> B[Retrieval]
    B --> C[Retrieval metrics]
    B --> D[Generation]
    D --> E[Generation metrics]
    C --> F{Which stage regressed?}
    E --> F
```

## Retrieval-Stage Signals

These need no ground truth and can be computed on every request:

- **Top-k similarity scores**: the mean and minimum similarity of retrieved chunks. A falling trend suggests queries are moving away from your corpus.
- **No-good-match rate**: share of queries where the best score is below a threshold.
- **Source diversity**: how many distinct documents appear in top-k. A collapse onto one document can mean an indexing problem.
- **Document hit concentration**: a handful of chunks served for most queries may hide gaps elsewhere.

```python
import numpy as np

def retrieval_stats(scores: list[float], doc_ids: list[str], threshold: float = 0.55) -> dict:
    return {
        "top1": max(scores),
        "mean_topk": float(np.mean(scores)),
        "no_good_match": max(scores) < threshold,
        "distinct_docs": len(set(doc_ids)),
    }
```

## Generation-Stage Signals

- **Groundedness**: are claims supported by the retrieved context? Score with a judge on a sample.
- **Citation validity**: do cited sources exist in the retrieved set?
- **Abstention rate**: how often the model says it does not know. Too high means retrieval is missing content. Too low on out-of-scope questions means it is guessing.

If groundedness is high but users are unhappy, suspect retrieval returning the wrong content. If retrieval looks fine but groundedness is low, suspect the prompt or model.

## Detecting Query Drift

Compare the distribution of recent query embeddings to a reference window. A simple, cheap check is the distance between centroids, plus the share of recent queries far from any reference cluster.

```python
def centroid_shift(reference: np.ndarray, recent: np.ndarray) -> float:
    a, b = reference.mean(axis=0), recent.mean(axis=0)
    return 1 - float(a @ b / (np.linalg.norm(a) * np.linalg.norm(b)))

def novel_query_rate(reference: np.ndarray, recent: np.ndarray, min_sim: float = 0.6) -> float:
    ref = reference / np.linalg.norm(reference, axis=1, keepdims=True)
    rec = recent / np.linalg.norm(recent, axis=1, keepdims=True)
    best = (rec @ ref.T).max(axis=1)
    return float((best < min_sim).mean())
```

Cluster the novel queries and read a sample. They usually point to a missing topic in the knowledge base, which is a content fix, not a model fix.

## Corpus and Index Health

- Track document age and the share of answers citing documents older than a freshness limit.
- Record the index version on every trace so a quality change can be tied to a rebuild.
- After re-embedding or changing chunking, replay a fixed set of queries and compare retrieved IDs before and after.

## Keep a Small Canary Set

A few dozen queries with known good sources, run on a schedule against production, give you a regression signal that does not depend on traffic mix. Alert when recall of expected sources falls.

---

*Part of the [Observability series]({{ site.baseurl }}/tags/observability-series/). Related: [evaluating RAG beyond RAGAS]({{ site.baseurl }}/posts/evaluating-rag-beyond-ragas/) and [Arize Phoenix for tracing and debugging]({{ site.baseurl }}/posts/arize-phoenix-tracing-debugging/).*
