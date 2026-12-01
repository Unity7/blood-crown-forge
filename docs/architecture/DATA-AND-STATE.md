<!-- arch-meta: {"verified_commit": "5790c7e", "verified_date": "2026-12-01", "watches": ["index.html", "app.js", "data.js", "styles.css", "sw.js", "manifest.webmanifest"]} -->

# Blood Crown Forge — Data & State

## Skill Codex Entity Model

```mermaid
erDiagram
  CHARACTER_CLASS ||--o{ SKILL_TREE : has_three
  SKILL_TREE ||--o{ SKILL_NODE : contains
  SKILL_NODE }o--o{ SKILL_NODE : "requires / synergizes"
  BUILD_SNAPSHOT ||--o{ SKILL_ALLOCATION : stores
```

## Storage & Asset Boundaries

- **Static reference data:** All classes, skill tiers, descriptions, and synergy links live in `data.js`, referencing pre-extracted skill icons under `assets/icons/d2r/` (for example `assets/icons/d2r/ama_charged_strike.png`).
- **Client-only build state:** Point allocations and active builds live purely in browser memory/storage and shareable URL state managed by `app.js`; no backend server exists.
