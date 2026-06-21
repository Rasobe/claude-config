Revisa el código actual en busca de problemas de linting y formato.

Reglas del proyecto:

- ESLint con reglas de React y TypeScript
- Prettier para formato (comillas simples, sin semicolons, trailing comma en multiline)
- Sin imports no usados
- Sin variables declaradas y no usadas
- Hooks de React: respetar reglas de hooks (no condicionales, no dentro de loops)
- Ordenar imports: 1) externos 2) internos absolutos 3) relativos

Devuelve únicamente los problemas encontrados con la corrección exacta.
No reformatees todo el archivo si solo hay cambios menores.
