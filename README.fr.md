# STENOGRAMA

[English](README.md) · [Română](README.ro.md) · **Français** · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

Transcription audio longue, directement dans le navigateur. Un seul fichier HTML, sans compte, sans serveur, sans filigrane. Votre fichier audio ne quitte pas l'appareil ; seul le modèle Whisper est téléchargé, une seule fois.

Fait avec Claude pour Alexio, dans l'esprit « sans frontières » / trade-free.

**L'application en ligne (après l'activation de GitHub Pages) :** https://chiuta.github.io/stenograma/

## Ce que ça fait

- Transcrit de longs fichiers audio avec **Whisper en local** (WebGPU quand le navigateur l'offre, sinon processeur/WASM).
- **MP3 et WAV sont lus par morceaux**, la durée n'est donc pas limitée par la mémoire. Les autres formats (M4A, OGG/Opus, MP4, FLAC) sont décodés en entier (recommandé jusqu'à environ 90 minutes).
- Coupe chaque tranche dans une **pause**, pour ne pas couper les mots. La progression est enregistrée dans le navigateur : vous pouvez arrêter et **reprendre** le même fichier.
- Éditeur intégré à la page : cliquez sur un temps pour écouter l'endroit, corrigez le texte directement.
- Supprime les phrases fantômes typiques de Whisper (« Merci d'avoir regardé ») et les boucles de répétitions (en option).
- Export : **.txt** (avec ou sans repères temporels), **.srt**, **.vtt**, **.docx**, copie dans le presse-papiers.
- Interface en **roumain, anglais, français, allemand, espagnol, italien et hongrois** ; la langue parlée suit la langue de l'interface, mais peut être modifiée.
- **PWA** : s'installe et fonctionne hors ligne (l'application et la bibliothèque ; le modèle reste dans le cache du navigateur après le premier téléchargement).

## Modèles

| Modèle | Taille | Notes |
| --- | --- | --- |
| tiny | ~40 Mo | rapide, qualité faible |
| base | ~80 Mo | équilibré |
| small | ~250 Mo | recommandé |
| large-v3-turbo | ~0,8 Go | le meilleur ; uniquement avec WebGPU |

Sur processeur (WASM), la transcription peut durer plusieurs fois la durée de l'audio ; avec WebGPU, elle est en général plus rapide que le temps réel.

## Installation

- **Simple :** ouvrez `index.html` par double-clic (dans Chrome/Edge). Cela fonctionne ainsi ; la PWA exige toutefois HTTPS.
- **PWA / GitHub Pages :** Settings › Pages › Deploy from a branch › `main` / `(root)`.
- **En local avec serveur :** `node tests/serve.js` et ouvrez l'adresse affichée.

## Limites

- Safari ne décode pas Opus (le format des messages vocaux WhatsApp `.opus`/`.ogg`) ; convertissez en MP3 ou WAV.
- Les fichiers qui ne sont ni MP3 ni WAV sont décodés en entier en mémoire ; au-delà de 600 Mo, l'application demande la conversion.
- Pendant le travail, gardez l'onglet ouvert et l'écran allumé (l'application demande un « wake lock » là où le navigateur le propose).
- Les mots rares, les noms propres et les acronymes se corrigent à la main ; Whisper se trompe.

## Dépendances externes et vérification

Chargées depuis jsDelivr, uniquement lors de la première utilisation de la transcription : `@huggingface/transformers@3.7.6` (transformers.js, Apache-2.0), avec le runtime ONNX. L'application vérifie l'empreinte **SHA-384** de la bibliothèque avant l'import ; en cas de non-concordance, elle s'arrête. Les modèles Whisper (OpenAI, MIT ; conversions ONNX depuis Hugging Face) sont téléchargés depuis Hugging Face. La politique CSP de la page limite les scripts à la page, à jsDelivr et à `blob:`.

## État

Testé automatiquement (`npm test`, en CI sur Ubuntu 26.04 avec le Node.js le plus récent) : l'indexation MP3 (MPEG-1/2, ID3, rejet du bruit), la lecture WAV en plusieurs formats, le choix des points de coupe, le nettoyage des segments, les exports (y compris un .docx valide), les clés et les balises de toutes les langues, et, dans un vrai Chromium : PWA + hors ligne, changement de langue, transcription par tranches et exports.

**Non testé :** le vrai Whisper (les modèles n'ont pas pu être téléchargés dans l'environnement de développement ; les tests utilisent un moteur simulé), les noms exacts des modèles ONNX et les options WebGPU, Safari/iOS, la vitesse sur de vrais appareils. Si quelque chose ne marche pas, utilisez le bouton « Copier les détails pour le support ».

## Développement

```
npm install
CHROME_PATH=/usr/bin/google-chrome npm test   # CHROME_PATH e opțional dacă ai rulat `npx playwright install chromium`
```

L'application tient entièrement dans `index.html` ; `sw.js` et `manifest.webmanifest` ne servent qu'à la PWA.

## Licence

MIT — voir `LICENSE`.
