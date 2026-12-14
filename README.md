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
- **Einstellungen**: Absenderdaten, Stundensätze, km-Satz, Steuerhinweis, Backup/Wiederherstellung

## Wo liegen die Daten?

Nur im Browser des jeweiligen Geräts (`localStorage`). Es gibt keinen Server, es wird nichts übertragen.
Das heißt aber auch:

- Handy und PC haben **getrennte Daten**. Zum Übertragen: *Einstellungen → Backup herunterladen* und auf dem anderen Gerät *Backup einspielen*.
- Browserdaten löschen löscht auch die App-Daten. **Regelmäßig ein Backup herunterladen.**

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
