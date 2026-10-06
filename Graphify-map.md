# Graphify map: tempo-rhythm

> Refreshed 6 Oct 2026 (IDT) from the latest CI artifact `graphify-graph` (Actions run 37434172494, built 2026-10-06 11:09 IDT) at `integration` `10524f9`. Graphify 0.9.74, local tree-sitter AST, no model calls. Generated summary; the graph file itself is not stored in the wiki.

**Size:** 12,429 nodes · 16,717 edges · 1,259 source files.

**Get the full graph:**

```
gh run download -R Levidavidspublic/tempo-rhythm -n graphify-graph -D graphify-out
```

## Areas (by node count)

| Area | Files | Nodes |
|---|---:|---:|
| `.agents` | 314 | 3,446 |
| `.claude` | 308 | 3,405 |
| `docs` | 111 | 1,763 |
| `apps/web` | 215 | 1,290 |
| `convex` | 84 | 551 |
| `apps/mobile` | 79 | 531 |
| `scripts` | 34 | 292 |
| `reusable-workflows` | 6 | 246 |
| `packages/ui` | 19 | 170 |
| `(root files)` | 10 | 169 |
| `.cursor` | 26 | 149 |
| `(none)` | 0 | 135 |
| `packages/config` | 2 | 76 |
| `tests` | 27 | 59 |
| `packages/utils` | 6 | 49 |

## How the areas connect (top cross-area edges)

```mermaid
graph LR
  A0["apps/web"] ---|103| A1["convex"]
  A0["apps/web"] ---|96| A2["docs"]
  A3["apps/mobile"] ---|61| A4["tests"]
  A0["apps/web"] ---|42| A5["packages/ui"]
  A1["convex"] ---|24| A2["docs"]
  A0["apps/web"] ---|17| A4["tests"]
  A1["convex"] ---|12| A4["tests"]
  A2["docs"] ---|12| A6["scripts"]
  A3["apps/mobile"] ---|11| A5["packages/ui"]
  A7["(root files)"] ---|11| A2["docs"]
  A8["packages/utils"] ---|9| A4["tests"]
  A7["(root files)"] ---|8| A4["tests"]
  A9[".agents"] ---|6| A1["convex"]
  A10["factory"] ---|6| A6["scripts"]
```

## Edge types

`contains` 10,086 · `calls` 1,998 · `imports` 1,578 · `imports_from` 1,388 · `method` 483 · `references` 438 · `rationale_for` 341 · `indirect_call` 249 · `re_exports` 68 · `defines` 38

## Most connected nodes

| Node | File | Edges |
|---|---|---:|
| `icons/index.tsx` | `packages/ui/src/icons/index.tsx` | 153 |
| `requireUser()` | `convex/lib/requireUser.ts` | 146 |
| `ref_react` | `` | 91 |
| `Tempo_Flow_Master_Document.md` | `docs/design/claude-export/design-system/uploads/Tempo_Flow_Master_Document.md` | 91 |
| `ref_convex` | `` | 86 |
| `Button` | `apps/web/components/ui/button.tsx` | 83 |
| `ref_bun_test` | `` | 77 |
| `Base()` | `packages/ui/src/icons/index.tsx` | 73 |
| `ScaffoldScreen()` | `apps/web/components/tempo/ScaffoldScreen.tsx` | 66 |
| `test-factory.mjs` | `scripts/factory/test-factory.mjs` | 65 |
| `TaskViewsScreen.tsx` | `apps/web/components/tasks/TaskViewsScreen.tsx` | 60 |
| `cn()` | `apps/web/lib/utils.ts` | 55 |


See also [[Architecture maps|Architecture-maps]] and the [[Factory loop|Factory-loop]].
