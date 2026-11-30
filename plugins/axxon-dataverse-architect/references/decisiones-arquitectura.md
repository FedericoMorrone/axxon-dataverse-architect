# Decisiones de arquitectura del plugin (resumen empaquetado)

Resumen de los ADR de `axxon-dataverse-architect` que las skills citan. Los ADR completos viven
en `docs/` del repo, que **no** viaja con el plugin: acá está lo que una skill necesita para
actuar. Si un ADR cambia, se actualiza este resumen en el mismo PR.

| ADR | Estado | Decisión en una línea |
|---|---|---|
| ADR-001 | Aceptado | Cada operación tiene un canal fijo; el agente solo escribe en DEV, TEST/PROD van por pipeline con gate |
| ADR-002 | Aceptado | Una instancia del MCP Server propio por cliente; una org de ADO de Axxon con un Project por cliente |
| ADR-003 | Aceptado | Skills en formato Claude Skill, skill conductora, contexto del proyecto en archivos del Project |
| ADR-004 | Aceptado (MVP) | MCP Apps con 3 widgets en HTML/CSS/JS vanilla (form, vista, sitemap) |
| ADR-005 | Aceptado | Los ADR del proyecto del cliente se registran en la wiki de proyecto de ADO (`adr-recorder`) |
| ADR-006 | Aceptado | Low-code primero; pro-code solo con criterio explícito y tres puertas de validación |

## ADR-001 — Canales de ejecución

| Operación | Canal |
|---|---|
| Metadata, forms, vistas, business rules | Web API / herramientas del agente, **solo contra DEV** |
| Seguridad (roles, BU, teams, field security) | XML de solución versionado en git, revisado por PR |
| Environment variables / connection references | `pac solution create-settings` → JSON por ambiente |
| Promoción DEV → TEST → PROD | Pipeline de Azure DevOps con **gate de aprobación humana** |

Consecuencias para las skills:
- El agente **nunca** importa ni despliega en TEST o PROD (tampoco `pac plugin push`).
- La fuente de verdad de lo construido es el **repo** del proyecto; los cambios de código
  entran por PR revisado por una persona. El agente no aprueba, completa ni mergea PRs.

## ADR-002 — Topología

- El **MCP Server propio** ("D365 Architect MCP Server") se despliega **una vez por cliente**
  (Function App, Key Vault y Service Principal propios, acotados a DEV), desde una plantilla
  única de Axxon. Por defecto en la suscripción Azure del cliente.
- **Azure DevOps:** una organización de Axxon con **un Project por cliente**, con su repo,
  pipeline y service connection propios. Una org separada solo si el contrato lo exige.
- Conectores de terceros (por ejemplo FlowAgent, `dataverse-connect`) **no reemplazan** a ese
  MCP Server: son vías adicionales para tareas puntuales.

## ADR-003 — Plataforma

- Formato oficial de Claude Skill (`SKILL.md` + `scripts/` + `references/`); el conductor
  `dataverse-architect` aplica las reglas transversales (canal, confirmación, errores).
- El contexto del proyecto (ambiente DEV, solución, publisher, rama) vive en archivos del
  Project (`.d365-project.md` / `.d365-session.md`), no en una tabla de Dataverse.
- No hay log de auditoría regulatorio en el paquete base: si un proyecto lo necesita, es una
  decisión propia de ese proyecto.

## ADR-004 — MCP Apps

MVP de vistas previas interactivas para `form-designer`, `view-designer` y `app-composer`, en
HTML/CSS/JS sin framework. Implementación pendiente.

## ADR-005 — Registro de ADRs del proyecto

`adr-recorder` registra las decisiones del proyecto del cliente en la **wiki de proyecto** de
ADO (índice + una página por ADR), vía el MCP oficial, y las vincula a la User Story. Un ADR
aceptado no se edita: se reemplaza por uno nuevo.

## ADR-006 — Pro-code

`build-approach-advisor` decide low-code vs. pro-code con una matriz de criterios. Todo
pro-code pasa tres puertas: **Plan** aprobado por el usuario antes de escribir código,
**Resultado** aprobado antes del push y del registro en DEV, y **PR** aprobado por una persona
del equipo en ADO.
