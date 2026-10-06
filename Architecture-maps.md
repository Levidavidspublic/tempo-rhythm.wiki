# Architecture maps (Archify): Tempo Flow

> Refreshed 6 Oct 2026 (IDT) from `docs/architecture/` on `integration` (Archify v3.0.1, added in #573 on 5 Oct, mapped from `06bde50`). The diagrams below are Mermaid redraws of the Archify JSON so they render in the wiki; the standalone HTML is the original. **The Graphify graph wins when they disagree.**

Originals: [system-architecture.html](https://github.com/Levidavidspublic/tempo-rhythm/blob/integration/docs/architecture/system-architecture.html) · [factory-workflow.html](https://github.com/Levidavidspublic/tempo-rhythm/blob/integration/docs/architecture/factory-workflow.html) (download and open in a browser) · [README](https://github.com/Levidavidspublic/tempo-rhythm/blob/integration/docs/architecture/README.md)

> Note: these maps predate the 5 Oct PRD/TRD (#645). They still show Mistral slots and the 3 Oct factory; the 5 Oct TRD replaces `ai_router.ts` with a Convex Agent on DeepInfra (TRD §3). Archify refreshes them through a `config` PR when it next runs.

## System architecture

```mermaid
flowchart LR
  subgraph Client_devices["Client devices"]
    person["Person<br/><small>browser and phone</small>"]
    mobile["Mobile app<br/><small>Expo SDK 54</small>"]
  end
  subgraph Vercel_hosting["Vercel hosting"]
    vercel["Vercel<br/><small>preview + production</small>"]
    web["Web app<br/><small>Next.js 16 PWA</small>"]
  end
  subgraph Convex_cloud["Convex cloud"]
    auth["Convex Auth<br/><small>Resend magic link</small>"]
    convex["Convex functions<br/><small>queries, mutations, http</small>"]
    data["Convex data<br/><small>dev, test, prod</small>"]
  end
  polar["Polar<br/><small>web checkout</small>"]
  mistral["Mistral API<br/><small>fast, balanced, deep</small>"]
  revenuecat["RevenueCat<br/><small>mobile entitlements</small>"]
  person -->|HTTPS| web
  web -->|Convex client| convex
  convex -->|indexed I/O| data
  person -->|Expo app| mobile
  mobile -->|Convex client| convex
  vercel -->|hosts| web
  web -->|checkout| polar
  auth -->|session| convex
  convex -->|chat completions| mistral
  revenuecat -->|webhook POST| convex
```

**Apps and host**

- Web is apps/web (Next.js 16). Mobile is apps/mobile (Expo 54). Package manager is Bun.
- Vercel preview of integration is https://preview.tempoflow.dev (docs/ENVIRONMENTS.md). Production hostname: UNKNOWN.
- Polar checkout route sets server to sandbox.

**Convex deployments**

- Registry: dev tremendous-bass-443, staging ceaseless-dog-617, prod precious-wildcat-890.
- Workflows call ceaseless-dog-617 the test deployment. ENVIRONMENTS.md also allows a personal dev slug.
- convex-deploy-test pushes integration convex/ to the test deployment. Live prod deploys are Amit only.

**AI slots**

- convex/lib/ai_router.ts calls https://api.mistral.ai/v1/chat/completions with native fetch.
- Slots: fast mistral-small-latest, balanced mistral-medium-latest, deep mistral-large-latest.
- TRD section 3 still names OpenRouter and Gemma. That is not what this router calls.

**Trust boundary**

- People, Vercel, Polar, Mistral, and RevenueCat sit outside the Convex security group.
- Convex Auth, functions, and data sit inside it. The RevenueCat webhook is the crossing into Convex.
- Web checkout calls Polar from the Next.js route. The access token stays in server env.

## Factory workflow

```mermaid
flowchart LR
  ticket["Ticket<br/><small>docs to issue</small>"]
  dispatch["Dispatcher<br/><small>Copilot, routing</small>"]
  checks["Checks<br/><small>CI and guards</small>"]
  bugbot["Bugbot<br/><small>planned</small>"]
  ship["Ship<br/><small>queue, preview, live</small>"]
  pause["Pause<br/><small>vars or force</small>"]
  blocked["blocked:amit<br/><small>after 3 fixes</small>"]
  lanes["3 lanes<br/><small>Claude Cursor Codex</small>"]
  ticket --> dispatch
  dispatch -->|route| lanes
  lanes --> checks
  checks --> bugbot
  bugbot -->|clear| ship
  bugbot -->|fix loop| lanes
  checks -->|3 failures| blocked
  pause -->|force=true| dispatch
```

**Present workflows**

- Ticket files land via factory-write-tickets. factory-promote opens GitHub issues from docs/tickets.
- Dispatcher is factory-dispatch (gh-aw lock + markdown). Engine is Copilot. Model is FACTORY_MODEL_DISPATCH. It routes; it does not implement the ticket.
- Lanes: factory-lane-claude, factory-lane-cursor, factory-lane-codex. Checks present: CI, scope-guard, config-guard, Security.

**Planned or UNKNOWN**

- Bugbot review is planned. No Bugbot workflow file is in .github/workflows/.
- Ship means: GitHub merge queue into integration, then Vercel preview plus convex-deploy-test to ceaseless-dog-617. Queue enabled on the repo: UNKNOWN. No merge_group workflow file is present.
- One-click live deploy is planned. No deploy-live workflow is in .github/workflows/. Live prod remains Amit only. graphify.yml pause and archify.yml are added in this config change; they are not on the mapped integration commit yet.

**Pause and failure**

- FACTORY_PAUSED_ALL or FACTORY_PAUSED skips factory jobs. force=true on workflow_dispatch runs anyway, and the lane and dispatcher steps reject a bot actor.
- factory-failures.yml describes the failure branch: after 3 failed fixes, blocked:amit.
- config-guard.yml is present (same check family as scope-guard). It is named in the Checks card because a node has only three source slots.

## Refresh

`.github/workflows/archify.yml` refreshes these on a push to `integration` (pause-gated, at most hourly) by opening a `config` PR from `config/architecture-refresh`; it never merges. See also [[Graphify map|Graphify-map]].
