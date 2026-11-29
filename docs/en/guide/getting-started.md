---
title: Quick start
---

# Quick start

## Install

Install individual modules as needed — not the whole set. The point of the matrix is that **you pay the dependency cost only for the capabilities you actually use**.

```bash
go get github.com/oagentkit/llm@latest        # model client (tier 2)
go get github.com/oagentkit/agent@latest      # agent orchestration (tier 3)
go get github.com/oagentkit/mcpkit@latest    # MCP tool pool (tier 1)
```

Installing `agent` (tier 3) pulls in `llm` + `textx` automatically, and the chain stops there — it will **not** drag in unrelated dependency floors beyond eino. That is exactly what tiering is for.

::: danger Do not import the facade repo
```go
import "git.enjoye.top/enjoydream/agentkit/agentrun"  // ❌ original monorepo path
import "github.com/oagentkit/agent/agentrun"          // ✅ after the split
```

The facade repo [`oagentkit/agentkit`](https://github.com/oagentkit/agentkit) is only a re-export compatibility layer: 47 packages, zero logic forwarding, retires **after v1.x** per the deadline fixed in its README. New code must use the module paths listed above.

:::

::: danger Import paths are not a pure prefix mapping
When migrating from the old monorepo, **the intermediate directory level is dropped**:

```
new path = github.com/oagentkit/{repo}/{pkg-last-segment}
           last segment == repo name → collapses to github.com/oagentkit/{repo}

agentkit/knowledge/rag   →  oagentkit/rag           ❌ not rag/knowledge/rag
agentkit/worker/pglease  →  oagentkit/queue/pglease  ❌ not queue/worker/pglease
agentkit/llm             →  oagentkit/llm           ❌ not llm/llm
```

For the full 47-entry mapping run `rewrite_imports.py --print-rules`; the machine-readable mapping is the `fromLegacy` field in [`versions.json`](https://oagentkit.github.io/versions.json).
:::

### One-shot import rewrite

Drop three files into the same directory and run (`rewrite_imports.py` depends on `matrix_paths.py` in the same directory; the matrix definition is passed explicitly via `--modules`):

```bash
curl -sSfL https://raw.githubusercontent.com/oagentkit/matrix-tools/main/scripts/rewrite_imports.py -o rewrite_imports.py
curl -sSfL https://raw.githubusercontent.com/oagentkit/matrix-tools/main/scripts/matrix_paths.py -o matrix_paths.py
curl -sSfL https://raw.githubusercontent.com/oagentkit/matrix-tools/main/modules.json -o modules.json

# show the mapping (no file changes)
python3 rewrite_imports.py --org oagentkit --modules ./modules.json --print-rules

# rewrite for real (--root points at your project root; only quoted strings inside import blocks change, gofmt runs automatically afterwards)
python3 rewrite_imports.py --org oagentkit --modules ./modules.json --root . --apply
```

After rewriting, finish with: `go mod tidy && go build ./... && gofmt -l .`.

::: warning Do not run it as `python3 -c "exec(urlopen(...).read())"`
That way the script runs without `__file__`: locating the sibling dependency and spawning subprocesses both blow up (`NameError: name '__file__' is not defined`). The script must be run as a file.
:::

## Pick modules by need

| What you want to do | Install | Tier |
| --- | --- | --- |
| Model calls, fallback, budget control, cost accounting | [`llm`](/modules/llm.html) | tier 2 |
| ReAct / reflection / routing / multi-expert collaboration | [`agent`](/modules/agent.html) | tier 3 |
| Connect MCP servers, fetch tool catalogs | [`mcpkit`](/modules/mcpkit.html) | tier 2 |
| Tool priority governance, concurrent scheduling, sensitive-operation audit | [`toolgate`](/modules/toolgate.html) | tier 2 |
| System-prompt assembly, mid-run steering | [`promptx`](/modules/promptx.html) | tier 1 |
| Token usage, traces, staged tagging | [`obs`](/modules/obs.html) | tier 2 |
| Redaction, SSRF protection, shell sandbox parsing | [`guardx`](/modules/guardx.html) | tier 0 |
| Tool-name sanitization, JS identifier normalization (both assembly sides must match) | [`toolname`](/modules/toolname.html) | tier 0 |
| Session compaction, diff parsing, code symbol index | [`textx`](/modules/textx.html) | tier 0 |
| Event bus, flow control, subprocesses, hot-swap, hooks | [`runtime`](/modules/runtime.html) | tier 0 |
| Task queues, active/standby leader election | [`queue`](/modules/queue.html) | tier 2 |

See the [module overview](/modules/) for all 14 modules.

## Matrix-wide conventions

These rules are written down in **every repo's `AGENTS.md`**. Learn them early and you avoid half the pitfalls:

**Error handling** — always use `github.com/oekit/pkg/errors`; business errors use `BizError`:

```go
import "github.com/oekit/pkg/errors"

// wrap the underlying error, attach structured context
if err := doIt(); err != nil {
    return errors.Wrap(err, "failed to parse user input", "uid", uid)
}

// business errors use BizError: the first argument is the business code (int), not an err
if err := doIt(); err != nil {
    return errors.WrapBizError(40010, "failed to parse user input", err)
}
```

::: tip There is no `errors.WrapBiz`
`oekit/pkg/errors` has no `WrapBiz`. The actual exports are `Wrap(err, msg, kv...)`,
`NewBizError(code, msg)`, `WrapBizError(code, msg, cause)`, and
`WrapBizErrorWithStatus(bizCode, httpCode, msg, cause)`.
The business code is an `int` — never pass an `err` in the first argument slot.
:::

Never discard an error with `_`.

**Concurrency** — no bare `go func`; use the `GoSafe` family from `oekit/concurrency/async` (panics are recovered):

```go
import "github.com/oekit/concurrency/async"

async.GoSafe(func() { /* ... */ })   // ✅ panic is contained
// go func() { /* ... */ }()          // ❌ one panic takes down the whole process
```

Protect shared state with mutex / atomic; use `atomic.Pointer[T]` for mutable package-level state.

**API naming** — functional options are named `XxxOption`; bare `Option` is forbidden (co-importing multiple packages would collide):

```go
type ModelOption func(*modelConfig)   // ✅ carries the repo/package prefix
// type Option func(*cfg)             // ❌ collides
```

Exported symbols use PascalCase plus godoc comments; package docs live in `doc.go`.

**Logging** — go through `oekit/logx`; component loggers use `logx.Delegating`:

```go
logger := logx.Delegating("oagentkit-agent")
```

User-facing final output must pass `guardx/fence` untrusted-text neutralization before it reaches the logs.

## Look up the API

When in doubt, the source is authoritative. Every repo ships tests; check with `go doc`:

```bash
go doc github.com/oagentkit/llm
go doc github.com/oagentkit/agent/dispatch
```

Each repo's `AGENTS.md` is that repo's **authoritative spec** — the module pages on this site are summaries only and do not replace it.

## Next steps

- [Architecture overview](/en/guide/architecture.html) — layering invariants, dependency direction, cross-matrix name collisions
- [AI agent orchestration](/en/guide/ai-agent.html) — build a guarded agent from scratch
