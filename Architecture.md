# Architecture: Tempo Flow

| Layer | Choice |
|---|---|
| Back end | Convex + Convex Auth (Password + magic link by email via Resend) |
| Web | Next.js 16 App Router PWA on Vercel, project `tempo-rhythm-web` (repo path `apps/web`) |
| Mobile | Expo + NativeWind, one-to-one native shell (SDK pinned when the shell phase starts) |
| Pages | Markdown pages with fenced JSON blocks, one `notes` row each, drawn by json-render |
| Memory | One Convex adapter over the `memories` table |
| AI (runtime models) | Provider seam; DeepInfra Nemotron ladder (`DEEPINFRA_API_KEY`); Together failover per PRD |
| Tooling | Bun 1.3.9 workspaces + Turborepo, Biome, Vitest, Playwright, native `fetch` only |

Environments: Convex dev `tremendous-bass-443`, staging `ceaseless-dog-617`, prod `precious-wildcat-890`. Vercel prod `tempo-rhythm-web`; Vercel staging: UNKNOWN.
Rules: the model never writes to the database (it proposes blocks, code validates, the user accepts). The user never sees JSON. No OpenRouter; Zustand treated as banned.
UNKNOWN: whether Tempo moves Convex code from `convex/` to the template layout `packages/backend/convex/`.

If this page and the repo disagree, the repo wins (AGENTS.md).

---
Sources: `docs/tempo-flow/02-TRD.md (v2 2026-09-20 + decision update 2026-09-30)` · `docs/tempo-flow/04-PRD-TEMPO-FLOW.md (session-b)` · `docs/tempo-flow/03-APP-FLOW.md (v2)` · `docs/tempo-flow/06-ROADMAP.md (v2)` · `docs/_shared/03b-product-stanzas.md` · `docs/_shared/06-GITHUB-DOCS-SET.md`
_Draft by Grok Bot, 2026-09-30 (IDT). Not pushed._