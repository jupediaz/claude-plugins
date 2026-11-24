---
name: port-lookup
description: Identify which project and service uses a specific port. Triggers when user asks "what project uses port X", "who owns port X", "a quién pertenece el puerto X", "qué proyecto usa el puerto X", "what's on port X".
allowed-tools: Bash, Read, Glob, Grep
---

# Port Lookup

Identify which project and service is configured to use a specific port.

**Port to look up**: $ARGUMENTS

## Protocol

### Step 1: Parse the port number

Extract the port number from $ARGUMENTS. The user might say:
- `8755` (just the number)
- `port 8755`
- `localhost:8755`
- `who uses 8755`

### Step 2: Search all servers.json files

```bash
# Find all servers.json across projects
find ~/Dev/code -maxdepth 3 -path "*/.claude/servers.json" -type f 2>/dev/null
```

For each found `servers.json`, read it and check if any service uses the requested port.

### Step 3: Also check Caddy routes

Read `/Users/josediaz/Dev/code/dev-proxy/config/routes.json` and check if any route's upstream matches the port.

### Step 4: Check what's actually running on that port

```bash
lsof -iTCP:{PORT} -sTCP:LISTEN -nP
```

### Step 5: Report

```
## Port {PORT} - Lookup Results

### Configured In
- **Project**: agenteuno
- **Service**: API Server
- **Domain**: dev.api.agenteuno.com
- **Config**: ~/Dev/code/agenteuno/.claude/servers.json

### Currently Running
- **PID**: 12345
- **Process**: node
- **Command**: npm run dev:api

### Caddy Route
- dev.api.agenteuno.com → localhost:9481
```

If the port is NOT found in any config, show:
- What process is running on it (if any)
- The deterministic port ranges for all known projects (calculate from directory names)
- Suggest which project it might belong to based on the port range
