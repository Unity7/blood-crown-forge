<!-- arch-meta: {"verified_commit": "5790c7e", "verified_date": "2026-12-01", "watches": ["index.html", "app.js", "data.js", "styles.css", "sw.js", "manifest.webmanifest"]} -->

# Blood Crown Forge — Core Flows

## Skill Tree Allocation & Offline Load

```mermaid
sequenceDiagram
  participant Player
  participant SW as sw.js
  participant App as app.js
  participant Data as data.js

  Player->>SW: Open installed PWA (online or offline)
  SW-->>App: Serve cached shell, data.js & icon assets
  App->>Data: Hydrate selected class & three skill trees
  Player->>App: Allocate / refund skill points
  App->>App: Validate level & prerequisite edges, recompute synergies & build link
```

- **Direct static hosting:** Zero bundler step is required — pushing to `main` publishes directly via GitHub Pages (`.nojekyll`).
