# STENOGRAMA

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · **Hrvatski** · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

Transkripcija dugih audiozapisa izravno u pregledniku. Jedna HTML datoteka, bez računa, bez poslužitelja, bez vodenog žiga. Tvoja audiodatoteka ne napušta uređaj; samo se model Whisper preuzima jednom.

Napravljeno s Claudeom za Alexija, u duhu „bez granica” / trade-free.

**Aplikacija uživo (nakon aktiviranja GitHub Pages):** https://chiuta.github.io/stenograma/

## Što radi

- Transkribira duge audiodatoteke pomoću **lokalnog modela Whisper** (WebGPU kada ga preglednik ima, inače procesor/WASM).
- **MP3 i WAV čitaju se u dijelovima**, pa trajanje nije ograničeno memorijom. Ostali formati (M4A, OGG/Opus, MP4, FLAC) dekodiraju se u cijelosti (preporučuje se do ~90 minuta).
- Svaki isječak reže na **stanci**, kako ne bi razbio riječi. Napredak se sprema u pregledniku: možeš zaustaviti i **nastaviti** istu datoteku.
- Uređivač na stranici: klikni na vrijeme da čuješ to mjesto, tekst ispravljaš izravno.
- Uklanja fraze-duhove tipične za Whisper („Hvala na gledanju”) i petlje ponavljanja (neobavezno).
- Izvoz: **.txt** (s vremenskim oznakama ili bez njih), **.srt**, **.vtt**, **.docx**, kopiranje u međuspremnik.
- Sučelje na **rumunjskom, engleskom, francuskom, njemačkom, španjolskom, talijanskom i mađarskom**; govorni jezik prati jezik sučelja, ali se može promijeniti.
- **PWA**: instalira se i radi izvan mreže (aplikacija i biblioteka; model ostaje u predmemoriji preglednika nakon prvog preuzimanja).

## Modeli

| Model | Veličina | Napomene |
| --- | --- | --- |
| tiny | ~40 MB | brz, slabija kvaliteta |
| base | ~80 MB | uravnotežen |
| small | ~250 MB | preporučen |
| large-v3-turbo | ~0,8 GB | najbolji; samo uz WebGPU |

Na procesoru (WASM) transkripcija može trajati nekoliko puta dulje od zvuka; uz WebGPU je u pravilu brža od stvarnog vremena.

## Instalacija

- **Jednostavno:** otvori `index.html` dvostrukim klikom (u Chromeu/Edgeu). Radi i tako; ali PWA zahtijeva HTTPS.
- **PWA / GitHub Pages:** Settings › Pages › Deploy from a branch › `main` / `(root)`.
- **Lokalno s poslužiteljem:** `node tests/serve.js` i otvori prikazanu adresu.

## Ograničenja

- Safari ne dekodira Opus (format WhatsApp glasovnih poruka `.opus`/`.ogg`); pretvori u MP3 ili WAV.
- Datoteke koje nisu MP3/WAV dekodiraju se u cijelosti u memoriju; iznad 600 MB aplikacija traži pretvorbu.
- Dok radi, drži karticu otvorenom, a zaslon budnim (aplikacija traži „wake lock” ondje gdje ga preglednik nudi).
- Rijetke riječi, vlastita imena i akronimi ispravljaju se ručno; Whisper griješi.

## Vanjske ovisnosti i provjera

Učitavaju se s jsDelivra, samo pri prvom korištenju transkripcije: `@huggingface/transformers@3.7.6` (transformers.js, Apache-2.0), s ONNX izvršnim okruženjem. Aplikacija prije uvoza provjerava otisak **SHA-384** biblioteke; pri nepodudaranju se zaustavlja. Modeli Whisper (OpenAI, MIT; ONNX pretvorbe s Hugging Facea) preuzimaju se s Hugging Facea. CSP politika na stranici ograničava skripte na stranicu, jsDelivr i `blob:`.

## Stanje

Automatski testirano (`npm test`, u CI-ju na Ubuntu 26.04 s najnovijom verzijom Node.js-a): indeksiranje MP3 (MPEG-1/2, ID3, odbacivanje šuma), čitanje WAV-a u više formata, odabir točaka rezanja, čišćenje segmenata, izvozi (uključujući valjan .docx), ključevi i oznake svih jezika, a u pravom Chromiumu: PWA + izvan mreže, promjena jezika, transkripcija po isječcima i izvozi.

**Netestirano:** pravi Whisper (modeli se nisu mogli preuzeti u razvojnom okruženju; testovi koriste simulirani mehanizam), točni nazivi ONNX modela i opcije WebGPU-a, Safari/iOS, brzina na stvarnim uređajima. Ako nešto ne radi, koristi gumb „Kopiraj pojedinosti za podršku”.

## Razvoj

```
npm install
CHROME_PATH=/usr/bin/google-chrome npm test   # CHROME_PATH e opțional dacă ai rulat `npx playwright install chromium`
```

Aplikacija je u cijelosti u `index.html`; `sw.js` i `manifest.webmanifest` služe samo za PWA.

## Licenca

MIT — vidi `LICENSE`.
