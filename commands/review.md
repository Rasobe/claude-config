Revisa el código que acabo de escribir o modificar.

Busca en este orden de prioridad:

1. Bugs o edge cases no manejados (null, undefined, async sin await, etc.)
2. Problemas de seguridad (XSS, exposición de datos sensibles, dependencias de input no sanitizado)
3. Violaciones de TypeScript (any implícito, tipos forzados innecesariamente)
4. Inconsistencias con el estilo del resto del archivo
5. Complejidad innecesaria que pueda simplificarse sin cambiar el comportamiento

Formato de respuesta:

- Si no hay nada relevante en una categoría, no la menciones
- Sé concreto: indica línea o función, no generalidades
- No sugieras refactors grandes si no te los pido explícitamente
