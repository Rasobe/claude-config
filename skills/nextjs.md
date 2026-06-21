# Skill: Next.js App Router

## Arquitectura

- App Router siempre; no Pages Router en proyectos nuevos
- Server Components por defecto
- `'use client'` solo cuando necesitas: hooks, interactividad, o browser APIs
- No pongas lógica de fetch en Client Components si puede ir en Server Component

## Fetching

- fetch nativo en Server Components con opciones de caché de Next.js
- Para mutaciones: Server Actions o API Routes según complejidad
- Nunca useEffect + fetch para datos iniciales de página

## Estructura de carpetas

- /app → rutas
- /components → componentes reutilizables sin lógica de ruta
- /lib → utilities, helpers, clientes de APIs externas
- /hooks → custom hooks
- /types → tipos globales compartidos

## Rendimiento

- Imágenes siempre con next/image
- Links siempre con next/link
- Fonts con next/font
- No importes librerías pesadas en Client Components si hay alternativa server-side

## Errores comunes a evitar

- No uses useState o useEffect en Server Components
- No expongas variables de entorno sin prefijo NEXT*PUBLIC* en el cliente
- No hagas fetch dentro de useEffect en páginas que podrían ser Server Components
