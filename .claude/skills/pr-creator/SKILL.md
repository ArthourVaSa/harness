---
name: pr-creator
description: Crea una rama feat/001/{nombre-feature}, agrega solo los archivos trabajados de la feature, hace commit y push al remoto. Úsalo después de que QA apruebe el trabajo del developer.
---

# PR Creator

Este skill crea la rama, hace commit selectivo y push del trabajo aprobado por QA. **No inicia git ni crea repos remotos** — asume que ya existen.

## Pre-requisitos

Antes de empezar, verifica:

```bash
git rev-parse --is-inside-work-tree   # debe imprimir true
git remote get-url origin              # debe existir
```

Si algo falla, detente y reporta al usuario qué falta. **No intentes auto-arreglar.**

## Pasos exactos (en orden)

### Paso 1 — Obtener nombre de la feature
Si quien te invoca no proveyó `{nombre-feature}`, pregunta al usuario:
> "¿Cuál es el nombre de la feature en kebab-case? (ej: `crud-todos`, `dark-mode`)"

Valida que el nombre solo tenga `[a-z0-9-]`. Si no, pide otro.

### Paso 2 — Crear rama
```bash
git checkout -b feat/001/{nombre-feature}
```

Si la rama ya existe, pregunta al usuario si quiere usarla, renombrar o cancelar.

### Paso 3 — Identificar archivos candidatos
```bash
git status --porcelain
```

Lista todos los archivos modificados y nuevos.

### Paso 4 — Filtrar artefactos generados (OBLIGATORIO)

De la lista anterior, **excluye** cualquier ruta que matchee estos patrones:

- `build/` (Flutter build output)
- `.dart_tool/`
- `.idea/`, `.vscode/`
- `*.iml`
- `*.lock` salvo `pubspec.lock` (que sí se commitea en apps Flutter)
- `.DS_Store`, `*.log`
- `coverage/`
- `ios/Pods/`, `ios/.symlinks/`, `ios/Flutter/Flutter.framework`, `ios/Flutter/Flutter.podspec`
- `android/.gradle/`, `android/local.properties`, `android/key.properties`
- `*.env`, `.env*`, `*.pem`, `*.key`, `credentials*.json` (nunca commitees secretos)

Adicionalmente, **para cada candidato sobreviviente** corre:
```bash
git check-ignore <ruta>
```
Si el comando devuelve la ruta (exit code 0), está en `.gitignore` y debe descartarse.

### Paso 5 — Confirmar lista con el usuario

Imprime la lista final con un encabezado claro:

```
Voy a agregar al commit estos N archivos:
  M  lib/feature/foo.dart
  A  test/feature/foo_test.dart
  ...

¿Procedo? (sí/no)
```

Si el usuario dice no, pregunta qué quitar o agregar. **No procedas sin confirmación explícita.**

### Paso 6 — Git add específico
```bash
git add <archivo1> <archivo2> ...
```

Nunca uses `git add -A`, `git add .` ni `git add *`.

### Paso 7 — Commit
Construye un mensaje descriptivo basado en la feature implementada. Usa HEREDOC:

```bash
git commit -m "$(cat <<'EOF'
feat({nombre-feature}): <descripción corta>

<bullets de qué se implementó>

Co-Authored-By: Claude <noreply@anthropic.com>
EOF
)"
```

### Paso 8 — Push
```bash
git push -u origin feat/001/{nombre-feature}
```

### Paso 9 — Reporte final

```
PR Creator: completado
- Rama: feat/001/{nombre-feature}
- Commit: <hash corto>
- Push: ok
- URL del repo: <git remote get-url origin>
```

## Reglas estrictas

- **Nunca** `git add -A`, `git add .`, ni `git add *`.
- **Nunca** `git push --force`, `--no-verify`, ni `git config` changes.
- **Nunca** commitear archivos secretos (`.env`, `*.key`, `credentials*`).
- Si el filtro descarta TODOS los archivos, detente y pregunta al usuario qué pasó (probablemente trabajo en el lugar equivocado).
- Si el push falla por permisos o no encuentra remote, reporta y detente. No intentes `gh repo create` desde aquí — ese paso es manual de bootstrap.

## Fuera de scope

- `gh pr create` (crear el Pull Request en GitHub) — no se incluye en este skill por decisión del usuario. Si en el futuro lo agregamos, sería el paso 10.
- Resolución de conflictos de merge — fuera de scope; pide ayuda al usuario.
