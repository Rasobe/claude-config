---
name: new-feature
description: Crea una feature completa atravesando las cuatro capas hexagonales (domain, application, infrastructure, ui). Úsala cuando se pida añadir una entidad, un caso de uso, o una funcionalidad nueva a un proyecto React/Next.js/React Native con arquitectura hexagonal.
model: claude-haiku-4-5
---

# Nueva feature

Referencia: la cadena completa de `example` en el proyecto (o la entidad equivalente
más reciente). Crea en este orden, sin saltarte pasos:

1. `domain/<entidad>/<entidad>.ts`
   Interface con campos `readonly`, ID branded (`type XId = string & { readonly __brand: 'XId' }`),
   reglas de negocio como funciones puras si las hay. Sin clases. Sin imports de librerías.

2. `domain/<entidad>/<entidad>.repository.ts`
   Puerto. Devuelve tipos de dominio, nunca DTOs. Añade aquí el método nuevo si se
   está extendiendo un puerto existente.

3. `domain/<entidad>/<entidad>.errors.ts` (solo si el caso de uso puede fallar de
   forma significativa para el dominio, p. ej. "no encontrado")
   Subclase de `Error`. Sin parameter properties en el constructor
   (`erasableSyntaxOnly` está activo): declara el campo aparte y asígnalo en el cuerpo.

4. `application/<entidad>/<caso-de-uso>.ts`
   Un fichero por caso de uso. Firma: `(repo) => (input) => Promise<T>`.
   Función currificada, no clase, no método `execute()`.
   Si el repositorio puede devolver `null` y eso es un error de dominio, el caso de
   uso decide lanzarlo aquí — no lo dejes como `null` hasta la UI.

5. `infrastructure/<entidad>/<entidad>.schema.ts`
   Zod con la forma REAL de la API: snake_case, fechas como string, enums en el
   formato que use el backend. No maquillar aquí — esto valida lo que realmente
   llega por red.

6. `infrastructure/<entidad>/<entidad>.mapper.ts`
   DTO → dominio. Único fichero que conoce la forma de la API.

7. `infrastructure/<entidad>/<entidad>.http-repository.ts`
   Factory `create<Entidad>HttpRepository` (nunca sufijo `Impl`).
   Patrón por método: parse → map. Traduce errores HTTP a dominio
   (ejemplo: 404 → `null`, y el caso de uso decide si eso es un error).

8. Registra el/los caso(s) de uso nuevo(s) en `infrastructure/container.ts`.
   Nunca dejes un caso de uso sin registrar.

9. (Solo si se pidió UI) `ui/features/<entidad>/hooks/use-*.ts`
   TanStack Query consumiendo `useContainer()`. Query keys centralizadas en
   `ui/shared/lib/query-keys.ts`.

10. (Solo si se pidió UI) `ui/features/<entidad>/pages/` o `components/`
    Textos vía `useTranslation()`, nunca hardcodeados. Estados vacío/error con rol
    accesible (`role="alert"`, `<output>`). `pages/` solo si cuelga directamente
    de una ruta; si es una pieza reutilizada por una página, va en `components/`.

11. (Solo si se pidió UI) Traducciones en
    `ui/shared/i18n/locales/{es,en}/<entidad>.json`, planas y sin anidar salvo que
    el proyecto ya use namespaces con separador `:`.

## Tests mínimos

- Dominio: solo si hay reglas de negocio puras que testear.
- Mapper: siempre, incluyendo el caso nulo/edge si el campo es opcional.
- Componente (si hay UI): estado vacío y error, inyectando un container falso vía
  el provider del proyecto. Nunca mockear `fetch` ni módulos.

## No hagas

- No crear carpetas vacías ni "por si acaso".
- No empezar por el componente ni por la UI.
- No dejar que un DTO salga de `infrastructure/`.
- No fusionar schema y mapper en un solo paso.
- No usar DI containers externos (tsyringe, Inversify): todo pasa por
  `container.ts` con inyección manual.

## Cuándo NO usar esta skill sin supervisión

Si la tarea requiere decidir nombres de dominio ambiguos, elegir entre varias
formas válidas de modelar algo, o hay duda real de diseño (no solo mecánica de
capas), señala la duda en vez de asumir y seguir. Esta skill está pensada para
tareas de patrón conocido, no para decisiones de arquitectura nuevas.