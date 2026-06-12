---
name: start-servers
description: Start all development servers for the current project with stable port assignments, automatic domain routing via Caddy reverse proxy, and HTTPS dev URLs
argument-hint: Optional service name (e.g., 'redis', 'web', or 'all')
disable-model-invocation: true
allowed-tools: Bash, Read, Write, Glob, Grep, AskUserQuestion
---

# Start Development Servers

Start the development environment for the current project with automatic HTTPS domain routing.

**Service to start**: $ARGUMENTS (default: all)

## Protocol

### Step 1: Read Project Server Configuration

Look for `.claude/servers.json` in the current project root.

**If `.claude/servers.json` EXISTS AND has `domain` field:**
- Read it and use the configured services, ports, commands, and domain
- Proceed to Step 4

**If `.claude/servers.json` EXISTS but MISSING `domain` field:**
- Read it (has services/ports already)
- Proceed to Step 3 (domain setup only)

**If `.claude/servers.json` DOES NOT EXIST:**
- Proceed to Step 2 (full auto-detect and configure)

### Step 2: Auto-Detect and Configure (first-time only)

Analyze the project to detect required services:

1. **Read `package.json`** - Check scripts (`dev`, `start`, `worker`), dependencies (`ioredis`/`bullmq` = Redis, `pg` = PostgreSQL)
2. **Read `.env.local` or `.env`** - Check for port configurations (`PORT=`, `REDIS_PORT=`, `DATABASE_URL=`, `NEXT_PUBLIC_APP_URL=`)
3. **Check for `docker-compose.yml`** - Additional services
4. **Check framework configs** - `next.config.*`, `vite.config.*`, `nuxt.config.*`
5. **Check for monorepo** - `apps/`, `packages/`, workspace configs in package.json

**Port Assignment - Deterministic Hash:**

Calculate base port:
```bash
BASE_PORT=$(echo -n "$(basename $(pwd))" | cksum | awk '{print ($1 % 1200) * 5 + 3500}')
echo "Base port: $BASE_PORT (range: $BASE_PORT-$((BASE_PORT+4)))"
```

**Formula**: `(cksum % 1200) * 5 + 3500`
- Range: 3500-9499
- Block: 5 ports per project
- Deterministic: same name = same port

**Port offsets:**
- +0: Web server
- +1: API server
- +2: Worker
- +3: Cache/Redis
- +4: Database

**Build initial `.claude/servers.json` (WITHOUT domain yet):**
```json
{
  "project": "<name>",
  "configured_at": "<ISO date>",
  "services": [...]
}
```

Save the file, then proceed to Step 3 for domain setup.

### Step 3: Smart Domain Proposal (CRITICAL)

This step runs whenever `servers.json` exists but has NO `domain` field.

**3a. Gather intelligence about the project:**

Collect data from ALL of these sources:
1. **Project directory name**: `basename $(pwd)` (e.g., `trichosuite`, `agenteuno`, `dancesteps`)
2. **package.json**: `name`, `homepage`, `description` fields
3. **Environment files** (.env, .env.local, .env.production): Search for `NEXT_PUBLIC_APP_URL`, `NEXTAUTH_URL`, `APP_URL`, `SITE_URL`, `BASE_URL`, `VITE_APP_URL` - extract hostnames
4. **vercel.json**: `alias` field
5. **CLAUDE.md / .claude/CLAUDE.md**: Search for domain mentions (regex: `https?://[a-zA-Z0-9.-]+\.[a-z]{2,}`)
6. **Deployment configs**: `docker-compose.epyc.yml`, `netlify.toml`, `wrangler.toml`
7. **Existing Caddy routes**: Check `/Users/josediaz/Dev/code/dev-proxy/config/routes.json`

**3b. Generate domain proposals:**

Using the gathered intelligence, propose 3-4 domain variants for the user to choose from.

**Rules for generating proposals:**
- If a real production domain was found in env files / deployment configs / CLAUDE.md, use that as the FIRST (recommended) option
- Otherwise, derive from the project directory name:
  - Clean the name: remove hyphens, underscores → camelCase or concatenated (e.g., `tricho-suite` → `trichosuite`)
  - Generate TLD variants: `.com`, `.app`, `.dev`, `.ai`, `.io`
  - Pick the 3-4 most fitting based on the project type:
    - SaaS / business apps → prefer `.com`, `.app`, `.ai`
    - Developer tools → prefer `.dev`, `.io`, `.tools`
    - AI/ML projects → prefer `.ai`, `.dev`, `.app`
    - Healthcare/medical → prefer `.com`, `.health`, `.app`
- Include one option with a different name if the project name suggests it (e.g., `trichosuite` could also be `tricho.app`)

**3c. Ask the user using AskUserQuestion:**

Present the proposals to the user. Example:

```
I need to set up the local development domain for this project.
The dev environment will use `dev.{domain}` format with HTTPS via Caddy.

Which domain do you want to use for local development?
```

Options example for a project named "trichosuite":
1. `trichosuite.com` (Recommended) - Matches project name, professional SaaS domain
2. `trichosuite.app` - Modern app-focused TLD
3. `trichosuite.ai` - AI/tech-forward positioning
4. (Other - user types custom domain)

**IMPORTANT**: The first option should have "(Recommended)" appended and should be the detected production domain if found, or the `.com` variant otherwise.

**3d. Register the chosen domain:**

Once the user selects a domain:

1. **Update `servers.json`** - Add the `domain` field and `subdomain` field to each service:
   ```json
   {
     "domain": "trichosuite.com",
     "services": [
       { "name": "API", "subdomain": "api", ... },
       { "name": "Doctor Portal", "subdomain": "doctor", ... },
       { "name": "Patient Portal", "subdomain": "patient", ... },
       { "name": "Landing", "subdomain": null, ... }
     ]
   }
   ```

2. **Subdomain inference rules** (apply to each service):
   - Service type `web` with name containing `landing`/`main`/`home`/`marketing`: subdomain = null (root → `dev.{domain}`)
   - Service type `web` with specific name (e.g., `doctor`, `admin`, `patient`, `dashboard`): subdomain = that name in lowercase
   - Service type `api`/`backend`: subdomain = `api`
   - Service type `worker`: not navigable, no subdomain
   - If only ONE web service exists: subdomain = null (it IS the main app)
   - Other: subdomain = service key/name in lowercase

3. **Update each service's `url` field** with the computed dev URL:
   - `subdomain=null` → `https://dev.{domain}`
   - `subdomain="api"` → `https://dev.api.{domain}`
   - `subdomain="doctor"` → `https://dev.doctor.{domain}`

Proceed to Step 4.

### Step 4: Port Availability Check

For each service:
1. Run `lsof -iTCP:PORT -sTCP:LISTEN -nP`
2. If FREE: continue
3. If IN USE: Ask user (kill/find new port/skip)

### Step 5: Start Services

Start in `order` sequence:

1. **ALWAYS prefix with `ulimit -n 65536 &&`** on macOS
2. If `background: true`: Use `run_in_background: true`
3. Run healthcheck if defined
4. Wait between dependent services

### Step 6: Configure Dev Proxy (Caddy)

**This step is automatic and transparent to the user.**

After all services are started, configure the Caddy reverse proxy for HTTPS dev domains.

**6a. Ensure Caddy is running:**
```bash
/Users/josediaz/Dev/code/dev-proxy/scripts/caddy-ensure.sh
```
If Caddy is not running, it will be started automatically (requires sudo for ports 80/443).

**6b. Register routes for each navigable service:**

For each service with `navigable: true`, compute the dev domain and add the route:

```bash
# Domain convention:
# subdomain=null  → dev.{domain}
# subdomain="api" → dev.api.{domain}

/Users/josediaz/Dev/code/dev-proxy/scripts/caddy-add-route.sh "dev.{computed_domain}" {port} {project_name}
```

Example for a project with domain `trichosuite.com`:
```bash
/Users/josediaz/Dev/code/dev-proxy/scripts/caddy-add-route.sh dev.trichosuite.com 5182 trichosuite
/Users/josediaz/Dev/code/dev-proxy/scripts/caddy-add-route.sh dev.api.trichosuite.com 3010 trichosuite
/Users/josediaz/Dev/code/dev-proxy/scripts/caddy-add-route.sh dev.doctor.trichosuite.com 5180 trichosuite
/Users/josediaz/Dev/code/dev-proxy/scripts/caddy-add-route.sh dev.patient.trichosuite.com 5181 trichosuite
```

This automatically:
- Adds routes to `/Users/josediaz/Dev/code/dev-proxy/config/routes.json`
- Regenerates the Caddyfile
- Reloads Caddy (zero downtime)
- Adds entries to `/etc/hosts` (requires sudo)

**6c. Sync all hosts at once (if multiple routes added):**
```bash
/Users/josediaz/Dev/code/dev-proxy/scripts/hosts-sync.sh
```

### Step 7: Summary Report

Show navigable HTTPS dev URLs prominently:

```
## [Project Name] - Development Environment

| Service        | Port | Status | Dev URL                              |
|----------------|------|--------|--------------------------------------|
| Landing        | 5182 | Ready  | https://dev.trichosuite.com          |
| API            | 3010 | Ready  | https://dev.api.trichosuite.com      |
| Doctor Portal  | 5180 | Ready  | https://dev.doctor.trichosuite.com   |
| Patient Portal | 5181 | Ready  | https://dev.patient.trichosuite.com  |

### Dev URLs (HTTPS)
- **Landing**: https://dev.trichosuite.com
- **API**: https://dev.api.trichosuite.com
- **Doctor Portal**: https://dev.doctor.trichosuite.com
- **Patient Portal**: https://dev.patient.trichosuite.com

### Note
First time using HTTPS dev domains? You may need to accept Caddy's local certificate in your browser.
```

**IMPORTANT**: Always show the `https://dev.{domain}` URLs as the primary way to access services. NEVER show `http://localhost:{port}` - the whole point is to use real domain names.

### Edge Cases

**Multiple web apps (monorepo)**:
- If the project has multiple web apps (e.g., `apps/doctor`, `apps/patient`, `apps/landing`):
  - Each gets its own subdomain based on directory/service name
  - The "main" or "landing" app gets the root domain (subdomain=null)
  - Others get descriptive subdomains

**No navigable services**:
- If only backend services (workers, redis, etc.), skip Caddy setup
- Just show ports in the summary

**Domain already configured but services changed**:
- Re-read services from servers.json
- Apply subdomain inference to any NEW services lacking subdomain
- Don't re-ask for the domain
