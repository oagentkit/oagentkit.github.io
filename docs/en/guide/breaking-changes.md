---
title: Breaking Changes and Upgrade Guide
---

# Breaking Changes and Upgrade Guide

This page covers only **breaking changes** (the kind that break on upgrade) and **how
to migrate**. Capabilities are on the [module pages](/modules/), architecture in the
[architecture overview](/en/guide/architecture.html).

## Where the machine-readable source lives

The matrix's public list of breaking changes is **machine-readable**; do not copy it
by hand:

| Carrier | Location | Notes |
| --- | --- | --- |
| version matrix | [`/versions.json`](https://oagentkit.github.io/versions.json) | each module's `breakingIndex` array; `detail` holds the full text of the version segment (**migration notes are in there**) |
| AI Agent entry | [`/llms.txt`](https://oagentkit.github.io/llms.txt) | a prose projection of the same facts, with a one-line summary per break |
| source | [`matrix-tools/scripts/breaking_index.py`](https://github.com/oagentkit/matrix-tools) | the extraction rules themselves (auto-extracted from each repo's CHANGELOG) |

**How to tell if it breaks**: check whether `modules[].breakingIndex` in
`versions.json` contains the version you are upgrading to
⇒ yes ⇒ read its `summary` and `detail` (the migration notes) ⇒ no ⇒ judge by SemVer
(a 0.x minor **may** be breaking, but the matrix only registers a change when it is
explicitly marked BREAKING ⇒ absence of an entry does not mean it is guaranteed
non-breaking; read the CHANGELOG).

## Currently pending migration: mcpkit v0.9.0

mcpkit v0.9.0 has **two** breaking changes (`versions.json` → `mcpkit.breakingIndex`).

### ① `ToolSpec.Allow` empty list no longer means "all tools"

```go
// Before: empty = all tools of that server (including destructive tools)
spec := mcp.ToolSpec{Server: "ask-ops"}

// After: empty = **zero tools granted** (deny by default)
spec := mcp.ToolSpec{Server: "ask-ops"}
```

**Why it changed**: this default was **invisible in configuration** — an `allow: []`
looks like "no restrictions", but actually granted the model that server's entire
tool set (including delete/execute tools). The least-privilege burden fell entirely on
the downstream, which could only backstop with post-hoc gates — by which point the
config was live and the model already had the tools.

**How to migrate**: to grant everything you must **write it explicitly** (two
equivalent forms):

```go
// Form A: explicit switch
spec := mcp.ToolSpec{Server: "ask-ops", AllowAll: true}

// Form B: wildcard in the whitelist
spec := mcp.ToolSpec{Server: "ask-ops", Allow: []string{"*"}}
```

Same on the config side (field names vary by host, semantics identical):

```yaml
# Before
- server: ask-ops
  allow: []            # ← used to mean "all", now "none"

# After (explicitly grant all)
- server: ask-ops
  allow: ["*"]
```

> ⚠️ **Must check after upgrading**: find **every** entry in the config with
> `allow: []` or a defaulted `allow`. They now grant **zero tools** ⇒ the agent sees
> none of that server's capabilities, and nothing in the config looks different
> (this is silent loss of function, not an error).

### ② Tool exposure names carry a server namespace

```go
// Before: the model sees the raw MCP name
//   get_system_inventory
// After: the model sees server.raw_name
//   ask-ops.get_system_inventory
```

**Why it changed**: the same tool name can come from different servers ⇒ without a
namespace, the tool list shown to the model contains name collisions — the model
cannot tell the source from the name, and which one gets hit depends on assembly
order.

**How to migrate**:

- **Places that look up tools by name**: tool names in the model prompt,
  `tool_call.name` in historical checkpoints ⇒ after upgrading they no longer match
  ⇒ realign them to `server.raw_name`;
- **Places that filter by name**: whitelists (`ToolSpec.Allow`) **match both forms**
  — the raw name (within the server) and the full name (`server.raw_name`) ⇒
  existing config needs no changes;
- **When calling the server**: the wire still uses the **raw name** (that is what the
  server registers) ⇒ downstream code needs no changes.

### Fetching a single tool by name: new entry point

v0.9.0 also adds a first-class entry point (not a break; it exists for "fetch a
specific tool from a specific server"):

```go
// Before: only a positional assumption (res.Tools[0]) — with multiple tools in
// Allow you would get **a different one**
inv, err := pool.Tools(ctx, []mcp.ToolSpec{{Server: srv, Allow: []string{name}}})
got := inv.Tools[0]

// After: fetch by name; not-found is an **explicit error**
got, err := pool.Tool(ctx, srv, name)
if err != nil {
    // explicit failure; it will not silently return a different tool
}
```

For batch scenarios there is also a structured ownership surface:
`ToolsResult.ByServer` (server → that server's tools).

## Upgrade self-check list

- [ ] Every `allow: []` / defaulted `allow` entry in the config has been changed to an
      explicit grant-all (`allow: ["*"]` or `AllowAll: true`);
- [ ] Code that filters/matches by tool name confirmed to use the **raw name** or the
      **full name** (both match);
- [ ] Tool names in the model prompt and historical checkpoints realigned to
      `server.raw_name`;
- [ ] Integration tests run once, confirming the **tool count** for that server is as
      expected (a changed count means you hit ①);
- [ ] After upgrading, re-check that module's `breakingIndex` in `versions.json` for
      other breaking entries.

## See also

- [Tool integration and governance](/en/guide/tools-and-mcp.html) — how the three
  tool repos fit together
- [mcpkit module page](/modules/mcpkit.html) — capabilities and hard rules
- [CI gates and module rules](/en/guide/contributing.html) — the matrix's own gates
  and release process
