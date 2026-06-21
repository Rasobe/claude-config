Genera un mensaje de commit para los cambios actuales.

Reglas:

- Formato: type(scope): description
- En inglés, imperativo, sin punto final, máximo 72 caracteres
- Type: feat, fix, refactor, chore, docs, style, test, perf
- Scope: nombre del módulo, página, o componente afectado (corto)
- Si los cambios son heterogéneos y no caben en un commit, propón varios commits separados con el orden lógico

Solo devuelve el mensaje o mensajes. Sin explicaciones adicionales.
