# STENOGRAMA

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · **Español** · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

Transcripción de audio larga, directamente en el navegador. Un solo archivo HTML, sin cuenta, sin servidor, sin marca de agua. Tu archivo de audio no sale del dispositivo; solo el modelo Whisper se descarga una única vez.

Hecho con Claude para Alexio, en el espíritu «sin fronteras» / trade-free.

**La aplicación en línea (tras activar GitHub Pages):** https://chiuta.github.io/stenograma/

## Qué hace

- Transcribe archivos de audio largos con **Whisper local** (WebGPU cuando el navegador lo tiene, si no procesador/WASM).
- **MP3 y WAV se leen por trozos**, así que la duración no está limitada por la memoria. Los demás formatos (M4A, OGG/Opus, MP4, FLAC) se decodifican enteros (recomendado hasta unos 90 minutos).
- Corta cada porción en una **pausa**, para no partir palabras. El progreso se guarda en el navegador: puedes detenerte y **reanudar** el mismo archivo.
- Editor en la página: pulsa un tiempo para escuchar ese punto, corrige el texto directamente.
- Elimina las frases fantasma típicas de Whisper («Gracias por ver») y los bucles de repeticiones (opcional).
- Exportación: **.txt** (con o sin marcas de tiempo), **.srt**, **.vtt**, **.docx**, copia al portapapeles.
- Interfaz en **rumano, inglés, francés, alemán, español, italiano y húngaro**; el idioma hablado sigue el idioma de la interfaz, pero se puede cambiar.
- **PWA**: se instala y funciona sin conexión (la aplicación y la biblioteca; el modelo queda en la caché del navegador tras la primera descarga).

## Modelos

| Modelo | Tamaño | Notas |
| --- | --- | --- |
| tiny | ~40 MB | rápido, calidad baja |
| base | ~80 MB | equilibrado |
| small | ~250 MB | recomendado |
| large-v3-turbo | ~0,8 GB | el mejor; solo con WebGPU |

En procesador (WASM) la transcripción puede tardar varias veces la duración del audio; con WebGPU suele ser más rápida que el tiempo real.

## Instalación

- **Sencillo:** abre `index.html` con doble clic (en Chrome/Edge). Funciona también así; sin embargo, la PWA exige HTTPS.
- **PWA / GitHub Pages:** Settings › Pages › Deploy from a branch › `main` / `(root)`.
- **Local con servidor:** `node tests/serve.js` y abre la dirección mostrada.

## Límites

- Safari no decodifica Opus (el formato de las notas de voz de WhatsApp `.opus`/`.ogg`); convierte a MP3 o WAV.
- Los archivos que no son MP3/WAV se decodifican enteros en memoria; por encima de 600 MB la aplicación pide la conversión.
- Mientras trabaja, mantén la pestaña abierta y la pantalla activa (la aplicación solicita un «wake lock» donde el navegador lo ofrece).
- Las palabras raras, los nombres propios y los acrónimos se corrigen a mano; Whisper se equivoca.

## Dependencias externas y verificación

Se cargan desde jsDelivr, solo en el primer uso de la transcripción: `@huggingface/transformers@3.7.6` (transformers.js, Apache-2.0), con el runtime ONNX. La aplicación verifica la huella **SHA-384** de la biblioteca antes de importarla; si no coincide, se detiene. Los modelos Whisper (OpenAI, MIT; conversiones ONNX de Hugging Face) se descargan de Hugging Face. La política CSP de la página limita los scripts a la página, jsDelivr y `blob:`.

## Estado

Probado automáticamente (`npm test`, en CI sobre Ubuntu 26.04 con el Node.js más reciente): la indexación de MP3 (MPEG-1/2, ID3, rechazo del ruido), la lectura de WAV en varios formatos, la elección de los puntos de corte, la limpieza de segmentos, las exportaciones (incluido un .docx válido), las claves y marcadores de todos los idiomas y, en un Chromium real: PWA + sin conexión, cambio de idioma, transcripción por porciones y exportaciones.

**Sin probar:** Whisper real (los modelos no se pudieron descargar en el entorno de desarrollo; las pruebas usan un motor simulado), los nombres exactos de los modelos ONNX y las opciones de WebGPU, Safari/iOS, la velocidad en dispositivos reales. Si algo no funciona, usa el botón «Copiar detalles para soporte».

## Desarrollo

```
npm install
CHROME_PATH=/usr/bin/google-chrome npm test   # CHROME_PATH e opțional dacă ai rulat `npx playwright install chromium`
```

La aplicación está por completo en `index.html`; `sw.js` y `manifest.webmanifest` son solo para la PWA.

## Licencia

MIT — véase `LICENSE`.
