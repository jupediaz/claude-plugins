---
description: Convoca directamente a un cofundador virtual específico para consultas rápidas
args:
  - name: agente
    description: "Nombre del agente a convocar: cofundador, cfo, cto, pm, qa, security, seo, architect, perf, ux"
    required: false
---

# /convocar [agente]

Convoca directamente a un cofundador virtual para consultas específicas.

## Uso

```bash
/convocar cfo        # Consultar al CFO
/convocar security   # Auditoría de seguridad
/convocar perf       # Análisis de performance
/convocar            # Lista agentes disponibles
```

## Agentes Disponibles

- **cofundador** - Estrategia general, coordinación de equipo
- **cfo** - Análisis financiero, pricing, mercado
- **cto** - Stack técnico, arquitectura, viabilidad
- **pm** - Producto, MVP, roadmap, GTM
- **qa** - Testing, quality assurance
- **security** - Security audit, OWASP
- **seo** - SEO optimization, meta tags, performance
- **architect** - Arquitectura de sistemas, patterns
- **perf** - Performance optimization, Core Web Vitals
- **ux** - UX design, accessibility, user flows

## Implementación

{{#if agente}}
Invoca al agente **{{agente}}** usando Task tool:

```
Task tool → {{agente}} agent
Prompt: "[La consulta del usuario]

Contexto adicional si es necesario desde projects.json o repo actual."
```

Después de que el agente responda, muestra su respuesta directamente al usuario.

{{else}}
El usuario no especificó qué agente convocar.

Muestra la lista de agentes disponibles:

```markdown
## Cofundadores Virtuales Disponibles

### 🎯 Core Team (Tier 1)
- **/convocar cofundador** - Estrategia general, decisiones de negocio
- **/convocar cfo** - Finanzas, pricing, análisis de mercado
- **/convocar cto** - Tech stack, arquitectura, viabilidad técnica
- **/convocar pm** - Product strategy, MVP, roadmap

### 🛡️ Quality Team (Tier 2)
- **/convocar qa** - Testing, quality assurance, prevención de bugs
- **/convocar security** - Security audits, OWASP compliance
- **/convocar seo** - SEO optimization, meta tags, rankings

### 🔧 Specialized Team (Tier 3)
- **/convocar architect** - System design, escalabilidad, patterns
- **/convocar perf** - Performance optimization, Core Web Vitals
- **/convocar ux** - User experience, accessibility, diseño

## Ejemplos

```bash
# Consultar sobre estrategia de pricing
/convocar cfo "¿Qué modelo de pricing recomiendas para DocuExpert?"

# Review de seguridad
/convocar security "Audita la autenticación de TubExperto"

# Optimización de performance
/convocar perf "El LCP de mi landing page está en 4s, ¿qué optimizar?"

# Feedback de UX
/convocar ux "Review del flow de onboarding de mi app"
```

## Tip

Para análisis completos, usa mejor los skills:
- **/analizar** - Análisis completo de idea (convoca CFO, CTO, PM)
- **/review** - Quality review (convoca QA, Security, Perf, SEO)
- **/brainstorm** - Sesión de brainstorming profundo
- **/priorizar** - Ayuda a decidir qué proyecto trabajar

Para ver todos los comandos disponibles:
- **/ayuda** - Lista todos los comandos y skills
```

{{/if}}
