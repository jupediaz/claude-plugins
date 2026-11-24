---
name: stop-servers
description: Stop all running development servers for the current project and clean up Caddy proxy routes
argument-hint: Optional service name to stop (or 'all')
disable-model-invocation: true
allowed-tools: Bash, Read
---

# Stop Development Servers

Stop the development environment for the current project.

**Service to stop**: $ARGUMENTS (default: all)

## Protocol

### Step 1: Read Configuration

Read `.claude/servers.json` from the current project root.

If file doesn't exist, check for running processes on common ports (3000-9999) and offer to kill them.

### Step 2: Stop Services

For each service (or the specified service):

1. **If service has `stop` command defined**: Run it
2. **Otherwise, if service has a port**: Find process using `lsof -iTCP:PORT -sTCP:LISTEN -t` and kill it
3. **For background processes**: Use `ps aux | grep "command"` to find and kill

### Step 3: Clean Up Caddy Routes (optional)

If stopping ALL services (not a specific one), remove the project's proxy routes from Caddy:

```bash
# Get project name from servers.json
/Users/josediaz/Dev/code/dev-proxy/scripts/caddy-remove-route.sh --project {project_name}
```

This removes all routes for the project from:
- `/Users/josediaz/Dev/code/dev-proxy/config/routes.json`
- The Caddyfile (auto-regenerated)
- Reloads Caddy (if running)

**Note**: `/etc/hosts` entries are NOT removed (they're harmless and avoid needing sudo on stop). They'll be reused on next start.

**Note**: Do NOT stop Caddy itself. Other projects may be using it.

### Step 4: Verify

Run healthcheck or port check to verify service stopped.

### Step 5: Summary

```
## Stopped Services

| Service | Port | Domain                    | Status  |
|---------|------|---------------------------|---------|
| Web App | 4540 | dev.example.com           | Stopped |
| API     | 4541 | dev.api.example.com       | Stopped |
| Redis   | 4543 | (backend)                 | Stopped |

Proxy routes removed from Caddy.
```
