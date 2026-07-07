# Noah Webstudio – Portfolio Website

Moderne, responsive Website für Noah Webstudio – eine Full-Service Web-Design Agentur.

## 🎨 Features

- ✨ **Modern & Minimalistisch** – Klares Design mit dunklem Theme
- 📱 **Vollständig Responsive** – Optimiert für alle Bildschirmgrößen
- ⚡ **Animationen & Übergänge** – Smooth Scrolling, Fade-In Effekte
- 🎯 **Kontaktformular** – Mit Validierung und Feedback-Benachrichtigungen
- 🌐 **SEO-optimiert** – Meta-Tags und strukturierte Inhalte
- 🚀 **Performance** – Schnelle Ladezeiten, optimierte Assets

## 📁 Projektstruktur

```
portfolio-website/
├── index.html           # Hauptdatei
├── styles/
│   ├── main.css        # Hauptstile
│   └── animations.css  # Animationen & Keyframes
├── js/
│   └── main.js         # Interaktivität & Formularverarbeitung
└── README.md           # Diese Datei
```

## 🚀 Schnellstart

### Lokal testen

1. Repository klonen:
```bash
git clone https://github.com/KriegerNoa-spec/portfolio-website.git
cd portfolio-website
```

2. Mit Python Server starten (Python 3):
```bash
python -m http.server 8000
```

3. Im Browser öffnen: `http://localhost:8000`

### Mit Live Server (VSCode)

1. Extension "Live Server" installieren
2. `index.html` öffnen
3. Rechtsklick → "Open with Live Server"

## 🌐 GitHub Pages Deployment

1. Repository öffnen
2. Settings → Pages
3. Branch auf `main` setzen (oder `develop`)
4. Source auf Root folder
5. **Save** klicken

Website ist dann verfügbar unter: `https://KriegerNoa-spec.github.io/portfolio-website`

## 🛠️ Technologie Stack

- **HTML5** – Semantische Struktur
- **CSS3** – Flexbox, Grid, Animationen
- **Vanilla JavaScript** – Keine externen Dependencies
- **Responsive Design** – Mobile-First Approach

## 📝 Inhalte bearbeiten

### Texte ändern

Öffnen Sie `index.html` und bearbeiten Sie die Texte direkt. Beispiel:

```html
<h1 class="hero-title">Ihre neue Überschrift</h1>
```

### Farben anpassen

Bearbeiten Sie die CSS-Variablen in `styles/main.css`:

```css
:root {
    --bg: #0D0D0D;              /* Hintergrund */
    --accent: #3A86FF;          /* Akzentfarbe */
    --text: #FFFFFF;            /* Textfarbe */
    /* ... weitere Variablen */
}
```

### Portfolio-Projekte hinzufügen

Fügen Sie einfach neue `.project` Elemente hinzu:

```html
<div class="project slide-in-right">
    <div class="project-image" style="background: linear-gradient(...)"></div>
    <h3>Projekt Name</h3>
    <p>Projektbeschreibung</p>
</div>
```

## 🔗 Links

- [GitHub Repository](https://github.com/KriegerNoa-spec/portfolio-website)
- [GitHub Pages](https://KriegerNoa-spec.github.io/portfolio-website)

## 📧 Kontakt & Support

Fragen? Schreiben Sie an: [Hier Email eintragen]

---

**Made with ❤️ by Noah Webstudio**
