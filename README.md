# ShiftLedger

Die Büro-App für Freiberufler im Rettungsdienst: Aufträge durchrechnen, Fahrtenbuch führen, Einnahmen und Ausgaben im Blick behalten und Rechnungen als PDF schreiben.

**Zur App: <https://meaverz.github.io/shiftledger/>**

Die App läuft im Browser, auch offline, und lässt sich auf Handy und PC wie eine normale App installieren. Ein Konto brauchst du nicht.

## Funktionen

- **Start**: Überblick über das laufende Jahr, Fahrten, die noch bestätigt werden müssen, anstehende Aufträge und offene Rechnungen
- **Auftrag**: Rechner für deine Schichten, wahlweise mit Stundensatz, Preis pro Schicht oder Festpreis. Er zeigt sofort Honorar, Fahrtkosten, Gewinn, Steuerrücklage und deinen Stundenlohn inklusive Fahrzeit
  - *Auftrag anlegen*: Die Fahrten landen als „geplant“ im Fahrtenbuch
  - *Schichtbeginn und Schichtende*: Statt einer festen Schichtart wählst du Uhrzeiten, die Dauer rechnet die App selbst aus. Endet die Schicht vor dem Beginn, zählt das Ende als Folgetag (07:00 bis 07:00 = 24 h). Bei mehreren Schichten gelten erst einmal für alle dieselben Zeiten, du kannst aber jede einzeln ändern
  - *Zeiten nachtragen*: Über „Zeiten“ in der Auftragsliste trägst du nach dem Dienst die tatsächlichen Zeiten ein. Was länger dauert als geplant, zählt als Überstunden und wird mit deinem Überstundensatz bezahlt. Ohne eigenen Satz nimmt die App den Stundensatz bzw. Schichtpreis geteilt durch die geplanten Stunden, bei Festpreis gibt es Überstunden nur mit Satz. Betrag, geplante Fahrten und die spätere Rechnung passen sich an
  - *Kalender und Uhr*: Datum und Uhrzeit wählst du durch Antippen, im Kalender bzw. auf einer Uhr erst die Stunde, dann die Minute. Am PC kannst du auch weiterhin tippen
  - *Simulation*: Durchrechnen, ob sich ein Auftrag lohnt. Es wird nichts gespeichert, die Seite ist dabei rot eingefärbt
  - *Strecke automatisch*: Gib eine Postleitzahl oder einen Ort ein, dann rechnet die App die Strecke zum ungünstigsten Punkt dieses Gebiets aus (Worst Case). Voraussetzung: Deine Startadresse ist in den Einstellungen eingetragen. Eigene km-Angaben werden nicht überschrieben
- **Fahrtenbuch**: Fahrten bestätigen, bearbeiten und nachtragen. Erst bestätigte Fahrten zählen als Ausgabe
- **Finanzen**: Jahresübersicht nach Monaten und Kategorien, wiederkehrende Ausgaben (z. B. Versicherungen) und ein CSV-Export für den Steuerberater. Ausgaben werden nach den Kategorien der EÜR gebucht. An jede Ausgabe kannst du die Rechnung als PDF oder Foto anhängen
- **Rechnungen**: Übersicht über Aufträge, die noch nicht abgerechnet sind. Daraus erstellst du die Rechnung, lädst sie als PDF herunter und markierst sie als bezahlt
  - *E-Rechnung*: Die PDF enthält automatisch die Rechnungsdaten im Format ZUGFeRD / Factur-X (Profil EN 16931, PDF/A-3). Sie ist damit eine E-Rechnung im Sinne des Umsatzsteuergesetzes und kann von der Buchhaltungssoftware deiner Auftraggeber direkt eingelesen werden. Dafür müssen in den Einstellungen dein Name, deine Adresse (Straße, darunter PLZ und Ort) und deine Steuernummer oder USt-IdNr. eingetragen sein (nicht die persönliche Steuer-ID). Abschalten kannst du das in den Einstellungen
- **Belegnummern**: Jede Buchung und jede Rechnung bekommt automatisch eine fortlaufende Nummer, z. B. RE-2026-001 (eigene Rechnungen), AG-2026-014 (Ausgaben) oder EN-2026-002 (sonstige Einnahmen). Die vier Ziffern sind immer das Jahr des Belegdatums, keine Nummer wird doppelt vergeben. Du kannst sie bei Bedarf von Hand ändern
- **Steuerrücklage nach EÜR**: Ein Verlust vom Jahresanfang wird zuerst mit späteren Gewinnen verrechnet. Erst danach wird eine Rücklage fällig

## Installieren

### iPhone und iPad

1. Öffne <https://meaverz.github.io/shiftledger/> in **Safari**.
2. Tippe unten auf das **Teilen-Symbol** (Quadrat mit Pfeil nach oben).
3. Wähle **„Zum Home-Bildschirm“**. Eventuell musst du dafür in der Liste etwas nach unten scrollen.
4. Tippe auf **„Hinzufügen“**.

ShiftLedger erscheint jetzt als App-Symbol auf dem Home-Bildschirm und öffnet sich ohne Browserleiste.

> Ab iOS 16.4 geht das auch in Chrome oder Edge über deren Teilen-Menü. Mit Safari klappt es am zuverlässigsten.

### Android

**Chrome**
1. Öffne <https://meaverz.github.io/shiftledger/> in Chrome.
2. Tippe oben rechts auf **⋮**.
3. Wähle **„App installieren“**, auf manchen Geräten heißt es **„Zum Startbildschirm hinzufügen“**.
4. Bestätige mit **„Installieren“**.

**Samsung Internet**
1. Öffne die Adresse und tippe unten auf **☰**.
2. Wähle **„Seite hinzufügen zu“ → „Startbildschirm“**.

Die App erscheint danach im App-Menü und auf dem Startbildschirm.

### PC und Mac

**Chrome oder Edge (Windows, Mac, Linux)**
1. Öffne <https://meaverz.github.io/shiftledger/>.
2. Klicke rechts in der Adressleiste auf das **Installieren-Symbol** (Bildschirm mit Pfeil).
   Alternativ geht es auch über das Menü: in Chrome mit **⋮ → „Streamen, speichern und teilen“ → „Seite als App installieren“**, in Edge mit **… → „Apps“ → „Diese Website als App installieren“**.
3. Bestätige mit **„Installieren“**.

ShiftLedger öffnet sich danach in einem eigenen Fenster und lässt sich an Taskleiste, Startmenü oder Dock anheften.

**Safari auf dem Mac (ab macOS Sonoma)**
- Wähle in der Menüleiste **Ablage → „Zum Dock hinzufügen“**.

> Firefox kann Web-Apps nicht installieren. Dort kannst du ShiftLedger trotzdem ganz normal als Lesezeichen nutzen.

## Erste Schritte

1. Öffne **Menü → Einstellungen** und trag deine Daten für Rechnungen ein: Name, Adresse, Steuernummer und Bankverbindung.
2. Wähle den passenden **Steuerhinweis** für deine Rechnungen, z. B. Kleinunternehmer nach § 19 UStG. Den Text kannst du anpassen.
3. Leg deine **Stundensätze** je Schichtart, den **Kilometersatz** und deine **Steuerrücklage in %** fest.
4. Optional, aber empfohlen: **Mit OneDrive verbinden** (siehe unten).

## Deine Daten

Deine Daten werden immer direkt auf deinem Gerät gespeichert. Deshalb funktioniert die App auch ohne Internet.

### Mit OneDrive auf allen Geräten

Unter **Einstellungen → OneDrive-Synchronisierung → „Mit OneDrive verbinden“** meldest du dich mit deinem Microsoft-Konto an. Das machst du **auf jedem Gerät einmal**. Danach haben Handy und PC denselben Stand.

- Microsoft fragt beim ersten Verbinden, ob ShiftLedger auf **seinen eigenen App-Ordner** zugreifen darf. Auf deine anderen Dateien hat die App keinen Zugriff.
- Deine Daten liegen dann in deinem OneDrive unter **Apps → ShiftLedger → shiftledger.json**.
- Gespeichert wird automatisch ein paar Sekunden nach jeder Änderung. Abgeglichen wird beim Öffnen der App und alle zwei Minuten.
- Offline gemachte Änderungen werden übertragen, sobald du wieder Internet hast.
- Wurde derselbe Eintrag auf zwei Geräten geändert, gilt die zuletzt gemachte Änderung. Verschiedene Einträge werden zusammengeführt.
- Microsoft hält die Anmeldung etwa 24 Stunden. Danach springt die App beim Öffnen kurz zur Microsoft-Seite und wieder zurück, meist ohne Passwort. Klappt das nicht, steht oben **„OneDrive: Anmeldung nötig“**.

Oben rechts siehst du jederzeit den Stand, z. B. **„OneDrive ✓ 14:32“**.

Angehängte Belege liegen zusätzlich als eigene Dateien unter **Apps → ShiftLedger → Belege**. Fotos werden dabei automatisch verkleinert.

### Ohne OneDrive

Dann liegen die Daten nur auf dem jeweiligen Gerät. Lade regelmäßig unter **Einstellungen → Datensicherung → „Backup herunterladen“** eine Sicherung herunter. Damit kannst du deine Daten auch auf ein anderes Gerät übertragen („Backup einspielen“). Angehängte Belege sind im Backup **nicht** enthalten. Sie liegen ohne OneDrive nur auf dem Gerät, auf dem du sie angehängt hast.

> **Achtung:** Wenn du die App deinstallierst oder die Browserdaten löschst, sind die Daten auf diesem Gerät weg. Mit OneDrive kommen sie beim nächsten Verbinden zurück. Ohne OneDrive brauchst du ein Backup.

### Datenschutz

ShiftLedger hat keinen eigenen Server. Deine Daten gehen nur an dein eigenes OneDrive, wenn du es verbindest. Die App lädt keine Inhalte von Drittanbietern, auch keine Schriftarten oder Tracker.

Ausnahme: Für die automatische Strecke sendet die App deine Startadresse aus den Einstellungen und die eingegebene PLZ oder den Ort an [OpenStreetMap Nominatim](https://nominatim.org) (Ortssuche) und an den Routenplaner [OSRM](https://project-osrm.org). Das passiert nur, wenn du im Auftrag eine PLZ oder einen Ort eintippst. Ohne Startadresse wird nichts gesendet.

## Updates

Neue Versionen kommen automatisch. Wenn du nach einem Update noch die alte Ansicht siehst, schließ die App einmal komplett und öffne sie wieder.

## Hinweis

Die Steuerrücklage ist eine grobe Schätzung mit einem festen Prozentsatz und ersetzt keine Steuerberatung. Welcher Steuerhinweis für deine Rechnungen richtig ist, klärst du am besten mit deinem Steuerberater.

## Lizenzen

ShiftLedger verwendet [jsPDF](https://github.com/parallax/jsPDF) und [pdf-lib](https://github.com/Hopding/pdf-lib) (beide MIT-Lizenz), ein sRGB-Farbprofil von Marti Maria / littleCMS (zlib-Lizenz) und die Schrift [Archivo](https://github.com/Omnibus-Type/Archivo) (SIL Open Font License 1.1). Kartendaten © [OpenStreetMap-Mitwirkende](https://www.openstreetmap.org/copyright) (ODbL).
