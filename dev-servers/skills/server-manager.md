---
name: server-manager
description: Detects when user wants to start, stop, or manage development servers and follows the dev-servers protocol. Triggers on phrases like "start servers", "arranca servidores", "launch dev", "pon a funcionar", "inicia el servidor", "levanta los servicios", "run the app", "start the project"
tags: [servers, development, ports, services, start, stop]
---

# Server Manager - Automatic Detection

When you detect the user wants to start, stop, or manage development servers, follow this protocol.

## Detection Triggers

Activate when the user says things like:
- "start servers", "arranca servidores", "arranca el servidor"
- "launch dev", "start dev", "run dev"
- "pon a funcionar", "inicia el proyecto"
- "levanta los servicios", "start the project"
- "what ports are configured", "que puertos usa"
- "stop servers", "para los servidores"

## Protocol

**ALWAYS check for `.claude/servers.json` in the current project first.**

If the file exists: follow the `/start` or `/stop` command protocol accordingly.

If the file does not exist: follow the `/start` command's Step 2 (auto-detect and configure).

## Port Assignment Philosophy

The goal is **zero port collisions across all of Jose's projects**:

1. **Never use industry-default ports** (3000, 5000, 5173, 8000, 8080, 8888, etc.)
2. **Check sibling projects** for their port assignments before choosing
3. **Persist configuration** so ports are stable across sessions
4. **Group ports per project** when possible (e.g., project A uses 4700-4710, project B uses 4800-4810)

To check sibling projects for collisions:
```bash
# Find all servers.json across projects
find ~/Dev -name "servers.json" -path "*/.claude/*" -maxdepth 4 2>/dev/null
```

## Configuration File Location

Each project stores its server config at: `<project-root>/.claude/servers.json`

This file is the **single source of truth** for that project's development services, ports, and startup commands.

## Environment Variable Sync

When ports are configured in `servers.json`, ensure the corresponding `.env.local` variables match:
- `NEXT_PUBLIC_APP_URL` should use the web server port
- `NEXTAUTH_URL` should use the web server port
- `REDIS_PORT` / `REDIS_URL` should use the Redis port
- Any other port-referencing env vars

If there's a mismatch, warn the user and offer to fix it.
