# STENOGRAMA

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · **Qırımtatarca** · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

Uzun ses yazmalarnıñ doğrudan brauzerde metinge çevirilmesi. Bir tek HTML dosyası; hesap yoq, sunucı yoq, filigran yoq. Ses dosyañ cihazıñdan çıqmay; yalıñız Whisper modeli bir kere endirilir.

Alexio içün Claude ile yapıldı, „sıñırsız” / trade-free ruhuna uyğun olaraq.

**Canlı ilova (GitHub Pages açılğandan soñ):** https://chiuta.github.io/stenograma/

## Ne yapa

- Uzun ses dosyalarını **yerli Whisper** ile metinge çevire (brauzerde bar ise WebGPU, yoqsa işlemci/WASM).
- **MP3 ve WAV parça-parça oqula**, şuña köre müddet hafızağa bağlı degil. Diger formatlar (M4A, OGG/Opus, MP4, FLAC) bütünley çözüle (en çoq ~90 daqiqağa qadar tevsiye etilir).
- Er dilimni bir **toqtamada** keser, şuña köre sözler bölünmey. İlerleyiş brauzerde saqlana: aynı dosyanı toqtatıp **devam ettirip** olasıñ.
- Saifede redaktor: bir vaqıtqa basıp o yerni dinley, metinni doğrudan tüzetersiñ.
- Whisper'ge has ayalet cümleleni („İzlegeniñiz içün sağ olıñız”) ve tekrar döñgelerini çetleştire (istege köre).
- Çıqarma: **.txt** (vaqıt damğalı yaki damğasız), **.srt**, **.vtt**, **.docx**, panoğa köçürme.
- Arayüz **romen, ingliz, fransuz, alman, ispan, italyan ve macar** tillerinde; sözlengen til arayüz tilini taqip ete, amma deñiştirilip olur.
- **PWA**: quruldıra ve oflayn çalışa (ilova ve kitapçıq; model ilk endirmeden soñ brauzer keşinde qala).

## Modeller

| Model | Büyükligi | Notlar |
| --- | --- | --- |
| tiny | ~40 MB | tez, qalite zayıf |
| base | ~80 MB | muvazeneli |
| small | ~250 MB | tevsiye etilgen |
| large-v3-turbo | ~0,8 GB | eñ yahşısı; yalıñız WebGPU ile |

İşlemcide (WASM) metinge çevirüv ses müddetinden bir qaç kere uzun sürip ola; WebGPU ile adetince real vaqıttan tezdir.

## Qurulış

- **Basit:** `index.html` dosyasını çift basıp aç (Chrome/Edge'de). Bu türlü de çalışa; amma PWA içün HTTPS kerek.
- **PWA / GitHub Pages:** Settings › Pages › Deploy from a branch › `main` / `(root)`.
- **Sunucı ile yerli:** `node tests/serve.js` çalıştır ve köstergen adresni aç.

## Sıñırlar

- Safari Opus'nı çözmey (WhatsApp ses mesajlarınıñ formatı `.opus`/`.ogg`); MP3 yaki WAV'ğa çevir.
- MP3/WAV olmağan dosyalar hafızağa bütünley çözüle; 600 MB'dan ziyade olğanda ilova çevirmeni soray.
- Çalışqanda sekmeni açıq ve ekranını uyanıq tut (brauzer berse, ilova „wake lock” soray).
- Nadir sözler, has adlar ve qısqartmalar qolda tüzetile; Whisper yañıla.

## Taşqı bağlılıqlar ve doğrulav

jsDelivr'den yalıñız metinge çevirüvniñ ilk qullanuvında yüklene: `@huggingface/transformers@3.7.6` (transformers.js, Apache-2.0), ONNX çalışma zamanı ile birlikte. İlova kitapçıqnıñ **SHA-384** barmaq izini içeri aluvdan evel doğrula; uyuşmağanda toqtay. Whisper modelleri (OpenAI, MIT; Hugging Face'teki ONNX çevirmeleri) Hugging Face'ten endirile. Saifedeki CSP siyaseti betiklerni saife, jsDelivr ve `blob:` ile sıñırlay.

## Vaziyet

Avtomatik olaraq sınaldı (`npm test`, Ubuntu 26.04 üstünde eñ yañı Node.js ile CI'da): MP3 indekslev (MPEG-1/2, ID3, şuvultınıñ ret etilüvi), bir qaç formatta WAV oqumaq, kesim noqtalarınıñ saylanuvı, segmentlerniñ temizlenüvi, çıqarmalar (yaramlı .docx da), bütün tillerniñ açqıçları ve işaretlemeleri; real Chromium'da ise: PWA + oflayn, til deñiştirmek, dilimli metinge çevirüv ve çıqarmalar.

**Sınalmadı:** real Whisper (modeller yapuv muhitinde endirilip olmadı; sınavlar yalan bir motor qullana), ONNX modellerniñ tam adları ve WebGPU saylavları, Safari/iOS, real cihazlarda tezlik. Bir şey çalışmasa „Destek içün tafsilatnı köçür” töbesini qullan.

## Ösüş (yapuv)

```
npm install
CHROME_PATH=/usr/bin/google-chrome npm test   # CHROME_PATH e opțional dacă ai rulat `npx playwright install chromium`
```

İlova tamamen `index.html` içinde; `sw.js` ve `manifest.webmanifest` yalıñız PWA içündir.

## Lisenziya

MIT — baqıñız `LICENSE`.
