# Tempo Flow (`Division6066/tempo-rhythm`)

An executive-function aid for adults with ADHD, autism or learning disabilities: calendar, tasks and notes over one Markdown layer, with an adaptive coach.

## Product documents (updated 2026-10-03)
The six-document set. Each wiki page mirrors the file of the same name in [`docs/`](https://github.com/Division6066/tempo-rhythm/tree/integration/docs) on `integration`.

| Page | What it covers |
|---|---|
| [PRD](PRD) | What Tempo is, users, goals, features, product rules |
| [TRD](TRD) | Stack, environments, sign-in, AI routing, CI, review gate, env var names |
| [App flow](App-Flow) | Routes today, sign-in flow, target click-paths |
| [UI brief](UI-Brief) | References, layout, tokens, components, accessibility, tone |
| [Backend schema](Backend-Schema) | Convex tables today, planner tables proposed, block model |
| [Roadmap](Roadmap) | This weekend, the Sunday planner, next week, product phases |

_The sections below were written on 2026-09-30; where they differ, the six documents above are newer._

## Where things stand (2026-09-30)
The AI layer is down today: `convex/lib/ai_router.ts` needs the cancelled provider key (fix = #412). `/plan` is a scaffold; the working calendar is `/calendar` (PATH_DRIFT vs APP-FLOW). The coach page is a scaffold with template replies.

## Weekend goal
Sign-up works end to end, then first use (planner, calendar, chat).

## Ticket order (all labelled `triaged`; none is `ready`)
| Issue | Ticket | Order |
|---|---|---|
| #407 | TF-W01 Playwright smoke vs preview | 1 |
| #408 | TF-W02 Sign-up end to end | 2 |
| #409 | TF-W03 Turnstile on sign-up | 3 |
| #410 | TF-W04 Brain dump to Today | 4 |
| #411 | TF-W05 Calendar Day/Week/Month | 5 |
| #412 | TF-W06 AI calls off the cancelled provider | 6 |
| #413 | TF-W07 Coach chat real reply | 7 |
| #400 | TF-CI-02 Playwright Google Fonts | 8 |
| #399 | TF-CI-01 Pin bun-version | 9 |
| #401 | TF-DOCS-01 docs/LEDGER.md stub | 10 |

## Pages
[PRD](PRD) · [TRD](TRD) · [App flow](App-Flow) · [UI brief](UI-Brief) · [Backend schema](Backend-Schema) · [Roadmap](Roadmap) · [[Architecture]] · [[How the factory works|How-the-factory-works]] · [[Tickets and labels|Tickets-and-labels]] · [[Deploy flow|Deploy-flow]]

---
Sources: `docs/tempo-flow/02-TRD.md (v2 2026-09-20 + decision update 2026-09-30)` · `docs/tempo-flow/04-PRD-TEMPO-FLOW.md (session-b)` · `docs/tempo-flow/03-APP-FLOW.md (v2)` · `docs/_shared/03b-product-stanzas.md`
_Draft by Grok Bot, 2026-09-30 (IDT). Not pushed._