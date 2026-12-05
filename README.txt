OneBook V41.54 – vollständiges PWA-Paket mit ORIGINALEN OneBook-Symbolen

Dateien:
- index.html: aktuelle OneBook-Anwendung V41.54
- OneBook_V41_54_index.html: identische Kopie der Anwendung
- manifest.json: PWA-Manifest
- sw.js: Service Worker
- icon.svg, icon-192.png, icon-512.png: ORIGINAL-Branding aus V41.46
- HBuch.html: zusätzliche vorhandene HTML-Datei aus dem bisherigen vollständigen V41.46-Paket

Deployment:
1. Alle Dateien gemeinsam in das Hauptverzeichnis des GitHub-Pages-Repositories legen.
2. GitHub Pages über HTTPS bereitstellen.
3. App einmal online öffnen und Manifest/Service Worker im Browser prüfen.
4. Vor dem produktiven Einsatz OneBook-Daten sichern.

Hinweise:
- Die Originalgrafiken wurden unverändert aus dem vom Nutzer hochgeladenen V41.46-Vollpaket übernommen.
- Der Service Worker cached die App-eigenen Dateien; Firebase und externe Dienste benötigen weiterhin Internet.
- Das Vorhandensein der Dateien bestätigt noch keinen vollständigen Offline- oder Firebase-Laufzeittest.
