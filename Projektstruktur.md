Das Angular-Frontend von Pigeon Connects folgt einer klar strukturierten Ordnerorganisation. Die Hauptbestandteile liegen in diesen zentralen Verzeichnissen:


```plaintext
src/
├── app/
│   ├── pages/
│   │   ├── chat/
│   │   │   ├── chat.component.ts
│   │   │   ├── chat.component.html
│   │   │   └── chat.component.css
│   │   ├── login/
│   │   │   ├── login.component.ts
│   │   │   ├── login.component.html
│   │   │   └── login.component.css
│   │   └── register/
│   │       ├── register.component.ts
│   │       ├── register.component.html
│   │       └── register.component.css
│   │
│   ├── shared/
│   │   ├── alert-box/
│   │   │   └── alert-box.component.*
│   │   ├── footer/
│   │   │   └── footer.component.*
│   │   └── google-sign-in/ (optional / vorbereitet)
│   │
│   ├── services/
│   │   ├── chat.service.ts
│   │   ├── nachricht.service.ts
│   │   └── user.service.ts
│   │
│   ├── models/
│   │   └── chat.model.ts
│   │
│   ├── app.routes.ts
│   └── app.config.ts
│
├── assets/
│   ├── pigeon.jpg
│   └── icons/
│       ├── instagram.png
│       ├── arroba.png
│       └── twitter.png
│
├── index.html
├── main.ts
└── styles.css
```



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

app.routes.ts
app.config.ts
main.ts usw.


