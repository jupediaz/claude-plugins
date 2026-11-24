---
name: list-servers
description: List all configured and running development servers for the current project. Shows ports, domains, dev URLs, and running status.
disable-model-invocation: true
allowed-tools: Bash, Read, Glob
---

# List Development Servers

Show the current state of all development servers for this project.

## Protocol

### Step 1: Read Configuration

Read `.claude/servers.json` from the current project root.

**If NOT found:**
- Calculate what the deterministic port range WOULD be:
  ```bash
  BASE_PORT=$(echo -n "$(basename $(pwd))" | cksum | awk '{print ($1 % 1200) * 5 + 3500}')
  ```
- Show: "No servers configured for this project. Run `/start-servers` to set up."
- Show the calculated port range as reference
- **STOP HERE.**

### Step 2: Check Running Status

For each service, check if the port is in use:
```bash
lsof -iTCP:{PORT} -sTCP:LISTEN -nP 2>/dev/null
```

### Step 3: Check Caddy Routes

Read `/Users/josediaz/Dev/code/dev-proxy/config/routes.json` and check which routes are registered for this project.

Also check if Caddy is running:
```bash
curl -s -o /dev/null -w '%{http_code}' http://localhost:2019/config/ 2>/dev/null
```

### Step 4: Display Report

```
## [Project Name] - Server Status

**Domain**: {domain} (or "Not configured - run /start-servers")
**Caddy**: Running / Not running

| Service        | Port | Running | Caddy Route | Dev URL                              |
|----------------|------|---------|-------------|--------------------------------------|
| Landing        | 5182 | Yes     | Yes         | https://dev.trichosuite.com          |
| API            | 3010 | No      | Yes         | https://dev.api.trichosuite.com      |
| Doctor Portal  | 5180 | Yes     | Yes         | https://dev.doctor.trichosuite.com   |
| Patient Portal | 5181 | Yes     | No          | https://dev.patient.trichosuite.com  |

### Quick Actions
- `/start-servers` - Start all services
- `/stop-servers` - Stop all services
- `/restart-servers` - Restart all services
```

If domain is not configured, show ports only and suggest `/start-servers` to set up domain routing.
