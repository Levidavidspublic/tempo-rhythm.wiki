# Tickets and labels

## The ticket: eleven fields + MODEL (each a `##` heading)
FOR · WHEN · WHY · GOAL · SCOPE · MUTATES · STEPS · DONE · EVIDENCE · DO NOT · REPORT, plus **MODEL**, which is exactly `code model` or `runtime model`.
- The first line of the body is `Order: N`. The title carries a prefix such as `[TF-W01]`.
- SCOPE: at most 3 files + 1 test. More than that means two tickets (stop with SCOPE_OVERFLOW).
- MUTATES is exhaustive. DONE is a command plus its expected output: a Playwright test name, what it clicks, what must appear, and a speed limit. If a human has to form an opinion, the ticket is wrong.
- Where the docs are silent, the ticket says UNKNOWN. Nobody guesses.

## Labels
| Label | Meaning |
|---|---|
| `triaged` | Reviewed by the factory triage pass: specced, **not** startable |
| `ready` | **Starts the factory.** Specified well enough for an agent to start. Only Amit or Grok Bot sets it |
| `agent:claude` / `agent:cursor` / `agent:codex` | Router trigger: which builder takes the ticket |
| `dispatched:claude` / `dispatched:cursor` / `dispatched:codex` | Set by the Router once the ticket is handed over |
| `bug` | Something isn't working |
| `needs-amit` | Needs Amit's decision (product, legal, key). Not startable; do not infer |
| `stale` | Stale candidate; review before closing. Nothing is deleted |

Also seen: `claimed` (mirrors the assignee) · `evidence` (branch pushed, proof attached). The template's `labels.json` also defines `agent:ready|working|review|blocked|done`, `backend-change` and `stop-test` (02-FACTORY-TICKET-TEMPLATE section 5).
Label drift: the docs say `ready` and the template says `agent:ready`. Which one the Router reads outside Tempo: UNKNOWN. In Tempo it fires on `agent:*`.

## Secrets in tickets
Names only. Report `NAME = SET` or `NAME = UNSET`, never a value.

---
Sources: `docs/_shared/03a-AGENTS-core.md (+ decision update 2026-09-30)` · `docs/_shared/02-REPO-TICKETS.md` · `docs/monorepo-template/02-FACTORY-TICKET-TEMPLATE.md` · `label descriptions in tempo-rhythm and monorepo-template `.github/labels.json``
_Draft by Grok Bot, 2026-09-30 (IDT). Not pushed._