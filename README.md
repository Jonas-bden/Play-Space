# Rundum Zen Grundlagen - Landing Page

Eine moderne, animierte Storytelling Landing Page für das Zen-Studienprogramm "Rundum Zen Grundlagen - Kapitel 1: Eine neue Ausrichtung".

## Features

### 🎨 Modernes Design
- Elegante Farbpalette mit Zen-inspirierten Erdtönen
- Glassmorphism-Effekte
- Responsive Design für alle Bildschirmgrößen
- Typografie mit Cormorant Garamond (Display) und Montserrat (Body)

### ✨ Animationen
- **Scroll-Reveal**: Elemente erscheinen sanft beim Scrollen
- **Parallax-Effekte**: Hero-Hintergrund bewegt sich mit unterschiedlicher Geschwindigkeit
- **Hover-Animationen**: Interaktive Karten und Buttons
- **Timeline-Animation**: Gestaffelte Einblendung der Wochen-Timeline
- **Smooth Scrolling**: Sanfte Navigation zwischen Sektionen

### 🎯 Interaktive Elemente
- Sticky Navigation mit Scroll-Effekt
- Scroll-Indikator mit animierter Maus
- Ripple-Effekt auf CTA-Button
- Floating Animation für Scroll-Indikator
- Mouse-Move Parallax für Hero-Content

### 📱 Responsive
- Mobile-First-Ansatz
- Breakpoints für Tablet und Desktop
- Touch-optimierte Interaktionen

## Struktur

```
.
├── index.html      # Haupt-HTML-Datei mit semantischer Struktur
├── style.css       # Alle Styles, Animationen und Responsive-Design
├── script.js       # JavaScript für Interaktivität und Animationen
└── README.md       # Diese Datei
```

## Sektionen

1. **Hero Section**: Eindrucksvoller Einstieg mit Titel und Untertitel
2. **Intro Section**: Kurze Vorstellung des Programms
3. **Timeline Section**: 12-Wochen-Programm visualisiert
4. **Features Section**: Highlights des Programms in Karten
5. **Teacher Section**: Vorstellung von Tatsudo Nicole Baden Roshi
6. **CTA Section**: Call-to-Action für Voranmeldung
7. **Footer**: Kontakt und Social Links

## Verwendung

### Lokale Vorschau
1. Öffne `index.html` direkt im Browser
2. Oder starte einen lokalen Server:
   ```bash
   python -m http.server 8000
   ```
   Dann besuche: `http://localhost:8000`

### Anpassungen

#### Farben ändern
Bearbeite die CSS-Variablen in `style.css`:
```css
:root {
    --primary: #8B4F4F;
    --secondary: #C4A57B;
    --accent: #D4A373;
    /* ... */
}
```

#### Inhalte ändern
Bearbeite den Text direkt in `index.html`.

#### Animationen anpassen
Passe die Timing-Funktionen in `script.js` an:
- `observerOptions.threshold`: Wann Animationen starten
- Verzögerungen in setTimeout-Funktionen
- CSS-Transitions in `style.css`

## Technologien

- **HTML5**: Semantisches Markup
- **CSS3**:
  - CSS Grid & Flexbox
  - CSS Custom Properties (Variablen)
  - CSS Animations & Transitions
  - Media Queries
- **Vanilla JavaScript**:
  - Intersection Observer API
  - Event Listeners
  - Smooth Scrolling
  - DOM Manipulation

## Browser-Kompatibilität

- Chrome/Edge: ✅
- Firefox: ✅
- Safari: ✅
- Mobile Browsers: ✅

## Performance

- Optimierte Animationen mit CSS transforms
- Intersection Observer für effizientes Scroll-Tracking
- Debounced Scroll Events
- Lazy Loading für Animationen

## Zukünftige Erweiterungen

- [ ] Voranmeldungs-Formular integrieren
- [ ] Newsletter-Anmeldung
- [ ] Video-Einbettung von Tatsudo Nicole Baden Roshi
- [ ] Testimonials-Sektion
- [ ] FAQ-Bereich
- [ ] Blog/Artikel-Integration

## Lizenz

Alle Rechte vorbehalten © 2026 Rundum Zen

---

Erstellt mit 🎋 für innere Klarheit und Frieden
