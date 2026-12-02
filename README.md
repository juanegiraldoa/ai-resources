# AI Resources

Repositorio centralizado y versionado de recursos para mis agentes de IA: **skills**, **subagentes** y **comandos**.

La idea es simple: cada recurso vive en su propia carpeta, se documenta con Markdown y evoluciona mediante commits, de modo que siempre puedo saber qué versión usa cada agente y volver atrás si algo deja de funcionar.

## Estructura

```text
.
├── src/
│   ├── agents/                  # Subagentes de OpenCode
│   ├── commands/                # Comandos de barra (/commit, ...)
│   └── skills/                  # Skills que los agentes cargan bajo demanda
└── README.md
```

| Ruta            | Descripción                                                                  |
| --------------- | ---------------------------------------------------------------------------- |
| `src/skills/`   | Habilidades que el agente carga cuando la tarea coincide con su descripción. |
| `src/agents/`   | Definiciones de subagentes: prompt, modelo, herramientas y permisos.         |
| `src/commands/` | Comandos de barra que se ejecutan con `/nombre`.                             |

## Agentes

Un agente es un archivo Markdown con frontmatter y un system prompt. El agente `git` existente declara, por ejemplo:

```yaml
---
description: |
  Executes Git and GitHub CLI operations in the user's repository...
mode: subagent
color: "#f05032"
steps: 15
permissions:
  - action: shell
    resource: "*"
    effect: ask
  - action: shell
    resource: "git status*"
    effect: allow
  - action: shell
    resource: "git push --force*"
    effect: deny
---
```

- **`mode`**: `subagent` para agentes invocados desde el agente principal.
- **`permissions`**: listas de `allow`, `ask` y `deny` por acción (`shell`, `edit`, `webfetch`, `websearch`, `subagent`). Todo lo no listado se pregunta o se deniega según la política.
- **`steps`**: límite de pasos autónomos.

## Comandos

El comando `/commit` delega en el agente `git`:

```yaml
---
description: Commit changes on git
agent: git
---
```

Su cuerpo describe el flujo: leer el estilo de los últimos commits, revisar el diff, hacer `git add`, redactar el mensaje y crear **un único commit** sin push.

## Skills

Cada skill es una carpeta con un `SKILL.md` en la raíz. El archivo empieza con frontmatter YAML que declara el nombre y, sobre todo, **cuándo debe activarse**:

```markdown
---
name: java-code-style
description: Convenciones de estilo y buenas prácticas para escribir y revisar código Java. Úsala cuando la tarea implique Java, Maven o Gradle.
---

# Java Code Style

Instrucciones, ejemplos y reglas que el agente debe seguir...
```

Recomendaciones:

- **`name`**: identificador en `kebab-case`, igual al nombre de la carpeta.
- **`description`**: qué hace la skill y cuándo usarla; es lo que el agente lee para elegirla.
- **Cuerpo**: instrucciones concretas, ejemplos y referencias.
- **`drafts/`**: opcional, para material que aún no se publica como skill.

## Cómo añadir un recurso

### Skill

1. Crea la carpeta: `mkdir -p src/skills/mi-skill`.
2. Añade `src/skills/mi-skill/SKILL.md` con `name`, `description` y el contenido.
3. Usa `drafts/` para lo que aún esté en progreso.
4. Verifica que la descripción permita decidir cuándo usarla.
5. Haz commit y etiqueta la versión cuando sea estable.

### Agente

1. Crea `src/agents/mi-agente.md`.
2. Define `description`, `mode`, `permissions` y el system prompt.
3. Limita las acciones destructivas con `effect: deny`.
4. Enlaza el archivo en `~/.config/opencode/agents/`.

### Comando

1. Crea `src/commands/mi-comando.md`.
2. Define `description` y el `agent` que lo ejecuta.
3. Escribe los pasos en orden, sin operaciones interactivas.
