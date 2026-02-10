# Dev Servers - Quick Reference

> Manage development servers with stable, non-conflicting port assignments

---

## Commands

| Command | Purpose |
|---------|---------|
| `/start` | Start all project services (or a specific one) |
| `/stop` | Stop all project services (or a specific one) |

---

## Basic Usage

```
/start                # Start everything
/start redis          # Start only Redis
/stop                 # Stop everything
/stop worker          # Stop only the worker
```

The `server-manager` skill also detects natural language:

```
"start the servers"
"arranca el proyecto"
"stop the dev environment"
"what ports is this project using?"
```

---

## How It Works

### First Run (Auto-Detection)

On first `/start`, the plugin:

1. Scans `package.json` for scripts and dependencies
2. Reads `.env.local` / `.env` for existing port configs
3. Checks `docker-compose.yml` for services
4. Detects framework (Next.js, Vite, Nuxt, etc.)
5. Proposes a configuration and asks for confirmation
6. Saves to `.claude/servers.json`

### Port Assignment Rules

- **Never uses default ports** (3000, 5000, 5173, 8000, 8080)
- **Respects existing .env ports** - if `REDIS_PORT=6380` exists, uses 6380
- **Safe ranges for new services**:
  - Web servers: 4100-4999 or 7100-7999
  - APIs: 5100-5999 or 8100-8999
  - Redis/Cache: 6100-6999
  - Other: 9100-9999
- **Checks sibling projects** to prevent collisions
- **Persists assignments** in `.claude/servers.json`

### Subsequent Runs

After first configuration, `/start` reads `.claude/servers.json` and starts services in order, checking port availability first.

---

## Configuration File

Located at `<project-root>/.claude/servers.json`:

```json
{
  "project": "my-saas",
  "configured_at": "2026-02-10T12:00:00Z",
  "services": [
    {
      "name": "Redis",
      "type": "service",
      "start": "redis-server --port 6380 --daemonize yes",
      "stop": "redis-cli -p 6380 shutdown",
      "healthcheck": "redis-cli -p 6380 ping",
      "port": 6380,
      "navigable": false,
      "background": false,
      "order": 1,
      "env_vars": ["REDIS_PORT", "REDIS_URL"]
    },
    {
      "name": "Next.js",
      "type": "web",
      "start": "npm run dev -- -p 4721",
      "port": 4721,
      "navigable": true,
      "background": true,
      "order": 2,
      "env_vars": ["NEXT_PUBLIC_APP_URL", "NEXTAUTH_URL"]
    }
  ]
}
```

---

## Startup/Stop Behavior

**Start**: Services launch in `order` (lowest first).
- Background services use `run_in_background: true`
- Services with `healthcheck` are verified after starting

**Stop**: Services stop in **reverse order** (highest first).
- Services with ports: killed via `lsof -ti:PORT | xargs kill -9`
- Services with `stop` command: runs the stop command instead
- Services already stopped: shown as "Already stopped"

---

## Port Conflicts

If a port is already in use, you get three options:

1. **Kill existing process** - Useful if it is a leftover from a previous session
2. **Find a new port** - Assigns a new random port from the safe range
3. **Skip this service** - Leave it as-is

---

## Quick Tips

- **Delete `.claude/servers.json`** to reconfigure from scratch
- **Edit `.claude/servers.json`** manually to adjust ports or commands
- **Environment variables are synced** - the plugin warns if `.env.local` ports mismatch
- **Works across all projects** - each project has its own independent config
- **Zero collisions guaranteed** - checks all sibling projects before assigning ports

---

## File Locations

- **Plugin**: `~/.claude/plugins/dev-servers/`
- **Commands**: `~/.claude/plugins/dev-servers/commands/start.md`, `stop.md`
- **Skill**: `~/.claude/plugins/dev-servers/skills/server-manager.md`
- **Project config**: `<project-root>/.claude/servers.json`
