# Odiseo 1.2.11

Publicada el 2 de diciembre de 2026.

Esta versión agrega columnas personalizadas en la planilla de causas, habilita
la lectura de todo Google Drive y reduce el tooling del agente a lo esencial.

## Novedades

- **Columnas personalizadas en “Contabilidad y causas”**: podés crear columnas
  globales con el nombre que quieras y tipo texto o número. Los valores se
  guardan por causa y el sync de Iurix no los pisa.
- **Lectura completa de Google Drive**: la cuenta ahora puede buscar y
  descargar cualquier archivo del Drive, no solo los creados por Odiseo. Las
  cuentas ya conectadas tienen que reconectar Google para autorizar el permiso.

## Cambios

- **Menos herramientas**: se quitaron `list_processes`, `system_info`,
  `browser_press_key`, `browser_scroll`, `browser_back` y
  `browser_screenshot`. `run_powershell` sigue disponible para consultas del
  sistema y el navegador conserva navegación, lectura, click, escritura y
  cierre.

## Correcciones

- **Edición de la planilla**: editar una celda ya no borra el resto de la fila;
  el guardado es parcial y conserva los campos que no se tocaron.

## Cómo actualizar

Abrí Odiseo y entrá a **Configuración → Acerca de → Buscar actualizaciones**.
La descarga se verifica con la clave pública de la app antes de instalarse.

Si preferís instalar manualmente, el instalador está en `v1.2.11/`.
