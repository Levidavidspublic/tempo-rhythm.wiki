# How the factory works

```
GitHub issue (11 fields + MODEL)  ->  Amit or Grok Bot adds `ready`
  -> Router (label `agent:claude` | `agent:cursor` | `agent:codex`)
  -> Builder: Claude (runs in Actions) / Cursor or Codex (@mention), marks `dispatched:<agent>`
  -> branch `ticket/<ID>` from `integration` -> PR into `integration`
  -> machine checks (CI) -> auto-merge (squash) into `integration`
  -> Amit deploys `integration` -> `master` (live)
```

1. **Queue.** GitHub Issues are the only queue. A ticket is startable only with `ready`; only Amit or Grok Bot sets it.
2. **Claim.** One agent per ticket, claimed by assignee. Check open PRs for overlap first; overlap is a stop.
3. **Build.** Isolate, build, prove, ship. Read a file before editing it. Stay inside MUTATES.
4. **Checks.** CI must be green, no conflicts, and changed files must be a subset of MUTATES.
5. **Merge.** Agents merge into `integration` when all machine checks pass (decision 1, 2026-09-30). No agent ever targets `master`.
6. **Live.** Only Amit deploys to live.
7. **Stops are successes:** BLOCKED_DEPENDENCY · PATH_DRIFT · SCOPE_OVERFLOW · USER_CHANGES · VERIFICATION.

Lanes (one writer per system): Grok Bot runs GitHub issues, labels and GUI-only settings. Grok Build does front ends. Cursor does deployment and wiring. Amit owns decisions, secrets, spend and live.
Code models are mid-tier: GPT 5.6 Terra, GLM 5.3 Flash, DeepSeek V4.1 Flash, Claude Sonnet 5, Grok 4.5/4.6. No OpenRouter, ever.

In this repo: CI = ci.yml, security.yml, agent-router.yml, auto-arm-merge.yml, claude.yml. Router: present: `.github/workflows/agent-router.yml` (label `agent:claude|cursor|codex`) and `auto-arm-merge.yml` (arms squash auto-merge on non-draft PRs into `integration` only).
Still UNKNOWN: whether the review gate counts as a machine check; whether the three-loops-a-day limit still applies.

---
Sources: `docs/_shared/03a-AGENTS-core.md (+ decision update 2026-09-30)` · `docs/_shared/02-REPO-TICKETS.md` · `tempo-rhythm .github/workflows/agent-router.yml + auto-arm-merge.yml (integration branch)`
_Draft by Grok Bot, 2026-09-30 (IDT). Not pushed._