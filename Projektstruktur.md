Das Angular-Frontend von Pigeon Connects folgt einer klar strukturierten Ordnerorganisation. Die Hauptbestandteile liegen in diesen zentralen Verzeichnissen:

pages/
Enthält die Hauptseiten-Komponenten der App:

login/ → Login-Seite

register/ → Registrierung

chat/ → Haupt-Chatbereich

Jede Seite besteht aus:

einer Component-Datei (*.component.ts)

dem zugehörigen Template (*.html)

dem Stylesheet (*.css)

_______________________________________________

services/
Beinhaltet alle Services, die mit dem Backend kommunizieren:

nachricht.service.ts 

chat.service.ts → Nachrichten & Chats

user.service.ts → Registrierung & Login

_______________________________________________

shared/
Gemeinsame UI-Komponenten und wiederverwendbare Elemente:

alert-box/ → Zeigt Fehler- oder Erfolgsmeldungen an

footer/ → Footer der Seite

google-sign-in/ → (Optional/Platzhalter – falls Google Login integriert wird)

_______________________________________________

assets/
Statische Dateien wie:

Bilder (pigeon.jpg, Icons etc.)

Schriftarten, Emojis, ggf. Logos

_______________________________________________

models/

Objekt-Klassen:

chat.model.ts: Chat Objekt

_______________________________________________

Weitere wichtige Dateien:

`<html>`
`<body>`
`<!--StartFragment--><html><head></head><body>`
`Datei | Beschreibung`
`-- | --`
`app.routes.ts | Definiert die Routing-Pfade`
`app.config.ts | App-Konfiguration inkl. Routing & HTTP-Setup`
`main.ts | Einstiegspunkt der App`
`index.html | Wurzel-HTML der Anwendung`
`styles.css | globale Styles (optional, bei Bedarf)`

`</body></html><!--EndFragment-->`
`</body>`
`</html>`




