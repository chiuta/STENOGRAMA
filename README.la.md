# STENOGRAMA

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · **Latina**

Transcriptio longarum sonorum tabularum directe in navigatro. Unum tantum fasciculum HTML, sine ratione, sine servitore, sine aquaria nota. Fasciculus tuus sonorus machinam non relinquit; solum exemplar Whisper semel deponitur.

Factum cum Claude pro Alexio, in spiritu „sine finibus” / trade-free.

**Applicatio viva (postquam GitHub Pages activatae sunt):** https://chiuta.github.io/stenograma/

## Quid faciat

- Longos fasciculos sonoros transcribit per **Whisper locale** (WebGPU, cum navigatrum id habet, alioqui processor/WASM).
- **MP3 et WAV per partes leguntur**, itaque duratio memoria non circumscribitur. Alia formata (M4A, OGG/Opus, MP4, FLAC) tota decodantur (suadetur usque ad ~90 minuta).
- Quamque partem in **pausa** secat, ne verba rumpat. Progressus in navigatro servatur: eundem fasciculum sistere et **resumere** potes.
- Editor in pagina: tempus preme ut locum audias, et textum directe corrige.
- Removet phrases umbrarum Whisper propriae („Gratias ago quod spectavistis”) et gyros repetitionum (ad libitum).
- Exportatio: **.txt** (cum notis temporis vel sine eis), **.srt**, **.vtt**, **.docx**, exscriptio in tabulam clipboard.
- Interfacies **Romanice, Anglice, Gallice, Germanice, Hispanice, Italice et Hungarice**; lingua dicta linguam interfaciei sequitur, sed mutari potest.
- **PWA**: institui potest et sine rete operatur (applicatio et bibliotheca; exemplar post primam depositionem in cella navigatri manet).

## Exemplaria

| Exemplar | Magnitudo | Notae |
| --- | --- | --- |
| tiny | ~40 MB | celere, qualitas infirma |
| base | ~80 MB | temperatum |
| small | ~250 MB | commendatum |
| large-v3-turbo | ~0,8 GB | optimum; solum cum WebGPU |

In processore (WASM) transcriptio aliquoties diutius quam sonus durare potest; cum WebGPU plerumque celerior est quam tempus verum.

## Institutio

- **Simpliciter:** aperi `index.html` duplici pressu (in Chrome/Edge). Sic quoque operatur; PWA tamen HTTPS requirit.
- **PWA / GitHub Pages:** Settings › Pages › Deploy from a branch › `main` / `(root)`.
- **Localiter cum servitore:** `node tests/serve.js` et aperi inscriptionem ostensam.

## Fines

- Safari Opus non decodat (formatum nuntiorum vocalium WhatsApp `.opus`/`.ogg`); converte in MP3 vel WAV.
- Fasciculi qui non sunt MP3/WAV tota in memoriam decodantur; supra 600 MB applicatio conversionem petit.
- Dum operatur, tabulam apertam et screen vigilantem serva (applicatio „wake lock” petit ubi navigatrum id praebet).
- Verba rara, nomina propria et acronyma manu corriguntur; Whisper errat.

## Dependentiae externae et verificatio

Ex jsDelivr onerantur, solum primo transcriptionis usu: `@huggingface/transformers@3.7.6` (transformers.js, Apache-2.0), cum ambitu exsecutionis ONNX. Applicatio digitorum impressionem **SHA-384** bibliothecae ante importationem verificat; si discrepat, desistit. Exemplaria Whisper (OpenAI, MIT; conversiones ONNX ex Hugging Face) ex Hugging Face deponuntur. Consilium CSP in pagina scripta ad paginam, jsDelivr et `blob:` circumscribit.

## Status

Automatice probatum (`npm test`, in CI in Ubuntu 26.04 cum recentissima Node.js): indicatio MP3 (MPEG-1/2, ID3, reiectio strepitus), lectio WAV pluribus formatis, electio punctorum sectionis, purgatio segmentorum, exportationes (etiam .docx validum), claves et notae omnium linguarum, et in Chromium vero: PWA + sine rete, mutatio linguae, transcriptio per partes et exportationes.

**Non probata:** Whisper verum (exemplaria in ambitu evolutionis deponi non potuerunt; probationes machinam simulatam adhibent), nomina exacta exemplarium ONNX et optiones WebGPU, Safari/iOS, celeritas in machinis veris. Si quid non operatur, utere bullam „Exscribe singula ad auxilium”.

## Evolutio

```
npm install
CHROME_PATH=/usr/bin/google-chrome npm test   # CHROME_PATH e opțional dacă ai rulat `npx playwright install chromium`
```

Applicatio tota in `index.html` est; `sw.js` et `manifest.webmanifest` ad PWA tantum sunt.

## Licentia

MIT — vide `LICENSE`.
