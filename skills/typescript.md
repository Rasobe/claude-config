# Skill: TypeScript estricto

## Configuración esperada

- strict: true en tsconfig
- noUncheckedIndexedAccess: true recomendado
- paths configurados para imports absolutos

## Reglas

- Nunca `any`; si viene de librería externa sin tipos, usa `unknown` y valida
- `interface` para objetos y contratos
- `type` para unions, intersections y aliases primitivos
- Genéricos cuando una función sirve para múltiples tipos
- Discriminated unions para modelar estados (loading/error/success), no booleanos separados

## Patrones preferidos

- Zod para validar datos externos (API responses, form inputs) y derivar tipos de ahí
- Const assertions (`as const`) para arrays y objetos que no cambian
- Evita type assertions (`as Tipo`) salvo que sean inevitables y lo justifiques
