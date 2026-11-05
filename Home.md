# Tempo Flow (`Levidavidspublic/tempo-rhythm`)

An executive-function coach and daily planner for adults with ADHD, autism or learning disabilities: an agent-first, modifiable markdown note taker with a coach chat beside it (live voice, English and Hebrew), plus scheduled jobs. (PRD §0, 5 Oct 2026.)

_Home updated 5 Nov 2026 for the PRD mirror only. If a wiki page and the repo disagree, the repo file wins. The new PRD is on `docs/tempo-product-docs-2026-11-05`, not on `integration` yet._

## Current product documents (5 Oct 2026)

| Page | What it covers | Source on `integration` |
|---|---|---|
| [PRD](PRD) | MVP, Gen 1, Gen 2, Gen 3, from Amit's 5 Nov words. Mirror only | [`docs/product/PRD.md`](https://github.com/Levidavidspublic/tempo-rhythm/blob/docs/tempo-product-docs-2026-11-05/docs/product/PRD.md) @ c8aa7900 (draft PR #1359). Not on `integration` yet |
| [TRD](TRD) | Stack (Convex Agent + Vercel AI SDK, json-render), routing (DeepSeek V4.1 Flash interim, Deepgram Flux / Nova-3 `he`), blocks, modules, memory, voice, RTL, security rules, CI | [`docs/TRD.md`](https://github.com/Levidavidspublic/tempo-rhythm/blob/integration/docs/TRD.md) @ 3af307e (#645) |

**Older companion docs (3 Oct, written before the 5 Oct PRD; where they differ, the PRD/TRD win):** [App flow](App-Flow) · [UI brief](UI-Brief) · [Backend schema](Backend-Schema) · [Roadmap](Roadmap)

## Maps

- [[Architecture maps (Archify)|Architecture-maps]]: system architecture + factory workflow, from `docs/architecture/` (5 Oct; predates the 5 Oct PRD).
- [[Graphify map|Graphify-map]]: code graph summary from the latest CI artifact (`integration` @ 10524f9, 6 Oct).
- [[Architecture]]: the 1 Oct stack summary (older).

## Factory

- [[Factory loop|Factory-loop]]: the batch loop (one Bugbot review per loop), copied from `factory/LOOP.md`.
- [[How the factory works|How-the-factory-works]] · [[Tickets and labels|Tickets-and-labels]] · [[Deploy flow|Deploy-flow]] (1 Oct pages, partly superseded by the loop).

## Where things stand (6 Oct)

- Next week's target (PRD §3.1): magic link → write a note → talk or type to a coach that acts (notes, Today, templates, scheduled jobs), English or Hebrew, on `preview.tempoflow.dev`.
- The 9-ticket NW batch (1 data + 8 components) is **not filed yet**. Batches B01–B04 built planner, settings and coach-control components the PRD places at MVP; most are not wired into pages.
- Open tickets were annotated on 6 Oct with a "Doc sync, 6 Oct" note saying which 5 Oct PRD section governs them. Only Amit deploys to live.

_The 30 Sep weekend ticket order (#407–#413, #399–#401) that used to be here is superseded; see the issues list and the PRD._
