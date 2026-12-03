# DEADSHOT BEATS – Integration Carbon / Copper (Vorschau-Stand)

Alles in diesem Ordner (`deadshot-preview`) ist eine **Kopie** mit den Änderungen. Die produktive Website (`Srript`s`, GitHub, Vercel) wurde dafür **nicht verändert**. Die Ausgangsstände liegen zusätzlich in `_backup-original-live/`.

## 1. Bestandsaufnahme

| Bereich | Wie es heute funktioniert | Umgang im neuen Design |
|---|---|---|
| Startseite `index.html` | Eine statische Seite, lädt Beats und Lizenzen per JavaScript aus Firebase **Firestore** (`beats`, `licenses`). Audio kommt aus dem öffentlichen **Cloudflare-R2-Bucket**. | Komplett neues Layout, **gleiche Datenquellen**: 28 echte Beats werden angezeigt (per Test bestätigt). |
| Beat-Datenmodell | `{id, name, genre, bpm, key, price, yt, file, (wavFile, trackoutFile)}`. **Es gibt keine Cover-Bilder.** | Cover werden aus BPM/Key/ID generiert (Kupfer-Linie, große BPM-Zahl). Echte Cover wären ein späteres Feld `cover`. |
| Player | HTML5-Audio, Play/Pause, Vor/Zurück, Seek, Lautstärke, Wiedergabe nächster Beat. | Gleiche Funktionen und IDs, neues Aussehen (schwebendes Dock). Wellenform ist dekorativ, der Fortschritt echt. |
| Kauf | Modal mit Lizenzwahl → `POST /api/create-checkout` → **Stripe Checkout** → `success.html`. Preis = Basispreis × Faktor (1 / 2 / 3,4 / 17,2). WAV/Trackout/Exclusive nur wählbar, wenn `wavFile`/`trackoutFile` existieren. | Logik **1:1 übernommen**. |
| Auslieferung | `api/webhook.js` (Stripe-Webhook) → Mail über **Resend** mit Download-Links aus R2. | Unverändert. |
| Kontaktformular | Cloudflare Worker `lively-wood-2e7c` → Resend-Mails. | Unverändert. |
| Teilen-Funktion | `navigator.share` / Link kopieren. | Übernommen. |
| Admin `admin.html` | Login über Firebase Auth. Beats anlegen/bearbeiten/löschen, MP3/WAV-Upload über Worker `broad-resonance-69c2`, Lizenzen verwalten, Code-Export. | **Alles erhalten.** Neu: zusätzlicher Reiter „Sound Kits“. Farben folgen automatisch der neuen Palette. |
| Mobile | Nav-Links verschwanden, kein Menü. | Neues Hamburger-Menü, alle Bereiche mobil gedacht. |

### Auffälligkeiten (bitte lesen)
1. **Der bestehende Upload-Worker prüft keine Anmeldung.** Jeder, der die Worker-URL kennt (steht im öffentlichen HTML), kann MP3/WAV in deinen Bucket laden. Der neue Worker v2 prüft für Kits immer das Firebase-Login (nur deine Admin-Mail) und kann das optional auch für Beats (`REQUIRE_AUTH_FOR_BEATS=true`).
2. **Firestore-Regeln** konnte ich nicht einsehen. Prüfe in der Firebase Console, dass `beats`/`licenses` nur lesbar und nur für dich schreibbar sind.
3. Auf `Imprint`, `Privacy`, `Terms` verlinkt der Footer weiterhin nur auf `#`. Für einen Shop in Deutschland ist das rechtlich nötig, bitte Seiten ergänzen.
4. In der Vorschau-Admin siehst du die **Live-Datenbank**. Beat-Änderungen dort wirken sofort live (Hinweis-Banner ist eingebaut). Kits liegen in einer neuen Collection `soundkits`, die nichts Bestehendes berührt.

## 2. Geänderte / neue Dateien (nur in `deadshot-preview`)
- `index.html` neu (Design + Logik wie bisher), `site.css` neu, `style.css` jetzt nur noch Farb-Tokens
- `admin.html` erweitert um Sound-Kit-Verwaltung, `admin.css` ergänzt
- `success.html` / `success.css`: unverändert im Code, Farben kommen aus den neuen Tokens
- `R2 upload worker v2 (Beats + Sound Kits) · JS.txt` neu (noch nicht deployt)
- `api/` unverändert (Stripe, Webhook, Contact)

## 3. Textvorschläge (Entwurf, auf der Vorschau mit `?texts=1` gestrichelt markiert)
Die Seite ist englisch wie bisher.

| Stelle | Vorschlag |
|---|---|
| Hero-Eyebrow | Independent beat label |
| Hero-Headline | DEAD / SHOT |
| Subheadline | **One shot. No filler.** Dark, heavy beats built by hand for artists who want a sound of their own, not a template. Press play and hear it for yourself. |
| Beat-Store-Einleitung | Press play. If it hits, license it. |
| Sound Kits (Coming soon) | **First kit loading.** Drums, loops and one-shots from the same sessions as the beats, packaged like products, not like a folder dump. The first kit is in the works. |
| About | No template. No filler. One shot, one sound. / DEADSHOT is an independent beat label. Every track is built the way hardware is built: stripped down, heavy, finished down to the last detail. / From dark trap to melodic and cinematic, the range is wide, the edge is always the same. Need something made for you? Custom beats, mixing and features are one message away. |
| Call-to-Action | Hear the beats · Sound kits · License this beat · Buy · Tell me when it drops · Request a custom beat |

Hinweis: „Tell me when it drops“ führt aktuell zum Kontaktformular (Betreff „Sound Kit Notification“). Eine echte Mail-Liste gibt es nicht.

## 4. Sound Kits

**Website:** Zeigt den Coming-Soon-Zustand, solange kein Kit mit `status = published` existiert. Sobald du eins veröffentlichst, erscheint es als Produktkarte (Cover, Name, Beschreibung, Sample-Anzahl, Kategorien, Preis). Der Kaufen-Button ist dort bewusst **deaktiviert („Checkout soon“)**, bis der Kaufweg freigegeben ist.

**Admin (Reiter „Sound Kits“):** Anlegen, bearbeiten, löschen; Name, Beschreibung, Preis, Sample-Anzahl, Kategorien, Tags, Cover, ZIP, Entwurf/Veröffentlicht, Liste aller Kits. Eingaben und Dateien werden clientseitig und im Worker v2 serverseitig geprüft (Typ, Größe, Dateikopf, nur Admin-Login).

### Konzept: Kauf und Download (bitte erst freigeben, nicht umgesetzt)
Die bestehende Kauf-Infrastruktur passt **nicht direkt**, weil sie beat-spezifisch ist (Lizenzen, `beatName`, Mail mit MP3/WAV-Links). Nötig wären:
1. `api/create-checkout.js`: Typ `kit` mit `kitId`; Preis **serverseitig aus Firestore** lesen (nicht vom Browser vertrauen), Metadaten `type=kit`.
2. `api/webhook.js`: bei `type=kit` das Kit laden und Download-Mail senden. **Empfohlen:** kurzlebiger, signierter Link statt öffentlicher R2-URL (sonst ist die ZIP für jeden mit der URL abrufbar, wie bei den Beats heute).
3. Mail-Vorlage für Kits, `success.html` mit Kit-Variante.
4. Große ZIPs (> ca. 95 MB) brauchen einen Multipart-/Presigned-Upload statt Worker-Upload.

### Nötige Einrichtung (erst nach deiner Freigabe)
- **Firestore-Regeln** für `soundkits`: öffentlich lesbar nur wenn `status == 'published'`, schreiben nur für deine Admin-Mail, z. B.
  `match /soundkits/{id} { allow read: if resource.data.status == 'published' || request.auth.token.email == 'DEINE_MAIL'; allow write: if request.auth.token.email == 'DEINE_MAIL'; }`
- **Worker v2** als neuen Worker deployen (Anleitung im Kopf der Datei) und die URL bei `R2_UPLOAD_WORKER` in `admin.html` setzen. Bis dahin funktionieren Kit-Uploads nicht (Beats weiter über den alten Worker).

## 5. Vorschau veröffentlichen (ohne Live-Seite anzufassen)
Weil das Projekt auf GitHub + Vercel liegt:
1. GitHub → Repository → Add file → Upload files → Inhalt von `deadshot-preview` hochladen (Ordner `api` mit, `_backup-original-live` und die `.md`/`.txt`-Dateien nicht nötig) und beim Commit **„Create a new branch“** wählen, z. B. `carbon-copper-preview`. **Nicht** auf `main` committen.
2. Vercel baut automatisch eine **Preview-URL** (`…vercel.app`) nur für diesen Branch. Dort sind Checkout und Kontaktformular **gesperrt** (nur `deadshotbeats.com` darf bestellen), die Live-Seite bleibt unberührt.
3. Nach deiner Prüfung: Branch zusammenführen (Merge) = Veröffentlichung. Vorher passiert nichts Live.
Lokal reicht auch ein Doppelklick auf `index.html` (dort ebenfalls gesperrter Checkout).

## 6. Teststand
Geprüft: Startseite lädt die 28 echten Beats aus Firestore (Desktop-Screenshot), Licenses/Kits/About/Kontakt/Footer, Skript-Syntax von Startseite und Admin, Sperre von Checkout/Kontakt außerhalb der Live-Domain.
**Nicht geprüft** (braucht Login/Deploy): Admin-Login und Kit-Upload, Beat-Upload, echter Stripe-Checkout (absichtlich gesperrt), Mobile auf echtem Gerät, Wiedergabe im Browser.
