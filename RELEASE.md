# Odiseo 1.2.10

Publicada el 1 de diciembre de 2026.

Esta versión corrige el número de versión que mostraba el “Acerca de” (antes decía 1.2.7 aunque la app instalada era 1.2.9) y agrega un botón para cancelar la espera del consentimiento de Google.

## Novedades

- **Cancelar consentimiento de Google**: mientras Integraciones espera el redirect OAuth hay un botón “Cancelar”. No borra tokens existentes y libera el puerto de redirect para volver a intentar.
- **Versión confiable**: `src/version.ts` pasó a 1.2.10 y `npm run build` falla si package.json, Cargo.toml, tauri.conf.json y la UI dejan de coincidir.

## Correcciones

- **Updater / Acerca de**: el panel mostraba “Instalada: v1.2.7” y “Ya tenés la versión más reciente” aunque el registro de Windows indicaba 1.2.9. Era solo el número pintado en la UI; el manifiesto firmado y la pubkey son correctos.
- **Google Drive en el prompt**: si Google no está conectado, el agente no ofrece tools `gdrive_*` ni dice que puede ver el Drive; si está conectado, aclara que el scope `drive.file` solo alcanza archivos creados o abiertos por Odiseo.

## Cómo actualizar

Abrí Odiseo y entrá a **Configuración → Acerca de → Buscar actualizaciones**.
La descarga se verifica con la clave pública de la app antes de instalarse.

Si preferís instalar manualmente, el instalador está en `v1.2.10/`.
