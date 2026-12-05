# L1 — [PBI] Report-theme wildcard values: sanitize settings after populate (parent §3.9)
[date: 2026-12-05] [retry-lesson? no] [scope: PBI]

**Context**: POC review for the DanBI dark report. Its theme sets `visualStyles["*"]["*"]` values (`title.show/fontColor/fontSize/fontFamily/alignment`, `legend.position = "TopRight"`, `padding`, axes, `labels`) that reach every visual whose object + property names match.

**Problem**: Parent §3.9: a theme value outside an ItemDropdown's items makes `populateFormattingSettingsModel` set `slice.value = undefined` → every `.value.value` read throws. NumUpDown values are copied unchecked.

**Root Cause**: Here, no actual collision: this visual's `title` object uses prefixed names (`showTitle`, `titleText`, `titlePosition`, `titleColor`, `titleFontSize`) and there's no `legend` object, so the DanBI wildcards match nothing. A different theme could still hit any name, so the guard is needed anyway.

**Solution** (v1.0.1.0):
- `sanitizeSettings(model)` in `src/settings.ts`: walks `model.cards[i].slices[j]` against a fresh `new ToggleFormattingModel()` (same index = same slice; all cards are SimpleCards). ItemDropdown value not in items → default item. NumUpDown not a finite number → default, then clamped to `options.minValue/maxValue` when set (none set today).
- Called in `update()` wrapping `populateFormattingSettingsModel(...)`, BEFORE the §11.0c `syncDropdown` calls (they only assign items that exist, so order is safe).
- The Apply-to `view` dropdowns get reset to "all" by sanitize (their items are only "all" at populate time). Harmless: `refreshViewItemsAndRead()` rebuilds items and re-reads `view` from raw metadata afterwards.
- Per-slot props (`*_0..*_4`) are read from raw `dv.metadata.objects` by the resolve helpers, not from slices, so sanitize doesn't affect them; their names can't match a wildcard anyway.
- Check: compile `settings.ts` with tsc (commonjs) into scratch and run a node script that sets an `undefined` dropdown, an unknown dropdown value, a string number and NaN, then asserts the defaults. The formattingmodel lib is ESM with extensionless imports → resolve with `require('module').registerHooks` adding `.js`.

**Impact**: Before assuming a §3.9 crash, list the theme's `*.*` object/property names against `capabilities.json` objects: prefixed property names avoid collisions by design. Keep the sanitize pass regardless; any external theme can send any value.
