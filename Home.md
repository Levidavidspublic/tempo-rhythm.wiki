# Tempo Flow (`Division6066/tempo-rhythm`)

An executive-function aid for adults with ADHD, autism or learning disabilities: calendar, tasks and notes over one Markdown layer, with an adaptive coach.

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
[[Architecture]] · [[How the factory works|How-the-factory-works]] · [[Tickets and labels|Tickets-and-labels]] · [[Deploy flow|Deploy-flow]]

---
Sources: `docs/tempo-flow/02-TRD.md (v2 2026-09-20 + decision update 2026-09-30)` · `docs/tempo-flow/04-PRD-TEMPO-FLOW.md (session-b)` · `docs/tempo-flow/03-APP-FLOW.md (v2)` · `docs/_shared/03b-product-stanzas.md`
_Draft by Grok Bot, 2026-09-30 (IDT). Not pushed._