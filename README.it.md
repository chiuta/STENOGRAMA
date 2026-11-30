# STENOGRAMA

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · **Italiano** · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

Trascrizione audio lunga, direttamente nel browser. Un solo file HTML, senza account, senza server, senza filigrana. Il tuo file audio non lascia il dispositivo; solo il modello Whisper viene scaricato una volta sola.

Fatto con Claude per Alexio, nello spirito «senza frontiere» / trade-free.

**L'app online (dopo l'attivazione di GitHub Pages):** https://chiuta.github.io/stenograma/

## Cosa fa

- Trascrive file audio lunghi con **Whisper in locale** (WebGPU quando il browser lo ha, altrimenti processore/WASM).
- **MP3 e WAV vengono letti a blocchi**, quindi la durata non è limitata dalla memoria. Gli altri formati (M4A, OGG/Opus, MP4, FLAC) vengono decodificati interi (consigliato fino a circa 90 minuti).
- Taglia ogni fetta in una **pausa**, per non spezzare le parole. L'avanzamento viene salvato nel browser: puoi fermarti e **riprendere** lo stesso file.
- Editor nella pagina: premi su un tempo per ascoltare il punto, correggi il testo direttamente.
- Elimina le frasi fantasma tipiche di Whisper («Grazie per la visione») e i cicli di ripetizioni (facoltativo).
- Esportazione: **.txt** (con o senza indicatori di tempo), **.srt**, **.vtt**, **.docx**, copia negli appunti.
- Interfaccia in **rumeno, inglese, francese, tedesco, spagnolo, italiano e ungherese**; la lingua parlata segue la lingua dell'interfaccia, ma si può cambiare.
- **PWA**: si installa e funziona offline (l'app e la libreria; il modello resta nella cache del browser dopo il primo download).

## Modelli

| Modello | Dimensione | Note |
| --- | --- | --- |
| tiny | ~40 MB | veloce, qualità scarsa |
| base | ~80 MB | bilanciato |
| small | ~250 MB | consigliato |
| large-v3-turbo | ~0,8 GB | il migliore; solo con WebGPU |

Sul processore (WASM) la trascrizione può durare diverse volte la durata dell'audio; con WebGPU è di solito più veloce del tempo reale.

## Installazione

- **Semplice:** apri `index.html` con doppio clic (in Chrome/Edge). Funziona anche così; la PWA richiede però HTTPS.
- **PWA / GitHub Pages:** Settings › Pages › Deploy from a branch › `main` / `(root)`.
- **In locale con server:** `node tests/serve.js` e apri l'indirizzo mostrato.

## Limiti

- Safari non decodifica Opus (il formato dei messaggi vocali di WhatsApp `.opus`/`.ogg`); converti in MP3 o WAV.
- I file che non sono MP3/WAV vengono decodificati interi in memoria; oltre 600 MB l'app richiede la conversione.
- Mentre lavora, tieni aperta la scheda e lo schermo acceso (l'app richiede un «wake lock» dove il browser lo offre).
- Le parole rare, i nomi propri e gli acronimi si correggono a mano; Whisper sbaglia.

## Dipendenze esterne e verifica

Caricate da jsDelivr, solo al primo utilizzo della trascrizione: `@huggingface/transformers@3.7.6` (transformers.js, Apache-2.0), con il runtime ONNX. L'app verifica l'impronta **SHA-384** della libreria prima dell'importazione; in caso di mancata corrispondenza si ferma. I modelli Whisper (OpenAI, MIT; conversioni ONNX da Hugging Face) vengono scaricati da Hugging Face. La policy CSP della pagina limita gli script alla pagina, a jsDelivr e a `blob:`.

## Stato

Testato automaticamente (`npm test`, in CI su Ubuntu 26.04 con il Node.js più recente): l'indicizzazione MP3 (MPEG-1/2, ID3, rifiuto del rumore), la lettura WAV in più formati, la scelta dei punti di taglio, la pulizia dei segmenti, le esportazioni (incluso un .docx valido), le chiavi e i marcatori di tutte le lingue e, in un vero Chromium: PWA + offline, cambio della lingua, trascrizione a fette ed esportazioni.

**Non testato:** il vero Whisper (i modelli non si sono potuti scaricare nell'ambiente di sviluppo; i test usano un motore simulato), i nomi esatti dei modelli ONNX e le opzioni WebGPU, Safari/iOS, la velocità su dispositivi reali. Se qualcosa non funziona, usa il pulsante «Copia i dettagli per il supporto».

## Sviluppo

```
npm install
CHROME_PATH=/usr/bin/google-chrome npm test   # CHROME_PATH e opțional dacă ai rulat `npx playwright install chromium`
```

L'app è interamente in `index.html`; `sw.js` e `manifest.webmanifest` servono solo per la PWA.

## Licenza

MIT — vedi `LICENSE`.
