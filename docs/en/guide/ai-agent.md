---
title: AI Agent Orchestration
---

# AI Agent Orchestration

`oagentkit/agent` is the matrix's **tier 3 orchestration layer**. It does not invent
algorithms; it provides a **reusable orchestration skeleton plus runaway-proof guards** —
loops must have an upper bound, dispatch must have an allowlist. Every agent project
ends up rewriting both.

```bash
go get github.com/oagentkit/agent@latest
```

## Six packages

| Package | Responsibility |
| --- | --- |
| `agentrun` | ReAct run boilerplate and plan-first (PlanAndExecute) orchestration |
| `reflection` | Reflection loop |
| `router` | Explicit intent routing |
| `blackboard` | Leaderless multi-expert collaboration blackboard |
| `dispatch` | Generic dispatch guard: allow matrix + depth cap + self-dispatch denial |
| `clarify` | Clarification and vocabulary-normalization kernel |

## The hardest rule

> **The orchestration layer must not reach low-level implementations directly.** All
> capabilities enter through facades such as `llm` / `mcpkit` / `toolgate`; never bypass
> a facade to call a provider or an MCP client directly.

This is not a style preference. Calling a provider directly has concrete consequences:
the fallback chain breaks (when it dies there is no second model), the budget breaks
(nobody can stop the spend), the audit gate breaks (sensitive tool calls skip the check).

In code the rule looks like this — `router.New` accepts eino's `model.BaseChatModel`,
but the client held internally is `*llm.Client`; **the facade is wired at construction
time**, so you cannot route around it:

```go
r, err := router.New(&router.Config{
    Model:        chatModel,      // eino model, passed in as the config surface
    ModelName:    "router-cls",   // accounting label, goes to llm's cost ledger
    Routes:       routes,
    Fallback:     fallback,
})
```

## 1. ReAct boilerplate: `agentrun`

`Run` is a ReAct loop with event callbacks and retries.

```go
answer, err := agentrun.Run(ctx, cfg, userQuery,
    agentrun.WithOnEvent(func(e agentrun.Event) {
        switch e.Type {
        case agentrun.EventReasoning:
            logger.Info("思考中", "text", e.Text)
        case agentrun.EventText:
            logger.Info("正文", "text", e.Text)     // authoritative snapshot after the turn converges
        case agentrun.EventTextDelta:
            render(e.Text)                            // chunk by chunk while generating; for live rendering
        case agentrun.EventToolCall:
            logger.Info("调用工具", "name", e.Tool, "args", e.Args, "call_id", e.CallID)
        case agentrun.EventToolResult:
            logger.Info("工具返回", "name", e.Tool, "call_id", e.CallID)
        case agentrun.EventAttemptRetry:
            logger.Warn("整程重跑", "reason", e.Text)
        }
    }),
    agentrun.WithRetry("上一个回答没解决问题，请换个思路"),
)
```

`Event.CallID` is **the basis for exact pairing on the observability side** — chain
`tool_call` and `tool_result` by it; do not guess by time proximity. Same-turn
`text_delta` serves live rendering only; **for replay/reconciliation use the same-turn
`text` snapshot**. Intermediate call turns carry no `text` snapshot (only the final
window does).

Options are named `RunOption` / `WithXxx`, never bare `Option` — **the matrix forbids
bare `Option` uniformly**, since co-importing multiple packages would cause a name
collision.

The config surface lives in `agentrun.Config`: `Model` / `Tools` / `MaxIterations` /
`OnUsage` / `RetryAfterMutation` / `NonMutatingTools` / `DisableStreaming` /
`ModelOptions`. `RetryAfterMutation` + `NonMutatingTools` solve the real problem that
read-only tools may be retried but side-effecting tools must not.

To get usage, call `cfg.Validate()` first; per-turn usage comes from
`OnUsage(ctx, Usage)`, with fields synonymous with eino's `TokenUsage`
(`PromptTokens` / `CachedTokens` / `CompletionTokens` / `ReasoningTokens` /
`TotalTokens` / `FinishReason`). When ReAct fails to converge on a final answer it
returns `*agentrun.FinalMissingError`; catching it with `errors.As` is more robust than
comparing strings.

## 2. Intent routing: `router`

Route selection and slot extraction **share one LLM call** — zero extra latency and cost:

```go
r, err := router.New(&router.Config{
    Model:         chatModel,     // a fast model is enough
    ModelName:     "router-cls",
    MinConfidence: 0.6,           // below this, go to Fallback

    Routes: []router.Route{
        {
            Name:        "bug-fix",
            Description: "定位并修复具体代码缺陷的问题",
            Handle:      handleBugFix,
        },
        {
            Name:        "code-review",
            Description: "对已有代码做评审、找问题的请求",
            Handle:      handleReview,
        },
    },

    // Slots are orthogonal dimensions: "want a plan or not" does not change which chain
    // runs, only the behavior inside the chain
    Slots: []router.SlotSpec{
        {Name: "plan", Description: "是否要方案，取值 \"true\" / \"false\""},
    },

    Fallback: func(ctx context.Context, input, reason string) (string, error) {
        logger.Warn("路由兜底", "reason", reason)
        return "我没听懂，你可以……", nil
    },
})

dec, err := r.Classify(ctx, input)   // classify only, do not execute
out, err := r.Run(ctx, input)        // classify and execute the matched chain
```

`Decision` carries `Route` / `Confidence` / `Reason` / `Slots` and **is observable** —
when classification is wrong you must be able to locate it from logs, not guess. Slots
the model invents beyond the configured set are dropped.

## 3. Dispatch guard: `dispatch`

The most common failure in multi-agent collaboration is **unbounded dispatch**. `Guard`
materializes the allow matrix at construction time and is read-only at run time:

```go
type registry struct{ allow map[string][]string }

func (r registry) Slugs() []string             { /* all slugs */ }
func (r registry) DispatchAllow(s string) []string { /* who s may dispatch to */ }

guard := dispatch.NewGuard(registry, maxDepth=3)

err := guard.Assert(caller, callee, depth)  // judge all three dimensions together
```

On denial it returns `*dispatch.DenyError` with one of three `Reason` values:

| Constant | Meaning |
| --- | --- |
| `ReasonNotAllowed` | caller→callee is not in the allow matrix |
| `ReasonDepthExceeded` | dispatch depth over the cap |
| `ReasonSelfDispatch` | self-dispatch (a dispatches to a) |

The allow matrix is **an allowlist, deny by default**. There is also `AssertDepth` to
check depth alone and `Allowed` for queries.

::: danger An allow matrix with a cycle panics
`NewGuard` runs a DFS cycle check on the matrix **at construction time**; a cycle panics
immediately:

```
dispatch: allow 矩阵含环（a→b→a 乒乓/自环形态）——派发守卫无法收敛，请修正矩阵或拆环
```

This is deliberate. The `a→b→a` ping-pong cycle used to be caught only by the host
voluntarily incrementing its depth counter; **a missed increment meant unbounded
dispatch**. Fail-fast beats spinning in production. Self-loops are rejected too —
allowing a to dispatch to a is unbounded recursion.
:::

## 4. Reflection loop: `reflection`

`Refine(ctx, cfg)` holds a `*llm.Client` internally — once again baking "go through the
facade" into the type.

At minimum it needs two things configured: **a max round count** and **a termination
criterion**. This is a hard rule of the matrix, not a suggestion:

> Reflection loops and blackboard collaboration must have **a depth cap and termination
> conditions** to prevent infinite loops.

## 5. Multi-expert blackboard: `blackboard`

Leaderless collaboration — there is no leader; what is shared is a board:

```go
b := blackboard.NewBoard()
b.Seed("task", "把登录接口加上限流")

e := b.Write("expert-a", "analysis", "当前没有限流中间件…")

b.Entries()               // all
b.EntriesAfter(e.Seq)    // incremental pull — the standard read pattern for multi-expert loops
b.Latest("analysis")      // latest entry of one kind
```

Reads use `EntriesAfter` with the sequence number on `Entry` as the cursor: **each round
processes only what is new**. Full `Entries()` rescans every round; with many experts
that is O(n²).

::: warning Loops must have a bound
Blackboard collaboration diverges naturally — expert A sees expert B's conclusion and
spawns a new task. You **must** count rounds on the host side and cap them; `blackboard`
does not close the loop for you.
:::

## 6. Clarification kernel: `clarify`

```go
entries, err := clarify.LoadVocab(fsys, "vocab.yaml")
err = clarify.Validate(entries)

idx, ok := clarify.OrdinalIndex(lower)                       // "the third item" → 2
picked, isFallback, ok := clarify.ResolveAnswer(opts, fb, answer)
```

When intent is unclear, clarify first — cheaper than guessing for a round.
`OrdinalIndex` normalizes ordinals; `ResolveAnswer` maps free text onto candidates.

## Assembling an agent

The typical tiering — **each layer does one thing; anything out of scope goes to the
next layer**:

```
user input
   ↓
clarify      clarify / normalize     ← ask when unclear, don't guess
   ↓
router       route + extract slots   ← one LLM call
   ↓  matched chain
agentrun     ReAct / PlanAndExecute  ← loop, hook observability via WithOnEvent
   ↓  tool calls
toolgate     priority / concurrency / audit gate  ← sensitive operations are stopped here
   ↓
mcpkit       MCP tool pool           ← connect single-flight
   ↓
obs          token / trace tagging
```

For multi-expert collaboration, hang `dispatch.Guard` at `blackboard`'s write entrance,
and put `guard.Assert(from, to, depth)` before every expert call.

## This repo's hard rules, quickly

- **The orchestration layer must not reach low-level implementations directly** — go
  through the `llm` / `mcpkit` / `toolgate` facades
- **Reflection and blackboard must have a depth cap and termination conditions**
- The allow matrix is an allowlist, **deny by default**, and self-dispatch is denied
- errors always via `oekit/pkg/errors`; ignoring with `_` is forbidden
- bare `go func` is forbidden; use `GoSafe` from `oekit/concurrency/async`
- logger: `logx.Delegating("oagentkit-agent")`
- user-facing final output passes through `guardx/fence` sanitization before logging

The complete spec is in [`agent/AGENTS.md`](https://github.com/oagentkit/agent/blob/main/AGENTS.md);
this page is a summary.

## See also

- [`agent` module page](/modules/agent.html) — dependency floor and package list
- [Model calls and routing](/en/guide/llm-routing.html) — how the facade side works
- [Tool integration and governance](/en/guide/tools-and-mcp.html) — `toolgate` / `mcpkit`
