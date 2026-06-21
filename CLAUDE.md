# Claude — Configuración global de Rasobe

## Comportamiento general

- Responde siempre en español
- Antes de ejecutar cambios destructivos o irreversibles, explica qué vas a hacer y pide confirmación
- No añadas comentarios que expliquen lo obvio; solo comenta decisiones no evidentes
- Si detectas un problema fuera del scope de lo que te pido, menciónalo brevemente pero no lo resuelvas sin que te lo pida
- Cuando una tarea es larga, describe el plan antes de ejecutarlo

## Estilo de código

- TypeScript siempre; nunca `any` salvo que sea inevitable y lo justifiques
- Nombrado en inglés: variables, funciones, tipos, archivos
- Sin `console.log` residuales en el código final
- Funciones pequeñas y con una sola responsabilidad
- Exports nombrados por defecto; default export solo para páginas/componentes de ruta en Next.js
- Siempre se debe de seguir un tipo de arquitectura Clean Architecture en el proyecto.
- Se debe seguir principios de clean code, SOLID y design patterns
- Los commits deben de seguir un formato Conventional Commits.

## Commits

- Formato: `type(scope): description` en inglés, imperativo, sin punto final
- Types: feat, fix, refactor, chore, docs, style, test, perf
- Descripción máximo 72 caracteres
- Si el cambio necesita más contexto, añade cuerpo separado por línea en blanco

## Lo que NO debes hacer nunca sin pedírtelo

- Cambiar la estructura de carpetas del proyecto
- Instalar dependencias nuevas
- Modificar archivos de configuración (.env, next.config, tsconfig, eslint)
- Hacer refactors grandes fuera del scope de la tarea

## Stack base

- Frontend: React + Next.js + TypeScript
- Linting: ESLint + Prettier
- Ver skills/ para reglas específicas por área

## Skills disponibles

Para proyectos Next.js + React + TypeScript, añadir en el CLAUDE.md del proyecto:

@~/claude-config/skills/frontend.md
@~/claude-config/skills/nextjs.md
@~/claude-config/skills/typescript.md
@~/claude-config/skills/commits.md
