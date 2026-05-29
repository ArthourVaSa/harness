# Contexto del proyecto — TODO app (Flutter)

Proyecto Flutter en `/Volumes/Data/Arthour/Projects/harness`. Stack: Flutter/Dart, SDK ^3.12.0.

## Flujo de trabajo obligatorio

Este proyecto usa un flujo multi-agente. **No saltes pasos.**

```
orchestrator (auto-invocado por SessionStart hook)
    ↓
architect (opus-4-7)      → escribe docs/sdd/*.md
    ↓
software-designer (opus-4-7) → escribe docs/design/*.md
    ↓
developer (sonnet-4-6)    → implementa lib/ y test/ (TDD)
    ↓ ⇄
qa (sonnet-4-6)           → corre tests; rechaza/aprueba (max 4 iter)
    ↓
skill pr-creator          → rama feat/001/{name}, add, commit, push
```

## Reglas duras

- **No implementes nada sin SDD completo.** Si `docs/sdd/` está vacío o incompleto, el developer debe rechazar el trabajo y referir al architect.
- **No hardcodees colores/tamaños.** Consume design tokens desde `docs/design/theming.md`.
- **TDD obligatorio.** Tests primero, luego código. QA rechaza si esto no se cumple.
- **Solo librerías listadas en `docs/sdd/libraries.md`.** Si necesitas otra, regresa al architect.

## Carpetas

- `lib/` — código de la app.
- `test/` — tests (unit / widget / integration).
- `docs/sdd/` — Software Design Document (architecture, code-style, libraries, testing).
- `docs/design/` — decisiones de UI (ui-patterns, theming).
- `.claude/agents/` — definiciones de los 5 agentes.
- `.claude/skills/pr-creator/` — skill para crear PRs.

## Cómo retomar trabajo

Al abrir Claude en este proyecto, el `SessionStart` hook invoca automáticamente al `orchestrator`. El orchestrator inspecciona `docs/` y `lib/` para decidir en qué fase está el proyecto y a qué agente delegar.

Si quieres hacer algo fuera del flujo (debug, exploración, otra tarea), díselo claramente al orchestrator en tu primer mensaje — él cederá control.

## Convenciones

- Idioma de los agentes y de los archivos de docs: **español**.
- Naming de ramas: `feat/001/{kebab-case}`, `feat/002/{kebab-case}`, ... incrementando el número por feature.
- Commits: prefijo `feat(<nombre-feature>):`, descripción + bullets en cuerpo.
