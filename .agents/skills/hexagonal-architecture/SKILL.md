---
name: hexagonal-architecture
description: Aplica arquitectura hexagonal frontend (domain/application/infrastructure/ui) al crear o revisar features en proyectos React, React Native o Next.js. Úsala cuando se pida un nuevo caso de uso, repositorio, componente que consume datos, o al auditar si algo rompe las capas.
---

# Arquitectura hexagonal — frontend

## Capas y dirección de dependencias

    ui ─────────────┐
                    ├──> application ──> domain
    infrastructure ─┘

- **domain/** — modelos, reglas de negocio puras, puertos (interfaces). Cero
  imports de framework, fetch, o cualquier librería. Datos + funciones, sin clases
  (excepción: subclases de `Error`).
- **application/** — casos de uso, un fichero por caso. Función currificada:
  `(repo) => (input) => Promise<T>`. Solo importa domain.
- **infrastructure/** — adaptadores: HTTP, storage, mappers, schemas de validación
  runtime (Zod). Implementa los puertos. `container.ts` es el composition root:
  único punto que decide qué implementación concreta se usa (DI manual, sin
  tsyringe/Inversify — el grafo de dependencias frontend es plano).
- **ui/** — componentes, hooks, estado servidor (TanStack Query), formularios.
  Consume casos de uso vía `useContainer()`. Nunca instancia repositorios.

## Reglas no negociables

- Agrupar por contexto de negocio (`domain/post/`), nunca por tipo técnico
  (`domain/models/`). El rol va en el sufijo del fichero: `.repository`, `.mapper`,
  `.schema`, `.errors`.
- El schema de validación describe la forma REAL de la API (snake_case, fechas
  como string). El mapper traduce a dominio. Nunca fusionar ambos pasos.
- Los DTOs nunca salen de `infrastructure/`.
- Todo caso de uso se registra en `container.ts`. Ninguno queda huérfano.
- La UI solo puede importar de `infrastructure/` a través de `container.ts`
  (excepción declarada explícitamente en la config de lint), nada más.
- Repositorios son factories (`createHttpXRepository`), nunca `Impl`.
- Tests de componente inyectan un container falso vía provider — nunca mockean
  `fetch` ni módulos.

## Al crear una feature nueva

Orden estricto, sin saltarse pasos: domain → application → infrastructure
(schema → mapper → repositorio) → registro en container → ui (hooks → componentes).
No empezar por el componente.

## Adaptar por plataforma

- **React/Vite**: TanStack Query en `ui/features/*/hooks/`.
- **Next.js**: mismo domain/application/infrastructure sin cambios. En `ui/`,
  decidir explícitamente si el fetch va en Server Component (sin pasar por el
  container de cliente) o el componente es `'use client'` y usa el container normal.
- **React Native**: mismas capas. `infrastructure/` cambia HTTP fetch por lo mismo,
  pero storage usa AsyncStorage en vez de localStorage tras el mismo tipo de puerto.