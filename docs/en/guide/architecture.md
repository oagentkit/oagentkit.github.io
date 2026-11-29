---
title: Architecture overview
---

# Architecture overview

## Layering criteria

The axis oagentkit splits on is **framework coupling**, not feature directories. Three hard criteria:

1. **Different dependency floors** — if the heavy third-party dependencies (eino / milvus / mcp-go / lib/pq / mvdan.cc/sh / yaml) differ, they must be split into separate repos. Different floors mean different upgrade cadences; mixed in one repo, everything is dragged down by the slowest.
2. **Different consumer sets** — who imports it decides whether it should be independently released or act as a facade.
3. **Different change cadences** — when an upstream issue close-out round touches only some of the packages, the whole repo should not be released.

### eino is the "framework layer" of this matrix

13 packages depend directly on `github.com/cloudwego/eino`. Its standing in this matrix equals Hertz / Kitex in oekit — **eino is that floor**, not an optional add-on.

## Dependency direction

**tier N must not depend on tier > N.** This is the only structural invariant across the matrix.

<DependencyGraph />

The graph data is generated from `data/modules.json` and shares the same dependency declarations as the matrix table below — you will never see "the graph says A depends on B but the table says A does not".

::: tip An acyclic graph means the repo split is viable
The dependency graph is **acyclic**, at most 3 hops deep. This is no coincidence — it was the hard evidence that the bottom-up repo split is viable: acyclic means the split cannot create circular module dependencies.

`tier 3 · agent` holds just one module with zero in-matrix dependents — it is the apex of the matrix; all four `tier 0` modules have zero in-matrix dependencies and form the foundation of the whole graph.
:::

### Facade layer

**The orchestration layer must not reach past the facades into concrete implementations.** All capabilities enter through facades such as `llm` / `mcpkit` / `toolgate`; bypassing a facade to call a provider or MCP client directly is not allowed.

This is not a style preference: going direct binds your orchestration code to a concrete provider's interfaces, and the fallback chain, budgets, and audit gates all stop working — they hang off the facade.

## Boundary with oekit

oagentkit depends on three oekit packages. This is **one-way**:

| oekit package | Where oagentkit uses it |
| --- | --- |
| `oekit/pkg` | errors / stringx / encoding / mathx |
| `oekit/concurrency` | goroutine pool / single-flight / retry / token bucket / sliding window / timing wheel |
| `oekit/logx` | logging facade for the whole matrix; component loggers are always `logx.Delegating` |

The reverse does not hold: oekit, as a microservice toolkit, does not adapt to LLM scenarios.
`obs` is the **only** repo in the matrix that adapts eino callbacks directly —
`oekit/tracing` provides the Provider, oagentkit provides the adapter layer that hooks LLM calls onto it; the two are complementary, not overlapping.

→ Positioning of the two matrices, oekit's 24-module layering, entry-point list: **[Sister project oekit](/en/guide/oekit.html)**

## Common pitfalls

### Import paths are not a pure prefix mapping

New path = `github.com/oagentkit/{repo}/{pkg-last-segment}`; when the last segment matches the repo name it collapses to `github.com/oagentkit/{repo}`.
The **intermediate directory level of the old monorepo path is dropped**, because in the new matrix that organizational role is carried by the **repo**:

| Old monorepo | New path | What intuition writes (wrong) |
| --- | --- | --- |
| `agentkit/knowledge/rag` | `oagentkit/rag` | `oagentkit/rag/knowledge/rag` |
| `agentkit/worker/pglease` | `oagentkit/queue/pglease` | `oagentkit/queue/worker/pglease` |
| `agentkit/llm` | `oagentkit/llm` | `oagentkit/llm/llm` |

The last row is the trickiest: **when the package's last segment matches the repo name, the package lives at the module root and the path does not repeat the last segment**.
Intuition appends one more segment per the general formula and writes `llm/llm`. Go convention has always been that a package name does not repeat the last segment of its import path.
The machine-readable mapping is the `fromLegacy` field in [`versions.json`](https://oagentkit.github.io/versions.json).

### `progress` is a name collision with opposite semantics

| | Semantics |
| --- | --- |
| `oekit/concurrency/progress` | long-task **phase progress tracker** |
| `oagentkit/runtime/progress` | generic **event bus** |

**Aligning by package name will mislead you.** Both repos are in your imports; align segment-by-segment on the full prefix, do not guess from the last segment.

### `pacer` ≠ `ratelimit`

- `pacer` is **aggregation buffering** — accumulate until the window is full, then send; shaves peaks.
- `ratelimit` is **admission control** — admit by rate, guard against overrun.

For "batch things up and send together" use pacer; for "never exceed N per second" use ratelimit.

### `runtime/breaker` is retired

The `breaker` package under `runtime` has been **removed**. The original three-state circuit breaker moved to
[`oekit/concurrency/breaker`](https://github.com/oekit/concurrency/breaker),
consumed through the admission adapter layer in `llm/breaker.go`.

**The retirement was done in stages**; the order cannot be swapped:

1. **Upstream gains the capability first** — the upstream breaker lacked epoch binding, probe deadlines, independent cooldown, and count-based triggering, so library-form consumers could only maintain a second circuit breaker in parallel. Only after the requirement chain `#17 → #19 → #20 → #25` fully closed did upstream have equivalent capability.
2. **Consumers switch dependencies** — `llm` was extracted from `oagentkit/runtime` and switched to `oekit/concurrency/breaker` (v0.9.0 → v0.12.0).
3. **Delete the package last** — `runtime` removed the implementation on 2026-10-18 02:07 with `refactor!`.

Doing any step early breaks the build: deleting the package while consumers still import it fails outright; switching before upstream has the capability loses semantics.

Leftover: `llm` still keeps a count-based admission veto as a safety net; it can be removed once upstream `#25` fully converges.

See the [module overview](/modules/index.html) for the full issue chain.

## Related

- [Module overview](/modules/) — the full matrix of 14 modules
- [CI gates & module rules](/en/guide/contributing.html) — which path a rule change takes
