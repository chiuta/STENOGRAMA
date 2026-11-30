# STENOGRAMA

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · **Čeština** · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

Přepis dlouhých zvukových nahrávek přímo v prohlížeči. Jeden soubor HTML, bez účtu, bez serveru, bez vodoznaku. Tvůj zvukový soubor neopouští zařízení; jednorázově se stahuje pouze model Whisper.

Vytvořeno s Claudem pro Alexia, v duchu „bez hranic” / trade-free.

**Živá aplikace (po aktivaci GitHub Pages):** https://chiuta.github.io/stenograma/

## Co dělá

- Přepisuje dlouhé zvukové soubory pomocí **lokálního modelu Whisper** (WebGPU, pokud ho prohlížeč má, jinak procesor/WASM).
- **MP3 a WAV se čtou po částech**, takže délka není omezena pamětí. Ostatní formáty (M4A, OGG/Opus, MP4, FLAC) se dekódují celé (doporučeno do ~90 minut).
- Každý úsek řeže v **pauze**, aby nerozdělil slova. Průběh se ukládá v prohlížeči: můžeš zastavit a **obnovit** stejný soubor.
- Editor na stránce: klikni na čas, abys slyšel dané místo, a text opravuj přímo.
- Odstraňuje typické přízračné věty Whisperu („Děkuji za sledování”) a smyčky opakování (volitelně).
- Export: **.txt** (s časovými značkami nebo bez nich), **.srt**, **.vtt**, **.docx**, kopírování do schránky.
- Rozhraní v **rumunštině, angličtině, francouzštině, němčině, španělštině, italštině a maďarštině**; mluvený jazyk následuje jazyk rozhraní, ale lze ho změnit.
- **PWA**: instaluje se a funguje offline (aplikace a knihovna; model zůstává po prvním stažení v mezipaměti prohlížeče).

## Modely

| Model | Velikost | Poznámky |
| --- | --- | --- |
| tiny | ~40 MB | rychlý, slabá kvalita |
| base | ~80 MB | vyvážený |
| small | ~250 MB | doporučený |
| large-v3-turbo | ~0,8 GB | nejlepší; pouze s WebGPU |

Na procesoru (WASM) může přepis trvat několikanásobek délky zvuku; s WebGPU je zpravidla rychlejší než v reálném čase.

## Instalace

- **Jednoduše:** otevři `index.html` dvojklikem (v Chrome/Edge). Funguje i tak; PWA však vyžaduje HTTPS.
- **PWA / GitHub Pages:** Settings › Pages › Deploy from a branch › `main` / `(root)`.
- **Lokálně se serverem:** `node tests/serve.js` a otevři zobrazenou adresu.

## Omezení

- Safari nedekóduje Opus (formát hlasových zpráv WhatsAppu `.opus`/`.ogg`); převeď na MP3 nebo WAV.
- Soubory, které nejsou MP3/WAV, se dekódují celé do paměti; nad 600 MB aplikace žádá převod.
- Dokud pracuje, nech kartu otevřenou a obrazovku vzhůru (aplikace žádá „wake lock”, pokud ho prohlížeč nabízí).
- Vzácná slova, vlastní jména a zkratky se opravují ručně; Whisper se mýlí.

## Externí závislosti a ověření

Načítají se z jsDelivr, pouze při prvním použití přepisu: `@huggingface/transformers@3.7.6` (transformers.js, Apache-2.0), s běhovým prostředím ONNX. Aplikace před importem ověřuje otisk **SHA-384** knihovny; při neshodě se zastaví. Modely Whisper (OpenAI, MIT; konverze ONNX z Hugging Face) se stahují z Hugging Face. Politika CSP na stránce omezuje skripty na stránku, jsDelivr a `blob:`.

## Stav

Automaticky testováno (`npm test`, v CI na Ubuntu 26.04 s nejnovější verzí Node.js): indexování MP3 (MPEG-1/2, ID3, odmítnutí šumu), čtení WAV v několika formátech, volba bodů řezu, čištění segmentů, exporty (včetně platného .docx), klíče a značky všech jazyků, a ve skutečném Chromiu: PWA + offline, změna jazyka, přepis po úsecích a exporty.

**Netestováno:** skutečný Whisper (modely se ve vývojovém prostředí nepodařilo stáhnout; testy používají simulovaný engine), přesné názvy modelů ONNX a možnosti WebGPU, Safari/iOS, rychlost na skutečných zařízeních. Pokud něco nefunguje, použij tlačítko „Kopírovat údaje pro podporu”.

## Vývoj

```
npm install
CHROME_PATH=/usr/bin/google-chrome npm test   # CHROME_PATH e opțional dacă ai rulat `npx playwright install chromium`
```

Aplikace je celá v `index.html`; `sw.js` a `manifest.webmanifest` slouží pouze pro PWA.

## Licence

MIT — viz `LICENSE`.
