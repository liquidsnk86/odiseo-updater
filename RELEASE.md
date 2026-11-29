# Odiseo 1.2.8

Publicada el 29 de noviembre de 2026.

Esta versión suma el plan Max 2, hace visibles los límites por plan, agrega
cuota mensual de lecturas de documentos con Gemini y simplifica el tooling del
agente para enfocarlo en el trabajo del estudio.

## Novedades

- **Plan Max 2**: la card Max gira en 3D y muestra Max 2 ($180.000/mes), con
  link de pago y límites visibles.
- **Límites por plan**: expedientes por sync, fallos y lecturas de documentos
  por mes, mostrados en las cards.
- **Lecturas de documentos con Gemini**: PDFs/documentos se leen con Gemini y
  consumen cuota mensual según el plan.
- **Búsqueda de causas más precisa**: `search_causas` evita volcar toda la
  tabla; `list_causas` acepta límite.
- **Agente más enfocado**: se quitaron las herramientas de búsqueda web
  general; el navegador integrado sigue disponible para flujos del estudio.

## Cómo actualizar

Abrí Odiseo y entrá a **Configuración → Acerca de → Buscar actualizaciones**.
La descarga se verifica con la clave pública de la app antes de instalarse.

Si preferís instalar manualmente, el instalador está en `v1.2.8/`.
