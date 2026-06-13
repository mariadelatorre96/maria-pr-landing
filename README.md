# María PR — Landing

Sitio de una página para María PR. HTML estático, sin build, sin dependencias.

## Estructura
- `index.html` — la landing (nombre, fotos B&N en movimiento, formulario).
- `assets/` — las 5 fotografías de fondo (.webp).
- `apps-script.gs` — el código de Google Apps Script que recibe el formulario (guarda en Google Sheet + manda correo). NO es parte del sitio; se pega en Google Apps Script.
- `GUIA-DEPLOY.md` — pasos para dejar todo en línea.

## Deploy
Es un sitio estático: cualquier hosting sirve. Recomendado: Vercel (gratis).
Ver `GUIA-DEPLOY.md` para el paso a paso completo.

## El formulario
Antes de publicar, abre `index.html` y reemplaza `FORM_ENDPOINT` con la URL de tu Google Apps Script (ver guía).
