# Odiseo 1.2.9

Publicada el 30 de noviembre de 2026.

Esta versión agrega el resumen de PDFs desde el visor embebido y hace más
tolerante al agente en los turnos largos, con lectura local de documentos y
avisos claros cuando se usa el modo gratuito.

## Novedades

- **Resumir PDF desde el visor**: el visor embebido suma un botón “Resumir”
  que extrae el texto del documento y pide el resumen al agente, sin volcar
  todo el PDF en el chat.
- **Lectura de PDFs sin depender de Gemini**: la extracción es local, así que
  funciona también con Groq y OpenAI. `read_pdf_file` devuelve tramos con
  `offset` y `max_chars`.
- **BYOK sin cuota de documentos**: con API key propia no se descuentan las
  lecturas mensuales del plan.
- **Loop agéntico más tolerante**: 5 rondas con key propia y 3 en modo
  gratuito, hasta 16 tools activas y resultados de 6.000 caracteres. Se evita
  el corte prematuro al agendar o consultar.
- **Cierre con resultado confirmado**: si el modelo no redacta el cierre,
  `tool_result_digest` muestra el último resultado exitoso.
- **Precarga de Google separada**: Calendar, Drive y Sheets se activan solo
  cuando corresponde.
- **Tooling de Iurix más claro**: `iurix_expediente` e `iurix_pdf` distinguen
  actuación (`act`) de escrito (`escId`).

## Correcciones

- **PDFs de fallos con Groq**: el texto se recorta según el proveedor para
  evitar errores 413 por tamaño del pedido.
- **Avisos de modo gratuito**: el chat y Configuración → Modelo explican el
  cupo compartido y ofrecen cargar una API key propia.

## Cómo actualizar

Abrí Odiseo y entrá a **Configuración → Acerca de → Buscar actualizaciones**.
La descarga se verifica con la clave pública de la app antes de instalarse.

Si preferís instalar manualmente, el instalador está en `v1.2.9/`.
