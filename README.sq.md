# STENOGRAMA

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · **Shqip** · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

Transkriptim i incizimeve të gjata audio drejtpërdrejt në shfletues. Një skedar i vetëm HTML, pa llogari, pa server, pa filigran. Skedari yt audio nuk largohet nga pajisja; vetëm modeli Whisper shkarkohet një herë.

Bërë me Claude për Alexion, në frymën e «pa kufij» / trade-free.

**Aplikacioni drejtpërdrejt (pas aktivizimit të GitHub Pages):** https://chiuta.github.io/stenograma/

## Çfarë bën

- Transkripton skedarë të gjatë audio me **Whisper lokal** (WebGPU kur e ka shfletuesi, përndryshe procesor/WASM).
- **MP3 dhe WAV lexohen në copa**, kështu që kohëzgjatja nuk kufizohet nga memoria. Formatet e tjera (M4A, OGG/Opus, MP4, FLAC) dekodohen të plota (rekomandohet deri në ~90 minuta).
- E pret çdo copë në një **pushim**, që të mos i çajë fjalët. Përparimi ruhet në shfletues: mund ta ndalosh dhe ta **rinisësh** të njëjtin skedar.
- Redaktor brenda faqes: shtyp mbi një kohë për të dëgjuar vendin dhe korrigjo tekstin drejtpërdrejt.
- Heq frazat-fantazma tipike të Whisper («Faleminderit që shikuat») dhe sythet e përsëritjeve (opsionale).
- Eksport: **.txt** (me ose pa shenja kohore), **.srt**, **.vtt**, **.docx**, kopjim në clipboard.
- Ndërfaqe në **rumanisht, anglisht, frëngjisht, gjermanisht, spanjisht, italisht dhe hungarisht**; gjuha e folur ndjek gjuhën e ndërfaqes, por mund të ndryshohet.
- **PWA**: instalohet dhe punon pa internet (aplikacioni dhe biblioteka; modeli mbetet në memorien e fshehtë të shfletuesit pas shkarkimit të parë).

## Modelet

| Modeli | Madhësia | Shënime |
| --- | --- | --- |
| tiny | ~40 MB | i shpejtë, cilësi e dobët |
| base | ~80 MB | i ekuilibruar |
| small | ~250 MB | i rekomanduar |
| large-v3-turbo | ~0,8 GB | më i miri; vetëm me WebGPU |

Në procesor (WASM) transkriptimi mund të zgjasë disa herë sa kohëzgjatja e audios; me WebGPU zakonisht është më i shpejtë se koha reale.

## Instalimi

- **Thjesht:** hap `index.html` me dy klikime (në Chrome/Edge). Punon edhe kështu; por PWA kërkon HTTPS.
- **PWA / GitHub Pages:** Settings › Pages › Deploy from a branch › `main` / `(root)`.
- **Lokalisht me server:** `node tests/serve.js` dhe hap adresën e shfaqur.

## Kufizime

- Safari nuk dekodon Opus (formati i mesazheve zanore të WhatsApp `.opus`/`.ogg`); konverto në MP3 ose WAV.
- Skedarët që nuk janë MP3/WAV dekodohen të plotë në memorie; mbi 600 MB aplikacioni kërkon konvertim.
- Sa kohë punon, mbaje skedën të hapur dhe ekranin zgjuar (aplikacioni kërkon «wake lock» ku e ofron shfletuesi).
- Fjalët e rralla, emrat e përveçëm dhe shkurtesat korrigjohen me dorë; Whisper gabon.

## Varësi të jashtme dhe verifikim

Ngarkohen nga jsDelivr, vetëm në përdorimin e parë të transkriptimit: `@huggingface/transformers@3.7.6` (transformers.js, Apache-2.0), me mjedisin e ekzekutimit ONNX. Aplikacioni verifikon gjurmën **SHA-384** të bibliotekës para importimit; në rast mospërputhjeje ndalon. Modelet Whisper (OpenAI, MIT; konvertime ONNX nga Hugging Face) shkarkohen nga Hugging Face. Politika CSP në faqe i kufizon skriptet te faqja, jsDelivr dhe `blob:`.

## Gjendja

Testuar automatikisht (`npm test`, në CI në Ubuntu 26.04 me versionin më të fundit të Node.js): indeksimi i MP3 (MPEG-1/2, ID3, refuzimi i zhurmës), leximi i WAV në disa formate, zgjedhja e pikave të prerjes, pastrimi i segmenteve, eksportet (përfshirë një .docx të vlefshëm), çelësat dhe shenjat e të gjitha gjuhëve, dhe në Chromium të vërtetë: PWA + pa internet, ndryshimi i gjuhës, transkriptimi në copa dhe eksportet.

**Të patestuara:** Whisper i vërtetë (modelet nuk mund të shkarkoheshin në mjedisin e zhvillimit; testet përdorin një motor të simuluar), emrat e saktë të modeleve ONNX dhe opsionet e WebGPU, Safari/iOS, shpejtësia në pajisje të vërteta. Nëse diçka nuk punon, përdor butonin «Kopjo detajet për mbështetje».

## Zhvillimi

```
npm install
CHROME_PATH=/usr/bin/google-chrome npm test   # CHROME_PATH e opțional dacă ai rulat `npx playwright install chromium`
```

Aplikacioni është tërësisht në `index.html`; `sw.js` dhe `manifest.webmanifest` janë vetëm për PWA.

## Licenca

MIT — shih `LICENSE`.
