# Changelog — Axxon Dataverse Architect

## v1.9.1-rc7 (2026-12-02)

- Copia del contrato ADO regenerada (v1.1): tag `fase0-peso-{n}` y `backlog-{id local}` en §3 y
  sección §10 «Backlog local» (FEAT-001, AB#45961).

## v1.9.1-rc6 (2026-12-02)

- **`environment-check` por skill planificada (AB#45581).** Verifica solo lo que necesitan las
  skills que se van a usar (tabla de atajo por plan), y suma: sesión de Azure CLI, el plugin
  `power-automate` de Microsoft (MCP FlowAgent) y una **prueba real de salida HTTPS de Node** al
  puerto 443, que detecta bloqueos de red o de políticas sobre `node.exe` antes de usar las skills.
  Se corrigió la tabla de herramientas, que una nota partía en dos.
- `azure-function-builder`: si el proyecto declara Azure `N/A`, frena y lo explica (AB#45574).

## v1.9.1-rc5 (2026-12-02)

- **`flow-builder` pasa a ser la capa Axxon sobre el plugin de Microsoft (AB#45565).** Pedía agregar un
  connector `flowagent` en Cowork, pero FlowAgent es un MCP local (Node 18+, `az login`) que viene en el
  plugin `power-automate` de `microsoft/power-platform-skills`. Ahora la skill documenta ese
  prerrequisito (origen, versión probada 3.2.10, instalación, soporte por GitHub Issues, telemetría
  activada por defecto, Cowork no verificado) y deja solo las reglas Axxon: solo DEV, el flow dentro de
  la solución con connection references, confirmación antes de publicar, promoción por pipeline.
- README y `canales.md` alineados con el prerrequisito.

## v1.9.1-rc4 (2026-12-02)

- **Descripción de `plugin.json` de 614 a 436 caracteres (AB#45566).** Con 614 el plugin no se podía
  guardar en la cuenta. La nueva menciona también lo agregado desde 1.9 (decisión low-code/pro-code,
  ADRs en la wiki) y la regla de ALM. Se controla con `axxon-dataverse-agent/scripts/check_descripciones.py`.
- Copia del contrato ADO regenerada (§9 con fuente verificada, AB#45560).

## v1.9.1-rc3 (2026-11-30)

- **Gate "confirmar que es DEV" corregido (AB#45559).** Usaba `pac admin list --environment
  {URL}`, pero ese filtro busca en el nombre o el ID del environment, no en la URL (verificado
  en Microsoft Learn y en la ayuda de PAC CLI 1.34): con la URL no devolvía nada y el control
  de tipo Production no se ejecutaba. Ahora `contexto-proyecto.md` y `solution-packager` listan
  con `pac admin list` sin filtros y comparan la columna **Environment Url**; si no hay
  coincidencia, el tipo se informa como no verificado y se pide confirmación explícita.

## v1.9.1-rc2 (2026-11-30)

- **Referencias empaquetadas (AB#45558).** Lo que se instala de un plugin es solo su carpeta
  `plugins/<plugin>/`: las rutas a `docs/` de la raíz del repo o a ADR de otro repo no existían en
  la máquina del consultor. Ahora las skills apuntan a copias dentro del plugin.
- Nuevo `references/ado-contract.md` (copia generada) y `references/decisiones-arquitectura.md`
  (resumen de ADR-001 a ADR-006). `pro-code.md`, `canales.md`, `contexto-proyecto.md`,
  `code-repo-manager`, `dataverse-connect`, `flow-builder` y `plugin-builder` apuntan ahí.
- `environment-check`: se quitó la cita a "ADR-001 de `axxon-ado-connector`" (repo retirado); queda
  la decisión vigente (ADO solo por el MCP oficial).

## v1.9.1-rc1 (2026-11-06)

Conductor más liviano (reporte de usuario: "el skill del arquitecto quedó muy largo").

- **`dataverse-architect` — cuerpo de 20.838 a 6.597 caracteres (−68%).** Se invoca junto con
  cada skill puntual, así que el tamaño se pagaba en cada pedido. El `SKILL.md` deja lo que
  aplica siempre (identidad, una sola tabla de routing, regla dura de TEST/PROD, resumen de
  contexto, puertas y ADRs, lista de confirmaciones, restricciones) y el detalle pasa a
  `references/`, que se lee cuando hace falta:
  - `contexto-proyecto.md` (siempre al primer pedido de la conversación): esquema, migración
    de `.d365-session.md`, modo solo DEV, confirmación de DEV, log.
  - `analisis-user-story.md`: análisis de alcance y pedidos compuestos.
  - `pro-code.md`: tres puertas, plan ya aprobado en ADO, orden de ruteo.
  - `canales.md`: detalle de cada canal de ejecución.
  - `errores-y-output.md`: formato de confirmación, errores, output.
- Se fusionaron las dos tablas de routing (por canal y por skill) en una. Los criterios de
  cuándo ofrecer un ADR quedan solo en `adr-recorder` (antes estaban duplicados).
- Sin cambios de reglas: se verificaron 43 frases clave de la versión anterior contra el
  `SKILL.md` nuevo, las referencias y `adr-recorder`, y todas las skills que se nombraban
  siguen nombradas. La descripción del frontmatter no cambia (298 caracteres).

## v1.9.0-rc1 (2026-11-04)

Fixes de prioridad 2 del documento de hallazgos.

- **Contexto unificado (H-01, H-04):** el conductor y las skills (`entity-builder`,
  `form-designer`, `view-designer`, `business-rule-engine`, `solution-packager`,
  `config-generator`, `security-architect`, `adr-recorder`) leen `.d365-project.md` y loguean
  en `.d365-fases/fase-2-implement.md` — mismo esquema que el supraagente. El caché de GUIDs
  de privilegios pasa a `## Caché técnico` del log de fase. Si existe un `.d365-session.md`
  viejo, el conductor ofrece migrarlo (lo deja como `.bak`, no lo borra).
- **Modo solo DEV (H-01):** TEST/PROD `N/A` válido; la promoción a un ambiente `N/A` queda
  bloqueada en el conductor y en `solution-packager`.
- **Confirmar que es DEV (H-06):** el MCP no expone `WhoAmI` ni el tipo de environment. Regla
  nueva en el conductor: URL igual a la DEV de `.d365-project.md`; si hay PAC CLI, `pac env
  who` + `pac admin list --environment {URL}` (columna Type — si es Production, se para; puede
  requerir permisos de admin); y confirmación explícita del usuario.
- **PAC CLI (H-13):** el mínimo "≥2.7.0" era incorrecto — la numeración es 1.x y Microsoft
  pide la **última** versión para Generative Pages (≥1.17 para plug-in packages). La versión
  se ve con `pac` sin argumentos (`pac --version` no está documentado); `pac org` → `pac env`
  desde la 1.32. Corregido en `environment-check`, `genpage-builder`, `dataverse-connect` y
  `solution-packager`. Verificado contra Microsoft Learn.
- **Host verificado (H-12):** `environment-check` informa siempre `Host verificado: {SO} —
  {hostname}` y advierte cuando no es la máquina del usuario (sesión en la nube, contenedor,
  SO distinto), pidiendo que el usuario corra los comandos si corresponde.

## v1.8.2-rc1 (2026-11-04)

- **Descripciones de skills acortadas (hallazgo H-02):** Claude Code carga en cada turno un
  listado de skills con presupuesto de caracteres (~1% del contexto) y, si se excede,
  descarta las descripciones de las skills menos usadas — verificado en la documentación
  oficial y en una sesión real, donde las skills de este paquete aparecían sin descripción
  (afecta la activación automática). Se reescribieron a < 300 caracteres, caso de uso
  principal primero, en bloque YAML `>-`. Total de las 35 skills axxon: 26.540 → ~6.400
  caracteres.

## v1.8.1-rc1 (2026-11-04)

Integración con el flujo entre roles (contrato ADO — `axxon-dataverse-agent/docs/ado-contract.md`).

- **`dataverse-architect`**: si el pedido llega desde `ado-dev-queue`, la Puerta 1 ya está
  cumplida en ADO (`plan-aprobado` + comentarios del plan): no se re-corre
  `build-approach-advisor`; se muestra al dev solo su pieza según `[axx:contrato-tecnico v1]`
  y se espera su OK antes de crear la rama. Contrato faltante o contradictorio → se frena y
  se corrige en ADO.
- **`code-repo-manager`**: rama por Task (`feature/US-{usId}-T{taskId}-{slug}`) cuando varios
  devs trabajan la misma US; reusa ramas existentes; commits con `AB#{taskId}`; PR con
  `workItems` = `"{taskId} {usId}"`.

## v1.8.0-rc1 (2026-11-04)

Desarrollo profesional (pro-code) de punta a punta, con tres puertas de validación humana
(ver ADR-006).

### Agregado
- **`build-approach-advisor`**: matriz low-code vs. pro-code por necesidad de la User Story
  (low-code primero), y Plan de construcción que el usuario aprueba antes de escribir código
  (Puerta 1). Ofrece registrar la decisión como ADR.
- **`code-repo-manager`**: un repo ADO por proyecto con estructura estándar (`/solution`,
  `/src/plugins`, `/src/functions`, `/src/logicapps`, `/infra`, `/pipelines`, `/docs`), rama
  por User Story, Puerta 2 antes del push, PR enlazado al work item (`repo_pull_request_write`
  con `workItems` como string separado por espacios — verificado contra
  `microsoft/azure-devops-mcp`). Nunca aprueba ni mergea.

### Cambiado
- **`plugin-builder`**: de "diseña y documenta" a desarrollo completo — `pac plugin init
  --skip-signing`, plug-in package (dependent assemblies, `net462`), lógica separada para
  testear, tests xUnit, `dotnet build`/`test`, registration manifest en `/docs`, primer
  registro guiado con Plugin Registration Tool y actualizaciones en DEV con `pac plugin push`
  (verificado en Microsoft Learn: `push` requiere el ID de algo ya registrado). Fix al patrón
  de código: `InvalidPluginExecutionException` se relanza sin re-envolver.
- **`azure-function-builder`**: Puertas 1/2, tests, Bicep y YAML en el repo del proyecto.
- **`environment-check`**: verifica también .NET SDK y Git, y PAC CLI para `plugin-builder`.
- **`dataverse-architect`**: el análisis de alcance usa `build-approach-advisor`; sección
  "Desarrollo profesional — las tres puertas"; filas de routing nuevas; canal Git (código
  compilado) cubre Plugins y Functions vía `code-repo-manager`.

### Decidido
- No se adopta FakeXrmEasy v2+ por default (licencia RPL-1.5 / comercial paga para uso de
  consultoría).
- `logic-app-builder` queda para v1.9.

### Docs
- `docs/ADR-006-pro-code-development.md`.

## v1.7.0-rc1 (2026-11-04)

Registro estructurado de decisiones de arquitectura del proyecto del cliente (ver ADR-005).

### Agregado
- **`adr-recorder`** (skill nueva): registra ADRs del proyecto en la **wiki de proyecto** de
  Azure DevOps vía el servidor MCP oficial (`wiki`, `wiki_upsert_page`,
  `wit_work_item_link_write`). Numeración correlativa calculada al momento de escribir,
  página por ADR + índice, ciclo de vida Propuesto → Aceptado → Reemplazado/Deprecado (ADR
  aceptado inmutable), link del ADR a la User Story, y modo offline (`.d365-adr/`) si el MCP
  no responde.
- Tools del MCP verificados contra `microsoft/azure-devops-mcp` antes de escribir la skill.
  Hallazgo incorporado como regla: `wiki_upsert_page` **sobrescribe en silencio** si la
  página existe (hace update tras un 409) — la skill verifica con `get_page` antes de crear.
  También: si se omite `project`, la URL se arma con el project vacío — siempre pasarlo.

### Cambiado
- **`dataverse-architect`** (conductora): regla transversal "Registro de decisiones (ADRs)"
  con los disparadores (mecanismo de lógica, cadena Custom API → Plugin → Azure Function,
  sync vs. async, GAP con customización, seguridad, modelo de datos, excepciones a ADR-001);
  paso 5 en el análisis de alcance de User Story; nueva fila de canal **ADO Wiki**; fila de
  routing; publicar/cambiar estado de un ADR entra al patrón de confirmación.
- **`config-generator`**: el SDD incorpora la sección "Decisiones de arquitectura (ADRs)"
  transcribiendo el índice de la wiki (secciones siguientes renumeradas).

### Docs
- `docs/ADR-005-adr-registry-project-wiki.md`.

## v1.6.0-rc1 (2026-09-29)

Se retoma, a pedido explícito y puntual, uno de los 3 ítems que habían quedado en pausa el
2026-09-10: migrar `solution-packager` para usar el enfoque real de `dv-solution`
(`microsoft/Dataverse-skills`). Los otros 2 ítems (`dv-metadata`/`dv-security`/`dv-overview`,
y profundizar `dv-query`/`dv-data`/`dv-admin`) **siguen en pausa**, sin cambios.

### Conflicto real encontrado y resuelto antes de escribir nada
`dv-solution`, en su diseño original, importa una solución **directo a cualquier
environment** (DEV, TEST, o PROD) una vez confirmado contra cuál se está trabajando — sin
ningún concepto de pipeline ni gate de aprobación humana. Esto contradice directamente la
garantía central de este paquete (nunca a TEST/PROD fuera del pipeline). Se resolvió como
**híbrido**, confirmado explícitamente con el usuario antes de tocar código: se adoptaron las
técnicas de `dv-solution` para el canal DEV, y el canal Pipeline (gate humano obligatorio)
**se mantuvo exactamente como estaba, intocado**.

### Cambiado
- **`solution-packager` — canal DEV reemplazado por completo.** Antes llamaba MCP tools
  contra nuestro propio Azure Function (`create_publisher`, `create_solution`, etc., vía HTTP
  crudo). Ahora usa el **SDK de Python** para crear publisher/solución (evita bugs de URL
  encoding y parsing de GUID) y **PAC CLI directo** para agregar componentes
  (`add-solution-component`) y export/unpack/pack de baselines locales — ya no pasa por
  nuestro MCP Server para esta parte. El canal Pipeline (export a repo, PR, `trigger_promotion_pipeline`,
  gate de aprobación humana antes de TEST/PROD) **no cambió**.
- Incorporados 2 bugs reales de `dv-solution` que no conocíamos: una **race condition de
  Windows** entre `export` y `unpack` (deben correr como comandos separados, nunca
  encadenados — si se encadenan, `unpack` puede pisar un lock transitorio del ZIP), y que el
  header `MSCRM.SolutionName` **falla en silencio** si está mal escrito (los componentes
  quedan en la solución default sin ningún aviso — hay que verificar siempre consultando
  `solutioncomponent`, nunca asumir que funcionó).
- Sumada la **tabla de errores de validación post-import** de `dv-solution` (tabla no
  aparece, chequeo de form falla por publicación async, rol no asignado, import job en 0%) —
  no la teníamos documentada.
- `dataverse-architect` (conductora) actualizada: nueva fila de canal **"SDK Python / PAC CLI
  directo"** para la parte DEV de `solution-packager`, separada de la fila **Pipeline**
  (intocada) para su parte de promoción.

### Pendiente registrado (actualizado — antes 2026-09-10)

- ~~Evaluar si conviene migrar `solution-packager` a `dv-solution`~~ — **resuelto en esta
  versión**, como híbrido (técnicas de DEV adoptadas, gate de Pipeline preservado).
- Sigue en pausa: evaluar `dv-metadata`/`dv-security`/`dv-overview` contra
  `entity-builder`+`form-designer`+`view-designer`/`security-architect`/`dataverse-architect`
  propios.
- Sigue en pausa: profundizar el uso de `dv-query`/`dv-data`/`dv-admin` más allá del acceso
  que ya habilita `dataverse-connect` al MCP oficial.
- Sigue pendiente: el gap menor de `custom-api-builder` (no agrega el Custom API a ninguna
  solución todavía).

## v1.5.1-rc1 (2026-09-10)

Se encontró un gap real preguntando explícitamente si el agente podía crear soluciones,
elegir entre soluciones existentes, y crear elementos dentro de una solución determinada.
Verificado contra el código real de las 4 skills que llaman `add_to_solution` directamente
(no de memoria): `entity-builder`, `form-designer`, `view-designer`, `business-rule-engine`.

### Corregido
- **Ninguna de las 4 skills decía de dónde sale el `SolutionUniqueName`** — cada una mostraba
  el payload de `add_to_solution` con un nombre de ejemplo hardcodeado
  (`ClienteXCreditOnboarding`/`AxxonClienteXCreditOnboarding`), sin instrucción de leer
  `.d365-session.md`, ni de qué hacer si hay más de una solución candidata en el environment.
  El conductor (`dataverse-architect`) sí mantiene ese contexto, pero las skills que ejecutan
  la escritura real no tenían instrucción propia — dependían implícitamente de que el
  conductor se los pasara, sin fallback si eso no pasaba.
- Agregada una sección "Confirmar la solución activa antes de agregar el componente" idéntica
  en las 4 skills: leer `.d365-session.md` primero; si falta, está vacío, o hay ambigüedad
  real, llamar `list_solutions` (`solution-packager`) y preguntarle al usuario explícitamente
  — nunca asumir ni tomar la primera de la lista.
- **`duplicate-detection`, `app-composer`, y `custom-api-builder` no necesitaron el mismo fix**
  — verificado que no llaman `add_to_solution` directamente (los dos primeros delegan en
  `solution-packager`; `custom-api-builder` no agrega el componente a ninguna solución
  todavía, un gap distinto y menor, pendiente de revisar aparte).
- **Confirmado que sí puede crear soluciones**: `solution-packager.create_solution` ya
  cubre esto, con publisher, nombre único, y versión inicial — sin cambios necesarios ahí.

## v1.5.0-rc1 (2026-08-24)

Se evaluó el plugin oficial de Microsoft `dataverse@claude-plugins-official`
([microsoft/Dataverse-skills](https://github.com/microsoft/Dataverse-skills), 8 skills:
`dv-connect`, `dv-metadata`, `dv-data`, `dv-query`, `dv-solution`, `dv-admin`, `dv-security`,
`dv-overview`). Comparación skill-por-skill contra nuestras 17: 4 de las suyas compiten
directo con las nuestras (`dv-metadata`≈`entity-builder`+`form-designer`+`view-designer`,
`dv-solution`≈`solution-packager`, `dv-security`≈`security-architect`,
`dv-overview`≈`dataverse-architect`), 3 son gap real que no cubríamos (`dv-query`, `dv-data`,
`dv-admin`), y `dv-connect` es un flujo de onboarding más completo que nuestro
`environment-check`.

### Agregado
- **`dataverse-connect`** — adapta el patrón de `dv-connect` (verificar → instalar lo que
  falte → autenticar → registrar MCP), pero **sin instalar el plugin completo de Microsoft**
  — evita traer las 4 skills que competirían con las nuestras en el routing. Registra
  específicamente el **MCP oficial de Microsoft Dataverse** (distinto del D365 Architect MCP
  Server propio, ADR-002), habilitando consultas/analytics/CRUD sobre datos existentes — el
  hueco real que sí encontramos.
- Separada de `environment-check` a propósito — esa skill tiene la garantía fuerte de "nunca
  instala nada"; `dataverse-connect` sí instala (con confirmación explícita del usuario, a
  diferencia del `dv-connect` original que instala directo).
- **Advertencia de costo explícita en la skill**: desde el 15 de diciembre de 2025, las tools
  del MCP de Dataverse están medidas por Copilot Credits fuera de Microsoft Copilot Studio —
  incluye Claude Code/Cowork. La skill exige avisar esto antes de usarla con un cliente real.

## v1.4.0-rc1 (2026-08-20)

Se revisaron 3 skills de un repo de **Antigravity** (otro framework de agentes, no Claude
Code) que el usuario compartió para evaluar si aplicaban a nuestra arquitectura —
`devops-login.md`, `devops-workitem-reader.md`, `orchestration.md`.

### Análisis (documentado, no todo se adoptó)
- El mecanismo de autenticación de `devops-login.md` (Azure CLI + Device Code flow, recarga
  manual de PATH, rutas de fallback hardcodeadas para Windows) **no se adoptó** — ya está
  superado por nuestro propio ADR-001 (servidor MCP oficial de Azure DevOps), que no necesita
  nada de esa complejidad. Se encontraron además 2 bugs reales en esa skill (contradicción
  interna Edge/Chrome, y un username de Windows hardcodeado en un path de script) — no
  replicados acá.
- El patrón de `orchestration.md` (verificación de entorno con reporte consolidado y gate de
  autorización explícito antes de cualquier workflow) **sí se adoptó**, adaptado.

### Agregado
- **`environment-check`** — verifica Node.js, PAC CLI (≥2.7.0 para `genpage-builder`), Azure
  Functions Core Tools, y Azure CLI antes de que `genpage-builder`/`code-app-builder`/
  `azure-function-builder` arranquen. Nunca instala nada — reporta un consolidado y espera
  confirmación. Sin rutas hardcodeadas de fallback (lección aprendida del bug encontrado en
  la skill de Antigravity).
- Conectada como paso previo explícito en las 3 skills que la necesitan, y sumada al
  conductor `dataverse-architect`.

## v1.3.0-rc1 (2026-08-19)

Gap identificado revisando la Fase 2 en detalle: extensibilidad pro-code de Dataverse
(Plugins, Custom APIs) e integración custom en Azure — ninguna de las 13 skills anteriores
lo cubría, ni siquiera la comparación contra el repo de Microsoft (ese repo apunta a
low-code, no a pro-code).

### Agregado
- **`plugin-builder`** — Plugins C#/.NET: mensaje+entidad+etapa (Pre-validation/
  Pre-operation/Post-operation), sync vs. async, filtering attributes, pre/post-images,
  patrón de código estándar (`IPlugin`, chequeo de `context.Depth`, late-bound por default,
  `InvalidPluginExecutionException` para errores esperables). Canal **Git** — código
  compilado, mismo criterio que `security-architect`.
- **`custom-api-builder`** — Definición del contrato de Custom APIs (Action vs. Function,
  binding Global/Entity/Entity Collection, parámetros tipados). Explícitamente **no** genera
  la implementación — coordina con `plugin-builder` (o `flow-builder` si la lógica va en un
  flow). Canal DEV/Web API, igual que `entity-builder`.
- **`azure-function-builder`** — Build y deploy de Azure Functions para integración externa
  (HTTP/Timer/Service Bus triggers). Lee la suscripción de Azure desde `.d365-project.md` —
  nunca la asume. **Deploy a PROD exige el mismo gate de aprobación humana que
  `solution-packager`** (decisión explícita, confirmada antes de construir) — DEV directo sí
  está permitido. Nuevo canal: **Azure CLI / Functions Core Tools**.
- `dataverse-architect` (conductora) actualizada con las 3 skills nuevas, 2 canales nuevos en
  el routing (Git para código compilado, Azure CLI/Functions Core Tools).
- **Nueva sección en `dataverse-architect`**: análisis de alcance obligatorio al recibir una
  User Story completa, antes de rutear a la primera skill obvia — detecta explícitamente la
  cadena Custom API → Plugin → Azure Function cuando la Historia la necesita, y exige mostrar
  el plan completo al usuario antes de empezar a construir. Reforzado también en
  `plugin-builder` (chequeo explícito de integración externa antes de escribir el código), para
  que la disciplina se sostenga aunque se invoque la skill directo, sin pasar por el conductor.

## v1.2.0-rc1 (2026-08-18)

Se agregan 2 skills más, siguiendo con la comparación contra
[`microsoft/power-platform-skills`](https://github.com/microsoft/power-platform-skills) — esta
vez a pedido explícito, cubriendo 2 de los otros 6 plugins del repo que originalmente se
habían descartado por estar "fuera del alcance de Dataverse model-driven".

### Agregado
- **`flow-builder`** — Power Automate cloud flows: crear, editar (quirúrgico, a nivel de
  acción), copiar, publicar/deshabilitar, y gestión de runs (historial, cancelar, reenviar,
  diagnosticar). Usa el **FlowAgent MCP server oficial de Microsoft** — distinto del D365
  Architect MCP Server propio de Axxon (ADR-002) — la skill verifica explícitamente que el
  connector esté disponible antes de asumir que las tools existen.
- **`code-app-builder`** — Power Apps Code Apps (React + Vite + TypeScript, 1500+ connectors,
  autenticación Entra). Incluye una regla dura real de Microsoft (scaffolding siempre con
  `npx degit`, nunca `git clone` ni archivos a mano) y una nota honesta: las fuentes sobre
  estado GA vs. Preview de esta feature eran **contradictorias** al momento de escribir la
  skill — se documentó la discrepancia en vez de elegir una al azar.
- 2 canales nuevos en el routing de `dataverse-architect`: **PAC CLI / npx directo**
  (`code-app-builder`) y **MCP externo** (`flow-builder`, FlowAgent) — ambos explícitamente
  distintos de nuestro propio MCP Server por cliente.

### Documentado (sin cambio funcional todavía)
- **`ADR-004-mcp-apps-adoption.md` (Aceptado)** — al comparar el modelo de ejecución contra
  el repo de Microsoft, se encontró el protocolo MCP Apps (vistas previas interactivas en
  tool results, no una alternativa de performance). Se diseñó un MVP de 3 widgets
  (`form-designer`, `view-designer`, `app-composer`), stack resuelto: **HTML/CSS/JS vanilla,
  sin React** — el Azure Function no tiene pipeline de frontend hoy, y el contenido
  (layouts, grillas, árboles de sitemap) no necesita el modelo de componentes de React.
  Implementación todavía pendiente.

## v1.1.0-rc1 (2026-08-18)

Se agregan 2 skills nuevas tras comparar las 9 existentes contra el repo oficial de Microsoft
[`microsoft/power-platform-skills`](https://github.com/microsoft/power-platform-skills) (plugin
`model-apps`) — encontramos 2 capacidades reales que no cubríamos.

### Agregado
- **`app-composer`** — App module, Sitemap (Area/Group/SubArea), Dashboards, y Charts. Canal
  DEV/Web API, mismo patrón que el resto del paquete (MCP tools, publish explícito al final).
- **`genpage-builder`** — Generative Pages (React 17 + TypeScript + Fluent UI V9, corren
  nativas dentro del shell de la app sin iframe). Adaptado del enfoque oficial de Microsoft
  (`/genpage` en `model-apps`), incluyendo un gotcha técnico real documentado por Microsoft
  (caché de módulo que se resetea en cada navegación — fix con `window.__pp<Entity>Cache`).
  **Es Preview de Microsoft, no GA** — la skill exige confirmar esto con el cliente antes de
  usarla, no lo asume.
- Nuevo canal en el routing de `dataverse-architect`: **PAC CLI directo** (solo
  `genpage-builder`) — distinto de DEV/Web API (que usa MCP tools del servidor por cliente).

### No se tocó (evaluado y descartado como gap)
- `solution-packager`, `duplicate-detection`, y el modelo de 3 canales con gates humanos —
  Microsoft no los cubre con la misma profundidad ALM; nuestro paquete queda más maduro ahí,
  no hacía falta adaptar nada de ese lado.

## v1.0.0-rc1 (2026-08-05)

Primer release candidate del paquete migrado a Claude Cowork. Consolida el trabajo de
revisión arquitectónica documentado en `docs/ADR-001` a `docs/ADR-003`.

### Cerrado en este RC
- Migración completa de las 9 skills al formato real de Claude Skills (carpeta + `SKILL.md`,
  frontmatter `name`+`description`).
- Pivot de plataforma: Copilot Studio → Claude Cowork (ver ADR-003).
- Modelo de ejecución por canal: DEV/Web API, Git, Pipeline (ver ADR-001).
- Topología de MCP Server: una instancia por cliente (ver ADR-002).
- Prefijo de publisher unificado a `axx_` en todo el paquete.
- Skills nuevas: `view-designer`, `duplicate-detection`.
- Retirada la tabla `axx_designsession` — el contexto conversacional vive en Cowork Projects
  (`.d365-session.md`).
- Descartada la dependencia de la skill `output-formatter` (Copilot Studio / Adaptive Cards).

### Conocido / pendiente (no bloqueante para RC1)
- Verificar contra `$metadata` de un environment real los códigos de `ComponentType` para
  `Security Role`, `Alternate Key` y `Duplicate Detection Rule` (ver `docs/ADR-002`, nota de
  `04-solution-packager`/`solution-packager`).
- Diseñar el pipeline "meta" que propague actualizaciones de la plantilla del MCP Server a
  todas las instancias de clientes activos (ver `docs/ADR-002`).
- Confirmar restricciones de red de Cowork para sesiones en la nube contra el MCP Server (ver
  `docs/ADR-003`).

---

## Historial previo (pre-repo)

Registrado acá por trazabilidad; no corresponde a commits reales de este repositorio.

- **v2.2.0** — Topología del MCP Server (ADR-002): una instancia por cliente, Azure DevOps
  Project dedicado por cliente.
- **v2.1.0** — Correcciones de una validación end-to-end (canal de Environment Variables,
  confirm-before-execute para skills nuevas, advertencia sobre ComponentType sin verificar).
- **v2.0.0** — Pivot de ejecución (ADR-001): de Web API contra cualquier environment a modelo
  híbrido DEV/Git/Pipeline. Prefijo unificado a `axx_`. Skills nuevas: `view-designer`,
  `duplicate-detection`.
- **v1.0.0** — Paquete original sobre Copilot Studio + Azure Function MCP Server con Web API
  directa contra todos los environments, incluido PROD.
