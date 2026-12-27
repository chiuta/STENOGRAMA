# Jurnal de modificări — STENOGRAMA

Format: SemVer MAJOR.MINOR.PATCH. Date: AAAA-LL-ZZ.

## 1.1.1 — 2026-12-27

- Reluarea nu mai șterge transcrierea: done se păstrează per fișier și se șterge doar la «De la zero»
- fff-kit 1.8.5: bara de zoom nu mai acoperă controale; anularea importului și sincronizarea nu mai pierd date.

## 1.1.0 — 2026-12-26

- Versiunea este afișată în subsol și declarată în pagină (`application-version`, `last-updated`); în `app.json`, versiunea și data nu mai sunt goale.
- Actualizare automată v2: bara „Este disponibilă o versiune nouă” apare în cele 8 limbi ale interfeței (înainte doar în română și engleză), versiunea nouă se caută și la revenirea în filă, iar orice republicare a paginii e detectată (cheia de cache din `sw.js` e legată de hash-ul paginii); pagina se reîncarcă doar după „Actualizează”.
- fff-kit 1.8.3 reinjectat din hub (modulele quality și bundle, remedieri comune): dialogul „Calitate și securitate” se deschide și la `#/calitate`.

## 1.0.0 — 2026-11-25

- Transcriere audio lungă, local în browser (Whisper), export TXT/SRT/VTT/DOCX, PWA, teste și CI.
- Completări fără număr nou de versiune (până la 2026-12-23): portugheză (traducere AI), verificare SRI și CSP mai strict, SEO, modulul „Calitate și securitate”, anunțul de versiune nouă.
