# STENOGRAMA

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · **Magyar** · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

Hosszú hangfelvételek átírása közvetlenül a böngészőben. Egyetlen HTML-fájl, fiók nélkül, szerver nélkül, vízjel nélkül. A hangfájlod nem hagyja el az eszközt; csak a Whisper modell töltődik le egyszer.

Claude-dal készült Alexio számára, a „határok nélkül” / trade-free szellemében.

**Az élő alkalmazás (a GitHub Pages bekapcsolása után):** https://chiuta.github.io/stenograma/

## Mit tud

- Hosszú hangfájlokat ír át **helyi Whisperrel** (WebGPU, ha a böngésző támogatja, különben processzor/WASM).
- **Az MP3 és a WAV darabokban kerül beolvasásra**, így a hosszt nem korlátozza a memória. A többi formátumot (M4A, OGG/Opus, MP4, FLAC) egészben dekódolja (kb. 90 percig ajánlott).
- Minden szeletet egy **szünetnél** vág, hogy ne szakítson szavakat. Az előrehaladás a böngészőben mentődik: megállhatsz, és **folytathatod** ugyanazt a fájlt.
- Szerkesztő az oldalon: kattints egy időpontra, hogy meghallgasd a helyet, és javítsd közvetlenül a szöveget.
- Eltávolítja a Whisperre jellemző szellemmondatokat („Köszönöm, hogy megnézted”) és az ismétlési hurkokat (választható).
- Exportálás: **.txt** (időbélyegekkel vagy anélkül), **.srt**, **.vtt**, **.docx**, másolás a vágólapra.
- Felület **románul, angolul, franciául, németül, spanyolul, olaszul és magyarul**; a beszélt nyelv a felület nyelvét követi, de módosítható.
- **PWA**: telepíthető és offline is fut (az alkalmazás és a könyvtár; a modell az első letöltés után a böngésző gyorsítótárában marad).

## Modellek

| Modell | Méret | Megjegyzések |
| --- | --- | --- |
| tiny | ~40 MB | gyors, gyenge minőség |
| base | ~80 MB | kiegyensúlyozott |
| small | ~250 MB | ajánlott |
| large-v3-turbo | ~0,8 GB | a legjobb; csak WebGPU-val |

Processzoron (WASM) az átírás a hanghossz többszöröséig is tarthat; WebGPU-val általában gyorsabb a valós időnél.

## Telepítés

- **Egyszerű:** nyisd meg az `index.html` fájlt dupla kattintással (Chrome/Edge-ben). Így is működik; a PWA azonban HTTPS-t igényel.
- **PWA / GitHub Pages:** Settings › Pages › Deploy from a branch › `main` / `(root)`.
- **Helyben szerverrel:** `node tests/serve.js`, majd nyisd meg a kiírt címet.

## Korlátok

- A Safari nem dekódolja az Opust (a WhatsApp hangüzenetek `.opus`/`.ogg` formátuma); konvertáld MP3-ba vagy WAV-ba.
- Az MP3/WAV-tól eltérő fájlokat egészben dekódolja a memóriában; 600 MB felett az alkalmazás konvertálást kér.
- Munka közben tartsd nyitva a lapot és ébren a képernyőt (az alkalmazás „wake lock”-ot kér, ahol a böngésző kínálja).
- A ritka szavakat, tulajdonneveket és betűszavakat kézzel kell javítani; a Whisper téved.

## Külső függőségek és ellenőrzés

A jsDelivr-ről töltődnek be, csak az átírás első használatakor: `@huggingface/transformers@3.7.6` (transformers.js, Apache-2.0), az ONNX futtatókörnyezettel. Az alkalmazás az importálás előtt ellenőrzi a könyvtár **SHA-384** ujjlenyomatát; eltérés esetén leáll. A Whisper modellek (OpenAI, MIT; ONNX-konverziók a Hugging Face-ről) a Hugging Face-ről töltődnek le. Az oldal CSP-szabályzata a szkripteket az oldalra, a jsDelivr-re és a `blob:`-ra korlátozza.

## Állapot

Automatikusan tesztelve (`npm test`, CI-ben Ubuntu 26.04-en a legújabb Node.js-sel): az MP3-indexelés (MPEG-1/2, ID3, a zaj elutasítása), a WAV beolvasása több formátumban, a vágási pontok kiválasztása, a szegmensek tisztítása, az exportok (érvényes .docx is), az összes nyelv kulcsai és jelölői, valamint valódi Chromiumban: PWA + offline, nyelvváltás, szeletenkénti átírás és exportok.

**Nem tesztelt:** a valódi Whisper (a modelleket nem lehetett letölteni a fejlesztői környezetben; a tesztek szimulált motort használnak), az ONNX modellek pontos nevei és a WebGPU opciók, Safari/iOS, a sebesség valódi eszközökön. Ha valami nem működik, használd a „Részletek másolása a támogatáshoz” gombot.

## Fejlesztés

```
npm install
CHROME_PATH=/usr/bin/google-chrome npm test   # CHROME_PATH e opțional dacă ai rulat `npx playwright install chromium`
```

Az alkalmazás teljes egészében az `index.html`-ben van; az `sw.js` és a `manifest.webmanifest` csak a PWA-hoz kell.

## Licenc

MIT — lásd: `LICENSE`.
