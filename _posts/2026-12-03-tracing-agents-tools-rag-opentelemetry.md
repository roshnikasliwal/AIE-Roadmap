---
title: "Tracing Agents, Tool Calls, and RAG Pipelines with OpenTelemetry"
date: 2026-12-03 14:00:00 +0530
categories: [AI, Observability]
tags: [opentelemetry, observability, observability-series, agents, rag, python]
mermaid: true
---

A single LLM call is easy to trace. Real systems chain retrieval, several model calls, and tools. This post shows how to shape spans so the trace reads like the system's actual control flow.

## Target Trace Shape

```mermaid
flowchart TD
    A[invoke_agent support_agent] --> B[retrieve kb_search]
    A --> C[chat gpt-4o]
    A --> D[execute_tool get_account]
    A --> E[chat gpt-4o]
    B --> B1[embeddings text-embedding-3-small]
    B --> B2[vector_query]
```

The GenAI conventions define operations such as `invoke_agent`, `execute_tool`, and `retrieval`. Nesting follows causality: a tool call is a child of the agent run that triggered it.

## Agent Loop

```python
from opentelemetry import trace
from opentelemetry.trace import Status, StatusCode

tracer = trace.get_tracer("agent")

def run_agent(question: str) -> str:
    with tracer.start_as_current_span("invoke_agent support_agent") as span:
        span.set_attribute("gen_ai.operation.name", "invoke_agent")
        span.set_attribute("gen_ai.agent.name", "support_agent")
        messages = [{"role": "user", "content": question}]
        for step in range(5):
            reply = chat(client, "gpt-4o", messages)  # traced in the previous post
            if not reply.tool_calls:
                span.set_attribute("agent.steps", step + 1)
                return reply.content
            for call in reply.tool_calls:
                messages.append(run_tool(call))
        span.set_status(Status(StatusCode.ERROR, "max steps reached"))
        raise RuntimeError("agent did not finish")
```

## Tool Calls

```python
import json

def run_tool(call) -> dict:
    with tracer.start_as_current_span(f"execute_tool {call.name}") as span:
        span.set_attribute("gen_ai.operation.name", "execute_tool")
        span.set_attribute("gen_ai.tool.name", call.name)
        span.set_attribute("gen_ai.tool.call.id", call.id)
        try:
            result = TOOLS[call.name](**json.loads(call.arguments))
        except Exception as exc:
            span.record_exception(exc)
            span.set_status(Status(StatusCode.ERROR, str(exc)))
            result = {"error": str(exc)}
        return {"role": "tool", "tool_call_id": call.id, "content": json.dumps(result)}
```

Catching the error and returning it to the model matches how most agents recover, and the failed span still shows up in red in the trace.

## RAG Retrieval

Record how many chunks came back and how good they were. These are the numbers you need when answers go wrong.

```python
def retrieve(query: str, k: int = 5) -> list[dict]:
    with tracer.start_as_current_span("retrieval kb_search") as span:
        span.set_attribute("gen_ai.operation.name", "retrieval")
        span.set_attribute("retrieval.top_k", k)
        docs = vector_store.search(embed(query), k=k)
        span.set_attribute("retrieval.result_count", len(docs))
        if docs:
            span.set_attribute("retrieval.top_score", docs[0]["score"])
            span.set_attribute("retrieval.doc_ids", [d["id"] for d in docs])
        return docs
```

The `retrieval.*` keys here are custom, so put them under your own namespace and document them. A low `top_score` with a confident final answer is a classic hallucination signal.

## Propagating Context Across Services

If retrieval runs in a separate service, inject the trace context into the request so both sides join one trace:

```python
import requests
from opentelemetry.propagate import inject

headers: dict[str, str] = {}
inject(headers)  # adds the W3C traceparent header
requests.post(RETRIEVAL_URL, json={"query": query}, headers=headers, timeout=10)
```

The receiving service uses `extract(request.headers)` or its framework instrumentation to continue the trace. For threads and async tasks, OTel context is carried with `contextvars`, so it follows `asyncio` tasks but not plain thread pools unless you pass it explicitly.

---

*Part of the [Observability series]({{ site.baseurl }}/tags/observability-series/) - next: [the OpenTelemetry Collector]({{ site.baseurl }}/posts/opentelemetry-collector-pipelines-sampling/).*
