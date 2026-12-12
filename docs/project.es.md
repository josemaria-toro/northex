# northex

> English version: [project.en.md](project.en.md)

| Campo | Contenido |
|---|---|
| Proyecto | northex |
| Responsable | José María Toro |
| Repositorio | <https://github.com/josemaria-toro/northex> |
| Estado | En desarrollo |
| Última versión | Ninguna publicada todavía |
| Última actualización | 2026-12-12 |

## 1. Contexto y objetivos

### Contexto

Los agentes de IA que diseñan e implementan software necesitan reglas explícitas y compartidas; de lo contrario, cada sesión decide su propio estilo, arquitectura y flujo de trabajo. northex es el **harness de desarrollo** que proporciona esas reglas: un conjunto de guías, la configuración de OpenSpec que estructura cada cambio y las convenciones del repositorio (formularios de incidencias, scripts, configuración MCP). No es una aplicación: las aplicaciones se construyen siguiendo este harness.

### Objetivos

- Dar a los agentes una única fuente de verdad sobre cómo diseñar, implementar, documentar, asegurar e integrar software.
- Hacer trazable cada cambio mediante un flujo guiado por especificaciones (explorar, diseñar, implementar, archivar) con la aprobación del usuario entre fases.
- Mantener la configuración portable y versionada, de modo que todo el equipo y todos los agentes trabajen igual.

### Alcance

Incluido:

- Guías de desarrollo en `.harness/guides/` (OpenSpec, branching, documentación, seguridad, Python, React, base de datos, UI), cada una en inglés y español.
- Configuración de OpenSpec: `openspec/config.yaml` y los skills de Claude Code en `.claude/skills/`.
- `CLAUDE.md`, el contexto que el agente carga al iniciarse.
- Formularios de incidencias (`.github/ISSUE_TEMPLATE/`), `SECURITY.md`, `.mcp.json` y scripts auxiliares.

No incluido:

- Código de aplicaciones, servicios en ejecución, bases de datos o despliegues.
- Las herramientas de Python y React: se instalan por proyecto, según sus guías.

### Usuarios y actores

| Actor | Interacción |
|---|---|
| Desarrollador (usuario) | Elige el idioma de las respuestas, aprueba cada fase y cada commit, integra las ramas |
| Agente de IA (Claude Code) | Lee las guías y `CLAUDE.md`, ejecuta los skills de OpenSpec, propone e implementa cambios |
| Mantenedores | Evolucionan las guías y la configuración de OpenSpec |

### Glosario

| Término | Significado |
|---|---|
| Harness | Conjunto de guías y configuración que gobierna cómo trabajan los agentes |
| Especificación (*change*) | Cambio propuesto en `openspec/changes/<change-name>/` (propuesta, diseño, tareas, deltas) |
| Delta | Requisito `ADDED`, `MODIFIED`, `REMOVED` o `RENAMED` dentro de un cambio |
| Especificación vigente (*spec*) | Comportamiento actual en `openspec/specs/<capability>/spec.md` |
| Pregunta abierta | Duda sin resolver registrada en `Open Questions` de `design.md`; bloquea implementar y archivar |
| Deuda | Trabajo diferido, registrado como issue de GitHub con la etiqueta `debt`, nunca como archivo |
| Skill | Conjunto de instrucciones empaquetado para Claude Code, en `.claude/skills/` |
| MCP | Model Context Protocol; aquí se usa para exponer `codegraph` al agente |

### Restricciones y supuestos

- Se requiere Node.js 22.20 o superior y OpenSpec 2.x.
- Solo un cambio abierto a la vez y como máximo 10 deltas por cambio.
- Todo lo que se escribe en el repositorio o el remoto va en inglés; el idioma de la conversación lo elige el usuario.
- Los commits se hacen con la identidad del usuario, configurada localmente en el repositorio; nada se atribuye a agentes de IA.
- Las ramas permanentes son `main` (producción) y `develop` (desarrollo); nadie hace commit directamente en ellas.

## 2. Diagrama de arquitectura

El harness se sitúa entre el desarrollador y el agente: el agente carga las guías y los skills de OpenSpec desde el repositorio, usa la CLI de OpenSpec para gestionar los cambios y usa GitHub para ramas, pull requests y tickets de deuda.

```mermaid
flowchart LR
    dev([Desarrollador]) -->|aprueba fases y commits| agent[Agente de IA<br/>Claude Code]
    agent -->|lee| repo[(Repositorio northex<br/>guías, CLAUDE.md, skills)]
    agent -->|ejecuta| cli[CLI de OpenSpec]
    cli -->|lee y escribe| specs[(openspec/<br/>specs y changes)]
    agent -->|consulta código| cg[codegraph<br/>servidor MCP]
    agent -->|HTTPS, CLI gh| gh[GitHub<br/>ramas, PRs, issues de deuda]
    dev -->|integra PRs| gh
```

| Elemento | Descripción |
|---|---|
| Desarrollador | Decide, aprueba e integra |
| Agente de IA | Sigue el harness; trabaja solo dentro de la rama del cambio |
| Repositorio northex | Contiene guías, `CLAUDE.md`, skills y configuración |
| CLI de OpenSpec | Valida, lista, muestra y archiva cambios |
| codegraph | Servidor MCP por stdio (`codegraph serve --mcp`) para navegar el código |
| GitHub | Remoto, pull requests, formularios de incidencias y tickets de deuda |

Decisiones clave: desarrollo guiado por especificaciones con puertas de aprobación explícitas; skills copiados (no enlazados) en `.claude/skills/` para que el repositorio sea portable; deuda registrada en el gestor de incidencias para que nunca se desvíe del código.

## 3. Diagrama de componentes

```mermaid
flowchart TB
    subgraph repo["Repositorio northex"]
        claude[CLAUDE.md] --> guides[".harness/guides/"]
        claude --> skills[".claude/skills/"]
        skills --> config["openspec/config.yaml"]
        config --> changes["openspec/changes/"]
        changes -->|archivar| specs["openspec/specs/"]
        script["scripts/materialize-claude-skills.sh"] --> skills
        forms[".github/ISSUE_TEMPLATE/"]
        mcp[".mcp.json"]
        sec["SECURITY.md"]
    end
    skills -->|CLI openspec| cli[CLI de OpenSpec]
    mcp --> cg[codegraph]
    forms --> gh[Issues de GitHub]
```

| Componente | Responsabilidad |
|---|---|
| `CLAUDE.md` | Contexto que carga el agente: reglas clave y enlaces a las guías |
| `.harness/guides/` | Fuente de verdad de las reglas de desarrollo; `ui/example/` es la referencia visual |
| `openspec/config.yaml` | Esquema de OpenSpec, contexto del proyecto, reglas por artefacto y guía por operación |
| `openspec/specs/` | Especificaciones vigentes |
| `openspec/changes/` | El único cambio abierto; `archive/` contiene los terminados |
| `.claude/skills/` | Skills de OpenSpec: explore, propose, update-change, apply-change, archive-change, sync-specs y el skill de entrada |
| `scripts/materialize-claude-skills.sh` | Sustituye los symlinks de OpenSpec por copias reales y elimina `.agents/` |
| `.github/ISSUE_TEMPLATE/` | Formularios de feature, bug, debt, hotfix y chore; incidencias en blanco desactivadas |
| `.mcp.json` | Declara el servidor MCP `codegraph` |
| `SECURITY.md` | Política de reporte privado de vulnerabilidades |

## 4. Diagrama de clases

El proyecto no está orientado a objetos y no tiene clases de dominio. El equivalente es la estructura de los artefactos de OpenSpec que produce cada cambio.

```mermaid
classDiagram
    class Change {
        +string name
        +Branch branch
    }
    class Proposal {
        +why
        +whatChanges
        +impact
    }
    class Design {
        +decisions
        +risks
        +openQuestions
    }
    class Tasks {
        +checkboxes
    }
    class Delta {
        <<enumeration>>
        ADDED
        MODIFIED
        REMOVED
        RENAMED
    }
    class Spec {
        +string capability
    }
    class DebtTicket {
        +kind
        +description
        +origin
    }
    Change "1" *-- "1" Proposal
    Change "1" *-- "1" Design
    Change "1" *-- "1" Tasks
    Change "1" *-- "1..10" Delta
    Delta --> Spec : se fusiona al archivar
    Design ..> DebtTicket : difiere a
```

## 5. Ejemplos de uso

Preparar el repositorio (requiere Node.js 22.20 o superior):

```bash
npm install -g @fission-ai/openspec@latest
openspec init --tools claude --scope project
bash scripts/materialize-claude-skills.sh
```

Resultado esperado: `.claude/skills/` contiene directorios reales y el script imprime `.claude is self-contained`.

Comprobar el estado del proyecto:

```bash
openspec list --changes          # ningún cambio abierto
openspec validate --all --strict # valida specs y cambios
gitleaks detect --source .       # sin secretos en el repositorio
```

Sesión típica con el agente:

1. El agente pregunta el idioma de las respuestas (inglés o español).
2. Usar `/openspec-explore`; el agente ofrece tickets de deuda abiertos (`gh issue list --label debt --state open`) o un tema nuevo.
3. Tras la aprobación, se crea la rama `<type>/<change-name>` y `/openspec-propose` redacta el cambio.
4. Tras aprobar la propuesta: commit 1 y después `/openspec-apply-change`.
5. Tras aprobar la implementación: commit 2, después `/openspec-archive-change` y commit 3.
6. El agente te pide integrar la rama (PR hacia `develop`).

## 6. Configuración

| Clave | Descripción | Tipo | Valor por defecto | Obligatoria | Origen |
|---|---|---|---|---|---|
| `schema` | Esquema de flujo de OpenSpec | string | `spec-driven` | Sí | `openspec/config.yaml` |
| `context` | Restricciones del proyecto inyectadas en cada artefacto de OpenSpec | string | reglas del harness | No | `openspec/config.yaml` |
| `rules.<artifact>` | Reglas por artefacto (`proposal`, `specs`, `design`, `tasks`) | lista de strings | reglas del harness | No | `openspec/config.yaml` |
| `operations.<operation>.guidance` | Guía orientativa para `apply` y `archive` | lista de strings | reglas del harness | No | `openspec/config.yaml` |
| `mcpServers.codegraph` | Servidor MCP `codegraph serve --mcp` por stdio, siempre cargado | objeto | — | No | `.mcp.json` |
| `user.name`, `user.email` | Identidad git del desarrollador, local al repositorio | string | — | Sí | `.git/config` |
| `profile` | Perfil de flujos de OpenSpec | string | `core` | No | Configuración de usuario de OpenSpec (`openspec config list`) |

Este proyecto no usa secretos.

## 7. Casos de uso

### UC-01 Entregar un cambio con OpenSpec

| Campo | Contenido |
|---|---|
| Actores | Desarrollador, agente de IA |
| Precondiciones | OpenSpec inicializado; sin cambio abierto (`openspec list --changes` vacío); identidad git local configurada; `develop` existe |
| Flujo principal | 1. El agente pregunta el idioma de las respuestas. 2. Se explora con el usuario sin crear archivos. 3. El usuario aprueba; se acuerda el nombre y se crea la rama desde `develop` sincronizada. 4. Diseño: propuesta, diseño, tareas y deltas; `openspec validate --strict`; máximo 10 deltas. 5. El usuario aprueba; commit 1. 6. Se implementan las tareas y se ejecutan las verificaciones del proyecto. 7. El usuario aprueba; commit 2. 8. Archivado; commit 3. 9. El usuario integra el PR. |
| Flujos alternativos y errores | Más de 10 deltas: el usuario elige continuar, redefinir o mover deltas a deuda. Preguntas abiertas: se resuelven o se mueven a deuda antes de implementar o archivar. El diseño cambia al implementar: se vuelve a diseño y se pide nueva aprobación. La validación falla: se corrige y se valida de nuevo. |
| Postcondiciones | Deltas fusionados en `openspec/specs/`; el cambio está en `openspec/changes/archive/`; sin cambio abierto; la rama integrada y eliminada |

```mermaid
sequenceDiagram
    actor Dev as Desarrollador
    participant Ag as Agente de IA
    participant OS as CLI de OpenSpec
    participant GH as GitHub
    Ag->>Dev: ¿Idioma de las respuestas?
    Dev-->>Ag: Inglés o español
    Ag->>GH: Listar tickets de deuda abiertos
    Ag->>Dev: ¿Ticket de deuda o tema nuevo?
    Dev-->>Ag: Tema y aprobación para diseñar
    Ag->>Ag: Crear rama type/change-name
    Ag->>OS: Redactar y validar el cambio (strict)
    Dev-->>Ag: Aprueba la propuesta
    Ag->>Ag: Commit 1
    Ag->>Ag: Implementar tareas y verificar
    Dev-->>Ag: Aprueba la implementación
    Ag->>Ag: Commit 2
    Ag->>OS: Archivar el cambio
    Ag->>Ag: Commit 3
    Ag->>Dev: ¿Integrar la rama?
    Dev->>GH: Integra el PR
```

### UC-02 Diferir trabajo como deuda

| Campo | Contenido |
|---|---|
| Actores | Desarrollador, agente de IA |
| Precondiciones | Una pregunta abierta o un delta que el usuario acepta diferir |
| Flujo principal | 1. El agente crea un issue de GitHub con el formulario Debt (tipo, descripción, origen). 2. La pregunta o el delta se elimina del cambio. 3. El número del ticket se anota en `Decisions` (`Deferred to #123`). |
| Flujos alternativos y errores | Sin gestor de incidencias disponible: el agente avisa al usuario y no registra la deuda en archivos. |
| Postcondiciones | El cambio de fase queda desbloqueado; la deuda sigue abierta en el gestor |

```mermaid
sequenceDiagram
    actor Dev as Desarrollador
    participant Ag as Agente de IA
    participant GH as GitHub
    Ag->>Dev: ¿Resolver o diferir esta pregunta?
    Dev-->>Ag: Diferir
    Ag->>GH: Crear issue (formulario Debt, etiqueta debt)
    GH-->>Ag: #123
    Ag->>Ag: Quitar la pregunta, anotar "Deferred to #123"
```

## 8. Integración con otros sistemas

| Sistema | Sentido | Protocolo / formato | Autenticación | Contrato | Contacto | Comportamiento ante fallo |
|---|---|---|---|---|---|---|
| GitHub | Saliente | HTTPS, CLI `gh` | Sesión `gh` del usuario | [API REST de GitHub](https://docs.github.com/en/rest) | Propietario del repositorio | El agente avisa al usuario; la deuda no se registra en archivos |
| CLI de OpenSpec | Local | Línea de comandos | — | [Documentación de OpenSpec](https://github.com/Fission-AI/OpenSpec) | Proyecto upstream | Los errores de validación bloquean el cambio de fase |
| codegraph | Local | MCP por stdio | — | `.mcp.json` | Proyecto upstream | El agente recurre a Read, Grep y Glob |

## 9. Entornos disponibles

| Entorno | Propósito | Rama / versión desplegada | URL | Acceso | Responsable |
|---|---|---|---|---|---|
| Desarrollo | No aplica: no hay ejecución que desplegar | `develop` | — | — | José María Toro |
| Producción | No aplica: no hay ejecución que desplegar | `main` | — | — | José María Toro |

El repositorio no contiene ninguna aplicación desplegable. `develop` y `main` contienen el propio harness, que se consume clonándolo o copiándolo.

## 10. Generación de artefactos

### Requisitos

- Node.js 22.20 o superior y OpenSpec 2.x.
- Docker, `gh`, `gitleaks` y `codegraph`.

### Pasos de construcción

No hay nada que compilar. Verificar el repositorio con:

```bash
openspec validate --all --strict
gitleaks detect --source .
bash scripts/materialize-claude-skills.sh   # tras cada `openspec init` o `openspec update`
```

### Artefactos generados

Ninguno. Las versiones se identifican con la etiqueta `v<major>.<minor>.<revision>` en `main`.

### Pipeline de CI

Todavía no hay ningún pipeline definido.

## 11. Despliegue

### Proceso por entorno

No aplica. El harness se consume desde el repositorio; los cambios llegan a `develop` mediante pull requests desde ramas `feature/*`, `bug/*` y `chore/*`, y a `main` solo desde ramas `release/*` o `hotfix/*`.

### Pasos

1. Crear una rama de release desde `develop` (`release/<x-y-z>`).
2. Actualizar la versión, el registro de cambios y la documentación en esa rama.
3. Integrar en `main` y etiquetar `v<x.y.z>`; integrar también en `develop`.

### Verificación posterior

`openspec validate --all --strict` y `gitleaks detect --source .` pasan en `main`.

### Reversión (rollback)

Revertir el commit de merge en una rama `hotfix/*` y publicar una nueva revisión; las etiquetas nunca se mueven ni se reescriben.

## 12. Registro de cambios

## [Unreleased]

### Added
- Guías de desarrollo de OpenSpec, branching, documentación, seguridad, Python, React, base de datos y UI, en inglés y español.
- Configuración de OpenSpec para Claude Code, con el contexto del proyecto en `openspec/config.yaml` y los skills en `.claude/skills/`.
- `CLAUDE.md` con el contexto que carga el agente.
- Documento de proyecto en inglés y español.

[Unreleased]: https://github.com/josemaria-toro/northex/commits/develop
