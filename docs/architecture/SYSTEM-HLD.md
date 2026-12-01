<!-- arch-meta: {"verified_commit": "5790c7e", "verified_date": "2026-12-01", "watches": ["index.html", "app.js", "data.js", "styles.css", "sw.js", "manifest.webmanifest"]} -->

# Blood Crown Forge — System Design (HLD)

## Zero-Build PWA Architecture

```mermaid
flowchart TB
  HTML["Single-Page Shell\n(index.html, styles.css, manifest.webmanifest)"]
  App["Interactive Forge Controller\nClass Tabs, Skill Tree Graph, Synergies & Build State\n(app.js)"]
  Data["Skill Codex & Class Dataset\n(data.js)"]
  Icons["Pre-Converted Skill Icon Atlas\n(assets/icons/d2r/*.png)"]
  SW["Offline Service Worker\n(sw.js)"]

  HTML --> App
  App --> Data
  App --> Icons
  HTML --> SW
```

## Components

| File | Responsibility |
| --- | --- |
| `index.html` & `styles.css` | Responsive dark-fantasy ARPG character forge shell, PWA metadata, and tree layout styles |
| `app.js` | Renders class tabs, prerequisite dependency lines, point allocation/respec logic, synergy calculators, and URL/local build state |
| `data.js` | Structured class definitions, skill trees, tier prerequisites, and synergy tables |
| `sw.js` & `manifest.webmanifest` | Installable PWA manifest and cache-first service worker for offline build planning; `.nojekyll` enables direct GitHub Pages hosting |
