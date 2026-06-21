# Skill: Frontend React + TypeScript

## Componentes

- Funcionales siempre; nunca class components
- Props tipadas con interface (no type para props, salvo que necesites union/intersection)
- Un componente por archivo
- Nombre del archivo = nombre del componente (PascalCase)
- Si un componente supera ~150 líneas, probablemente necesita dividirse

## Hooks

- Custom hooks en /hooks/, prefijo `use`
- No llames hooks dentro de condicionales o loops
- useEffect: siempre con dependencias explícitas
- Evita useEffect para derivar estado; usa useMemo o calcula directamente en render

## Estado

- Estado local con useState para UI simple
- Si el estado se comparte entre 3+ componentes no relacionados, considera Context o Zustand
- No pongas lógica de negocio en componentes; extráela a hooks o utilities

## Tipos

- Nunca `any`; si no sabes el tipo, usa `unknown` y valídalo
- Tipos de API response siempre definidos explícitamente
- Evita type assertions (`as Tipo`) salvo que sean inevitables

## Imports

- Paths absolutos configurados en tsconfig (no `../../../`)
- Barrel exports (index.ts) solo si el módulo tiene 3+ exports relacionados
