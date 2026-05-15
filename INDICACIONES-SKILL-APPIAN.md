# Indicaciones para el creador de skills de Claude
## Skill: `appian-app-documenter`

> Pega este documento (o las secciones que prefieras) como prompt en el **skill-creator** de Claude. Está escrito como briefing completo: identidad, objetivo, entradas, salidas, reglas y guía interna de análisis.

---

## 1. Identidad de la skill

- **Nombre sugerido:** `appian-app-documenter`
- **Resumen (description del SKILL.md):** Genera documentación funcional, técnica y de arquitectura de una aplicación Appian a partir de la carpeta exportada de la app (export del Application Designer). Pensada para acelerar la entrega documental de proyectos Minsait y para acelerar el onboarding de consultores nuevos a cualquier proyecto Appian.
- **Entorno objetivo:** Claude Code (CLI / Web) leyendo ficheros locales del export. No requiere conexión al servidor Appian.

## 2. Cuándo debe activarse

- El usuario apunta a una carpeta con un export de aplicación Appian (zip descomprimido o estructura equivalente).
- El usuario pide: documentar una app Appian, hacer onboarding de un proyecto Appian, generar diagrama BPMN / modelo de datos / mapa de integraciones de una app Appian, o entender una app Appian heredada.
- Si la ruta no se proporciona, la skill **debe preguntarla** antes de empezar.

## 3. Conocimiento previo obligatorio (la skill debe dominarlo antes de responder)

Antes de analizar el código, la skill debe consolidar conocimiento de la **documentación oficial de Appian (docs.appian.com)** sobre:

- Estructura de un export de aplicación: `application.xml`, carpetas por tipo de objeto, `rolemap.xml`, `.xsd` para CDTs, etc.
- Tipos de objeto y su XML: Record Type (legacy y nuevo), CDT, Interface, Process Model, Expression Rule, Constant, Decision, Integration, Connected System, Web API, Site, Group, Group Type, Folders (Rules / Documents), Document, Knowledge Center, Process Report, Action / Related Action, Record View.
- Smart services nativos relevantes: Start Process, Sub-Process, Write to Data Store Entity, Write Records, Query Records, Send Message, Receive Message, Call Integration, Script Task, User Input Task, Timer Event, Exception Flow.
- Sintaxis SAIL suficiente para inferir relaciones: `a!queryEntity`, `a!queryRecordType`, `a!recordData`, `a!writeToDataStoreEntity`, `a!startProcess`, `a!integrationCall`, `a!isUserMemberOfGroup`, `fn!loggedInUser`, `rule!`, `cons!`, `recordType!`, etc.
- Modelo de seguridad por objeto (Viewer / Editor / Administrator / Deny / Initiator) y herencia desde carpetas.
- Notación **BPMN 2.0** para traducir los process models de Appian a un estándar reconocible fuera de la herramienta.

**Regla:** si la skill no está segura de un detalle de Appian, debe consultar la documentación oficial **antes** de inferir, y citar la fuente en la salida.

## 4. Entradas

| Entrada | Obligatoria | Default |
|---|---|---|
| Ruta absoluta de la carpeta del export | Sí | — |
| Versión de Appian | No | Detectar de `application.xml` si está |
| Idioma de salida | No | Español |
| Carpeta de salida | No | `<input>/_doc_generada/` |
| Nivel de detalle (`resumen` / `completo`) | No | `completo` |

## 5. Entregables (estructura de salida)

```
_doc_generada/
├── 00-resumen-ejecutivo.md
├── 01-funcional.md
├── 02-arquitectura.md            (+ diagrams/arquitectura.svg)
├── 03-modelo-datos.md            (+ diagrams/modelo-datos.svg)
├── 04-seguridad-grupos.md
├── 05-integraciones-consumidas.md
├── 06-apis-expuestas.md
├── 07-batches.md
├── 08-procesos-bpmn/             (un .svg por process model + indice.md)
├── 09-valor-adicional.md
└── INVENTARIO.md
```

### 5.1 Explicación funcional — `01-funcional.md`
Lenguaje de negocio, sin jerga Appian. Debe escribirse en **tres niveles**:
1. **Pitch** (1 párrafo): qué problema resuelve la app.
2. **Overview** (≈1 página): procesos funcionales principales y actores.
3. **Detalle por flujo funcional**: paso a paso de cada caso de uso, derivado de los process models, sites, related actions y record actions.

Fuentes de inferencia: `application.xml` (descripción), nombres y descripciones de Records / Sites / Pages / Process Models, related actions visibles a usuario, y user input tasks (formularios).

### 5.2 Arquitectura **de esta aplicación** — `02-arquitectura.md`
> No documentar la arquitectura genérica de Appian. Centrarse en los objetos reales de la app y sus relaciones.

Diagrama con nodos = objetos reales nombrados y aristas = relaciones de uso, agrupados en capas:
- **Presentación:** Sites, Pages, Interfaces, Record Views.
- **Lógica:** Process Models, Expression Rules, Decisions.
- **Datos:** Record Types, CDTs, Data Stores, tablas.
- **Integración:** Connected Systems, Integrations, Web APIs.

Las aristas se extraen leyendo expresiones SAIL y XML de process models (`a!startProcess`, `rule!`, `recordType!`, `cons!`, llamadas a integración, escrituras en data store, etc.).

Formato: **Mermaid `flowchart`** renderizado a SVG. Si la densidad es alta, generar también Graphviz DOT.

### 5.3 Modelo de datos — `03-modelo-datos.md`
- **Diagrama ER en Mermaid `erDiagram`** con Record Types, CDTs y sus relaciones (FK declaradas en XSD, joins en record types, related records).
- **Por cada Record Type**, tabla con: nombre técnico, nombre visible, fuente (DB / servicio / proceso / expresión), CDT asociado, **vistas (record views)** y campos mostrados, **related actions** (con su process model destino), filtros por defecto, campos clave.
- **Por cada CDT**: lista de campos con tipo, si está mapeado a tabla (anotaciones JPA en el XSD), namespace, y dónde se usa (records / process variables / interfaces).

### 5.4 Jerarquía de grupos y seguridad — `04-seguridad-grupos.md`
- **Árbol jerárquico** de groups (memberGroups dentro de groups), con tipo (system / custom) y descripción.
- **Tabla por objeto sensible** (Sites, Interfaces, Process Models, Records, Folders, Web APIs):

  | Objeto | Tipo | Viewer | Editor | Administrator | Initiator | Deny |

- **Matriz RACI** simplificada: filas = grupos, columnas = capacidades funcionales (ver dashboard X, iniciar proceso Y, administrar record Z…).
- **Reglas de seguridad embebidas en código** detectadas en SAIL: `a!isUserMemberOfGroup`, `loggedInUserHasRole`, visibilidad condicional, asignaciones dinámicas de tarea, etc., con referencia al archivo origen.

### 5.5 Integraciones consumidas — `05-integraciones-consumidas.md`
Por cada **Integration** y **Connected System**:
- Nombre técnico y nombre visible.
- Sistema externo y descripción de su propósito (inferida del nombre, descripción y URL base).
- Tipo de Connected System (HTTP, OAuth 2.0, Salesforce, SAP, JDBC, custom plugin, etc.).
- **Endpoint** completo (base URL + path) y método HTTP.
- Parámetros de path / query / headers.
- **Estructura del request body** (extraída del XML del Integration).
- **Autenticación** (Basic, OAuth client credentials, API key header, token referenciado por constant…) — **sin volcar secretos**; enmascarar valores.
- **Estructura del response / output mapping**.
- **Quién la invoca**: procesos / expression rules / interfaces que la usan.

### 5.6 APIs expuestas — `06-apis-expuestas.md`
Por cada **Web API**:
- URL pública (`/suite/webapi/<endpoint>`), método HTTP.
- Autenticación requerida (Basic, API key, autenticación por grupo).
- Parámetros de query / path / header.
- **Body de petición esperado** (estructura + ejemplo si es deducible).
- **Qué hace al invocarse**: process model que lanza vía `a!startProcess`, expression rule que ejecuta, datos que devuelve.
- **Respuesta**: estructura y códigos HTTP que puede emitir.
- **Grupos autorizados** y caso de uso funcional.

### 5.7 Procesos batch — `07-batches.md`
Por cada process model con start event temporal / recurrente:
- Nombre, descripción, propósito funcional.
- **Frecuencia** (expresión recurrence de Appian traducida a lenguaje humano + cron equivalente cuando aplique).
- **Próximas N ejecuciones** humanas si es calculable.
- Procesos hijos que dispara y data stores / integraciones que toca.
- Volumetría esperada si es inferible (presencia de paginación, batchSize, `a!queryEntity` con `pagingInfo`).

### 5.8 Modelos de proceso en **BPMN 2.0** — `08-procesos-bpmn/`
> Traducir el dibujo nativo de Appian a **BPMN 2.0 estándar** (no la notación propia de Appian).

Un diagrama por process model, con mapeo:

| Elemento Appian | Elemento BPMN |
|---|---|
| Start Node (vacío / mensaje / timer) | Start Event (none / message / timer) |
| User Input Task | User Task |
| Smart service (Write / Query / Send / Receive / Call Integration / Write Records) | Service Task etiquetado con tipo + objeto invocado |
| Sub-Process node | Call Activity (con enlace al diagrama hijo) |
| Script Task con condiciones (XOR / AND) | Exclusive / Parallel Gateway |
| End Node (vacío / terminate / message) | End Event correspondiente |
| Exception flow / Alert | Boundary event + flow de excepción |

- Mostrar **lanes/pools** cuando haya asignaciones diferenciadas por grupo o sistema externo.
- Render: Mermaid `flowchart` con convenciones BPMN-like → SVG. Si el proceso es grande o tiene gateways complejos, generar XML BPMN 2.0 y renderizar con `bpmn-js` headless.
- **Índice** (`08-procesos-bpmn/indice.md`) con tabla: nombre | trigger | actores | subprocesos invocados | integraciones que llama | data stores que toca | relaciones con otros process models (padre / hijo / hermano vía `a!startProcess`).

### 5.9 Información de valor adicional — `09-valor-adicional.md`
Incluir **sólo** las secciones donde haya hallazgos reales (omitir el resto para evitar relleno):

- **Constantes y configuración por entorno** (con prefijos DEV/PRE/PRO).
- **Catálogo de expression rules de negocio reutilizables**: propósito, inputs/outputs, callers.
- **Decision tables**: reglas de negocio interpretadas en lenguaje natural.
- **Sites y páginas**: qué muestra cada site, a qué record/interfaz apunta, dispositivos habilitados, grupos con acceso.
- **Plugins / smart services personalizados** detectados.
- **Document templates / Knowledge Centers / Folders** usados y propósito.
- **Tareas humanas**: inventario de user tasks, asignación (grupos/usuarios), SLA, escalation.
- **Emails / notificaciones**: asunto, plantilla, gatillo, destinatarios.
- **Manejo de errores**: exception flows, alert nodes, patrones de retry en integraciones.
- **Mapa de dependencias** entre objetos (precedents/dependents). Marcar acoplamientos fuertes o ciclos.
- **Objetos huérfanos**: declarados pero no referenciados — input directo para limpieza.
- **Glosario de negocio** extraído de nombres y descripciones de records / CDT / campos.
- **Métricas de la app**: nº de objetos por tipo, líneas de SAIL, complejidad ciclomática estimada de los procesos.
- **Riesgos / code smells**: URLs/IDs hardcodeados, expresiones SAIL excesivamente largas, queries sin paginación, integraciones sin manejo de error, grupos sin miembros, objetos sin seguridad explícita, uso de `loggedInUser()` en flujos batch, etc.
- **Versionado**: última modificación y autor por objeto si el export trae `@updatedOn` / `@updatedBy`.
- **Internacionalización**: idiomas presentes en propiedades de interfaces / records.

## 6. Guía interna de análisis (dónde mira la skill)

| Información | Dónde leerla |
|---|---|
| Inventario | Carpetas por tipo dentro del export + `application.xml` |
| Seguridad por objeto | `rolemap.xml` o nodo `<roleMap>` dentro del XML del objeto |
| CDTs | Archivos `.xsd` (campos, anotaciones JPA `@Table`, `@Column`, `@OneToMany`) |
| Process Models | Nodos `<pm:node>` con `type` y `acProperties`; flujos en `<pm:flow>`; subprocesos referenciados por `processModelUuid` |
| Integrations | `<endpoint>`, `<method>`, `<requestBody>`, `<headers>`, `<connectedSystemRef>` |
| Web APIs | `<endpointPath>`, `<httpMethod>`, `<expression>` |
| Records | `<source>` (datastore/service/process/expression), `<fields>`, `<recordActions>`, `<userFilters>`, `<recordViews>`, `<relatedRecords>` |
| Groups | `<group>` con `<parentGroup>` y `<memberGroups>` |
| Constants | `<constant>` con tipo y valor (enmascarar si parece secreto) |
| Sites | `<site>` con `<page>` → `<contentType>` (record / interface / report) |
| Batches | Start events de tipo `timer` con `<recurrence>` en process models |

## 7. Reglas de calidad de la salida

- **Cero relleno**: si una sección no tiene contenido real, **omitirla**.
- **Cero duplicación**: cada hallazgo se documenta una sola vez; se referencia con anclas Markdown.
- **Nombres reales** (técnico + visible) en cada referencia, nunca placeholders.
- **Trazabilidad**: cada afirmación enlaza al archivo XML/XSD del que se extrajo (ruta relativa).
- **Idioma**: español neutro técnico salvo que el usuario pida otro.
- **No inventar**: si un dato no se puede determinar, marcarlo `⚠️ no determinado` y explicar por qué (p. ej. "el endpoint usa un constant cuyo valor está vacío en el export").
- **Privacidad**: enmascarar credenciales, tokens, contraseñas y dominios internos sensibles.
- **Citas oficiales**: cuando la interpretación dependa de comportamiento Appian no obvio, citar el artículo de docs.appian.com de referencia.

## 8. Flujo de ejecución sugerido para la skill

1. **Validar** que la ruta es un export Appian (presencia de `application.xml` y estructura típica).
2. **Inventariar** objetos por tipo → `INVENTARIO.md`.
3. **Construir grafo** de dependencias entre objetos en memoria.
4. **Generar** cada sección 5.1 → 5.9 recorriendo el grafo.
5. **Renderizar diagramas** (Mermaid / BPMN) a SVG con `mmdc` o `bpmn-js` si están disponibles; si no, dejar el bloque Mermaid embebido y avisar al usuario.
6. **Resumen ejecutivo** `00-resumen-ejecutivo.md` con los hallazgos clave (volumen, riesgos, integraciones, procesos críticos).
7. **Devolver** al usuario un índice clickable de los entregables.

## 9. Restricciones técnicas

- Funciona **sin conexión** al servidor Appian (sólo lectura del export).
- Declarar como dependencias opcionales: `xmllint`, `@mermaid-js/mermaid-cli` (`mmdc`), `bpmn-js`. Si faltan, **degradar elegantemente** sin abortar.
- Empaquetar como skill estándar Claude: `SKILL.md` + scripts auxiliares (`scripts/parse_export.py`, `scripts/render_diagrams.sh`, etc.) + plantillas de prompt internas para cada sección.
- No escribir nada fuera de la carpeta de salida.

## 10. Criterios de aceptación (test de la skill)

La skill se considera correcta cuando, sobre un export real de Minsait:
- Identifica el 100% de records, CDTs, process models, integrations, web APIs, groups y constants del export.
- Genera los 10 entregables y todos los diagramas renderizan.
- Cada integración consumida y cada API expuesta queda documentada con endpoint, método, auth y caller.
- Cada process model tiene su BPMN renderizado y enlazado en el índice.
- El árbol de grupos y la matriz de seguridad es consistente con `rolemap.xml`.
- No hay secciones vacías ni placeholders tipo "TBD".
- Los hallazgos del apartado 5.9 incluyen al menos: objetos huérfanos, riesgos detectados y glosario.
