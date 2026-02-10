# Role Empathy - Quick Reference

> Design software from the perspective of who uses it

---

## Skills

| Command | Model | Purpose | When to Use |
|---------|-------|---------|-------------|
| `/role-empathy` | Opus | Deep role analysis and persona generation | Starting a new project, adding roles |
| `/ux-validate` | Sonnet | Validate feature implementation against roles | After implementing a feature, before PR |
| `/competitor-analyze` | Opus | Analyze competitor UX and design patterns | Benchmarking, design inspiration |

---

## How It Works (3 Layers)

```
Layer 1: Global principle in CLAUDE.md        (always active, zero effort)
Layer 2: SessionStart hook                    (auto-detects role analysis file)
Layer 3: On-demand skills                     (invoke when needed)
```

You don't need to configure anything. Layer 1 and Layer 2 work automatically.

---

## /role-empathy

Scans the codebase and generates comprehensive role analysis.

```
/role-empathy
```

**6 phases:**
1. Role Discovery - finds roles from DB schema, auth, routes
2. Persona Generation - who they are, fears, motivations, tech level
3. Tool & Feature Mapping - what each role needs to see and do
4. UX Principles - data density, tone, mobile priority per role
5. Inter-Role Flows - how data flows between roles
6. Competitive Benchmarking - comparison against documented competitors

**Output**: `docs/ROLE_EMPATHY_ANALYSIS.md`

---

## /ux-validate

Validates implemented features against role expectations.

```
/ux-validate
# "I just built the client dashboard. /ux-validate"
```

**What it checks per role type:**

| Role Type | Validation Criteria |
|-----------|-------------------|
| Admin | Data density, bulk actions, metrics, impersonation |
| Business Owner | KPIs visible without scroll, actionable, time-to-insight <5s |
| Team Member | Task queue prominent, clear permissions, communication |
| End User | Mobile-first, emotional tone, progress visible, minimal complexity |

**Output**: PASS / NEEDS WORK / FAIL per role with specific findings.

---

## /competitor-analyze

Analyzes a competitor's product using Playwright to capture screenshots and extract design patterns.

```
/competitor-analyze https://competitor.com
```

**Requires Playwright** (for browser automation).

**What it produces:**
- Screenshots in `docs/screenshots/competitors/[name]/`
- Full analysis in `docs/COMPETITIVE_ANALYSIS_[NAME].md`
- Design system extraction (colors, typography, layout)
- UX pattern documentation
- Competitive assessment (strengths, weaknesses, gaps)

---

## Typical Workflow

### New Project

```
1. Open project in Claude Code
   -> Hook auto-detects: "No role analysis found"

2. /role-empathy
   -> Generates docs/ROLE_EMPATHY_ANALYSIS.md

3. /competitor-analyze https://competitor.com
   -> Benchmarks against the competition

4. Build features normally
   -> AI automatically considers roles from the analysis

5. /ux-validate
   -> Checks your implementation against role expectations
```

### Existing Project (Adding a Role)

```
1. /role-empathy
   -> Updates existing analysis with the new role

2. Build features for the new role

3. /ux-validate
   -> Validates against all roles including the new one
```

---

## Files Generated

| File | Skill | Content |
|------|-------|---------|
| `docs/ROLE_EMPATHY_ANALYSIS.md` | /role-empathy | Complete role analysis |
| `docs/DESIGN_SYSTEM_ANALYSIS.md` | /competitor-analyze | Design system extraction |
| `docs/COMPETITIVE_ANALYSIS_[X].md` | /competitor-analyze | Competitor deep-dive |
| `docs/screenshots/competitors/[x]/` | /competitor-analyze | Visual captures |

---

## Quick Tips

- `/role-empathy` and `/ux-validate` work **without Playwright** (code analysis only)
- `/competitor-analyze` **requires Playwright** (needs browser automation)
- The analysis file is the **single source of truth** for role expectations
- Running `/role-empathy` again **updates** the existing file, not overwrites
- Feature Port plugin reads `ROLE_EMPATHY_ANALYSIS.md` when porting features

---

## File Locations

- **Plugin**: `~/.claude/plugins/role-empathy/`
- **Skills**: `~/.claude/plugins/role-empathy/skills/*.md`
- **Hook**: `~/.claude/plugins/role-empathy/hooks/session-start.md`
- **Agent**: `~/.claude/plugins/role-empathy/agents/role-analyzer.md`

---

**Full docs**: See [README.md](./README.md)
