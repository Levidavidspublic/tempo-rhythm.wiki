# Deploy flow: preview vs deploy

**Words (decision 2, 2026-09-30):**
- **preview** = internal testing (Amit and the agents)
- **deploy** = live, to end users

| Step | Who | Where |
|---|---|---|
| PR from `ticket/<ID>` | agent | into `integration` |
| Machine checks pass, auto-merge | agents / CI | `integration` |
| Preview (internal testing) | agents, Amit | see below |
| Deploy (live) | **Amit only** | `master` |

## Preview in this repo
PREVIEW target: UNKNOWN (no preview Convex deployment exists; Vercel previews are disabled). It must never point at prod. TF-03 (backlog) waits on Amit.

## Deploy in this repo
Deploy = `master` to Convex prod `precious-wildcat-890` + Vercel `tempo-rhythm-web`. Convex prod is months stale and PR #327 (integration to master) conflicts; both gate the first deploy (PRD).

## Rules
- No agent merges to or deploys to `master`, and no agent action ever targets it.
- Playwright smoke tests run against the preview URL, never against live data or prod.
- Secrets are set by Amit on each host by prompt only, never on a command line or in a file.

---
Sources: `docs/tempo-flow/02-TRD.md (v2 2026-09-20 + decision update 2026-09-30)` · `docs/_shared/03a-AGENTS-core.md (+ decision update 2026-09-30)`
_Draft by Grok Bot, 2026-09-30 (IDT). Not pushed._