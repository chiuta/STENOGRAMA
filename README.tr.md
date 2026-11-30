# STENOGRAMA

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · **Türkçe** · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

Uzun ses kayıtlarının doğrudan tarayıcıda yazıya dökülmesi. Tek bir HTML dosyası; hesap yok, sunucu yok, filigran yok. Ses dosyan cihazından çıkmaz; yalnızca Whisper modeli bir kez indirilir.

Alexio için Claude ile yapıldı, „sınırsız” / trade-free ruhuna uygun olarak.

**Canlı uygulama (GitHub Pages etkinleştirildikten sonra):** https://chiuta.github.io/stenograma/

## Ne yapar

- Uzun ses dosyalarını **yerel Whisper** ile yazıya döker (tarayıcıda varsa WebGPU, yoksa işlemci/WASM).
- **MP3 ve WAV parça parça okunur**, dolayısıyla süre belleğe bağlı değildir. Diğer biçimler (M4A, OGG/Opus, MP4, FLAC) bütünüyle çözülür (en fazla ~90 dakikaya kadar önerilir).
- Her dilimi bir **duraklamada** keser, böylece kelimeler bölünmez. İlerleme tarayıcıda kaydedilir: aynı dosyayı durdurup **devam ettirebilirsin**.
- Sayfa içi düzenleyici: bir zamana tıklayarak o yeri dinlersin, metni doğrudan düzeltirsin.
- Whisper'a özgü hayalet cümleleri („İzlediğiniz için teşekkürler”) ve tekrar döngülerini kaldırır (isteğe bağlı).
- Dışa aktarma: **.txt** (zaman damgalı veya damgasız), **.srt**, **.vtt**, **.docx**, panoya kopyalama.
- Arayüz **Romence, İngilizce, Fransızca, Almanca, İspanyolca, İtalyanca ve Macarca** olarak sunulur; konuşulan dil arayüz dilini izler, ancak değiştirilebilir.
- **PWA**: kurulabilir ve çevrimdışı çalışır (uygulama ve kitaplık; model ilk indirmeden sonra tarayıcı önbelleğinde kalır).

## Modeller

| Model | Boyut | Notlar |
| --- | --- | --- |
| tiny | ~40 MB | hızlı, düşük kalite |
| base | ~80 MB | dengeli |
| small | ~250 MB | önerilen |
| large-v3-turbo | ~0,8 GB | en iyisi; yalnızca WebGPU ile |

İşlemcide (WASM) yazıya dökme, ses süresinin birkaç katı sürebilir; WebGPU ile genellikle gerçek zamandan daha hızlıdır.

## Kurulum

- **Basit:** `index.html` dosyasını çift tıklayarak aç (Chrome/Edge'de). Böyle de çalışır; ancak PWA için HTTPS gerekir.
- **PWA / GitHub Pages:** Settings › Pages › Deploy from a branch › `main` / `(root)`.
- **Sunucuyla yerel:** `node tests/serve.js` çalıştır ve gösterilen adresi aç.

## Sınırlar

- Safari Opus'u çözmez (WhatsApp sesli mesajlarının biçimi `.opus`/`.ogg`); MP3 veya WAV'a dönüştür.
- MP3/WAV olmayan dosyalar belleğe bütünüyle çözülür; 600 MB üzerinde uygulama dönüştürme ister.
- Çalışırken sekmeyi açık ve ekranı uyanık tut (tarayıcı sunuyorsa uygulama „wake lock” ister).
- Nadir kelimeler, özel adlar ve kısaltmalar elle düzeltilir; Whisper hata yapar.

## Dış bağımlılıklar ve doğrulama

jsDelivr'den yalnızca yazıya dökmenin ilk kullanımında yüklenir: `@huggingface/transformers@3.7.6` (transformers.js, Apache-2.0), ONNX çalışma zamanıyla birlikte. Uygulama, içe aktarmadan önce kitaplığın **SHA-384** parmak izini doğrular; uyuşmazlıkta durur. Whisper modelleri (OpenAI, MIT; Hugging Face'teki ONNX dönüşümleri) Hugging Face'ten indirilir. Sayfadaki CSP ilkesi betikleri sayfa, jsDelivr ve `blob:` ile sınırlar.

## Durum

Otomatik olarak test edildi (`npm test`, Ubuntu 26.04 üzerinde en yeni Node.js ile CI'da): MP3 dizinleme (MPEG-1/2, ID3, gürültü reddi), birden çok biçimde WAV okuma, kesim noktalarının seçimi, segmentlerin temizlenmesi, dışa aktarmalar (geçerli .docx dahil), tüm dillerin anahtarları ve işaretlemeleri; gerçek Chromium'da ise: PWA + çevrimdışı, dil değiştirme, dilimli yazıya dökme ve dışa aktarmalar.

**Test edilmedi:** gerçek Whisper (modeller geliştirme ortamında indirilemedi; testler sahte bir motor kullanır), ONNX modellerinin tam adları ve WebGPU seçenekleri, Safari/iOS, gerçek cihazlardaki hız. Bir şey çalışmazsa „Destek için ayrıntıları kopyala” düğmesini kullan.

## Geliştirme

```
npm install
CHROME_PATH=/usr/bin/google-chrome npm test   # CHROME_PATH e opțional dacă ai rulat `npx playwright install chromium`
```

Uygulama tamamen `index.html` içindedir; `sw.js` ve `manifest.webmanifest` yalnızca PWA içindir.

## Lisans

MIT — bkz. `LICENSE`.
