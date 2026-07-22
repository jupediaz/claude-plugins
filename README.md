# Codelabs Plugins for Claude Code (ARCHIVED)

> **Archived 2026-07-11.** This repo captured a 2026-02/03 snapshot of an early plugin
> architecture (5 small, single-purpose plugins) plus a public-distribution plan
> (`claude-bootstrap`, `claude-plugins-private` on GitHub) that was never launched
> (those repos don't exist). It has no active installer or consumer today.
>
> **What's live now:** development moved to `~/.claude/plugins/` on the author's
> machine, version-controlled since 2026-07-11. Every plugin below has since been
> consolidated or superseded:
>
> | This repo (frozen, Feb/Mar 2026) | Superseded by |
> |---|---|
> | `codelabs-advisors` (6 audit skills) | `codelabs-toolkit` (44 skills, actively maintained) |
> | `role-empathy` (3 skills + agent + hook) | `codelabs-toolkit` (skills) + `codelabs-role-empathy` (agent + hook only) |
> | `feature-port` (3 skills + 2 agents) | `codelabs-toolkit` (skills) + `codelabs-feature-port` (agents only) |
> | `dev-servers` (1 monolithic skill) | `codelabs-dev-servers` (8 granular skills: start/stop/list/restart/port-lookup/...) |
> | `virtual-cofounders` (10 agents, 8 `vc-*` skills) | `codelabs-cofounder` (6 agents: cto/cfo/pm/qa/security/ux, plus a journal layer, MemoryFirst integration and a `cofounder`/`socio` skill this repo never had) |
>
> The 5 plugin directories below are kept as a historical record only. Their
> install/update instructions referenced GitHub repos that were never published
> (`josediaz/claude-plugins`, `claude-bootstrap`, `claude-plugins-private`, all
> return 404) — do not follow them.

---

## Original description

A curated collection of 5 plugins for [Claude Code](https://docs.anthropic.com/en/docs/claude-code):
technical audits, virtual co-founders, feature porting between projects, role-based UX
analysis, and development server management. Superseded as of 2026-07-11 (see above).
