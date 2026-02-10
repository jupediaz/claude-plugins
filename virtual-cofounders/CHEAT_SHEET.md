# Virtual Cofounders - Quick Reference

> Team of 10 specialized agents acting as your co-founders

---

## Skills (Complete Workflows)

| Command | Purpose | When to Use |
|---------|---------|-------------|
| `/analizar` | Full business analysis (CFO + CTO + PM) | New idea, validate opportunity |
| `/brainstorm` | Idea exploration with market research | Exploring new spaces, need inspiration |
| `/priorizar` | Project prioritization with ROI scoring | Multiple projects, which to work on |
| `/review` | Quality review (QA + Security + Perf + SEO) | Pre-launch, post-feature, periodic audit |

---

## Commands (Direct Invocation)

| Command | Purpose |
|---------|---------|
| `/convocar [agent]` | Invoke a specific expert for a focused question |
| `/consultar [project]` | Query project info from your portfolio |
| `/equipo` | View all agents with their specialties |
| `/ayuda` | Full command reference and help |

---

## Agents

### Core Team (Opus - strategic decisions)

| Agent | Invoke with | Specialty |
|-------|------------|-----------|
| Cofundador | `/convocar cofundador` | Strategy, coordination, GO/NO GO decisions |
| CFO | `/convocar cfo` | Market analysis, pricing, unit economics |
| CTO | `/convocar cto` | Tech stack, architecture, build vs buy |
| Architect | `/convocar architect` | System design, patterns, scalability |

### Specialized Team (Sonnet - focused execution)

| Agent | Invoke with | Specialty |
|-------|------------|-----------|
| Product Manager | `/convocar pm` | MVP scope, roadmap, go-to-market |
| QA Engineer | `/convocar qa` | Testing strategy, Playwright, regression |
| Security Expert | `/convocar security` | OWASP Top 10, vulnerability audit |
| SEO Specialist | `/convocar seo` | Technical SEO, Core Web Vitals, content |
| Perf Engineer | `/convocar perf` | Performance optimization, bundle size |
| UX Designer | `/convocar ux` | User flows, accessibility, design system |

---

## Common Workflows

### New Business Idea

```
1. /brainstorm          # Explore the space
2. /analizar            # Deep analysis of selected idea
3. /priorizar           # Rank against other projects
```

### Pre-Launch Checklist

```
1. /review              # Full quality review
2. Fix P0 issues        # Critical problems
3. Fix P1 issues        # Important issues
4. Document P2          # Post-launch backlog
```

### Quick Expert Consult

```
/convocar cfo           # "How should I price this?"
/convocar cto           # "Is this architecture scalable?"
/convocar security      # "Audit my auth system"
/convocar perf          # "My LCP is 4 seconds, help"
```

### Feature Decision

```
/convocar pm            # "Should I add feature X?"
/convocar cofundador    # "I'm stuck, what should I do?"
```

---

## Quick Tips

- **Skills run agents in parallel** - `/analizar` invokes CFO + CTO + PM simultaneously
- **Be specific** - "Audit the auth system" gets better results than "do a review"
- **Combine with other plugins** - `/review` pairs well with `/pre-launch-audit`
- **`/consultar list`** shows all your configured projects
- **ROI formula**: (Impact x Timing x Fit) / (Effort x 1.5)

---

## File Locations

- **Plugin**: `~/.claude/plugins/virtual-cofounders/`
- **Agents**: `~/.claude/plugins/virtual-cofounders/agents/*.md`
- **Skills**: `~/.claude/plugins/virtual-cofounders/commands/*.md`
- **Projects data**: `~/.config/codelabs/projects.json`

---

**Full docs**: See [USAGE.md](./USAGE.md) | [README.md](./README.md)
