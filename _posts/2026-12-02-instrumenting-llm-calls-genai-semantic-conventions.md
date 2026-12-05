---
title: "Instrumenting LLM Calls with the GenAI Semantic Conventions"
date: 2026-12-02 14:00:00 +0530
categories: [AI, Observability]
tags: [opentelemetry, observability, observability-series, llm, python]
mermaid: false
---

A span named `call_model` with no attributes tells you little. OpenTelemetry defines semantic conventions for generative AI, a shared set of span names and attribute keys, so any backend can recognize an LLM call and show model, tokens, and latency without custom parsing.

The GenAI conventions are still marked as in development, and attribute names have changed between versions. Pin your instrumentation library version and check the current spec before relying on a specific key.

## Core Attributes

| Attribute | Meaning |
|---|---|
| `gen_ai.operation.name` | `chat`, `embeddings`, `text_completion` |
| `gen_ai.provider.name` (earlier: `gen_ai.system`) | Provider, such as `openai` or `anthropic` |
| `gen_ai.request.model` | Model you asked for |
| `gen_ai.response.model` | Model that actually answered |
| `gen_ai.request.temperature`, `gen_ai.request.max_tokens` | Request parameters |
| `gen_ai.usage.input_tokens`, `gen_ai.usage.output_tokens` | Token counts |
| `gen_ai.response.finish_reasons` | Why generation stopped |

By convention the span name is the operation plus model, for example `chat gpt-4o`.

## Manual Instrumentation

```python
from opentelemetry import trace
from opentelemetry.trace import Status, StatusCode

tracer = trace.get_tracer("llm_client")

def chat(client, model: str, messages: list[dict]) -> str:
    with tracer.start_as_current_span(f"chat {model}", kind=trace.SpanKind.CLIENT) as span:
        span.set_attribute("gen_ai.operation.name", "chat")
        span.set_attribute("gen_ai.provider.name", "openai")
        span.set_attribute("gen_ai.request.model", model)
        span.set_attribute("gen_ai.request.temperature", 0.2)
        try:
            resp = client.chat.completions.create(model=model, messages=messages, temperature=0.2)
        except Exception as exc:
            span.record_exception(exc)
            span.set_status(Status(StatusCode.ERROR, str(exc)))
            span.set_attribute("error.type", type(exc).__name__)
            raise
        span.set_attribute("gen_ai.response.model", resp.model)
        span.set_attribute("gen_ai.usage.input_tokens", resp.usage.prompt_tokens)
        span.set_attribute("gen_ai.usage.output_tokens", resp.usage.completion_tokens)
        span.set_attribute("gen_ai.response.finish_reasons", [resp.choices[0].finish_reason])
        return resp.choices[0].message.content
```

## Auto-Instrumentation Libraries

If you do not want to write wrappers, community packages patch provider SDKs for you. For OpenAI there is `opentelemetry-instrumentation-openai-v2`:

```bash
pip install opentelemetry-instrumentation-openai-v2
```

```python
from opentelemetry.instrumentation.openai_v2 import OpenAIInstrumentor

OpenAIInstrumentor().instrument()
```

Other projects such as OpenLLMetry and OpenInference offer similar coverage for more providers and frameworks. Their attribute names may differ from the official spec, so check what your backend expects.

## Prompt and Completion Content

Prompts and responses often contain user data. The conventions treat content capture as opt-in, recorded as span events or log events rather than default attributes. Keep it off unless you need it, and redact before it leaves the process. The OpenAI instrumentation reads `OTEL_INSTRUMENTATION_GENAI_CAPTURE_MESSAGE_CONTENT=true` to enable it.

---

*Part of the [Observability series]({{ site.baseurl }}/tags/observability-series/) - next: [tracing agents, tools, and RAG pipelines]({{ site.baseurl }}/posts/tracing-agents-tools-rag-opentelemetry/).*
