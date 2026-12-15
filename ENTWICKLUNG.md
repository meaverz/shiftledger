# Hinweise für die Pflege der App

## Veröffentlichung

Die App wird über GitHub Pages aus dem Branch `main`, Ordner `/ (root)` ausgeliefert (*Settings → Pages*).

## Updates

Bei jeder Änderung an den Dateien in `sw.js` die Zeile `const VERSION = 'shiftledger-vN'` hochzählen. Sonst laden installierte Apps die neue Version nicht.

## OneDrive-App-Registrierung

Die Synchronisierung nutzt eine App-Registrierung in Microsoft Entra (portal.azure.com → App-Registrierungen):

- Name: `ShiftLedger`. Nach diesem Namen heißt auch der Ordner `OneDrive/Apps/ShiftLedger/`.
- Kontotypen: Organisationsverzeichnisse und persönliche Microsoft-Konten
- Umleitungs-URI: Plattform *Single-Page-Webanwendung (SPA)*, `https://meaverz.github.io/shiftledger/`
- Die Client-ID steht in `index.html` unter `const OD_CLIENT_DEFAULT`. Sie ist kein Geheimnis.

Ändert sich die Adresse der App, muss die Umleitungs-URI in der App-Registrierung angepasst werden.
