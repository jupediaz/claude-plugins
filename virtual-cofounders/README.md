# Virtual Co-founders Plugin

Tu equipo virtual de expertos para análisis de negocio, decisiones técnicas y estrategia de producto.

## 📦 Instalación

### Opción 1: Vía Marketplace Local (Recomendado)

```bash
# 1. Registrar el marketplace local
/plugin marketplace add ~/.claude/plugins/marketplace.json

# 2. Instalar el plugin
/plugin install virtual-cofounders

# 3. Usar los comandos (con namespace)
/virtual-cofounders:ayuda
```

### Opción 2: Para Desarrollo/Testing

```bash
# Lanzar Claude Code con el plugin
claude --plugin-dir ~/.claude/plugins/virtual-cofounders

# Comandos disponibles con namespace
/virtual-cofounders:ayuda
/virtual-cofounders:equipo
```

### Invocar Comandos

Todos los comandos requieren el namespace del plugin:
- `/virtual-cofounders:ayuda`
- `/virtual-cofounders:equipo`
- `/virtual-cofounders:analizar`
- `/virtual-cofounders:convocar`
- etc.

## 🎯 Qué hace

Este plugin te proporciona un equipo completo de cofundadores virtuales especializados:

### Tier 1 - Core Team (Siempre activos)
- **Cofundador**: Orchestrator principal que coordina todos los análisis
- **CFO**: Análisis financiero, mercado, competencia y pricing
- **CTO**: Stack tecnológico, arquitectura y estimaciones técnicas
- **Product Manager**: MVP definition, feature prioritization, go-to-market

### Tier 2 - Quality & Growth
- **QA Engineer**: Testing strategy, Playwright automation, quality assurance
- **Security Expert**: Vulnerability assessment, OWASP Top 10, security architecture
- **SEO Specialist**: Search optimization, meta tags, performance

### Tier 3 - Specialized (On-demand)
- **Architect**: System architecture, scalability patterns
- **Performance Engineer**: Speed optimization, bottleneck identification
- **UX Designer**: User experience, design system, accessibility

## 🚀 Comandos (Skills)

### `/analizar`
Análisis completo de una nueva idea de negocio:
- Viabilidad económica y de mercado
- Stack tecnológico recomendado
- Estimación de tiempo de MVP
- Estrategia de pricing
- Riesgos y mitigaciones

### `/brainstorm`
Sesión profunda de brainstorming con investigación de mercado y validación

### `/priorizar`
Ayuda a decidir en qué proyecto trabajar basándose en:
- ROI esperado
- Esfuerzo vs Impacto
- Fit estratégico
- Recursos disponibles

### `/review`
Revisión completa de calidad:
- QA (testing, responsive, i18n)
- Security audit
- Performance analysis
- SEO check

## 📋 Comandos

### `/ayuda`
Muestra todos los comandos, skills y agentes disponibles

### `/equipo`
Muestra el equipo completo de expertos con detalles de cada uno

### `/convocar <agente>`
Convoca a un agente específico:
```
/convocar cfo
/convocar cto
/convocar security
```

### `/consultar <proyecto>`
Consulta información sobre un proyecto específico:
```
/consultar docu-expert
/consultar lista
```

## 📊 Contexto

El plugin lee automáticamente:
- `~/.config/codelabs/projects.json` - Tus proyectos y preferencias
- `~/.config/codelabs/services.json` - Credenciales y servicios

## 🛠️ Tu Stack Preferido

- **Frontend**: Next.js 14 App Router + TypeScript + Tailwind CSS
- **Backend**: Next.js API Routes (FastAPI para Python heavy)
- **Database**: PostgreSQL (self-hosted, db.codelabs.studio)
- **Hosting**: EPYC server (Dokploy + docker-compose, todos los servicios)
- **Auth**: Keycloak @ auth.codelabs.studio
- **Email**: Mailcow @ mail.codelabs.studio
- **Payments**: Stripe
- **Storage**: Cloudflare R2

## 💡 Ejemplos de Uso

### Analizar una nueva idea
```
/analizar plataforma de búsqueda de restaurantes con IA
```

### Priorizar proyectos
```
/priorizar
```

### Review de calidad antes de lanzar
```
/review
```

### Consultar experto específico
```
/summon cfo
¿Qué pricing recomiendas para tubexperto?
```

## 🎯 Filosofía

Los agentes son:
- **Honestos**: No bullshit, análisis objetivos
- **Data-driven**: Basados en datos y research
- **Proactivos**: Te alertan de riesgos y oportunidades
- **Específicos**: Respuestas accionables, no genéricas

## 📝 Notas

- El contexto de proyectos se carga automáticamente al inicio de sesión
- Los agentes pueden invocar a otros agentes según necesidad
- Todos los análisis son específicos para tu stack y constrains
- Los agentes conocen tu infraestructura (Keycloak, Mailcow, PostgreSQL self-hosted, EPYC, etc.)
