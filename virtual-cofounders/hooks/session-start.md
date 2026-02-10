---
event: SessionStart
description: Carga contexto de proyectos cuando es relevante para la conversación
---

# Session Start Hook - Virtual Cofounders

Este hook se ejecuta al inicio de cada sesión para cargar contexto de proyectos **solo cuando es relevante**.

## Estrategia: Lightweight Context Loading

**NO cargues todo el contexto automáticamente**. Es demasiado token-heavy y no siempre es necesario.

**SÍ carga contexto cuando**:
- Usuario está en un directorio de proyecto conocido
- Usuario menciona un proyecto por nombre
- Usuario usa comandos de Virtual Cofounders

## Implementación

### 1. Detectar si es Relevante

Revisa el working directory:
```bash
pwd
```

Si el path contiene alguno de estos patrones, ES relevante:
- `/docu-expert/`
- `/tub-experto/`
- `/agentes/`
- Cualquier proyecto en `projects.json`

### 2. Carga Selectiva

**Si estás en un directorio de proyecto conocido:**

```markdown
<!-- CONTEXTO CARGADO AUTOMÁTICAMENTE -->

## 📂 Proyecto Actual: [Nombre del Proyecto]

Estás trabajando en **[Nombre]** ([dominio]).

**Stack**:
- Frontend: [stack.frontend[0]]
- Backend: [stack.backend[0]]
- Database: [stack.database[0]]

**Quick Actions**:
- `/review` - Quality review completo
- `/summon [agent]` - Consultar experto específico
- `/consult [project]` - Ver info de proyecto

<details>
<summary>Ver configuración completa</summary>

[Detalles del proyecto desde projects.json]

</details>

---

<!-- FIN CONTEXTO -->
```

**Si NO estás en un proyecto conocido:**

NO cargues nada. Espera a que el usuario:
- Use un comando de Virtual Cofounders
- Mencione un proyecto específico
- Pregunte sobre proyectos

## Lightweight Banner

Si decides NO cargar contexto automáticamente, muestra solo:

```markdown
💼 Virtual Cofounders disponible - usa `/summon`, `/analizar`, `/brainstorm`, `/priorizar`, o `/review`
```

Esto le recuerda al usuario que tiene el sistema disponible sin consumir tokens innecesariamente.

## Red Flags para NO Cargar

**NO cargues contexto si**:
- Usuario está en `/tmp/` o directorio random
- Sesión es para debugging de Claude Code mismo
- Usuario está explorando archivos de sistema
- Working directory es home (`~`)

## Carga Diferida

Si el usuario menciona un proyecto más tarde en la conversación, entonces:

1. Lee `projects.json` en ese momento
2. Carga solo el proyecto relevante
3. Úsalo para contexto

```markdown
[Cargo contexto de {{project}} para responder mejor...]

[Respuesta usando info del proyecto]
```

## Ejemplos

### Ejemplo 1: En proyecto conocido
```
Working Directory: ~/Dev/docu-expert
→ Carga contexto de DocuExpert automáticamente
```

### Ejemplo 2: En directorio random
```
Working Directory: ~/Downloads
→ NO carga contexto (solo banner ligero)
```

### Ejemplo 3: Usuario menciona proyecto
```
User: "Necesito mejorar el SEO de TubExperto"
→ Carga contexto de TubExperto en ese momento
→ Invoca seo-specialist agent con contexto
```

### Ejemplo 4: Usuario usa comando
```
User: "/analizar [nueva idea]"
→ Carga projects.json para contexto de portfolio
→ Ejecuta skill analizar
```

## Implementation Code

```javascript
// Pseudocode para la lógica

const workingDir = getCurrentWorkingDirectory();
const projects = readProjectsJson();

// Check if in known project
const currentProject = projects.find(p =>
  workingDir.includes(p.name) ||
  workingDir.includes(p.domain?.replace(/\./g, '-'))
);

if (currentProject) {
  // Load full context for current project
  displayProjectContext(currentProject);
} else {
  // Just show lightweight banner
  displayBanner();
}
```

## Tone

- **Minimalista**: No sobrecargues con información
- **Útil**: Carga lo necesario cuando es necesario
- **No invasivo**: El hook no debe interrumpir el flujo

---

El mejor hook es el que el usuario no nota que existe, pero le da contexto justo cuando lo necesita.
