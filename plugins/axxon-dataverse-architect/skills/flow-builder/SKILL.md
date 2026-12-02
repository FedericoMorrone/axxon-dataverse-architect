---
name: flow-builder
description: >-
  Reglas Axxon para Power Automate cloud flows construidos con el plugin power-automate de
  Microsoft (MCP FlowAgent): solo DEV, dentro de la solución, promoción por pipeline. Usar
  para automatizaciones, notificaciones o integraciones con connectors estándar.
---

# Flow Builder — Axxon Dataverse Architect

Esta skill **no construye flows por su cuenta**: es la capa Axxon sobre el plugin oficial de
Microsoft. El cómo (crear, editar, ejecutar, diagnosticar) lo resuelven las skills y el MCP
**FlowAgent** de ese plugin; acá están las reglas del proyecto que se aplican encima.

## Prerrequisito — plugin `power-automate` de Microsoft

| | |
|---|---|
| **Origen** | Plugin `power-automate` del repo [`microsoft/power-platform-skills`](https://github.com/microsoft/power-platform-skills) (`plugins/power-automate`). Trae el MCP **FlowAgent**, registrado como `flowagent`. No figura en Microsoft Learn. |
| **Versión probada** | 3.2.10 |
| **Instalación (Claude Code)** | `/plugin marketplace add microsoft/power-platform-skills` y `/plugin install power-automate@power-platform-skills` |
| **Cómo corre** | MCP local por stdio: `node` arranca `server/mcp.mjs` del plugin (bundle único, sin `npm install`). Requiere **Node.js 18+**. |
| **Autenticación** | `az login` local, en el mismo tenant e identidad que el `pac auth list` activo del proyecto. |
| **Soporte** | GitHub Issues del repo (https://github.com/microsoft/power-platform-skills/issues). Microsoft lo limita a ese canal. |
| **Telemetría** | Activada por defecto en el plugin de Microsoft. En proyectos de cliente, revisá con el consultor si corresponde desactivarla (lo explica `references/telemetry.md` de ese plugin). |
| **Cowork / claude.ai** | El repo solo documenta Claude Code y GitHub Copilot CLI. Como el MCP es un proceso local con Node y `az login`, **no está verificado** que funcione en Cowork. |

**Antes de cualquier acción:** confirmá que las tools del servidor `flowagent` están
disponibles en la sesión. Si no están, decilo, indicá el prerrequisito de arriba y pará: no lo
emules con la Web API directa ni con otro conector.

Este MCP es de Microsoft, no el D365 Architect MCP Server que Axxon despliega por cliente
(ADR-002, ver `../../references/decisiones-arquitectura.md`).

## Reglas Axxon sobre los flows

**Ambiente — solo DEV.** Se itera y se prueba en DEV, con la regla de "confirmar que es DEV"
del conductor `dataverse-architect`. **Nunca** se crea, edita ni publica un flow en TEST o PROD:
llega ahí dentro de la solución, por el canal Pipeline de `solution-packager` (ADR-001).

**Dentro de la solución del proyecto.** El flow se crea en la solución de `.d365-project.md`
(`## Solución Dataverse`), con connection references y no conexiones personales, para que sea
empaquetable y promovible. Si FlowAgent lo creó fuera de la solución, agregalo antes de cerrar.

**Publicar = correr en serio.** Antes de `publish`, mostrale al usuario el resumen del flow
(trigger, acciones, conexiones que usa) y pedí confirmación explícita. Nunca en silencio.

**Ediciones quirúrgicas.** Si el pedido cambia una acción, editá esa acción; no reescribas el
flow entero.

**Low-code primero.** Si el pedido no entra en un flow (transaccionalidad, volumen, lógica
compleja), es una decisión de `build-approach-advisor`, no algo que se fuerce acá.

**Log.** Registrá en el log de fase qué flow se creó o cambió, en qué solución y si quedó
publicado.

## Restricciones

- Nunca asumas que `flowagent` está disponible: confirmalo primero.
- Nunca publiques sin el resumen y la confirmación explícita del usuario.
- Nunca operes sobre TEST o PROD: solo DEV; la promoción va por pipeline.
- Nunca dejes un flow del proyecto fuera de la solución.
