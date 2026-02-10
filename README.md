# Codelabs Plugins for Claude Code

A curated collection of 5 plugins for [Claude Code](https://docs.anthropic.com/en/docs/claude-code) that extend the AI assistant with specialized capabilities: technical audits, virtual co-founders, feature porting between projects, role-based UX analysis, and development server management.

**Author**: Jose Diaz
**License**: MIT
**Version**: 1.0.0

---

## Plugins

| Plugin | Category | Description |
|--------|----------|-------------|
| [Codelabs Advisors](./codelabs-advisors/) | Quality | Expert advisors for security, SEO, performance, DNS/email, database, and pre-launch audits |
| [Virtual Cofounders](./virtual-cofounders/) | Business | Team of 10 virtual co-founders (CTO, CFO, PM, QA, etc.) for strategic decisions |
| [Role Empathy](./role-empathy/) | Design | Deep role analysis, persona generation, UX validation per role, and competitive analysis |
| [Feature Port](./feature-port/) | Productivity | Analyze, compare, and migrate features between projects |
| [Dev Servers](./dev-servers/) | Productivity | Manage development servers with stable, non-conflicting port assignments |

---

## Installation

### Quick Install (Public Plugins Only)

```bash
curl -sL https://raw.githubusercontent.com/josediaz/claude-bootstrap/main/bootstrap.sh | bash -s -- --mode public
```

This clones the repository and installs all 5 plugins into `~/.claude/plugins/`.

### Manual Install (Single Plugin)

Copy a single plugin directory into your Claude Code plugins folder:

```bash
# Clone the repo
git clone https://github.com/josediaz/claude-plugins.git
cd claude-plugins

# Copy the plugin you want
cp -R codelabs-advisors ~/.claude/plugins/codelabs-advisors
```

### Via Marketplace

```bash
/plugin marketplace add josediaz/codelabs-plugins
```

Then install individual plugins:

```bash
/plugin install codelabs-advisors@codelabs-plugins
/plugin install virtual-cofounders@codelabs-plugins
/plugin install role-empathy@codelabs-plugins
/plugin install feature-port@codelabs-plugins
/plugin install dev-servers@codelabs-plugins
```

---

## Plugin Details

### Codelabs Advisors (v1.1.0)

Expert technical auditors available in every project.

**Skills**: `security-audit`, `dns-email-setup`, `db-config-check`, `seo-audit`, `performance-audit`, `pre-launch-audit`
**Commands**: `/audit` (launches interactive audit selection)

```
/pre-launch-audit     # Comprehensive pre-production check
/seo-audit            # SEO optimization review
/security-audit       # Security vulnerability scan
/performance-audit    # Core Web Vitals and speed analysis
/dns-email-setup      # Email deliverability setup
/db-config-check      # Database and migration review
```

See [codelabs-advisors/CHEAT_SHEET.md](./codelabs-advisors/CHEAT_SHEET.md) for the quick reference.

---

### Virtual Cofounders (v1.0.0)

A complete team of 10 specialized virtual agents that act as co-founders.

**Agents**: cofundador, cfo, cto, product-manager, qa-engineer, security-expert, seo-specialist, architect, perf-engineer, ux-designer
**Skills**: `vc-analizar`, `vc-brainstorm`, `vc-priorizar`, `vc-review`, `vc-convocar`, `vc-consultar`, `vc-equipo`, `vc-ayuda`

```
/analizar     # Full business analysis (CFO + CTO + PM in parallel)
/brainstorm   # Idea exploration with market research
/priorizar    # Project prioritization with ROI scoring
/review       # Quality review (QA + Security + Perf + SEO)
/convocar     # Invoke a specific expert
/consultar    # Query project information
/equipo       # View the full team roster
/ayuda        # Help and command reference
```

See [virtual-cofounders/CHEAT_SHEET.md](./virtual-cofounders/CHEAT_SHEET.md) for the quick reference.

---

### Role Empathy (v1.0.0)

Ensures every feature is designed from the perspective of who uses it.

**Skills**: `role-empathy`, `ux-validate`, `competitor-analyze`
**Agent**: role-analyzer (internal, auto-triggered)
**Hook**: session-start (detects if roles are defined)

```
/role-empathy          # Deep role analysis and persona generation
/ux-validate           # Validate implemented features against role expectations
/competitor-analyze    # Analyze a competitor's UX and design
```

The system works in 3 layers:
1. **Global principle** in CLAUDE.md (always active)
2. **Session hook** that detects `docs/ROLE_EMPATHY_ANALYSIS.md`
3. **On-demand skills** for deep analysis

See [role-empathy/CHEAT_SHEET.md](./role-empathy/CHEAT_SHEET.md) for the quick reference.

---

### Feature Port (v1.1.0)

Migrate features between projects by analyzing source architecture and adapting to destination conventions.

**Skills**: `feature-analyze`, `feature-compare`, `feature-port`
**Agents**: feature-scanner, feature-extractor

```
/feature-analyze [project]                            # Discover all features in a project
/feature-compare [feature] in [A] vs [B]              # Side-by-side implementation comparison
/feature-port [feature] from [source] to [destination] # Migrate and adapt a feature
```

Typical workflow: Analyze -> Compare -> Port -> Validate

See [feature-port/CHEATSHEET.md](./feature-port/CHEATSHEET.md) for the quick reference.

---

### Dev Servers (v1.0.0)

Manage development servers with stable port assignments that persist across sessions and never collide between projects.

**Skills**: `server-manager` (auto-detects intent from natural language)
**Commands**: `/start`, `/stop`

```
/start                  # Start all project services
/start redis            # Start only Redis
/stop                   # Stop all project services
/stop worker            # Stop only the worker
```

Features:
- Auto-detects services from `package.json`, `.env`, `docker-compose.yml`
- Assigns ports from safe ranges (avoids 3000, 5000, 8080, etc.)
- Checks sibling projects to prevent port collisions
- Persists config in `.claude/servers.json`

See [dev-servers/CHEAT_SHEET.md](./dev-servers/CHEAT_SHEET.md) for the quick reference.

---

## Directory Structure

```
claude-plugins/
  marketplace.json                    # Plugin registry
  codelabs-advisors/
    .claude-plugin/plugin.json        # Plugin manifest
    skills/                           # 6 audit skills
    commands/                         # 1 command
    CHEAT_SHEET.md
    CUSTOMIZATION.md
    README.md
  virtual-cofounders/
    .claude-plugin/plugin.json
    agents/                           # 10 specialized agents
    commands/                         # 8 commands
    skills/                           # 8 skills
    hooks/                            # 1 session-start hook
    CHEAT_SHEET.md
    USAGE.md
    README.md
  role-empathy/
    .claude-plugin/plugin.json
    agents/                           # 1 role-analyzer agent
    skills/                           # 3 skills
    hooks/                            # 1 session-start hook
    CHEAT_SHEET.md
    README.md
  feature-port/
    .claude-plugin/plugin.json
    agents/                           # 2 agents
    skills/                           # 3 skills
    CHEATSHEET.md
    README.md
  dev-servers/
    .claude-plugin/plugin.json
    commands/                         # 2 commands (start, stop)
    skills/                           # 1 skill (server-manager)
    CHEAT_SHEET.md
```

---

## How Plugins Work

Claude Code plugins live in `~/.claude/plugins/`. Each plugin has:

- **`plugin.json`**: Manifest declaring the plugin name, version, and auto-discovery settings
- **`skills/`**: Markdown files defining capabilities Claude can invoke on demand
- **`commands/`**: Slash commands the user can type (e.g., `/start`, `/audit`)
- **`agents/`**: Subagent definitions with specialized system prompts
- **`hooks/`**: Event-driven automation (SessionStart, PreToolUse, etc.)

When Claude Code starts a session, it loads all plugins from `~/.claude/plugins/` and makes their skills, commands, agents, and hooks available.

---

## Private Extensions

Some plugins have private overlays with infrastructure-specific configurations (real server IPs, SSH credentials, internal paths). These are distributed separately via [claude-plugins-private](https://github.com/josediaz/claude-plugins-private) and merged at install time by the bootstrap script.

The public plugins are fully functional without the private overlays. The overlays add convenience features for the author's specific infrastructure.

---

## Updating

```bash
# Using the bootstrap script
curl -sL https://raw.githubusercontent.com/josediaz/claude-bootstrap/main/bootstrap.sh | bash -s -- --mode sync

# Or manually
cd ~/path-to/claude-plugins && git pull
cp -R codelabs-advisors ~/.claude/plugins/codelabs-advisors
# ... repeat for each plugin
```

---

## Uninstalling

```bash
# Using the uninstall script
curl -sL https://raw.githubusercontent.com/josediaz/claude-bootstrap/main/uninstall.sh | bash

# Or manually
rm -rf ~/.claude/plugins/codelabs-advisors
rm -rf ~/.claude/plugins/virtual-cofounders
rm -rf ~/.claude/plugins/role-empathy
rm -rf ~/.claude/plugins/feature-port
rm -rf ~/.claude/plugins/dev-servers
```

---

## Troubleshooting

### Plugin not loading

1. Verify the plugin directory exists:
   ```bash
   ls ~/.claude/plugins/[plugin-name]/.claude-plugin/plugin.json
   ```
2. Check that `plugin.json` is valid JSON
3. Restart Claude Code (close and reopen the terminal)

### Skill not triggering

- Skills with `description` fields trigger automatically based on intent detection
- Commands with `user_invocable: true` require explicit `/command` invocation
- Check that the skill `.md` file has correct YAML frontmatter

### Port conflict (Dev Servers)

```bash
# Check what is using a port
lsof -iTCP:4721 -sTCP:LISTEN

# Remove stale config and reconfigure
rm .claude/servers.json
/start
```

### Overlay not applied

If using private overlays, verify the overlay was applied:
```bash
# Example: check if email audit skill exists (private overlay)
ls ~/.claude/plugins/codelabs-advisors/skills/email-deliverability-audit/
```

If missing, re-run bootstrap with `--mode full`.

---

## Contributing

1. Fork this repository
2. Create a plugin following the [plugin structure](#how-plugins-work)
3. Add your plugin to `marketplace.json`
4. Submit a pull request

---

## Related Repositories

- [claude-bootstrap](https://github.com/josediaz/claude-bootstrap) - Installation and management scripts
- [claude-plugins-private](https://github.com/josediaz/claude-plugins-private) - Private overlays (not publicly accessible)
