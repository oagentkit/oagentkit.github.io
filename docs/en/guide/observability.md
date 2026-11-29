---
title: Observability
---

# Observability

`oagentkit/obs` is the matrix's **tier 1 capability layer**, and the **only** repo that
adapts eino callbacks directly. Together with [`llm`](/modules/llm.html)'s cost
accounting, it answers two questions:

- **Where is the money going** (aggregated by stage)
- **Which model did this call actually hit, and what error did it return** (trace)

```bash
go get github.com/oagentkit/obs@latest
```

## Two packages

| Package | Responsibility |
| --- | --- |
| `obsx` | LLM call tracing in the eino callbacks system + token usage collection + per-stage tagging |
| `langfuse` | read-only Langfuse Public API client (v3 self-hosted contract surface) |

## 1. Per-stage tagging

```go
ctx = obsx.WithStage(ctx, "R3")
stage := obsx.StageFromContext(ctx)
```

The stage vocabulary aligns with [`llm`'s `CostTracker`](/en/guide/llm-routing.html):
`R1`/`R2`/`R3`/`R4`/`R5`/`plugin:xxx`.

**Tag in both places** — pass one through the parameter slot of
`llm.Client.Generate(ctx, stage, ...)`, and one via `obsx.WithStage` on the context.
The context route wins on ergonomics: **no function signature changes**, and newly
created call sites pick up the stage name automatically.

## 2. TracingHandler

```go
h := obsx.NewTracingHandler(logger, obsx.Options{ /* ... */ })
h := obsx.NewTracingHandler(logger, opts)
```

Returns an eino `callbacks.Handler`; attach it straight to eino's callback chain:

```go
callbacks.AppendGlobalHandlers(h)
```

It takes over four callbacks:

| Callback | Records |
| --- | --- |
| `onStart` | call start (model, stage, input summary) |
| `onEnd` | normal completion + usage |
| `onError` | error |
| `onStreamEnd` | stream close + usage backfill |

## 3. Token usage

```go
usage := obsx.TokenUsageOf(output)          // from CallbackOutput
u, name := obsx.DrainStreamUsage(streamReader)
```

::: warning Streaming and non-streaming usage live in different places
Non-streaming: usage is in the `CallbackOutput` at `onEnd`.
Streaming: usage in incremental chunks may be empty — you only get it after
**draining the whole stream**, which is exactly why `DrainStreamUsage` exists.
Reading the last chunk with `TokenUsageOf` will most likely yield a zero value.
:::

## 4. Usage labels

Pair with [`llm.WithUsageLabels`](/en/guide/llm-routing.html):

```go
ctx = llm.WithUsageLabels(ctx, map[string]string{"tenant": "acme"})
ctx = llm.WithCallCounter(ctx)
```

Labels travel down the context and end up on `UsageRecord`, so you can split cost by
tenant / feature dimension.

## Trace reuse constraint (do not build your own)

> **Reuse the `oekit/tracing` Provider and the `oekit/logx` trace extractor
> (`logx.ExtractTrace` / `SetTraceExtractor`); do not build your own trace.**
> Otherwise trace_ids in the logs will not match OTel, and **cross-service
> traces break**.

This is the hardest rule in the repo. The symptom: logs look fine within a single
service, but the hop to the downstream service turns up nothing about the upstream —
because the two trace_id naming schemes disagree.

## Boundary with oekit

| | Responsibility |
| --- | --- |
| `oekit/tracing` (3 exports) | provides the Provider |
| `oagentkit/obs` | the adaptation layer that hangs LLM calls on it |

oekit, as a microservice toolchain, does no LLM scenario adaptation, so nothing
overlaps. **The two are complementary, not overlapping.**

## 5. Langfuse

`langfuse` is a **read-only Public API client** with a v3 self-hosted contract surface.

Read-only — it pulls traces back from Langfuse to read, never writes. The write side
still goes through your existing instrumentation pipeline.

## Troubleshooting order

When answers in production come back slow, expensive, or wrong, look in this order:

1. **`llm.Resilient.LastModel()`** — which model actually served the call?
   If it is not the primary model you configured, fallback has fired; check the
   reason recorded by `FailoverModel.OnFailover`.
2. **stage distribution** — `CostTracker.Summary()` breaks cost down by stage.
   A stage with an abnormally high share is the problem, not the model.
3. **trace** — stitch the full path together with the trace_id from
   `logx.ExtractTrace`; if cross-service hops don't connect, check whether the
   trace extractor is configured.
4. **is usage zero?** — in streaming scenarios, first confirm `DrainStreamUsage`
   was called.

## Hard rules — quick reference

- **do not build your own trace**; reuse `oekit/tracing` + the `logx` trace extractor
- streaming usage must be drained — don't just read the last chunk
- stage names must answer "why did this call cost this much"
- logger via `logx.Delegating("oagentkit-obs")`

## See also

- [`obs` module page](/modules/obs.html) — dependency floor and package list
- [Model calls and routing](/en/guide/llm-routing.html) — the cost accounting side
