---
title: CI Gates and Module Rules
---

# CI Gates and Module Rules

## The rule body lives in one repo: `.github`

> **Change CI rules only in the [`oagentkit/.github`](https://github.com/oagentkit/.github)
> repo** (`go-ci.yml@main`); each repo's `ci.yml` is just a thin call layer,
> **do not copy rules into the individual repos**.

Each repo's `ci.yml` looks like this, a dozen lines:

```yaml
name: CI
on:
  push:    { branches: [main] }
  pull_request: { branches: [main] }
  workflow_dispatch:
permissions:
  contents: read
concurrency:
  group: ci-${{ github.workflow }}-${{ github.event.pull_request.number || github.ref }}
  cancel-in-progress: true
jobs:
  ci:
    name: Lint & Test
    uses: oagentkit/.github/.github/workflows/go-ci.yml@main
    with:
      go-version: '1.26'
```

The rule body is `oagentkit/.github/.github/workflows/go-ci.yml`, split into `lint`
and `test` jobs. Because it is a reusable workflow, one change takes effect across
the whole org — which is exactly why you do not copy it into each repo.

### Gate inputs

| input | default | effect |
| --- | --- | --- |
| `go-version` | `1.24` | setup-go semantics (`1.24` → latest `1.24.x`) |
| `golangci-lint-version` | `v2.14.0` | golangci-lint version |
| `coverage-threshold` | `30` | minimum total coverage (percent), `0` = off |
| `test-script` | `go test -race -count=1 -coverprofile=coverage.out ./...` | the coverage gate kicks in automatically when the artifact set includes `coverage.out` |
| `additional-script` | empty | extra checks after tests; nested modules are already tested automatically, put only special cases here |
| `test-nested` | `true` | auto-discover and test nested go.mod submodules (build + test -race) |
| `govulncheck` | `true` | vulnerability scan, **non-blocking report** |
| `tidy-check` | `true` | `go mod tidy -diff`, detects go.mod/go.sum drift |

`tidy-check` catches these classes of problems: **version floors pointing at deleted
tags, stale import paths, non-canonical ordering**. Change the module path and forget
to update the imports, and it gets caught here.

The `.github` repo also has `workflow-lint.yml` running **actionlint**, plus
`sync-callers.sh` / `sync-dependabot.sh` that sync the call layer and dependabot
config across repos.

## Each repo's `AGENTS.md` is the authoritative spec

> **The `AGENTS.md` at each repo's root is that repo's authoritative spec**: tiering
> invariants, error handling, logging, concurrency safety, API naming, and that
> repo's engineering red lines.

This site's [module pages](/modules/) are only **summaries**. Before changing code,
defer to the `AGENTS.md` in the repo.

Matrix-wide rules:

- errors always `github.com/oekit/pkg/errors`, business errors via `BizError`; ignoring with `_` is forbidden
- no bare `go func`; use the `GoSafe` family in `oekit/concurrency/async`
- shared state via mutex / atomic; package-level mutable globals via `atomic.Pointer[T]`
- function options named `XxxOption`, **bare `Option` forbidden** (multi-package co-import hits a name collision)
- logging via `oekit/logx`, component loggers via `logx.Delegating("oagentkit-<repo>")`
- user-visible output passes through `guardx/fence` before landing in logs

## `matrix-tools`: everything generated from `modules.json`

| Script | Role |
| --- | --- |
| `gen_docs.py` | generates `README.md` and `AGENTS.md` for **each repo** from `modules.json` |
| `gen_llms_txt.py` | generates [`llms.txt`](https://oagentkit.github.io/llms.txt) |
| `gen_versions.py` | generates [`versions.json`](https://oagentkit.github.io/versions.json) |
| `verify_split.py` | ⚠️ **retired** (2026-10-21) — its duties "coverage / tiering direction / dependency closure" were taken over by `verify_ghost_packages.py`, `verify_import_direction.py`, `verify_import_paths.py` respectively |
| `rewrite_imports.py` | import path rewriting (⚠️ **not a pure prefix map**, see the path rules below) |
| `matrix_paths.py` | the **single source of truth** for old→new import path construction rules, shared by the scripts above |
| `verify_docs.py` | drift guard: regenerates `llms.txt` and diffs against the committed copy, exits 1 on mismatch |
| `verify_inventory.py` | invariant registry: each invariant needs **both its judging script and its CI wiring**; missing either turns red |
| `create_repos.py` / `publish_repo.sh` | repo creation and publishing |

**`modules.json` is the single source of truth.** 90% of the documentation across the
14 repos is isomorphic (tiering declarations, hard rules, dependency tables, the
"not owned by this repo" table) — hand-writing it inevitably drifts, so it is
generated.

### Import path rules (read before migrating)

Import paths are **not a pure prefix mapping**:

```
new path = github.com/oagentkit/{repo}/{last package-name segment}
```

The **intermediate directories of the old single-repo paths are dropped**, because in
the new matrix that organizational role is carried by the **repo**:

| Old single-repo | New path | What intuition writes (wrong) |
| --- | --- | --- |
| `agentkit/knowledge/rag` | `oagentkit/rag` | `oagentkit/rag/knowledge/rag` |
| `agentkit/worker/pglease` | `oagentkit/queue/pglease` | `oagentkit/queue/worker/pglease` |
| `agentkit/llm` | `oagentkit/llm` | `oagentkit/llm/llm` |

The last one is the biggest pitfall: **when the last package-name segment matches the
repo name, the path collapses to the module root**; the path does not repeat the final
segment.

Full mapping:

```bash
python3 ../matrix-tools/scripts/rewrite_imports.py --org oagentkit --print-rules
```

The machine-readable mapping lives in the `fromLegacy` field of
[`versions.json`](https://oagentkit.github.io/versions.json) — tools doing old→new
replacement read it instead of parsing script source.

This site's module pages work the same way: `scripts/gen_module_pages.py` in
[`oagentkit.github.io`](https://github.com/oagentkit/oagentkit.github.io) generates
the 14 module pages + sidebar + homepage matrix table from the same `modules.json`.

```bash
npm run gen:modules          # regenerate
python3 scripts/gen_module_pages.py --check   # check sync only (used by CI)
```

For page artifacts covered by CI, all you need to change is `data/modules.json`; do
not hand-edit `docs/modules/*.md`.

## Local development

```bash
go test ./... -race
go vet ./...
gofmt -l .
```

CI runs golangci-lint + `govulncheck`. **At minimum run `go test -race` locally** —
the matrix's goroutine-touching packages (`runtime`, `queue`, `mcpkit`'s connection
single-flight, `toolgate`'s concurrent scheduling) must all be verified under
`-race`.

## Documentation site

```bash
npm ci
npm run docs:dev        # local preview
npm run docs:build      # output to docs/.vitepress/dist
```

The site is built and deployed to GitHub Pages from the `main` branch; config lives
in `.github/workflows/pages.yml`.

## See also

- [Architecture overview](/en/guide/architecture.html) — tiering invariants and
  dependency direction
- [Getting started](/en/guide/getting-started.html) — matrix-wide conventions
