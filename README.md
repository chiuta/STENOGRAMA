# STENOGRAMA

**English** · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

Long audio transcription, right in the browser. A single HTML file, no account, no server, no watermark. Your audio file never leaves your device; only the Whisper model is downloaded, once.

Made with Claude for Alexio, in the "without borders" / trade-free spirit.

**Live app (after enabling GitHub Pages):** https://chiuta.github.io/stenograma/

## What it does

- Transcribes long audio files with **local Whisper** (WebGPU when the browser has it, otherwise CPU/WASM).
- **MP3 and WAV are read in chunks**, so the duration is not limited by memory. Other formats (M4A, OGG/Opus, MP4, FLAC) are decoded whole (recommended up to ~90 minutes).
- Cuts each slice at a **pause**, so that words are not split. Progress is saved in the browser: you can stop and **resume** the same file.
- In-page editor: click a timestamp to listen to that spot, and correct the text directly.
- Removes the typical Whisper ghost phrases ("Thanks for watching") and repetition loops (optional).
- Export: **.txt** (with or without timestamps), **.srt**, **.vtt**, **.docx**, copy to clipboard.
- Interface in **Romanian, English, French, German, Spanish, Italian and Hungarian**; the spoken language follows the interface language, but it can be changed.
- **PWA**: installs and runs offline (the app and the library; the model stays in the browser cache after the first download).

## Models

| Model | Size | Notes |
| --- | --- | --- |
| tiny | ~40 MB | fast, poor quality |
| base | ~80 MB | balanced |
| small | ~250 MB | recommended |
| large-v3-turbo | ~0.8 GB | best; only with WebGPU |

On the CPU (WASM), transcription can take several times the audio duration; with WebGPU it is usually faster than real time.

## Installation

- **Simple:** open `index.html` by double-clicking it (in Chrome/Edge). It works that way too; the PWA, however, requires HTTPS.
- **PWA / GitHub Pages:** Settings › Pages › Deploy from a branch › `main` / `(root)`.
- **Local with a server:** `node tests/serve.js` and open the address shown.

## Limits

- Safari does not decode Opus (the format of WhatsApp voice messages `.opus`/`.ogg`); convert to MP3 or WAV.
- Files that are not MP3/WAV are decoded whole in memory; above 600 MB the app asks for conversion.
- While it works, keep the tab open and the screen awake (the app requests a "wake lock" where the browser offers it).
- Rare words, proper names and acronyms must be corrected manually; Whisper makes mistakes.

## External dependencies and verification

Loaded from jsDelivr, only on first use of transcription: `@huggingface/transformers@3.7.6` (transformers.js, Apache-2.0), with the ONNX runtime. The app verifies the library's **SHA-384** fingerprint before importing it; on a mismatch it stops. The Whisper models (OpenAI, MIT; ONNX conversions from Hugging Face) are downloaded from Hugging Face. The CSP policy in the page restricts scripts to the page, jsDelivr and `blob:`.

## Status

Automatically tested (`npm test`, in CI on Ubuntu 26.04 with the latest Node.js): MP3 indexing (MPEG-1/2, ID3, rejection of noise), reading WAV in several formats, choosing cut points, cleaning segments, exports (including a valid .docx), the keys and markers of all languages, and in real Chromium: PWA + offline, language switching, slice-by-slice transcription and exports.

**Untested:** real Whisper (the models could not be downloaded in the development environment; the tests use a simulated engine), the exact names of the ONNX models and the WebGPU options, Safari/iOS, speed on real devices. If something does not work, use the "Copy details for support" button.

## Development

```
npm install
CHROME_PATH=/usr/bin/google-chrome npm test   # CHROME_PATH e opțional dacă ai rulat `npx playwright install chromium`
```

The app is entirely in `index.html`; `sw.js` and `manifest.webmanifest` are only for the PWA.

## License

MIT — see `LICENSE`.
