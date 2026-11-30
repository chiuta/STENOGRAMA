# STENOGRAMA

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · **Polski** · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

Transkrypcja długich nagrań audio bezpośrednio w przeglądarce. Jeden plik HTML, bez konta, bez serwera, bez znaku wodnego. Twój plik audio nie opuszcza urządzenia; tylko model Whisper pobiera się jednorazowo.

Stworzone z Claude dla Alexia, w duchu „bez granic” / trade-free.

**Działająca aplikacja (po włączeniu GitHub Pages):** https://chiuta.github.io/stenograma/

## Co robi

- Transkrybuje długie pliki audio za pomocą **lokalnego modelu Whisper** (WebGPU, gdy przeglądarka go ma, w przeciwnym razie procesor/WASM).
- **MP3 i WAV są czytane we fragmentach**, więc długość nie jest ograniczona pamięcią. Inne formaty (M4A, OGG/Opus, MP4, FLAC) są dekodowane w całości (zalecane do ~90 minut).
- Tnie każdy fragment w **pauzie**, aby nie rozcinać słów. Postęp jest zapisywany w przeglądarce: możesz zatrzymać i **wznowić** ten sam plik.
- Edytor na stronie: kliknij czas, aby odsłuchać dane miejsce, i poprawiaj tekst bezpośrednio.
- Usuwa typowe dla Whispera frazy-widma („Dziękuję za obejrzenie”) oraz pętle powtórzeń (opcjonalnie).
- Eksport: **.txt** (ze znacznikami czasu lub bez), **.srt**, **.vtt**, **.docx**, kopiowanie do schowka.
- Interfejs w **języku rumuńskim, angielskim, francuskim, niemieckim, hiszpańskim, włoskim i węgierskim**; język mówiony podąża za językiem interfejsu, ale można go zmienić.
- **PWA**: instaluje się i działa offline (aplikacja i biblioteka; model pozostaje w pamięci podręcznej przeglądarki po pierwszym pobraniu).

## Modele

| Model | Rozmiar | Uwagi |
| --- | --- | --- |
| tiny | ~40 MB | szybki, słaba jakość |
| base | ~80 MB | zrównoważony |
| small | ~250 MB | zalecany |
| large-v3-turbo | ~0,8 GB | najlepszy; tylko z WebGPU |

Na procesorze (WASM) transkrypcja może trwać kilkukrotnie dłużej niż nagranie; z WebGPU jest zazwyczaj szybsza niż czas rzeczywisty.

## Instalacja

- **Prosto:** otwórz `index.html` dwukrotnym kliknięciem (w Chrome/Edge). Tak też działa; PWA wymaga jednak HTTPS.
- **PWA / GitHub Pages:** Settings › Pages › Deploy from a branch › `main` / `(root)`.
- **Lokalnie z serwerem:** `node tests/serve.js` i otwórz wyświetlony adres.

## Ograniczenia

- Safari nie dekoduje Opus (formatu wiadomości głosowych WhatsApp `.opus`/`.ogg`); przekonwertuj na MP3 lub WAV.
- Pliki, które nie są MP3/WAV, są dekodowane w całości do pamięci; powyżej 600 MB aplikacja prosi o konwersję.
- Podczas pracy trzymaj kartę otwartą, a ekran włączony (aplikacja prosi o „wake lock”, gdy przeglądarka go oferuje).
- Rzadkie słowa, nazwy własne i akronimy poprawia się ręcznie; Whisper się myli.

## Zależności zewnętrzne i weryfikacja

Ładowane z jsDelivr, tylko przy pierwszym użyciu transkrypcji: `@huggingface/transformers@3.7.6` (transformers.js, Apache-2.0), wraz ze środowiskiem uruchomieniowym ONNX. Aplikacja przed importem weryfikuje odcisk **SHA-384** biblioteki; w razie niezgodności zatrzymuje się. Modele Whisper (OpenAI, MIT; konwersje ONNX z Hugging Face) są pobierane z Hugging Face. Polityka CSP na stronie ogranicza skrypty do strony, jsDelivr i `blob:`.

## Stan

Przetestowane automatycznie (`npm test`, w CI na Ubuntu 26.04 z najnowszą wersją Node.js): indeksowanie MP3 (MPEG-1/2, ID3, odrzucanie szumu), odczyt WAV w kilku formatach, wybór punktów cięcia, czyszczenie segmentów, eksporty (w tym poprawny .docx), klucze i znaczniki wszystkich języków, a w prawdziwym Chromium: PWA + offline, zmiana języka, transkrypcja we fragmentach i eksporty.

**Nieprzetestowane:** prawdziwy Whisper (modele nie dały się pobrać w środowisku deweloperskim; testy używają symulowanego silnika), dokładne nazwy modeli ONNX i opcje WebGPU, Safari/iOS, szybkość na prawdziwych urządzeniach. Jeśli coś nie działa, użyj przycisku „Kopiuj szczegóły dla wsparcia”.

## Rozwój

```
npm install
CHROME_PATH=/usr/bin/google-chrome npm test   # CHROME_PATH e opțional dacă ai rulat `npx playwright install chromium`
```

Aplikacja jest w całości w `index.html`; `sw.js` i `manifest.webmanifest` służą tylko dla PWA.

## Licencja

MIT — zobacz `LICENSE`.
