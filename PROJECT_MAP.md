# Halo Slicer — Project Map

## What this is
A Power BI custom visual: a glass-pill slicer with sliding thumb, per-value glow, and animated shimmer. Binds 1–5 fields; each renders an independent pill with single or multi-select. Cross-filters the report like a native slicer.

## Key files
- `src/visual.ts` — IVisual, toggle render loop, click/persist/sync/cascade logic, FX color reading
- `src/settings.ts` — ToggleFormattingModel (formattingSettings 6.x cards), color helpers
- `style/visual.less` — `.tb-root` scope, CSS-var–driven theming
- `capabilities.json` — data roles (field ×5, defaultValue measure) + format-pane objects
- `pbiviz.json` — visual metadata, API 5.11.0
- `package.json` — dependencies + build scripts
- `dist/toggleButtonDA2604241000A1B2.1.0.0.0.pbiviz` — last packaged artifact

## Architecture
`visual.ts` maintains an array of `ToggleState` objects (one per bound field slot, max 5). Each `update()` call: parses the categorical dataView → diffs against cached state via `renderKey` hash → either full-rebuilds DOM or patches CSS vars. Selections go through `host.applyJsonFilter` (IBasicFilter per field) rather than `selectionManager`, which avoids cross-product identity collisions on multi-field bind.

## Current state
- Done: multi-field bind, cascade filtering, multi-select mode, per-row FX (4-piece protocol), drag-to-scroll, external cross-filter sync, landing page, shimmer/glow animation
- In progress: **rename from "Glass Slicer" → "Halo Slicer"** — `pbiviz.json` updated, several files modified (USER_GUIDE.md, capabilities.json, package.json, visual.ts, visual.less); PRIVACY_POLICY.md added (untracked)
- Known issues: none logged

## Gotchas
- GUID kept as `toggleButtonDA2604241000A1B2` — changing it breaks existing reports
- `TB_DEBUG` must be `false` and zero `console.log` calls in `src/` for AppSource cert
- Cache-fallback (§P32) fires ONLY for `togIdx > 0` and `n === cachedItems.length - 1` — see retry-lesson 2026-04-29 in `.claude/CLAUDE.md`
- `applyJsonFilter` values must be native-typed (not string) — see retry-lesson 2026-04-28

## .claudeignore candidates
- `node_modules/`
- `dist/`
- `.tmp/`
