---
description: Consulta información sobre un proyecto específico del portfolio de José usando el conocimiento centralizado
args:
  - name: proyecto
    description: "Nombre del proyecto (docu-expert, tub-experto, etc.) o 'lista' para ver todos"
    required: false
---

# /consultar [proyecto]

Consulta información sobre proyectos del portfolio de José Díaz.

## Uso

```bash
/consultar docu-expert      # Info sobre DocuExpert
/consultar tub-experto      # Info sobre TubExperto
/consultar lista            # Lista todos los proyectos
/consultar                  # Muestra ayuda y proyectos
```

## Implementación

{{#if proyecto}}

{{#if (eq proyecto "lista")}}
Lee `~/.config/codelabs/projects.json` y muestra lista de proyectos:

```markdown
## Portfolio de Proyectos - José Díaz

### 🟢 En Producción
{{#each production_projects}}
- **{{name}}** ({{domain}})
  - Stage: {{stage}}
  - Priority: {{priority}}
  - Stack: {{stack_summary}}
  - Status: {{status}}
{{/each}}

### 🟡 En Desarrollo
{{#each development_projects}}
- **{{name}}**
  - Stage: {{stage}}
  - Stack: {{stack_summary}}
{{/each}}

### 🔵 Planeados
{{#each planned_projects}}
- **{{name}}**
  - Idea: {{brief_description}}
{{/each}}

### ⚪ Pausados
{{#each paused_projects}}
- **{{name}}**
  - Reason paused: {{reason}}
{{/each}}

---

**Uso**: `/consultar [nombre-proyecto]` para ver detalles de un proyecto específico
```

{{else}}
Lee `~/.config/codelabs/projects.json` y busca el proyecto.

Si lo encuentras, muestra:

```markdown
## 📊 Proyecto: {{project_name}}

**Dominio**: {{domain}}
**Stage**: {{stage}}
**Priority**: {{priority}}
**Status**: {{status}}

---

### 🏗️ Tech Stack

**Frontend**:
{{#each stack.frontend}}
- {{this}}
{{/each}}

**Backend**:
{{#each stack.backend}}
- {{this}}
{{/each}}

**Database**:
{{#each stack.database}}
- {{this}}
{{/each}}

**Infrastructure**:
{{#each stack.infrastructure}}
- {{this}}
{{/each}}

**Auth**: {{stack.auth}}

---

### 📧 Configuración de Email

{{#if email_accounts}}
**Cuentas**:
{{#each email_accounts}}
- {{email}} ({{purpose}})
  - SMTP: {{smtp.host}}:{{smtp.port}}
  - IMAP: {{imap.host}}:{{imap.port}}
{{/each}}
{{else}}
No hay cuentas de email configuradas
{{/if}}

---

### 🗄️ Base de Datos

{{#if database}}
- **Tipo**: {{database.type}}
- **Host**: {{database.host}}
- **Database**: {{database.database}}
- **Usuario**: {{database.user}}
{{else}}
No hay base de datos configurada
{{/if}}

---

### 🔐 Keycloak (Auth)

{{#if keycloak}}
- **Realm**: {{keycloak.realm}}
- **Client ID**: {{keycloak.client_id}}
- **Admin User**: {{keycloak.admin_user}}
{{else}}
Usando auth.codelabs.studio centralizado
{{/if}}

---

### 📝 Notas

{{notes}}

---

### 💡 Acciones Disponibles

**¿Qué quieres hacer?**

- `/convocar cfo` - Analizar financials/pricing
- `/convocar cto` - Review técnico
- `/convocar security` - Security audit
- `/convocar perf` - Performance optimization
- `/convocar seo` - SEO audit
- `/review` - Quality review completo

**Editar proyecto**:
Archivo: `~/.config/codelabs/projects.json`
```

Si NO lo encuentras:

```markdown
## ❌ Proyecto no encontrado: {{proyecto}}

**Proyectos disponibles**:
{{#each available_projects}}
- {{name}} ({{domain}})
{{/each}}

**¿Crear nuevo proyecto?**

Puedo añadir este proyecto a `projects.json`. Dime:
1. ¿Qué dominio usa? (ej: proyecto.com)
2. ¿En qué stage está? (planned/development/production)
3. ¿Qué stack técnico? (o usar default de José)
```

{{/if}}

{{else}}
Usuario no especificó proyecto. Muestra ayuda:

```markdown
## 💼 Consulta de Proyectos

**Uso**: `/consultar [nombre-proyecto]`

### Proyectos Disponibles

Lee `~/.config/codelabs/projects.json` y lista proyectos con:
- Nombre
- Dominio
- Stage
- Priority (si está configurada)

### Ejemplos

```bash
/consultar docu-expert      # Ver detalles de DocuExpert
/consultar tub-experto      # Ver detalles de TubExperto
/consultar lista            # Listar todos los proyectos
```

### Información Disponible

Para cada proyecto, puedo mostrarte:
- Tech stack completo
- Configuración de email (SMTP/IMAP)
- Credenciales de base de datos
- Configuración de Keycloak auth
- Notas y contexto

### ¿Qué proyecto quieres consultar?
```

{{/if}}

## Notas de Implementación

- Lee siempre de `~/.config/codelabs/projects.json`
- NO muestres passwords directamente (censura parcialmente si necesario)
- Si proyecto tiene muchos detalles, usa formato colapsable
- Sugiere acciones relevantes basadas en el stage del proyecto

## Ejemplos de Consultas

**Consulta simple**:
```
User: /consultar docu-expert
→ Muestra info completa del proyecto
```

**Lista proyectos**:
```
User: /consultar lista
→ Lista todos los proyectos agrupados por stage
```

**Proyecto no existe**:
```
User: /consultar nuevo-proyecto
→ Ofrece crear entrada en projects.json
```

**Sin argumentos**:
```
User: /consultar
→ Muestra ayuda y proyectos disponibles
```
