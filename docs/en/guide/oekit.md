---
title: oekit (sister project)
---

# oekit (sister project)

::: tip In a nutshell
oagentkit depends on three oekit packages; the reverse does not hold. **The two are independent matrices, not a sub-brand.**
:::

| | oagentkit | oekit |
| --- | --- | --- |
| Full name | Open Agent Kit | Open Easy Kit |
| Aimed at | Agent / LLM orchestration | Go microservices |
| Modules | 13 | 24 |
| Capability layers | 4 layers (tier 0–3) | 5 layers |
| Framework floor | eino | Hertz / Kitex |
| Good for | Building agents, connecting models & tools | Building microservices, governance & data access |

Both share one **methodology**, each independently released:

- Layer by **framework coupling**, not by feature directory
- Dependencies strictly bottom-up, acyclic
- Independent SemVer + independent CI per repo
- **`AGENTS.md` at every repo root** — the authoritative spec for AI agents
- CI gates are all reusable workflows; the rules themselves live in a single repo

## Entry points

| Where | URL |
| --- | --- |
| Docs site | [oekit.github.io](https://oekit.github.io) |
| Architecture overview (five-capability-layer architecture diagram) | [oekit.github.io/about/architecture](https://oekit.github.io/about/architecture.html) |
| Module index (machine-readable) | [oekit.github.io/llms.txt](https://oekit.github.io/llms.txt) |
| Version matrix | [oekit.github.io/versions.json](https://oekit.github.io/versions.json) |
| GitHub org | [github.com/oekit](https://github.com/oekit) |

## The three oekit packages oagentkit depends on

Just these three; the rest of oekit's modules are unrelated to this matrix.

| oekit package | Where oagentkit uses it |
| --- | --- |
| [`pkg`](https://github.com/oekit/pkg) | `errors` (Wrap/BizError) / `stringx` / `encoding` / `mathx` — 20-in-1 micro utility set with zero third-party dependencies |
| [`concurrency`](https://github.com/oekit/concurrency) | `GoSafe` goroutine pool / single-flight / retry / token bucket / sliding window / timing wheel / circuit breaker |
| [`logx`](https://github.com/oekit/logx) | logging facade for the whole matrix; component loggers are always `logx.Delegating("oagentkit-<repo>")` |

### Why these three

- **`pkg`** — pure standard library, zero third-party dependencies. Pulling it in does not raise the dependency floor; that is the first condition for entering the base dependencies.
- **`concurrency`** — concurrency primitives are business-agnostic; both matrices use them.
- **`logx`** — a logging facade is a **uniform requirement** across the matrix (every repo's `AGENTS.md` says logging goes through `logx`).

Conversely, oekit does **not** adapt to LLM scenarios: `oekit/tracing` provides the Provider;
hooking LLM calls onto it is done by [`obs`](/modules/obs.html) in this matrix.
The two are complementary, not overlapping.

## oekit's 24 modules

Dependencies strictly bottom-up, five capability layers:

| Layer | Modules |
| --- | --- |
| Base libraries | `pkg` `kitx` `concurrency` `core` |
| Observability | `logx` `tracing` `metrics` |
| Data access | `gormx` `redis` `etcdx` `data` `timertask` |
| Communication · service governance | `httpx` `nns-endpoint` `network` `nns` `registry` |
| Application bootstrap · framework ecosystem | `bootstrap` `hertz` `kitex` `middleware` `workflow` `k8s` |

Note that `pkg` / `concurrency` / `logx` sit in **different layers** — oagentkit picked one from each of three different layers, not because they happen to sit next to each other inside oekit.

See [oekit llms.txt](https://oekit.github.io/llms.txt) for the full list.

## Easily confused names

Both matrices have packages with **the same name but opposite or unrelated semantics**; aligning by package name will mislead you:

| Package name | oekit | oagentkit |
| --- | --- | --- |
| `progress` | long-task **phase progress tracker** (`NewTracker`/`PhaseConfig`/`PhaseStatus`) | generic **event bus** (`Bus[T]`, pub-sub + slow-consumer drop counting) |
| `breaker` | **current home** of the three-state circuit breaker | retired; the original implementation moved to oekit (see below) |

Both repos are in your imports — **align segment-by-segment on the full prefix**: `oekit/concurrency/progress` ≠ `oagentkit/runtime/progress`.

### `breaker` now lives in oekit

`runtime/breaker` has been removed; the three-state circuit breaker moved to
[`oekit/concurrency/breaker`](https://github.com/oekit/concurrency/breaker),
consumed through the admission adapter layer in `llm/breaker.go`.

This is exactly what "align by semantics" buys you: judging by semantics is what stopped us from concluding, as package-name alignment would have, that "runtime's breaker is the semantically truer one and should stay in runtime".

The staged discipline of the retirement is described in the [architecture overview](/en/guide/architecture.html).

## Related

- [Architecture overview](/en/guide/architecture.html) — this matrix's layering invariants
- [CI gates & module rules](/en/guide/contributing.html) — the methodology both matrices share
