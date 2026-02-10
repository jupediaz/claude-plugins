---
name: stop
description: Stop all running development servers for the current project
arguments:
  - name: service
    description: "Optional: stop only a specific service by name. Default: all services"
    required: false
    default: "all"
user_invocable: true
---

# Stop Development Servers

Stop the development environment for the current project.

**Scope**: {{ service }}

## Protocol

### Step 1: Read Configuration

Read `.claude/servers.json` from the current project root.

**If file does not exist:**
- Inform user that no server configuration was found for this project
- Suggest running `/start` first to configure servers
- Stop

### Step 2: Stop Services

Stop services in **reverse order** (highest `order` first, opposite of startup).

For each service:

1. **If service has a port**: Kill the process using that port:
   ```bash
   lsof -ti:PORT | xargs kill -9 2>/dev/null
   ```

2. **If service has a `stop` command**: Run the stop command instead (e.g., `redis-cli -p PORT shutdown`)

3. **If service has no port and no stop command** (like a worker): Find and kill by process pattern:
   ```bash
   # Try to find by the start command pattern
   ps aux | grep "<start command pattern>"
   ```

4. **Verify service is stopped**: Check the port is free or process is gone

### Step 3: Summary

```
## [Project Name] - Servers Stopped

| Service       | Port  | Status  |
|---------------|-------|---------|
| BullMQ Worker | --    | Stopped |
| Next.js       | 4721  | Stopped |
| Redis         | 6380  | Stopped |
```

### Special Cases

**If `{{ service }}` is NOT "all":**
- Only stop the matching service (case-insensitive name match)

**If a service is already stopped:**
- Show as "Already stopped" in the summary, don't error
