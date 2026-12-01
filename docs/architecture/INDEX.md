<!-- arch-meta: {"verified_commit": "5790c7e", "verified_date": "2026-12-01", "watches": ["index.html", "app.js", "data.js", "styles.css", "sw.js", "manifest.webmanifest"]} -->

# Blood Crown — Skill Codex & Character Forge — Architecture Overview

Blood Crown Forge (`Unity7/blood-crown-forge`) is a zero-build, installable offline-first PWA for browsing Blood Crown's isometric ARPG class skill trees, inspecting skill synergies/icons, and planning character builds (`index.html`, `app.js`, `data.js`, `manifest.webmanifest`).

## Document Map

| Document | Scope | Key Paths |
| --- | --- | --- |
| [System Design](SYSTEM-HLD.md) | Vanilla SPA shell, static skill-codex dataset, 400+ skill icon assets, and offline service worker | `index.html`, `app.js`, `data.js`, `styles.css`, `sw.js` |
| [Core Flows](CORE-FLOWS.md) | Class & tree browsing, skill point allocation/prerequisite validation, build sharing, and offline PWA caching | `app.js`, `sw.js`, `manifest.webmanifest` |
| [Data & State](DATA-AND-STATE.md) | Static skill tree catalog (`data.js`), D2R/Blood Crown icon assets, and client build persistence | `data.js`, `assets/icons/d2r/ama_avoid.png`, `app.js` |
