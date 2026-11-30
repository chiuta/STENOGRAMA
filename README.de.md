# STENOGRAMA

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · **Deutsch** · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

Lange Audio-Transkription, direkt im Browser. Eine einzige HTML-Datei, ohne Konto, ohne Server, ohne Wasserzeichen. Deine Audiodatei verlässt das Gerät nicht; nur das Whisper-Modell wird einmalig heruntergeladen.

Mit Claude für Alexio gemacht, im Geist von „ohne Grenzen“ / trade-free.

**Die Live-App (nach der Aktivierung von GitHub Pages):** https://chiuta.github.io/stenograma/

## Was sie kann

- Transkribiert lange Audiodateien mit **lokalem Whisper** (WebGPU, wenn der Browser es hat, sonst Prozessor/WASM).
- **MP3 und WAV werden stückweise gelesen**, die Dauer ist also nicht durch den Speicher begrenzt. Andere Formate (M4A, OGG/Opus, MP4, FLAC) werden vollständig dekodiert (empfohlen bis etwa 90 Minuten).
- Schneidet jeden Abschnitt in einer **Pause**, damit keine Wörter zerrissen werden. Der Fortschritt wird im Browser gespeichert: Du kannst anhalten und dieselbe Datei **fortsetzen**.
- Editor in der Seite: Klicke auf eine Zeit, um die Stelle anzuhören, und korrigiere den Text direkt.
- Entfernt die für Whisper typischen Geistersätze („Danke fürs Zuschauen“) und Wiederholungsschleifen (optional).
- Export: **.txt** (mit oder ohne Zeitmarken), **.srt**, **.vtt**, **.docx**, Kopieren in die Zwischenablage.
- Oberfläche auf **Rumänisch, Englisch, Französisch, Deutsch, Spanisch, Italienisch und Ungarisch**; die gesprochene Sprache folgt der Oberflächensprache, lässt sich aber ändern.
- **PWA**: lässt sich installieren und läuft offline (die App und die Bibliothek; das Modell bleibt nach dem ersten Download im Cache des Browsers).

## Modelle

| Modell | Größe | Hinweise |
| --- | --- | --- |
| tiny | ~40 MB | schnell, schwache Qualität |
| base | ~80 MB | ausgewogen |
| small | ~250 MB | empfohlen |
| large-v3-turbo | ~0,8 GB | das beste; nur mit WebGPU |

Auf dem Prozessor (WASM) kann die Transkription ein Mehrfaches der Audiodauer dauern; mit WebGPU ist sie in der Regel schneller als Echtzeit.

## Installation

- **Einfach:** Öffne `index.html` per Doppelklick (in Chrome/Edge). Das funktioniert auch so; die PWA verlangt jedoch HTTPS.
- **PWA / GitHub Pages:** Settings › Pages › Deploy from a branch › `main` / `(root)`.
- **Lokal mit Server:** `node tests/serve.js` und die angezeigte Adresse öffnen.

## Grenzen

- Safari dekodiert Opus nicht (das Format der WhatsApp-Sprachnachrichten `.opus`/`.ogg`); in MP3 oder WAV konvertieren.
- Dateien, die nicht MP3/WAV sind, werden vollständig im Speicher dekodiert; über 600 MB verlangt die App eine Konvertierung.
- Halte während der Arbeit den Tab geöffnet und den Bildschirm wach (die App fordert einen „Wake Lock“ an, wo der Browser ihn anbietet).
- Seltene Wörter, Eigennamen und Akronyme werden von Hand korrigiert; Whisper irrt sich.

## Externe Abhängigkeiten und Überprüfung

Von jsDelivr geladen, nur bei der ersten Nutzung der Transkription: `@huggingface/transformers@3.7.6` (transformers.js, Apache-2.0), mit der ONNX-Runtime. Die App prüft den **SHA-384**-Fingerabdruck der Bibliothek vor dem Import; bei Abweichung bricht sie ab. Die Whisper-Modelle (OpenAI, MIT; ONNX-Konvertierungen von Hugging Face) werden von Hugging Face heruntergeladen. Die CSP-Richtlinie der Seite beschränkt Skripte auf die Seite, jsDelivr und `blob:`.

## Stand

Automatisch getestet (`npm test`, in der CI auf Ubuntu 26.04 mit dem neuesten Node.js): die MP3-Indizierung (MPEG-1/2, ID3, Zurückweisung von Rauschen), das Lesen von WAV in mehreren Formaten, die Wahl der Schnittpunkte, die Bereinigung der Segmente, die Exporte (einschließlich eines gültigen .docx), die Schlüssel und Markierungen aller Sprachen und, in einem echten Chromium: PWA + offline, Sprachwechsel, Transkription in Abschnitten und Exporte.

**Nicht getestet:** das echte Whisper (die Modelle konnten in der Entwicklungsumgebung nicht heruntergeladen werden; die Tests verwenden eine simulierte Engine), die genauen Namen der ONNX-Modelle und die WebGPU-Optionen, Safari/iOS, die Geschwindigkeit auf echten Geräten. Wenn etwas nicht funktioniert, nutze die Schaltfläche „Details für den Support kopieren“.

## Entwicklung

```
npm install
CHROME_PATH=/usr/bin/google-chrome npm test   # CHROME_PATH e opțional dacă ai rulat `npx playwright install chromium`
```

Die App steckt vollständig in `index.html`; `sw.js` und `manifest.webmanifest` sind nur für die PWA.

## Lizenz

MIT — siehe `LICENSE`.
