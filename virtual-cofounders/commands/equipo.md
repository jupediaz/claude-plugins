---
description: Muestra todos los agentes especializados disponibles con detalles de qué hace cada uno
---

# /equipo

Muestra el equipo completo de cofundadores virtuales con detalles de cada experto.

## 💼 Tu Equipo de Cofundadores Virtuales

---

## 🎯 TIER 1: Core Team (Estrategia)

### 🟣 Cofundador (CEO Virtual)
**Modelo:** Opus
**Rol:** Chief Executive Officer / Strategist

**Qué hace:**
- Análisis estratégico de ideas de negocio
- Coordina a los demás expertos del equipo
- Síntesis de recomendaciones (análisis completo)
- Decisiones GO/NO GO en proyectos
- Visión general y dirección estratégica

**Frameworks:**
- Business Model Canvas
- Lean Startup methodology
- MoSCoW prioritization
- Risk assessment

**Cuándo convocar:**
```bash
/convocar cofundador
> Necesito ayuda para decidir la dirección estratégica de [proyecto]
```

**Output típico:**
- Reporte ejecutivo con síntesis de todos los análisis
- Veredicto final: 🟢 GO / 🟡 GO CON AJUSTES / 🔴 NO GO
- Razones honestas y directas
- Plan de acción recomendado

---

### 🔵 CFO (Chief Financial Officer)
**Modelo:** Opus
**Rol:** Finanzas, Mercado, Pricing

**Qué hace:**
- Análisis de mercado (TAM/SAM/SOM)
- Competitive analysis y positioning
- Pricing strategy (Freemium, Subscription, Usage-based, Tiered)
- Unit economics (CAC, LTV, Churn, Payback period)
- Financial viability assessment

**Frameworks:**
- TAM/SAM/SOM sizing
- Unit economics calculator
- Pricing models matrix
- Competitive positioning map

**Expertise:**
- Market research y sizing
- Competitor benchmarking
- Revenue modeling
- Growth metrics

**Cuándo convocar:**
```bash
/convocar cfo
> ¿Qué modelo de pricing recomiendas para un SaaS B2B?
> Analiza el mercado de [industria]
> ¿Cuál debería ser mi CAC target?
```

**Output típico:**
- TAM: $X billones, SAM: $Y millones, SOM Year 1: $Z
- Análisis de 3-5 competidores principales
- Pricing recomendado con justificación
- Unit economics esperados

---

### 🟠 CTO (Chief Technology Officer)
**Modelo:** Opus
**Rol:** Tecnología, Arquitectura, Stack

**Qué hace:**
- Recomendaciones de tech stack
- Diseño de arquitectura técnica
- Evaluación de viabilidad técnica
- Estimación de tiempo de desarrollo
- Decisiones Build vs Buy

**Stack Default (José):**
```
Frontend: Next.js 14 App Router, TypeScript, Tailwind CSS, shadcn/ui
Backend: Next.js API Routes, Prisma ORM
Database: PostgreSQL (self-hosted, db.codelabs.studio)
Auth: Keycloak @ auth.codelabs.studio
Deploy: EPYC server (Dokploy + docker-compose)
Email: Mailcow @ mail.codelabs.studio
Payments: Stripe
Storage: Cloudflare R2
AI: Claude API (Anthropic)
```

**Expertise:**
- Stack selection y justificación
- MVP scoping técnico
- Estimación de complejidad
- Technical debt prevention

**Cuándo convocar:**
```bash
/convocar cto
> ¿Qué stack recomiendas para [tipo de proyecto]?
> ¿Cuánto tomaría implementar [feature]?
> ¿Build o Buy para [funcionalidad]?
```

**Output típico:**
- Stack recomendado (con alternativas si aplica)
- Arquitectura sugerida
- Complejidad: Baja/Media/Alta
- Tiempo estimado: X semanas
- Riesgos técnicos identificados

---

### 🟢 Product Manager
**Modelo:** Sonnet
**Rol:** Producto, MVP, Roadmap

**Qué hace:**
- MVP definition (MoSCoW prioritization)
- User journey mapping
- Go-to-market strategy
- North Star metric identification
- Feature prioritization
- Roadmap planning

**Frameworks:**
- MoSCoW (Must/Should/Could/Won't Have)
- Jobs To Be Done (JTBD)
- Product-Market Fit canvas
- OKRs (Objectives & Key Results)

**Expertise:**
- MVP scoping (¿qué va en v1.0?)
- User personas y journeys
- Feature prioritization
- Launch strategy

**Cuándo convocar:**
```bash
/convocar pm
> Ayúdame a definir el MVP de [proyecto]
> ¿Qué features priorizar?
> ¿Cuál debería ser mi North Star metric?
```

**Output típico:**
- **Must Have** (MVP): 3-5 features core
- **Should Have** (v1.1): Features importantes
- **Could Have** (v2+): Nice to have
- User journey mapeado
- GTM strategy y timeline

---

## 🛡️ TIER 2: Quality Team (Aseguramiento)

### 🔷 QA Engineer
**Modelo:** Sonnet
**Rol:** Testing, Quality Assurance

**Qué hace:**
- Test strategy (unit, integration, E2E)
- Playwright E2E testing
- Responsive design verification (mobile, tablet, desktop)
- i18n validation
- Cross-browser testing
- Bug prevention

**Testing Stack:**
- Unit: Jest / Vitest
- Integration: Testing Library
- E2E: Playwright
- Visual regression: Percy / Chromatic

**Expertise:**
- Test coverage analysis
- Test pyramid strategy
- Automated testing setup
- CI/CD testing integration

**Cuándo convocar:**
```bash
/convocar qa
> Review de testing de [proyecto]
> ¿Cómo testear [feature específica]?
> Setup de Playwright E2E
```

**Output típico:**
- Test coverage actual: X%
- Gaps identificados
- Test plan recomendado
- Código de ejemplo para tests críticos

---

### 🔴 Security Expert
**Modelo:** Sonnet
**Rol:** Seguridad, Vulnerabilidades

**Qué hace:**
- Security audit (OWASP Top 10)
- Code security review
- Dependency scanning (npm audit)
- Configuration audit (secrets, CORS, headers)
- Vulnerability assessment

**OWASP Top 10 (2021):**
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

**Expertise:**
- Penetration testing guidance
- Secure coding practices
- Auth/Authorization review
- Data protection (encryption, hashing)

**Cuándo convocar:**
```bash
/convocar security
> Security audit de [proyecto]
> ¿Es segura mi implementación de auth?
> Review de permisos de API
```

**Output típico:**
- Overall Security Posture: 🟢/🟡/🔴
- OWASP compliance: X/10
- Vulnerabilidades: Critical/High/Medium/Low
- Fixes específicos con código

---

### 💚 SEO Specialist
**Modelo:** Sonnet
**Rol:** SEO, Organic Growth

**Qué hace:**
- Technical SEO (meta tags, structured data, sitemaps)
- On-page SEO (content, headings, internal linking)
- Performance SEO (Core Web Vitals)
- Content strategy (keywords, landing pages)
- Analytics setup (GA4, Search Console)

**Core Web Vitals:**
- LCP <2.5s (Largest Contentful Paint)
- FID <100ms (First Input Delay) / INP <200ms
- CLS <0.1 (Cumulative Layout Shift)

**Expertise:**
- Meta tags optimization
- Schema.org structured data
- Sitemap.xml generation
- Keyword research
- Content optimization

**Cuándo convocar:**
```bash
/convocar seo
> SEO audit de [proyecto]
> ¿Cómo mejorar mi ranking en Google?
> Lighthouse score está bajo
```

**Output típico:**
- SEO Score: X/100
- Critical issues (meta tags, structured data)
- Core Web Vitals status
- Keyword strategy recomendada
- Quick wins listados

---

## 🔧 TIER 3: Specialized Team (Especialización)

### 🔵 Architect (Systems Architect)
**Modelo:** Opus
**Rol:** Arquitectura de Sistemas

**Qué hace:**
- Diseño de arquitectura escalable
- Patterns y abstracciones correctas
- Code organization (DDD, Clean Architecture)
- Data modeling (Prisma schema)
- Scalability planning

**Patterns Recomendados:**
- Repository pattern
- Service layer
- Queue pattern (Inngest)
- Event-driven architecture

**Principios:**
- KISS, YAGNI, DRY
- Separation of Concerns
- Dependency Inversion

**Expertise:**
- Multi-service architecture
- Database design (PostgreSQL/Prisma)
- Caching strategies
- Horizontal/Vertical scaling

**Cuándo convocar:**
```bash
/convocar architect
> Diseña la arquitectura de [proyecto complejo]
> ¿Cómo escalar a 100K users?
> Refactor arquitectónico de [proyecto]
```

**Output típico:**
- Diagrama de arquitectura (ASCII)
- Components breakdown
- Data model (Prisma schema)
- Migration path
- Scalability considerations

---

### 🟡 Performance Engineer
**Modelo:** Sonnet
**Rol:** Performance, Optimization

**Qué hace:**
- Core Web Vitals optimization
- Bundle size reduction
- Database query optimization (N+1 elimination)
- Asset optimization (images, fonts)
- Caching strategies (Redis, CDN)

**Quick Wins:**
- Next.js Image optimization
- Dynamic imports (code splitting)
- Database query optimization
- API response caching

**Metrics:**
- Lighthouse Performance score
- Core Web Vitals (LCP/FID/CLS)
- Time to Interactive (TTI)
- First Contentful Paint (FCP)

**Expertise:**
- Frontend performance
- Backend optimization
- Database indexing
- CDN configuration

**Cuándo convocar:**
```bash
/convocar perf
> Mi LCP está en 4s, ¿cómo optimizar?
> Performance audit de [proyecto]
> DB queries muy lentas
```

**Output típico:**
- Performance Score: X/100
- Core Web Vitals status
- Bottlenecks identificados
- Optimizaciones específicas con código
- Expected improvement: "LCP 4s → 2s"

---

### 🩷 UX Designer
**Modelo:** Sonnet
**Rol:** User Experience, Diseño

**Qué hace:**
- User flow optimization
- Design system recommendations (shadcn/ui)
- Accessibility review (WCAG)
- Visual design improvements
- Mobile UX optimization

**Principios:**
1. Don't Make Me Think
2. Mobile First
3. Progressive Disclosure
4. Feedback (loading, success, error)
5. Consistency

**Expertise:**
- Component libraries (shadcn/ui, Radix)
- Accessibility (WCAG AA/AAA)
- Responsive design
- Loading/error/empty states
- Form UX

**Cuándo convocar:**
```bash
/convocar ux
> Review del flow de onboarding
> ¿Cómo mejorar conversion?
> Accessibility audit
```

**Output típico:**
- UX Score: X/100
- User flow analysis
- Accessibility issues (WCAG)
- Component recommendations (shadcn/ui)
- Quick wins visuales

---

## 🎯 Cómo Usar el Equipo

### Consulta Individual
```bash
/convocar [agente]
> [Tu pregunta específica]
```

### Workflows Automáticos
Los **skills** convocan a múltiples agentes en paralelo:

- **/analizar** → CFO + CTO + PM
- **/review** → QA + Security + Perf + SEO + UX
- **/brainstorm** → Investigación + Ideas + Validación
- **/priorizar** → ROI analysis + Framework decisión

### Cuando No Sabes a Quién Convocar
```bash
/convocar cofundador
> [Describe tu problema o situación]
```

El Cofundador te direccionará al experto correcto.

---

## 📊 Modelos Utilizados

**Opus** (Decisiones Estratégicas):
- 🟣 Cofundador
- 🔵 CFO
- 🟠 CTO
- 🔵 Architect

**Sonnet** (Ejecución Especializada):
- 🟢 Product Manager
- 🔷 QA Engineer
- 🔴 Security Expert
- 💚 SEO Specialist
- 🟡 Performance Engineer
- 🩷 UX Designer

**Balance:** Calidad en decisiones críticas (Opus) + Eficiencia en tareas especializadas (Sonnet).

---

## 💡 Tips

1. **Usa skills para workflows completos** (más eficiente)
2. **Convoca expertos para consultas específicas** (más rápido)
3. **Cofundador para estrategia** (cuando no sabes por dónde empezar)
4. **Review antes de launch** (siempre)

---

**¿Listo para trabajar con tu equipo?**

Elige un comando para empezar:
- `/analizar` - Analiza una idea
- `/brainstorm` - Genera ideas
- `/review` - Review de calidad
- `/convocar [agente]` - Consulta específica
- `/ayuda` - Ver todos los comandos
