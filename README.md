# SABINA ORIGINALS — V3.1 Private Cinema

- `index.html` — Startseite des Geschenks.
- `filme.html` — separate Filmkollektion „Deine Geschichte“.
- `css/style.css` — bestehendes Design.
- `css/cinema.css` — Design der Filmkollektion und des Videofensters.
- `js/main.js` — Navigation der Startseite.
- `js/cinema.js` — Filmfenster und YouTube-Einbettung.

## YouTube-Filme hinzufügen
Öffne `js/cinema.js` und trage die Video-ID in `FILMS` ein. Beispiel: `https://www.youtube.com/watch?v=AbCdEf12345` → ID `AbCdEf12345`. Das Video muss auf **„Nicht gelistet“ / „Доступ по ссылке“** stehen, nicht auf „Privat“.

Die Filme öffnen in einem eigenen Fenster direkt auf `filme.html`; Besucher bleiben auf der Website. Der Player nutzt `youtube-nocookie.com`.

## GitHub Pages
Alle Dateien und Ordner gemeinsam hochladen. `index.html` bleibt die Startseite; die Filmkollektion wird über `filme.html` geöffnet. Eigene Fotos und YouTube-IDs setzen wir im nächsten Schritt ein.
