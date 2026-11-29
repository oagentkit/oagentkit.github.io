---
title: Tool Integration and Governance
---

# Tool Integration and Governance

Tool capabilities are split across three repos in the matrix, each owning a segment:

| Repo | Tier | Responsibility |
| --- | --- | --- |
| [`mcpkit`](/modules/mcpkit.html) | tier 1 | MCP client / tool pool / connection single-flight / self-healing & lease |
| [`toolgate`](/modules/toolgate.html) | tier 2 | three-tier priority constraints / concurrent scheduling / operation audit gate |
| [`guardx`](/modules/guardx.html) | tier 0 | credential redaction / egress SSRF protection / tool permission decisions / Shell sandbox parsing / audit |

```bash
go get github.com/oagentkit/mcpkit@latest
go get github.com/oagentkit/toolgate@latest
go get github.com/oagentkit/guardx@latest
```

## 1. MCP tool pool: `mcpkit`

### Connections must be single-flighted

```go
pool := mcp.NewPool(
    mcp.ServerConfig{Name: "github", /* ... */},
    mcp.ServerConfig{Name: "fs",    /* ... */},
)

res, err := pool.Tools(ctx, []mcp.ToolSpec{
    {Server: "github", Allow: []string{"create_issue", "list_issues"}},
})
```

> **Connections must be single-flighted.** Concurrent connection attempts to the same
> server must be merged into one; never open a new connection per `Allow`.

This is a hard rule of the repo. Under concurrency, opening a new connection for every
call will riddle the MCP server with connections.
**Each waiter's ctx cancellation must take effect independently** — do not just block
on the single-flight leader, or the first requests time out while a later batch is
still stuck on the leader and everything deadlocks.

### Lease and self-healing

```go
pool.PingServer(ctx, "github")
n := pool.ReapIdle(30 * time.Minute)      // reap idle connections, returns count reaped
pool.StartIdleReaper(time.Minute, 30*time.Minute)
```

The pool also has **transport-layer self-healing** (`selfHealRedial`): when a
connection is judged dead, it reconnects and re-assembles the tools automatically,
unnoticed by the tool-call side.

### Normalizing tool annotations

```go
hints := mcp.ToolHints{}
hints.ConcurrentSafe()   // == ReadOnly && Idempotent
hints.RiskLevel()
```

> When normalizing tool annotations (`mcp.ToolAnnotation`), **treat `nil` as the spec's
> default — never as "unrestricted"**.

This judgment direction is critical: the natural reading of `nil` is "no annotation →
open up", but the MCP spec default is the conservative value.
**Opening up must be explicit; the default is conservative.**

### Errors as observations

```go
tools = mcp.WrapErrorAsObservation(tools)
```

Errors returned by MCP servers often carry observation information the model can read
("file not found: x", "rate limited, retry in 30s"). `WrapErrorAsObservation` turns
these errors into tool output instead of throwing them — the model sees them and can
self-correct; throw an exception and it just retries the same mistake.

## 2. Priority and concurrency: `toolgate`

### The three-tier constraint has tightening semantics

```go
tbl := toolprior.NewTable()
tbl.Add(toolprior.Entry{ /* ... */ })    // chainable

ordered := tbl.Ordered(ctx)
prompt := tbl.StrategyPrompt(ctx)        // policy description shown to the model
```

> The three-tier priority constraint has **tightening** semantics: an upper tier may
> only add restrictions; it **must not loosen** limits already set by a lower tier.

This is a whitelist design — each added tier can only get stricter. To loosen, remove
that tier; don't rewrite it to a laxer value.

Per-tool call cap:

```go
limited := toolprior.LimitCalls(t, maxCalls)
```

### Annotation-driven concurrent scheduling

```go
sched, err := scheduler.Schedule([]toolsched.Call{ /* ... */ })
```

The scheduler uses `Hints` to decide what can run in parallel, and **performs a
topological sort** — dependent calls run in order, independent ones are grouped and
parallelized by `maxConcurrency`.

> The concurrent scheduler's **dedup key must include every parameter that affects the
> result**, or inequivalent calls get wrongly merged.

Two calls that share only `name` but differ in parameters get merged into one if the
dedup key drops those parameters — the model thinks it issued two calls, but only one
ran.

### Operation audit gate: `policy`

Three-value verdicts plus two process values:

| Verdict | Meaning |
| --- | --- |
| `VerdictAuto` (`auto_proceed`) | proceed directly |
| `VerdictNeedHuman` (`need_human`) | requires human confirmation |
| `VerdictDeny` (`deny`) | deny |
| `VerdictPlanOnly` (`plan_only`) | plan mode: review only, no execution |
| `unknown` | gray area awaiting adjudication, **produced only by exception rules** |

Four execution modes:

| Mode | Meaning |
| --- | --- |
| `ModeConfirm` | confirm before changes (**default**) |
| `ModeAuto` | low risk (≤ `auto_max_risk`) auto-approved by the system |
| `ModePlan` | plan mode: proposal reviewed, not executed |
| `ModeFull` | full access: auto-approve ≤ `full_max_risk`, **highest-risk always double-confirmed by a human** |

The `Normalize` fallback is worth learning from:

> Empty / invalid values always fall back to `confirm`. Invalid values are already
> rejected with a 400 at the API entry (`ValidMode`); this is defense in depth —
> **the audit gate must never amplify permissions because of a dirty mode value**.

## 3. Security fence: `guardx`

```bash
go get github.com/oagentkit/guardx@latest
```

tier 0, zero dependencies on other matrix repos. Six packages:

| Package | Responsibility |
| --- | --- |
| `fence` | credential redaction, log text neutralization |
| `logredact` | log redaction |
| `egress` | URL egress SSRF protection |
| `permgate` | tool permission decision chain |
| `bashguard` | Shell sandbox parsing |
| `audit` | audit log |

Do two things up front:

1. **Run user-visible content through `fence` before it hits the logs** — the final
   user-facing output must pass untrusted-text neutralization before landing in logs,
   or ANSI escapes, control characters, and forged log lines in the model output will
   pollute your log system.
2. **Run outbound URLs through `egress`** — SSRF protection must cover both parsing
   and dialing; checking only the URL string won't stop DNS rebinding or redirects.

## Putting it together

```
Model wants to call a tool
   ↓
permgate     tool permission decision chain   ← does this tool have permission
   ↓
policy       operation audit gate             ← do high-risk ops need human confirmation
   ↓
toolprior    priority + call caps             ← tighten, never loosen
   ↓
toolsched    concurrent scheduling + dedup    ← dedup key includes all result-affecting params
   ↓
mcpkit       connection lease + self-healing
   ↓
guardx       egress SSRF / Shell sandbox parsing / output redaction
```

Every layer earns its place in this order — the ordering is not arbitrary:
**cheap checks go first** (`permgate` table lookups are orders of magnitude cheaper
than dialing), and **checks with side effects must run before execution** (`policy`
must come before `toolsched` — once concurrency is in flight, asking a human to
confirm is too late).

## Hard rules — quick reference

- `mcpkit`: connection single-flight; each waiter cancels via its own ctx; annotation `nil` = conservative default
- `toolgate`: the three-tier constraint only tightens; dedup key includes every result-affecting parameter
- `guardx`: SSRF protection at both parse + dial
- common to all three repos: errors go through `oekit/pkg/errors`; no bare `go func`, use `async.GoSafe`

## See also

- [`mcpkit`](/modules/mcpkit.html) · [`toolgate`](/modules/toolgate.html) · [`guardx`](/modules/guardx.html) module pages
- [AI Agent orchestration](/en/guide/ai-agent.html) — where tools come from and who calls them
