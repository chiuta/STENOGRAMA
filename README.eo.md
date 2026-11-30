# STENOGRAMA

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · **Esperanto** · [Latina](README.la.md)

Transskribo de longaj sonregistraĵoj rekte en la retumilo. Unu sola HTML-dosiero, sen konto, sen servilo, sen akvomarko. Via sondosiero ne forlasas la aparaton; nur la modelo Whisper elŝutiĝas unufoje.

Farita kun Claude por Alexio, laŭ la spirito de „sen limoj” / trade-free.

**La aplikaĵo vive (post aktivigo de GitHub Pages):** https://chiuta.github.io/stenograma/

## Kion ĝi faras

- Transskribas longajn sondosierojn per **loka Whisper** (WebGPU kiam la retumilo havas ĝin, alie procesoro/WASM).
- **MP3 kaj WAV legiĝas pece**, do la daŭro ne estas limigita de la memoro. Aliaj formatoj (M4A, OGG/Opus, MP4, FLAC) dekodiĝas tute (rekomendite ĝis ~90 minutoj).
- Tranĉas ĉiun pecon en **paŭzo**, por ne disrompi vortojn. La progreso konserviĝas en la retumilo: vi povas halti kaj **daŭrigi** la saman dosieron.
- Redaktilo en la paĝo: premu tempon por aŭskulti la lokon kaj korektu la tekston rekte.
- Forigas la tipajn fantomfrazojn de Whisper („Dankon pro spektado”) kaj la ciklojn de ripetoj (laŭvole).
- Eksporto: **.txt** (kun aŭ sen tempomarkoj), **.srt**, **.vtt**, **.docx**, kopiado al la poŝtabulo.
- Fasado en la **rumana, angla, franca, germana, hispana, itala kaj hungara**; la parolata lingvo sekvas la lingvon de la fasado, sed oni povas ŝanĝi ĝin.
- **PWA**: instaleblas kaj funkcias senrete (la aplikaĵo kaj la biblioteko; la modelo restas en la kaŝmemoro de la retumilo post la unua elŝuto).

## Modeloj

| Modelo | Grandeco | Notoj |
| --- | --- | --- |
| tiny | ~40 MB | rapida, malbona kvalito |
| base | ~80 MB | ekvilibra |
| small | ~250 MB | rekomendita |
| large-v3-turbo | ~0,8 GB | plej bona; nur kun WebGPU |

Per procesoro (WASM) la transskribo povas daŭri plurfoje la daŭron de la sono; per WebGPU ĝi kutime estas pli rapida ol reala tempo.

## Instalado

- **Simple:** malfermu `index.html` per duobla alklako (en Chrome/Edge). Ankaŭ tiel ĝi funkcias; tamen PWA postulas HTTPS.
- **PWA / GitHub Pages:** Settings › Pages › Deploy from a branch › `main` / `(root)`.
- **Loke kun servilo:** `node tests/serve.js` kaj malfermu la montritan adreson.

## Limoj

- Safari ne dekodas Opus (la formato de la voĉmesaĝoj de WhatsApp `.opus`/`.ogg`); konvertu al MP3 aŭ WAV.
- Dosieroj, kiuj ne estas MP3/WAV, dekodiĝas tute en la memoron; super 600 MB la aplikaĵo petas konvertadon.
- Dum ĝi laboras, lasu la langeton malfermita kaj la ekranon maldorma (la aplikaĵo petas „wake lock” kie la retumilo ofertas ĝin).
- Maloftaj vortoj, propraj nomoj kaj akronimoj korektiĝas permane; Whisper eraras.

## Eksteraj dependecoj kaj kontrolo

Ŝargitaj de jsDelivr, nur ĉe la unua uzo de la transskribo: `@huggingface/transformers@3.7.6` (transformers.js, Apache-2.0), kun la ONNX-rultempo. La aplikaĵo kontrolas la **SHA-384**-fingrspuron de la biblioteko antaŭ la importo; ĉe malakordo ĝi haltas. La Whisper-modeloj (OpenAI, MIT; ONNX-konvertoj de Hugging Face) elŝutiĝas de Hugging Face. La CSP-politiko en la paĝo limigas la skriptojn al la paĝo, jsDelivr kaj `blob:`.

## Stato

Aŭtomate testita (`npm test`, en CI sur Ubuntu 26.04 kun la plej freŝa Node.js): indeksado de MP3 (MPEG-1/2, ID3, malakcepto de bruo), legado de WAV en pluraj formatoj, elekto de tranĉpunktoj, purigado de segmentoj, eksportoj (inkluzive de valida .docx), ŝlosiloj kaj markoj de ĉiuj lingvoj, kaj en reala Chromium: PWA + senrete, ŝanĝo de lingvo, transskribo pece kaj eksportoj.

**Netestita:** reala Whisper (la modeloj ne povis elŝutiĝi en la evolua medio; la testoj uzas imititan motoron), la precizaj nomoj de la ONNX-modeloj kaj la WebGPU-opcioj, Safari/iOS, rapideco sur realaj aparatoj. Se io ne funkcias, uzu la butonon „Kopii detalojn por subteno”.

## Evoluigo

```
npm install
CHROME_PATH=/usr/bin/google-chrome npm test   # CHROME_PATH e opțional dacă ai rulat `npx playwright install chromium`
```

La aplikaĵo estas tute en `index.html`; `sw.js` kaj `manifest.webmanifest` servas nur por PWA.

## Licenco

MIT — vidu `LICENSE`.
