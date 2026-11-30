# STENOGRAMA

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · **Romani čhib** · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

Lungo audio-transkripcia, direkt andro browseri. Ekh unikalo HTML-file, bi kontosko, bi serveroskoro, bi vodeno chinhosko. Ćiro audio-file na džal avri andar o aparato; či o model Whisper pherel tele ekh sikavno.

Kerdo e Claudeja karing o Alexio, andi duhh „bi sinorenge” / trade-free.

**I aplikacia dži-ando-ćivo (palo aktivacia le GitHub Pages):** https://chiuta.github.io/stenograma/

## So kerel

- Transkribil lunge audio-filea e **lokalone Whispereha** (WebGPU kana o browseri si les, aver procesori/WASM).
- **MP3 taj WAV si genode pe kotora**, aleske o lungipe na si ograničimo katar i memoria. Averé formati (M4A, OGG/Opus, MP4, FLAC) si dekodime sa (rekomandisardo dži-ka ~90 minuturi).
- Čhinel sa kotor ando **ćhino pauzo**, te na phagel lava. O progresi garuvel pe andro browseri: efta te ačhes taj te **džas majdur** le istesa file.
- Editori andi pagina: ćhin pe ek vaxt te ašunes o than, ladžar o teksto direkt.
- Lel avri e fantomaćhe fraze tipikone le Whisperesko („Pe dikhipe, mištes”) taj o ciklusi le ripetirinengo (opcionalo).
- Eksporto: **.txt** (le vaxteskere markinenca vaj bi lende), **.srt**, **.vtt**, **.docx**, kopirinipe ando clipboard.
- Interfejso ando **romanipe, angliko, francuziko, nemcko, spaniko, italiko taj ungriko**; o vorbimo čhib džal pala i čhib le interfejsoski, ama šaj te ruminel pe.
- **PWA**: instalil pe taj kerel buti offline (i aplikacia taj i biblioteka; o model ačhel andro cache le browserosko palo o ankutno tele-pherdipe).

## Modelurja

| Model | Bareipe | Nota |
| --- | --- | --- |
| tiny | ~40 MB | zurales, laćho kvaliteto na |
| base | ~80 MB | ekvilibrimo |
| small | ~250 MB | rekomandisardo |
| large-v3-turbo | ~0,8 GB | o majlaćho; či e WebGPU-sa |

Pe procesori (WASM) i transkripcia šaj te del but droms sar o audio; e WebGPU-sa si, sar sa, majzurali sar o ćaćo vaxt.

## Instalacia

- **Sasto:** putr `index.html` duvar-klik (andro Chrome/Edge). Kerel buti vi aźa; ama o PWA mangel HTTPS.
- **PWA / GitHub Pages:** Settings › Pages › Deploy from a branch › `main` / `(root)`.
- **Lokalo e serveriha:** `node tests/serve.js` taj putr e adresa so sikavel pe.

## Limiturja

- O Safari na dekodil Opus (o formati le WhatsApp-voćenge `.opus`/`.ogg`); konvertisar ando MP3 vaj WAV.
- Le filea save na si MP3/WAV si dekodime sa andi memoria; maj but sar 600 MB i aplikacia mangel konvertisaripe.
- Dok kerel buti, rakh putrdi i fila taj o ekrano ušto (i aplikacia manglol „wake lock” kaj o browseri del les).
- E rarivne lava, e themutne anava taj e akronimi si te ladžaren pe vastesa; o Whisper garavel.

## Avrutne dependencie taj verifikacia

Phercarde katar o jsDelivr, či kana ankutno bišol e transkripcia: `@huggingface/transformers@3.7.6` (transformers.js, Apache-2.0), e ONNX runtime-eha. I aplikacia dikhel e **SHA-384** pečatura le bibliotekakiri angle o importi; te na si ekhe, ačhel. E Whisper-modelurja (OpenAI, MIT; ONNX-konversie katar o Hugging Face) pherde si tele katar o Hugging Face. I CSP-politika le paginakiri limitil e skripturia ko pagina, jsDelivr taj `blob:`.

## Stare

Testisardo automatikane (`npm test`, ando CI pe Ubuntu 26.04 e majneve Node.js-eha): o indeksiripe le MP3-engo (MPEG-1/2, ID3, odgovoripe le zgomotoske), o genipe le WAV-esko ando but formaturja, o alosaripe le čhinipnaskere ćhandimata, o ćistipe le segmentenge, o eksporturja (vi ek ćaćo .docx), o ćavie taj o markeri sa le čhibengere, taj, ando ćaćo Chromium: PWA + offline, ruminipe le čhibako, transkripcia pe kotora taj eksporturja.

**Na testisardo:** o ćaćo Whisper (o modelurja na zhutisarde te pheren pe tele andi dezvoltisaripeskeri sfera; o testurja kerena buti e simulisardone motoriha), e ćaće anava le ONNX modelurengere taj e WebGPU opcie, Safari/iOS, o zurales pe ćaće aparatura. Te vareso na kerel buti, kar buti e butonea „Kopirisar e detalie le suportoske”.

## Dezvoltisaripe

```
npm install
CHROME_PATH=/usr/bin/google-chrome npm test   # CHROME_PATH e opțional dacă ai rulat `npx playwright install chromium`
```

I aplikacia si sasti ando `index.html`; `sw.js` taj `manifest.webmanifest` si numa le PWA-ske.

## Licenca

MIT — dikh `LICENSE`.
