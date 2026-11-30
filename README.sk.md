# STENOGRAMA

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · **Slovenčina** · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

Prepis dlhých zvukových nahrávok priamo v prehliadači. Jeden súbor HTML, bez účtu, bez servera, bez vodoznaku. Tvoj zvukový súbor neopúšťa zariadenie; iba model Whisper sa stiahne jednorazovo.

Vytvorené s Claude pre Alexio, v duchu „bez hraníc” / trade-free.

**Živá aplikácia (po aktivácii GitHub Pages):** https://chiuta.github.io/stenograma/

## Čo robí

- Prepisuje dlhé zvukové súbory pomocou **lokálneho modelu Whisper** (WebGPU, keď ho prehliadač má, inak procesor/WASM).
- **MP3 a WAV sa čítajú po častiach**, takže dĺžka nie je obmedzená pamäťou. Ostatné formáty (M4A, OGG/Opus, MP4, FLAC) sa dekódujú celé (odporúča sa do ~90 minút).
- Každý úsek rozreže v **pauze**, aby nerozdelil slová. Priebeh sa ukladá v prehliadači: môžeš zastaviť a **obnoviť** ten istý súbor.
- Editor na stránke: klikni na čas, aby si si vypočul dané miesto, a text opravuj priamo.
- Odstraňuje typické duchovné vety Whisperu („Ďakujem za pozretie”) a slučky opakovaní (voliteľné).
- Export: **.txt** (s časovými značkami alebo bez nich), **.srt**, **.vtt**, **.docx**, kopírovanie do schránky.
- Rozhranie v **rumunčine, angličtine, francúzštine, nemčine, španielčine, taliančine a maďarčine**; hovorený jazyk sleduje jazyk rozhrania, ale dá sa zmeniť.
- **PWA**: dá sa nainštalovať a funguje offline (aplikácia a knižnica; model zostáva po prvom stiahnutí vo vyrovnávacej pamäti prehliadača).

## Modely

| Model | Veľkosť | Poznámky |
| --- | --- | --- |
| tiny | ~40 MB | rýchly, slabá kvalita |
| base | ~80 MB | vyvážený |
| small | ~250 MB | odporúčaný |
| large-v3-turbo | ~0,8 GB | najlepší; iba s WebGPU |

Na procesore (WASM) môže prepis trvať niekoľkonásobne dlhšie než zvuk; s WebGPU je spravidla rýchlejší než reálny čas.

## Inštalácia

- **Jednoducho:** otvor `index.html` dvojitým kliknutím (v Chrome/Edge). Funguje aj tak; PWA však vyžaduje HTTPS.
- **PWA / GitHub Pages:** Settings › Pages › Deploy from a branch › `main` / `(root)`.
- **Lokálne so serverom:** `node tests/serve.js` a otvor zobrazenú adresu.

## Obmedzenia

- Safari nedekóduje Opus (formát hlasových správ WhatsAppu `.opus`/`.ogg`); skonvertuj na MP3 alebo WAV.
- Súbory, ktoré nie sú MP3/WAV, sa dekódujú celé do pamäte; nad 600 MB aplikácia žiada konverziu.
- Kým pracuje, nechaj kartu otvorenú a obrazovku zobudenú (aplikácia žiada „wake lock”, ak ho prehliadač ponúka).
- Zriedkavé slová, vlastné mená a skratky sa opravujú ručne; Whisper sa mýli.

## Externé závislosti a overenie

Načítavajú sa z jsDelivr, iba pri prvom použití prepisu: `@huggingface/transformers@3.7.6` (transformers.js, Apache-2.0), s behovým prostredím ONNX. Aplikácia pred importom overuje odtlačok **SHA-384** knižnice; pri nezhode sa zastaví. Modely Whisper (OpenAI, MIT; konverzie ONNX z Hugging Face) sa sťahujú z Hugging Face. Politika CSP na stránke obmedzuje skripty na stránku, jsDelivr a `blob:`.

## Stav

Automaticky testované (`npm test`, v CI na Ubuntu 26.04 s najnovšou verziou Node.js): indexovanie MP3 (MPEG-1/2, ID3, odmietnutie šumu), čítanie WAV vo viacerých formátoch, výber bodov rezu, čistenie segmentov, exporty (vrátane platného .docx), kľúče a značky všetkých jazykov, a v skutočnom prehliadači Chromium: PWA + offline, zmena jazyka, prepis po úsekoch a exporty.

**Netestované:** skutočný Whisper (modely sa vo vývojovom prostredí nepodarilo stiahnuť; testy používajú simulovaný engine), presné názvy modelov ONNX a možnosti WebGPU, Safari/iOS, rýchlosť na skutočných zariadeniach. Ak niečo nefunguje, použi tlačidlo „Kopírovať údaje pre podporu”.

## Vývoj

```
npm install
CHROME_PATH=/usr/bin/google-chrome npm test   # CHROME_PATH e opțional dacă ai rulat `npx playwright install chromium`
```

Aplikácia je celá v `index.html`; `sw.js` a `manifest.webmanifest` slúžia iba pre PWA.

## Licencia

MIT — pozri `LICENSE`.
