# Atlas of a Life

An interactive visual atlas of history's most influential people — explore their stories, connections, and legacies through an immersive canvas-based interface with narration and discovery mechanics.

> *"Hear history speak in its own voice."*

## Features

- **Canvas-based star map** — historical figures rendered as an interactive constellation you can zoom, pan, and explore
- **Biographical journeys** — multi-chapter storytelling for each person with images, locations, and year markers
- **Connection mapping** — discover how historical figures influenced each other
- **Bilingual** — full EN/SK language toggle
- **Category filtering** — Science, Arts, Leadership, Philosophy, Literature, Technology, Exploration, Revolution, Music, Entertainment, Sport
- **Era slider** — filter by time period (600 BC - 2020)
- **Search** — instant search across all historical figures
- **Discovery mechanics** — tracks how many lives you've explored, suggests related figures
- **Holographic narration mode** — immersive storytelling experience
- **Mobile-first** — responsive design with touch support
- **Zero dependencies** — pure HTML/CSS/JavaScript, no frameworks, no build step

## Architecture

The entire application is a single self-contained HTML file (33,000+ lines):

```
atlas-of-a-life/
├── atlas-of-a-life.html          # Main application (13 MB)
├── atlas-of-a-life-mvp.html      # MVP version
├── atlas-of-a-life-v2.html       # V2 iteration
└── atlas-nightly-reports/         # Automated content reports
```

**Tech decisions:**
- Single-file architecture for zero-friction deployment (open in any browser)
- Canvas API for smooth rendering of 100+ animated nodes
- CSS animations and transitions for UI polish
- Google Fonts (Cormorant Garamond + Inter) for typographic quality

## How to Run

Just open atlas-of-a-life.html in any modern browser. No server, no install, no build step.

```bash
# Or serve locally
python -m http.server 8000
# Open http://localhost:8000/atlas-of-a-life.html
```

## Tech Stack

- Vanilla JavaScript (no frameworks)
- HTML5 Canvas API
- CSS3 animations and transitions
- Google Fonts
- Responsive / mobile-first design

## Roadmap

- YouTube integration for video content strategy
- Expanded figure database
- Community contributions for biographical data
- Mobile app wrapper (PWA)

## Author

**Tomas Batovsky** — Full-stack developer & creative technologist
Building immersive educational experiences at the intersection of history, design, and technology.
