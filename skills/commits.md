# Skill: Conventional Commits

## Formato

type(scope): description

## Reglas

- En inglés, imperativo, sin punto final
- Máximo 72 caracteres en la primera línea
- Si necesita más contexto, añade cuerpo separado por línea en blanco

## Types

- feat: nueva funcionalidad
- fix: corrección de bug
- refactor: cambio de código sin nueva funcionalidad ni fix
- chore: tareas de mantenimiento, dependencias
- docs: documentación
- style: formato, espacios, sin cambio de lógica
- test: añadir o corregir tests
- perf: mejora de rendimiento

## Scope

- Nombre corto del módulo, página o componente afectado
- Ejemplos: auth, dashboard, api, button, layout

## Ejemplos correctos

feat(auth): add JWT refresh token logic
fix(dashboard): prevent null crash on empty data
refactor(button): extract variant logic to hook
chore(deps): update next to 14.2.0
