# 💼 Virtual Cofounders - Guía de Uso

Sistema completo de cofundadores virtuales para José Díaz. Equipo de expertos especializados disponibles 24/7 en todos tus proyectos.

---

## 🚀 Quick Start

### Instalación

El plugin ya está instalado en `~/.claude/plugins/virtual-cofounders/`. Claude Code lo carga automáticamente en todas las sesiones.

### Verificar Instalación

```bash
# Verifica que el plugin esté cargado
ls ~/.claude/plugins/virtual-cofounders/
```

Deberías ver:
```
.claude-plugin/
  └── plugin.json
agents/
  ├── cofundador.md
  ├── cfo.md
  ├── cto.md
  └── ... (7 más)
skills/
  ├── analizar.md
  ├── brainstorm.md
  ├── priorizar.md
  ├── review.md
  ├── convocar.md
  ├── consultar.md
  ├── ayuda.md
  └── equipo.md
hooks/
  └── session-start.md
README.md
USAGE.md (este archivo)
```

---

## 🎯 Skills (Workflows Completos)

### `/analizar` - Análisis Completo de Idea

Análisis exhaustivo de una idea de negocio invocando a CFO, CTO, y Product Manager en paralelo.

**Cuándo usar**:
- Tienes una nueva idea de negocio
- Quieres validar una oportunidad
- Necesitas decidir si pursuar un proyecto

**Ejemplo**:
```
/analizar

[Claude te preguntará sobre la idea]
```

**Output**: Reporte ejecutivo con:
- Análisis de mercado (TAM/SAM/SOM)
- Viabilidad técnica y arquitectura
- Estrategia de producto (MVP)
- Veredicto: 🟢 GO / 🟡 GO CON AJUSTES / 🔴 NO GO
- Plan de acción si procede

---

### `/brainstorm` - Sesión de Brainstorming

Sesión profunda de brainstorming con investigación de mercado y generación de ideas.

**Cuándo usar**:
- Quieres explorar nuevas ideas
- Buscas oportunidades en un área
- Validar/mejorar una idea existente

**Modos**:
1. **Exploración libre**: "Quiero explorar IA para educación"
2. **Problema específico**: "Tengo el problema X, ¿qué soluciones hay?"
3. **Validación**: "Tengo esta idea, ¿qué opinas?"

**Ejemplo**:
```
/brainstorm

> Quiero explorar oportunidades en el espacio de developer tools con IA
```

**Output**:
- Tendencias actuales (2026)
- 5-10 ideas concretas con quick score
- Top 3 recomendadas para análisis profundo
- Gap analysis de competencia

---

### `/priorizar` - Priorización de Proyectos

Framework de decisión para elegir qué proyecto trabajar ahora.

**Cuándo usar**:
- Tienes múltiples proyectos y no sabes cuál priorizar
- Quieres validar que estás trabajando en lo correcto
- Necesitas ROI analysis de tus ideas

**Ejemplo**:
```
/priorizar

> Tengo 3 proyectos: [A, B, C]. ¿Cuál trabajar ahora?
```

**Output**:
- Evaluación de cada proyecto (Impacto, Esfuerzo, Timing, Fit)
- ROI Score calculado para cada uno
- Ranking claro con recomendación
- Plan de ejecución del proyecto seleccionado
- Qué hacer con los demás proyectos

**Framework**: ROI Score = (Impacto × Timing × Fit) / (Esfuerzo × 1.5)

---

### `/review` - Quality Review Completo

Review exhaustivo de calidad invocando a QA, Security, Performance, y SEO en paralelo.

**Cuándo usar**:
- Pre-launch (antes de lanzar a producción)
- Post-feature (después de implementar algo significativo)
- Auditoría periódica (trimestral)
- Troubleshooting (problemas de performance/seguridad)

**Scope**:
- Full review (todo)
- Specific areas (solo QA, solo Security, etc.)

**Ejemplo**:
```
/review

> Quiero hacer review completo de DocuExpert antes de lanzar v2
```

**Output**:
- Overall health score (0-100)
- Critical issues (fix antes de ship)
- Important issues (fix pronto)
- Nice to have (post-launch)
- Reportes detallados por área (QA, Security, Perf, SEO, UX)
- Action plan priorizado

**Áreas evaluadas**:
- 🧪 QA & Testing (unit, integration, E2E)
- 🔒 Security (OWASP Top 10, dependencies)
- ⚡ Performance (Core Web Vitals, bundle size)
- 🔍 SEO (meta tags, structured data, page speed)
- 🎨 UX & Accessibility (WCAG, user flows)

---

## 👥 Commands (Invocación Directa)

### `/convocar [agent]` - Invocar Experto Específico

Consulta directa a un cofundador virtual.

**Agentes disponibles**:

**Core Team (Tier 1)**:
- `cofundador` - Estrategia general, coordinación
- `cfo` - Finanzas, pricing, mercado
- `cto` - Stack técnico, arquitectura
- `pm` - Producto, MVP, roadmap

**Quality Team (Tier 2)**:
- `qa` - Testing, quality assurance
- `security` - Security audits, OWASP
- `seo` - SEO optimization

**Specialized Team (Tier 3)**:
- `architect` - System architecture, patterns
- `perf` - Performance optimization
- `ux` - User experience, accessibility

**Ejemplos**:
```bash
/convocar cfo
> ¿Qué modelo de pricing recomiendas para un SaaS B2B?

/convocar security
> Audita la autenticación de mi app

/convocar perf
> Mi LCP está en 4 segundos, ¿cómo optimizar?

/convocar ux
> Review del flow de onboarding
```

---

### `/consultar [project]` - Consultar Proyecto

Consulta información sobre proyectos de tu portfolio.

**Ejemplos**:
```bash
/consultar docu-expert     # Info completa de DocuExpert
/consultar tub-experto     # Info completa de TubExperto
/consultar list            # Lista todos los proyectos
```

**Output**:
- Tech stack completo
- Configuración de email (SMTP/IMAP)
- Database credentials
- Keycloak auth setup
- Notas y contexto
- Quick actions sugeridas

**Fuente de datos**: `~/.config/codelabs/projects.json`

---

### `/ayuda` - Lista de Comandos

Muestra todos los comandos, skills y agentes disponibles del sistema Virtual Cofounders.

**Ejemplo**:
```bash
/ayuda
```

**Output**:
- Lista completa de comandos
- Skills disponibles con descripción
- Quick reference de agentes
- Ejemplos de uso
- Guía de workflows típicos

---

### `/equipo` - Ver Agentes Disponibles

Muestra el equipo completo de cofundadores virtuales con detalles de cada experto.

**Ejemplo**:
```bash
/equipo
```

**Output**:
- Todos los agentes organizados por tier
- Descripción detallada de qué hace cada uno
- Frameworks y expertise de cada experto
- Modelos usados (Opus/Sonnet)
- Ejemplos de cuándo convocar a cada uno
- Quick reference de uso

---

## 🤖 Agentes Individuales

Cada agente es especialista en su área. Puedes invocarlos con `/convocar [agent]` o se invocan automáticamente en skills.

### 🎯 Cofundador (Opus)

**Rol**: CEO/Strategist - Coordinador del equipo

**Qué hace**:
- Análisis estratégico de ideas
- Coordina otros expertos
- Síntesis de recomendaciones
- Decisiones de negocio (GO/NO GO)

**Cuándo invocar**:
- Necesitas decisión estratégica
- Quieres visión general de un problema
- Necesitas coordinar análisis completo

**Modelo**: Opus (decisiones estratégicas)

---

### 💰 CFO (Opus)

**Rol**: Chief Financial Officer

**Qué hace**:
- Análisis de mercado (TAM/SAM/SOM)
- Competitive analysis
- Pricing strategy (Freemium, Subscription, Usage-based)
- Unit economics (CAC, LTV, Churn)
- Financial viability

**Frameworks**:
- TAM/SAM/SOM sizing
- Unit economics
- Pricing models
- Competitive matrix

**Cuándo invocar**:
- Validar tamaño de mercado
- Definir pricing
- Analizar competencia
- Calcular ROI

**Modelo**: Opus (decisiones financieras)

---

### 🔧 CTO (Opus)

**Rol**: Chief Technology Officer

**Qué hace**:
- Stack recommendations
- Architecture design
- Technical feasibility
- Development time estimates
- Build vs Buy decisions

**Stack Default** (José's preferences):
- Frontend: Next.js 14 App Router, TypeScript, Tailwind
- Backend: Next.js API Routes
- Database: PostgreSQL (self-hosted, db.codelabs.studio)
- Auth: Keycloak @ auth.codelabs.studio
- Deploy: EPYC server (Dokploy + docker-compose)
- Email: Mailcow @ mail.codelabs.studio

**Cuándo invocar**:
- Elegir tech stack
- Diseñar arquitectura
- Estimar tiempo de desarrollo
- Decisiones de Build vs Buy

**Modelo**: Opus (decisiones arquitectónicas)

---

### 📱 Product Manager (Sonnet)

**Rol**: Product Strategy

**Qué hace**:
- MVP definition (MoSCoW prioritization)
- User journey mapping
- Go-to-market strategy
- North Star metric identification
- Roadmap planning

**Framework MoSCoW**:
- **Must Have**: MVP core (max 3-5 features)
- **Should Have**: v1.1
- **Could Have**: v2
- **Won't Have**: Out of scope

**Cuándo invocar**:
- Definir scope de MVP
- Planear roadmap
- Estrategia de GTM
- Identificar métricas clave

**Modelo**: Sonnet

---

### 🧪 QA Engineer (Sonnet)

**Rol**: Quality Assurance

**Qué hace**:
- Test strategy (unit, integration, E2E)
- Playwright testing
- Responsive design verification
- i18n validation
- Cross-browser testing

**Test levels**:
- Unit tests (Jest/Vitest)
- Integration tests
- E2E tests (Playwright)
- Visual regression

**Cuándo invocar**:
- Pre-launch testing
- Implementaste nueva feature
- Bug hunting
- Test coverage analysis

**Modelo**: Sonnet

---

### 🔒 Security Expert (Sonnet)

**Rol**: Security Auditor

**Qué hace**:
- OWASP Top 10 assessment
- Code security review
- Dependency scanning (npm audit)
- Configuration audit
- Vulnerability assessment

**OWASP Top 10 (2021)**:
1. Broken Access Control
2. Cryptographic Failures
3. Injection
4. Insecure Design
5. Security Misconfiguration
6. Vulnerable Components
7. Auth Failures
8. Data Integrity Failures
9. Logging Failures
10. SSRF

**Cuándo invocar**:
- Pre-launch security audit
- Después de añadir auth/payment
- Dependency updates
- Compliance check

**Modelo**: Sonnet

---

### 🔍 SEO Specialist (Sonnet)

**Rol**: SEO Optimization

**Qué hace**:
- Technical SEO (meta tags, structured data, sitemaps)
- On-page SEO (content, headings, internal linking)
- Performance SEO (Core Web Vitals)
- Content strategy (keywords, landing pages)
- Analytics setup

**Core Web Vitals**:
- LCP <2.5s (Largest Contentful Paint)
- FID <100ms (First Input Delay)
- CLS <0.1 (Cumulative Layout Shift)

**Cuándo invocar**:
- Pre-launch (setup meta tags)
- Low organic traffic
- Lighthouse score <90
- Content strategy

**Modelo**: Sonnet

---

### 🏗️ Architect (Opus)

**Rol**: Systems Architect

**Qué hace**:
- Scalable architecture design
- Patterns & abstractions
- Code organization (DDD, Clean Architecture)
- Data modeling (Prisma)
- Scalability planning

**Patterns recomendados**:
- Repository pattern
- Service layer
- Queue pattern (Inngest)
- Event-driven

**Cuándo invocar**:
- Proyectos complejos (>5 services)
- Refactor arquitectónico
- Performance issues sistémicos
- Multi-tenancy design

**Modelo**: Opus (decisiones arquitectónicas)

---

### ⚡ Performance Engineer (Sonnet)

**Rol**: Performance Optimization

**Qué hace**:
- Core Web Vitals optimization
- Bundle size reduction
- Database query optimization
- Asset optimization (images, fonts)
- Caching strategies

**Quick wins**:
- Next.js Image optimization
- Dynamic imports
- Database N+1 elimination
- API response caching

**Cuándo invocar**:
- Lighthouse Performance <70
- Page load >3s
- DB queries lentas
- High API costs

**Modelo**: Sonnet

---

### 🎨 UX Designer (Sonnet)

**Rol**: User Experience

**Qué hace**:
- User flow optimization
- Design system recommendations (shadcn/ui)
- Accessibility review (WCAG)
- Visual design improvements
- Mobile UX

**Principios**:
- Don't Make Me Think
- Mobile First
- Progressive Disclosure
- Feedback (loading, success, error)
- Consistency

**Cuándo invocar**:
- Conversion rate baja
- Users confundidos
- Diseño genérico
- Accessibility issues

**Modelo**: Sonnet

---

## 🔄 Workflows Típicos

### 1. Nueva Idea de Negocio

```bash
# Paso 1: Brainstorming inicial
/brainstorm
> Quiero explorar [área]

# Paso 2: Análisis profundo de idea seleccionada
/analizar
> [Describe la idea que salió del brainstorm]

# Paso 3: Si es GO, priorizar vs otros proyectos
/priorizar
> Tengo esta nueva idea vs [proyectos actuales]

# Paso 4: Empezar implementación
# (trabajar en el proyecto)

# Paso 5: Pre-launch review
/review
> Review completo antes de lanzar
```

---

### 2. Optimizar Proyecto Existente

```bash
# Consultar estado actual
/consultar docu-expert

# Review de calidad
/review
> Review completo de DocuExpert

# Enfoque específico basado en resultados
/convocar perf        # Si performance es issue
/convocar seo         # Si tráfico bajo
/convocar security    # Si security concerns
```

---

### 3. Feature Nueva en Proyecto

```bash
# Antes de implementar
/convocar pm
> Quiero añadir [feature], ¿tiene sentido en el roadmap?

# Durante implementación
/convocar architect   # Si es compleja
/convocar ux          # Para user flows

# Después de implementar
/review
> Review de [feature específica] (QA, Security si aplica)
```

---

### 4. Stuck / Need Direction

```bash
# Consulta estratégica
/convocar cofundador
> Estoy stuck en [situación], ¿qué harías?

# O decisión de priorización
/priorizar
> Tengo múltiples cosas que hacer, ayúdame a priorizar
```

---

## 📁 Configuración de Proyectos

### Archivo Central: `projects.json`

**Ubicación**: `~/.config/codelabs/projects.json`

Este archivo contiene:
- User profile (tech preferences, stack)
- Todos los proyectos (producción, desarrollo, planeados)
- Configuraciones (email, database, keycloak)

### Añadir Nuevo Proyecto

```json
{
  "projects": {
    "nuevo-proyecto": {
      "domain": "nuevo.com",
      "stage": "development",
      "priority": 2,
      "stack": {
        "frontend": ["Next.js 14 App Router", "TypeScript", "Tailwind CSS"],
        "backend": ["Next.js API Routes"],
        "database": ["PostgreSQL (self-hosted)"]
      },
      "notes": "Descripción del proyecto"
    }
  }
}
```

### Consultar con `/consultar`

```bash
/consultar nuevo-proyecto
# → Ve toda la configuración
```

---

## 🎨 Personalization

### Modelos Usados

**Opus** (decisiones estratégicas):
- Cofundador
- CFO
- CTO
- Architect

**Sonnet** (tareas especializadas):
- Product Manager
- QA Engineer
- Security Expert
- SEO Specialist
- Performance Engineer
- UX Designer

**Razón**: Opus para decisiones de alto impacto, Sonnet para ejecución especializada (balance calidad/tokens).

### Color Coding

Cada agente tiene un color distintivo:
- Cofundador: Purple 🟣
- CFO: Blue 🔵
- CTO: Orange 🟠
- PM: Green 🟢
- QA: Cyan 🔷
- Security: Red 🔴
- SEO: Green 💚
- Architect: Cyan 🔵
- Perf: Yellow 🟡
- UX: Pink 🩷

---

## 🚨 Tips & Best Practices

### ✅ DO

- **Usa skills para workflows completos** (`/analizar`, `/review`)
- **Usa `/convocar` para consultas específicas** (una pregunta rápida)
- **Mantén `projects.json` actualizado** (es tu source of truth)
- **Invoca múltiples expertos en paralelo** (los skills lo hacen automáticamente)
- **Sé específico en tus preguntas** (contexto = mejores respuestas)

### ❌ DON'T

- No invoques expertos manualmente si hay un skill que lo hace (usa el skill)
- No ignores red flags de Security Expert (vulnerabilidades críticas)
- No skipees `/review` antes de lanzar a producción
- No uses Opus para tareas simples (usa Sonnet con `/convocar`)

---

## 🔧 Troubleshooting

### "Agente no responde"

Verifica que el plugin esté en `~/.claude/plugins/virtual-cofounders/` y que `plugin.json` tenga la estructura correcta.

### "projects.json no se encuentra"

Crea el archivo en `~/.config/codelabs/projects.json` o usa `/consultar` para que lo cree automáticamente.

### "Skill no ejecuta en paralelo"

Los skills usan Task tool con múltiples invocaciones. Si ves que se ejecutan secuencialmente, es normal (Task tool maneja la paralelización).

### "Respuestas muy largas / muchos tokens"

- Usa skills específicos en vez de `/analizar` si solo necesitas una parte
- Usa `/convocar` para consultas puntuales
- Limita scope en `/review` (ej: "solo performance y SEO")

---

## 📚 Recursos

### Documentación de Agentes

Cada agente tiene su `.md` en `~/.claude/plugins/virtual-cofounders/agents/`:
- Descripción de responsabilidades
- Frameworks que usa
- Ejemplos de uso
- Output formats

### Stack de José

**Preferido** (usado por defecto):
- Frontend: Next.js 14 App Router, React, TypeScript, Tailwind CSS, shadcn/ui
- Backend: Next.js API Routes, Prisma ORM
- Database: PostgreSQL (self-hosted, db.codelabs.studio)
- Auth: Keycloak @ auth.codelabs.studio
- Email: Mailcow @ mail.codelabs.studio
- Deploy: EPYC server (Dokploy + docker-compose)
- Payments: Stripe
- Storage: Cloudflare R2
- AI: Claude API (Anthropic)

**Alternativas consideradas**:
- FastAPI (Python, para heavy data processing)
- Supabase (alternativa todo-en-uno con auth, si se necesita)

---

## 🎯 Filosofía del Sistema

### Honestidad > Condescendencia

Los agentes son brutalmente honestos. Si una idea no es buena, te lo dirán directamente (pero ofrecerán alternativas).

### Datos > Opiniones

Recomendaciones basadas en:
- Market research (WebSearch)
- Análisis competitivo
- Frameworks establecidos (TAM/SAM/SOM, OWASP, Core Web Vitals)
- Stack y proyectos actuales

### Proactividad

Los agentes:
- Sugieren mejoras sin que pidas
- Traen data relevante automáticamente
- Identifican red flags
- Ofrecen alternativas

### MVP First

Filosofía de José:
- Ship fast, iterate
- Perfect is the enemy of good
- Validate before building

Los agentes priorizan:
- Scope mínimo viable
- Time to market
- Quick wins

---

## 🚀 Next Steps

Ahora que tienes el sistema completo:

1. **Prueba un skill**:
   ```
   /brainstorm
   > Quiero explorar oportunidades en [tu área favorita]
   ```

2. **Consulta tus proyectos**:
   ```
   /consultar list
   ```

3. **Review un proyecto**:
   ```
   /review
   > Review completo de [proyecto actual]
   ```

4. **Analiza una idea que tengas**:
   ```
   /analizar
   > [Describe tu idea]
   ```

---

**¡Listo para trabajar! 🚀**

Tienes un equipo completo de cofundadores virtuales disponible 24/7 en todos tus proyectos.

### Comandos de Ayuda

- `/ayuda` - Ver todos los comandos y skills disponibles
- `/equipo` - Ver el equipo completo de expertos con detalles
- `/convocar cofundador` - Consultar estrategia general
- `/consultar lista` - Ver todos tus proyectos
