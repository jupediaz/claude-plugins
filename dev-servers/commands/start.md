---
name: start
description: Start all development servers for the current project with stable port assignments
arguments:
  - name: service
    description: "Optional: start only a specific service by name (e.g., 'redis', 'web'). Default: all services"
    required: false
    default: "all"
user_invocable: true
---

# Start Development Servers

Start the development environment for the current project.

**Scope**: {{ service }}

## Protocol

### Step 1: Read Project Server Configuration

Look for `.claude/servers.json` in the current project root.

**If `.claude/servers.json` EXISTS:**
- Read it and use the configured services, ports, and commands
- Proceed to Step 3

**If `.claude/servers.json` DOES NOT EXIST:**
- Proceed to Step 2 to auto-detect and configure

### Step 2: Auto-Detect and Configure (first-time only)

Analyze the project to detect required services:

1. **Read `package.json`** - Check scripts (`dev`, `start`, `worker`, etc.), dependencies (`ioredis`/`bullmq` = Redis, `pg` = PostgreSQL, etc.)
2. **Read `.env.local` or `.env`** - Check for existing port configurations (`PORT=`, `REDIS_PORT=`, `REDIS_URL=`, `DATABASE_URL=`, `NEXT_PUBLIC_APP_URL=`, etc.)
3. **Check for `docker-compose.yml`** - Additional services definition
4. **Check for framework configs** - `next.config.*`, `vite.config.*`, `nuxt.config.*`, etc.

**Port Assignment Rules:**
- **NEVER use default ports**: avoid 3000-3010, 5000-5010, 5173, 8000-8010, 8080-8090
- **If .env.local already has configured ports** (e.g., `REDIS_PORT=6380`): USE those existing ports to avoid breaking the project
- **For truly new services with no port configured**: pick random ports from safe ranges:
  - Web servers: 4100-4999 or 7100-7999
  - APIs: 5100-5999 or 8100-8999
  - Redis/Cache: 6100-6999
  - Other services: 9100-9999
- **Verify chosen ports are not in use**: run `lsof -iTCP:PORT -sTCP:LISTEN` for each port
- **Ensure no collision with other projects**: check other `.claude/servers.json` files across sibling project directories

**Build the `servers.json` configuration:**

```json
{
  "project": "<project-name from package.json or directory name>",
  "configured_at": "<ISO date>",
  "services": [
    {
      "name": "<Human-readable name>",
      "type": "<web|api|service|worker|database>",
      "start": "<exact command to start this service>",
      "stop": "<command to stop, if needed (e.g., 'redis-cli -p PORT shutdown')>",
      "healthcheck": "<command to verify service is running>",
      "port": <port number or null if no port>,
      "navigable": <true if has web UI>,
      "background": <true if should run in background>,
      "order": <startup order, lower = first>,
      "env_vars": ["<list of .env vars that reference this port, e.g., 'REDIS_PORT', 'REDIS_URL'>"]
    }
  ]
}
```

**Show the user the proposed configuration and ask for confirmation before saving.**

### Step 3: Port Availability Check

For each service with a port:

1. Run `lsof -iTCP:PORT -sTCP:LISTEN -nP` to check if port is in use
2. If port is FREE: continue
3. If port is IN USE: **Ask the user** with these options:
   - **"Kill existing process"**: Kill whatever is using that port (it might be a previous instance)
   - **"Find a new port"**: Assign a new random port from the safe range and update servers.json
   - **"Skip this service"**: Don't start this service

### Step 4: Start Services

Start services in `order` sequence (lowest first). For each service:

1. **If `background: true`**: Run the start command with `run_in_background: true` in Bash
2. **If `background: false`** (like `redis-server --daemonize yes`): Run normally
3. **If has `healthcheck`**: Run healthcheck after starting to verify
4. **Wait briefly between services** if later ones depend on earlier ones (check `order`)

### Step 5: Summary Report

Display a clean summary table:

```
## [Project Name] - Development Environment

| Service       | Port  | Status | URL                          |
|---------------|-------|--------|------------------------------|
| Next.js       | 4721  | Ready  | http://localhost:4721        |
| Redis         | 6380  | PONG   | (backend service)            |
| BullMQ Worker | --    | Active | (background worker)          |

### Navigable URLs
- **App**: http://localhost:4721
- **Network**: http://<local-ip>:4721
```

Only show navigable URLs for services with `"navigable": true`.

### Special Cases

**If `{{ service }}` is NOT "all":**
- Only start the matching service (case-insensitive name match)
- Still check port availability for that service

**If services are already running (detected by port check):**
- Inform the user that services appear to be already running
- Ask if they want to restart (kill + start) or skip
