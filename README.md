# ShiftLedger

Büro-App für Freiberufler im Rettungsdienst. Sie läuft komplett im Browser, auch offline, und lässt sich auf Handy und PC wie eine App installieren.

## Funktionen

- **Start**: Jahresüberblick, noch nicht bestätigte Fahrten, anstehende Aufträge, offene Rechnungen
- **Auftrag**: Rechner für 8-, 12- und 24-h-Schichten mit Fahrtkosten, Steuerrücklage und effektivem Stundenlohn
  - *Auftrag anlegen*: Fahrten landen als „geplant“ im Fahrtenbuch
  - *Simulation*: nichts wird gespeichert, die Seite ist dabei rot eingefärbt
- **Fahrtenbuch**: Fahrten bestätigen, bearbeiten, nachtragen. Nur bestätigte Fahrten zählen als Ausgabe
- **Finanzen**: Jahresübersicht nach Monaten und Kategorien, wiederkehrende Ausgaben, CSV-Export, Steuerrücklage nach EÜR-Logik (Verluste vom Jahresanfang werden zuerst ausgeglichen)
- **Rechnungen**: aus Aufträgen erzeugen, als PDF herunterladen, als bezahlt markieren
- **Einstellungen**: Absenderdaten, Stundensätze, km-Satz, Steuerhinweis, OneDrive-Synchronisierung, Backup/Wiederherstellung

## Wo liegen die Daten?

Immer im Browser des jeweiligen Geräts (`localStorage`). Die App funktioniert dadurch auch offline.

Optional werden sie zusätzlich in **deinem OneDrive** gespeichert und zwischen Handy und PC abgeglichen
(*Einstellungen → OneDrive-Synchronisierung*). Die App sieht dabei nur ihren eigenen Ordner
`OneDrive/Apps/ShiftLedger/` und keine anderen Dateien.

- Gespeichert wird automatisch wenige Sekunden nach jeder Änderung, abgeglichen beim Öffnen der App und alle zwei Minuten.
- Offline gemachte Änderungen werden beim nächsten Abgleich übertragen.
- Wurde derselbe Eintrag auf zwei Geräten geändert, gewinnt die zuletzt gemachte Änderung. Verschiedene Einträge werden zusammengeführt.
- Ohne OneDrive: regelmäßig *Einstellungen → Backup herunterladen*.

## OneDrive einrichten (einmalig)

Microsoft erlaubt Web-Apps den Zugriff auf OneDrive nur über eine eigene App-Registrierung. Sie ist kostenlos.

1. <https://portal.azure.com> öffnen und mit deinem Microsoft-Konto (dem OneDrive-Konto) anmelden.
   Je nach Konto verlangt Microsoft dabei, ein kostenloses Azure-Konto anzulegen.
2. Nach **App-Registrierungen** suchen → **Neue Registrierung**.
3. Ausfüllen:
   - **Name**: `ShiftLedger` (so heißt später auch der Ordner in OneDrive)
   - **Unterstützte Kontotypen**: *Konten in einem beliebigen Organisationsverzeichnis und persönliche Microsoft-Konten*
   - **Umleitungs-URI**: Plattform **Single-Page-Webanwendung (SPA)**, Adresse `https://meaverz.github.io/shiftledger/`
     (genau so, mit `/` am Ende)
4. **Registrieren**. Auf der Übersichtsseite die **Anwendungs-ID (Client-ID)** kopieren.
5. Die Client-ID in `index.html` bei `const OD_CLIENT_DEFAULT` eintragen (ist bereits erledigt) (oder zum Testen in der App unter
   *Einstellungen → Client-ID*). Die Client-ID ist kein Geheimnis und darf öffentlich im Code stehen.
6. In der App auf jedem Gerät einmal **Mit OneDrive verbinden** tippen und anmelden.

Microsoft hält die Anmeldung für Web-Apps etwa 24 Stunden. Danach meldet die App dich beim Öffnen automatisch neu an
(kurzer Sprung zur Microsoft-Seite, meist ohne Passwort). Klappt das nicht, steht oben „OneDrive: Anmeldung nötig“.

## Auf GitHub Pages veröffentlichen

1. Auf GitHub ein neues Repository anlegen, z. B. `shiftledger`. Es kann öffentlich sein: im Repository liegt nur die App, keine deiner Daten.
2. Alle Dateien aus diesem Ordner hochladen (*Add file → Upload files*, oder per `git push`).
3. Im Repository: *Settings → Pages → Build and deployment → Source: Deploy from a branch*, Branch `main`, Ordner `/ (root)`, *Save*.
4. Nach ein bis zwei Minuten läuft die App unter `https://<dein-name>.github.io/shiftledger/`.

## Als App installieren

- **Android (Chrome)**: Menü ⋮ → *App installieren* bzw. *Zum Startbildschirm hinzufügen*
- **iPhone (Safari)**: Teilen-Symbol → *Zum Home-Bildschirm*
- **PC (Chrome/Edge)**: Installieren-Symbol rechts in der Adressleiste

## Updates

Nach dem Ändern von Dateien in `sw.js` die Zeile `const VERSION = 'shiftledger-v1'` hochzählen (`v2`, `v3` …), damit installierte Apps die neue Version laden.

## Lizenzen

- jsPDF (MIT) – `vendor/jspdf-LICENSE`
- Schrift Archivo (SIL Open Font License 1.1) – `fonts/OFL.txt`
