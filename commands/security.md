Analiza el código desde una perspectiva de seguridad frontend.

Revisa:

1. XSS: uso de dangerouslySetInnerHTML, innerHTML, o interpolación sin sanitizar
2. Exposición de datos sensibles en el cliente (API keys, tokens en código o localStorage)
3. Inputs de usuario que llegan a URLs, queries, o eval sin validación
4. Dependencias de terceros que manejan datos sensibles
5. Headers y políticas de seguridad si hay configuración de Next.js visible
6. Autenticación: tokens expuestos, rutas no protegidas, lógica de auth en cliente que debería estar en servidor

Para cada problema encontrado:

- Severidad: Alta / Media / Baja
- Descripción concisa del riesgo
- Corrección concreta
