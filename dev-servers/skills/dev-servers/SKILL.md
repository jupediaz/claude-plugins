---
name: dev-servers
description: Automatically start, stop, or manage development servers with HTTPS dev domains. Triggers when user says "start servers", "arranca servidores", "arranca el servidor", "launch dev", "start dev", "run dev", "pon a funcionar", "inicia el proyecto", "levanta los servicios", "start the project", "run the app", "what ports are configured", "que puertos usa", "stop servers", "para los servidores", "what domain", "qué dominio", "dev URL", or asks to run/manage local development environment.
allowed-tools: Bash, Read, Write, Grep, Glob
---

# Development Servers Manager - Auto-Detection

When the user wants to start, stop, or check development servers, automatically handle it.

## Detection

Activate for phrases like:
- "start servers", "arranca servidores", "arranca el servidor"
- "launch dev", "start dev", "run dev"
- "pon a funcionar", "inicia el proyecto"
- "levanta los servicios", "start the project"
- "what ports", "que puertos", "qué puertos usa"
- "stop servers", "para los servidores"
- "restart servers", "reinicia servidores", "reinicia los servicios"
- "list servers", "lista servidores", "qué servicios hay", "server status"
- "what domain", "dev URL", "qué dominio"
- "who uses port", "a quién pertenece el puerto"

## Action

**For starting**: Invoke the `/start-servers` skill

**For stopping**: Invoke the `/stop-servers` skill

**For restarting**: Invoke the `/restart-servers` skill

**For listing/checking**: Invoke the `/list-servers` skill

**For port lookup**: Invoke the `/port-lookup` skill

## Port Calculation

If user asks about ports and `.claude/servers.json` doesn't exist, calculate and show the deterministic port range:

```bash
BASE_PORT=$(echo -n "$(basename $(pwd))" | cksum | awk '{print ($1 % 1200) * 5 + 3500}')
echo "This project's port range: $BASE_PORT-$((BASE_PORT+4))"
echo "  Web:      $BASE_PORT"
echo "  API:      $((BASE_PORT+1))"
echo "  Worker:   $((BASE_PORT+2))"
echo "  Redis:    $((BASE_PORT+3))"
echo "  Database: $((BASE_PORT+4))"
```

Tell user these are deterministic based on project name hash, ensuring no conflicts across projects.

## Domain Info

If `.claude/servers.json` exists and has a `domain` field, show the dev URLs:

```
Dev URLs for this project:
- Web:   https://dev.{domain}
- API:   https://dev.api.{domain}
```

If no domain is configured, inform the user they can add one by running `/start-servers` which will prompt for it.
