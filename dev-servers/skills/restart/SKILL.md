---
name: restart-servers
description: Restart development servers (all or specific service). Automatically starts servers if they aren't running, including port calculation and domain setup if needed.
argument-hint: Optional service name to restart (or 'all')
disable-model-invocation: true
allowed-tools: Bash, Read, Write, Glob, Grep, AskUserQuestion
---

# Restart Development Servers

Restart the development environment. Smart fallback: if servers aren't running or aren't configured, this command handles everything automatically.

**Service to restart**: $ARGUMENTS (default: all)

## Protocol

### Step 1: Assess Current State

Check three things in order:

**1a. Does `.claude/servers.json` exist?**
- NO → This project has never been configured. Delegate entirely to `/start-servers` (which handles auto-detect, port calculation, domain proposal, and startup). **STOP HERE.**

**1b. Does `servers.json` have a `domain` field?**
- NO → Configuration exists but domain was never set up. Delegate to `/start-servers` (which will detect the missing domain and run the Smart Domain Proposal flow). **STOP HERE.**

**1c. Are any services actually running?**

Check each service's port:
```bash
lsof -iTCP:{PORT} -sTCP:LISTEN -nP 2>/dev/null
```

- **NONE running** → Servers were never started (or were stopped). Delegate to `/start-servers`. **STOP HERE.**
- **SOME running** → Partial state. Proceed to Step 2.
- **ALL running** → Normal restart. Proceed to Step 2.

### Step 2: Stop Running Services

For each running service (or the specific service requested):

1. Find PID: `lsof -iTCP:{PORT} -sTCP:LISTEN -t`
2. Kill gracefully: `kill {PID}`
3. Wait 2 seconds
4. Verify stopped: `lsof -iTCP:{PORT} -sTCP:LISTEN -nP`
5. If still running: `kill -9 {PID}`

### Step 3: Clean Caddy Routes (if restarting all)

If restarting ALL services (not a specific one):
```bash
/Users/josediaz/Dev/code/dev-proxy/scripts/caddy-remove-route.sh --project {project_name}
```

This ensures a clean slate for route re-registration.

### Step 4: Delegate to Start

Now delegate to `/start-servers` to handle:
- Port availability checks
- Starting services in order
- Re-registering Caddy routes
- Showing the summary with dev URLs

The `/start-servers` skill will see that `servers.json` exists WITH a domain, so it will skip Steps 2 and 3 and go straight to port checks and startup.

### Summary

The restart flow is essentially:
1. **Check state** → if not configured, delegate to start (full setup)
2. **Stop** → kill running processes
3. **Start** → delegate to `/start-servers` (which handles everything)

This means `/restart-servers` is ALWAYS safe to run, even on a fresh project. It will do the right thing.
