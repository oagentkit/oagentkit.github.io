---
title: Model Calls and Routing
---

# Model Calls and Routing

`oagentkit/llm` is the matrix's **tier 2 integration layer**, and the only model facade
the orchestration layer should use. It collects fallback, budget, cost, retry, and error
classification in one place — which is why the rule
["The orchestration layer must not reach low-level implementations directly"](/en/guide/ai-agent.html)
holds at the type level.

```bash
go get github.com/oagentkit/llm@latest
```

## 1. Client: `Client`

```go
budget := llm.NewBudget(200_000)          // task-level token budget
c := llm.NewClient(chatModel, "gpt-4o-mini", budget)

msg, err := c.Generate(ctx, "R1", msgs)          // plain generation
err = c.GenerateJSON(ctx, "R1", msgs, &out)      // structured output

used := c.UsedTokens()
left := budget.Remaining()
```

Every call carries a **`stage` string** (`R1`/`R2`/`R3`/`R4`/`R5`/`plugin:xxx`).
It is not a logging decoration — the cost ledger aggregates by stage, and `obs`'s
per-stage tagging relies on it. **Stage names must answer "why did this call cost this
money"**; do not fill in `"default"` everywhere.

### The budget must be checked before the call

> **The budget check must happen before the call, not as an after-the-fact deduction** —
> deducting afterwards is the same as having no budget.

`Client` takes the `TokenAccountant` interface, not just `*Budget`, so you can swap in
your own ledger (split by tenant, by user, by stage):

```go
type TokenAccountant interface { /* ... */ }
```

## 2. Fallback chain: `FailoverModel`

```go
chain := llm.NewFailoverModel(
    llm.ChainLink{Model: primary,   Name: "primary"},
    llm.ChainLink{Model: secondary, Name: "cheap-fallback"},
)
chain.OnFailover = func(from, to, reason string) {
    logger.Warn("模型降级", "from", from, "to", to, "reason", reason)
}
```

> **Every hop of the fallback chain must record a reason** (cost / rate limit / timeout /
> content policy); **never switch models silently**.

This is a hard rule of the matrix. Without a reason recorded, when production "answers
slowly and gets dumber" you cannot tell that a failover triggered. `OnFailover` is a
**per-hop** callback, not one call on final failure.

`FailoverModel` implements eino's `ToolCallingChatModel`, so `WithTools` / `Generate` /
`Stream` plug straight into eino orchestration.

## 3. Per-stage routing: `StageRouter`

Different stages use different models — cheap and fast for classification, strong for
generation:

```go
r := llm.NewStageRouter(defaultGen)
r.Use("router-cls", cheapFastModel)
r.Use("R5",        strongModel)
```

`StageRouter` implements `Generator`, with an interface aligned with `Client`
(`Generate` / `GenerateJSON` / `RawModel` / `UsedTokens`), so the facade can be swapped
wholesale and downstream orchestration code needs no changes.

## 4. Error classification: `RetryHint`

```go
hint := llm.ClassifyLLMError(err)
// hint.Retryable / hint.IsRateLimit / hint.IsTruncated

llm.IsRateLimitError(err)
llm.IsTruncatedError(err)
llm.RetryableLLMError(err)
```

The backoff policy distinguishes 429 from ordinary errors
(`backoffDelay(attempt, base, ceil, isRateLimit)`), and there is `RetryAfter` hint
parsing. **Truncated and rate limit must be handled separately** — truncation should be
retried with a shorter input, rate limiting should back off and wait; mixing the two
does both badly.

Streaming scenarios have a few dedicated checks:

```go
llm.IsTransientStreamError(err)
llm.IsContextExceededError(err)       // over context: compact, don't retry
llm.IsProviderBusyCode(code)
llm.SuspiciousEmptyResult(finishReason, respLen, toolCallCount, usageTotal)
llm.BusyAdmissionDelay(retry)
```

::: warning Context overflow is not a retryable error
`IsContextExceededError` means **the input is too long**. Retrying only overflows again.
The right handling is to compact the context (`textx/compact`) or split it, not to add
retries.
:::

## 5. Cost accounting: `CostTracker`

```go
ct := llm.NewCostTracker()
ct.Record("gpt-4o-mini", "R1", promptTokens, completionTokens, costPer1K)

for _, r := range ct.Records() { /* per-call detail */ }
sum := ct.Summary()      // map[model]*ModelSummary, with TotalTokens() / CallCount
```

`CostRecord` carries `Stage` (R1/R2/R3/R4/R5/plugin:xxx), so **cost can be aggregated by
stage** — the only basis for answering "where did the money go".

## 6. Usage labels: `WithUsageLabels`

```go
ctx = llm.WithUsageLabels(ctx, map[string]string{"tenant": "acme", "feature": "chat"})
ctx = llm.WithCallCounter(ctx)
```

Labels travel through the context, and `UsageRecord` aggregates by labels. Use it
together with `obs` traces; the effect is described under
[Observability](/en/guide/observability.html).

## 7. Resilience: `Resilient`

`NewResilient(chain *FallbackChain, cfg ResilientConfig)` wraps the fallback chain with
per-attempt timeout, retry count, and attempt budget. `LastModel()` tells you which model
was actually used last — **check it first when debugging**. `AttemptError` keeps every
attempt's error via `Unwrap() []error`, which is far more useful than keeping only the
last one.

## On panic

::: danger A panic must not just become an error
`RunSafe*` in `oekit/concurrency/async` funnels panics into the **global** `PanicHandler`
(the library does not call `SetPanicHandler`; the default is `log.Printf`), and the
returned `panic: X` **has no sentinel type** — it cannot be attached back to the domain
context. Before using `RunSafeErr`, confirm that losing the structured context is
acceptable.
:::

If you really need to recover, write it yourself and keep the type:

```go
defer func() {
    if r := recover(); r != nil {
        err = errors.WrapBiz(fmt.Errorf("阶段 %s panic: %v", stage, r), "生成失败")
    }
}()
```

## This repo's hard rules, quickly

- Every hop of the fallback chain records a reason; never switch models silently
- **The budget check must happen before the call**
- A panic must not just become an error (see above)
- errors always via `oekit/pkg/errors`; ignoring with `_` is forbidden
- bare `go func` is forbidden; use `async.GoSafe`
- logger: `logx.Delegating("oagentkit-llm")`

## See also

- [`llm` module page](/modules/llm.html) — dependency floor and package list
- [AI Agent orchestration](/en/guide/ai-agent.html) — the calling side of the facade
- [Observability](/en/guide/observability.html) — how usage and traces are wired together
