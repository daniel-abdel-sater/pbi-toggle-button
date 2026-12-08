# Halo Slicer — User Documentation

## Contents

- [Quick start](#quick-start)
- [Glossary](#glossary)
- [What it does](#what-it-does)
- [Fields](#fields)
  - [Field](#field)
  - [Default Selection (optional)](#default-selection-optional)
- [Sample data model](#sample-data-model)
- [Conditional formatting with DAX (Advanced)](#conditional-formatting-with-dax-advanced)
  - [How it works](#how-it-works)
  - [Per-button label & symbol colors](#per-button-label--symbol-colors)
  - [Thumb accent color (per active button)](#thumb-accent-color-per-active-button)
  - [Shimmer color (per button)](#shimmer-color-per-button)
- [Settings](#settings)
  - [Five settings you'll touch most](#five-settings-youll-touch-most)
  - [Fields Label](#fields-label)
  - [Sizing](#sizing)
  - [Capsule](#capsule)
  - [Track Fill](#track-fill)
  - [Thumb Style](#thumb-style)
  - [Content](#content)
  - [Text](#text)
  - [Thumb](#thumb)
  - [Animation](#animation)
  - [Orientation](#orientation)
  - [Spacing](#spacing)
  - [Selection Mode](#selection-mode)
- [Accessibility](#accessibility)
- [Common gotchas](#common-gotchas)
- [Tips](#tips)
- [Support](#support)

---

## Quick start

1. **Drop the visual on the canvas** and bind one column to **Field** — any low-cardinality column (status, year, region, on-time/late, yes/no). The pill renders one button per distinct value.
2. **Click a button** to filter the report. The thumb glides to the selected value and Power BI cross-filters every connected visual the same way a built-in slicer does.
3. **Style it** in the format pane — change Accent Color (Thumb card), turn on Shimmer (Animation card), or bind any color to a DAX measure via the **FX lightning bolt** for data-driven coloring.

---

## Glossary

Terms used throughout this guide:

- **Toggle** / **Pill** — one rendered slicer for one bound Field. Up to 5 toggles per visual.
- **Button** — one clickable cell inside a toggle. There's one button per distinct value of the bound field.
- **Thumb** — the sliding "selection pill" that moves to the active button. Hidden when nothing is selected or when 2+ values are active in multi-select.
- **Track** — the inner scroll area where buttons live. When buttons overflow, the track scrolls horizontally with edge fades and drag-to-scroll.
- **Capsule** — the glass-pill chrome surrounding the track (corner radius, padding, border).
- **Symbol** — optional small character prefix before the label (default `$`/`D`/`M` for sides A/B/C). Editable per toggle, hidden by default for sides D+.
- **Apply to** — dropdown that scopes the next setting to **All toggles** (default) or to a specific bound field. Per-field overrides survive field reordering.
- **FX** — the lightning-bolt button on every color picker. Click it to drive that color from a DAX measure instead of a fixed hex.

---

## What it does

- Renders any low-cardinality field as a glass-pill toggle — one button per distinct value, with a glowing thumb on the active value
- Bind up to 5 fields side-by-side; each gets its own pill, arranged horizontally or vertically (auto-detected or forced)
- Single-select, multi-select, or force-select per field
- Cross-filters the report via native `applyJsonFilter` — same behavior as the built-in slicer; integer / date / boolean columns filter as their native type
- FX conditional formatting on every color (label, symbol, thumb, shimmer)
- Selection persists across page navigation, report reloads, and Sync Slicers

---

## Fields

Bind these in the Visualizations pane. Required fields are marked ✅; everything else is optional.

### Field

- **What it is**: the column whose distinct values become buttons in the pill
- **Required**: ✅
- **How to use**: drop 1 to 5 columns. Each column produces its own toggle. Power BI's data reduction caps each toggle at the top 30,000 distinct values; in practice keep this under ~10 for a usable strip
- **Special treatment**: when 2+ fields are bound they must be from the same table or related tables — Power BI requires a relationship to evaluate multiple bound columns in one visual. The column's **format string is honored** (currency, percent, dates with `MMMM yyyy` etc.) — labels render as the data model formats them, not as raw values

### Default Selection (optional)

- **What it is**: a DAX measure that picks the value to select when the report first loads
- **Required**: ⚪
- **How to use**: bind one measure per Field, in the **same field-well order**. Return `1` for the value that should be the default, `0` for everything else. Only applies on first load — once the user clicks, their choice wins until the field is rebound
- **Special treatment**: ALWAYS return `0` (never `BLANK()`) for non-default rows. Power BI silently drops cross-product rows where every bound measure returns BLANK — the dropped rows then never appear as buttons, breaking the layout
- **DAX example**:
  ```dax
  Default Status =
  SWITCH(TRUE(),
      SELECTEDVALUE(DimStatus[StatusCode]) = "On Plan", 1,
      0)
  ```

---

## Sample data model

Every DAX example below references this star schema:

```
        DimDate                            DimStatus
        +----------+                       +------------+
        | DateKey  |    1                  | StatusCode |    1
        | Year     |  ----+                +------------+ ---+
        | MonthName|      |                                   |
        | Day      |      |                                   |
        +----------+      *                                   *
                  +-----------------------------------------------+
                  |                FactTasks                       |
                  | TaskID | DateKey | StatusCode | Cost           |
                  +-----------------------------------------------+
```

**Tables**

| Table | Columns | Role |
|---|---|---|
| `DimDate` | `DateKey`, `Year`, `MonthName`, `Day` | Date dimension |
| `DimStatus` | `StatusCode` (e.g. "On Plan", "Delayed") | Status dimension |
| `FactTasks` | `TaskID`, `DateKey`, `StatusCode`, `Cost` | Fact table |

**Relationships** — 1 → many

- `DimDate[DateKey]` → `FactTasks[DateKey]`
- `DimStatus[StatusCode]` → `FactTasks[StatusCode]`

**Measures** (referenced from the FX section below)

```dax
Default Status =
SWITCH(TRUE(),
    SELECTEDVALUE(DimStatus[StatusCode]) = "On Plan", 1,
    0)

Status Color =
SWITCH(TRUE(),
    SELECTEDVALUE(DimStatus[StatusCode]) = "On Plan", "#10B981",
    SELECTEDVALUE(DimStatus[StatusCode]) = "Delayed", "#EF4444",
    "#94A3B8")
```

Mental model: each bound Field becomes one Toggle; each distinct value of that Field becomes one Button.

---

## Conditional formatting with DAX (Advanced)

> ⚠️ **Advanced — skip unless you want data-driven colors.** All cosmetic tasks (single accent color, dark/light tweaks) work fine in the format pane without DAX.

Every color picker on the **Text**, **Thumb**, and **Animation** cards exposes the **FX lightning bolt**. Click it to drive that color from a DAX measure instead of a fixed hex — each button gets its own color based on the row it represents.

### How it works

- The DAX measure runs **once per button** in the row context of that button's distinct value
- Return a hex string (`"#10B981"`) — the visual reads it via PBI's conditional formatting pipeline
- Priority chain: **FX rule (per-row override)** → **format-pane constant (Apply-to slot)** → **format-pane constant (All toggles)** → **hardcoded default**
- A measure that returns `BLANK()` for some rows falls through to the next priority — useful for "color only the ones I care about"
- The FX rule applies per-Apply-to scope: setting it from **All toggles** colors every toggle; setting it from a per-toggle slot scopes the rule to that toggle only

> ⚠️ **FX gotcha 1 — `SELECTEDVALUE` is required.** The measure must read the bound field via `SELECTEDVALUE(DimStatus[StatusCode])` (or whatever your column is). A measure that uses `SUM` or aggregates over the table loses the per-row context and returns one color for everything.

> ⚠️ **FX gotcha 2 — Per-toggle slot vs All toggles.** If you set the rule from "All toggles" expecting per-button output but the rule was actually saved under a slot variant (e.g. you had "Toggle 2" selected in the Apply-to dropdown when you opened the FX editor), the rule only fires for that slot. To color every toggle, switch Apply-to back to "All toggles" before setting the FX rule.

### Per-button label & symbol colors

The **Text** card has 4 FX-enabled colors: Active label, Inactive label, Active symbol, Inactive symbol. Use these to tint each button's text and symbol independently.

```dax
Status Color =
SWITCH(TRUE(),
    SELECTEDVALUE(DimStatus[StatusCode]) = "On Plan", "#10B981",
    SELECTEDVALUE(DimStatus[StatusCode]) = "Delayed", "#EF4444",
    "#94A3B8")
```

Bind `Status Color` to **Label Color (Active)** and **Symbol Color (Active)** for a fully themed pill.

### Thumb accent color (per active button)

Open **Thumb → Accent Color → FX**. The same `Status Color` measure recolors the thumb (gradient + glow ring + bloom) based on which button is currently active. Combine with Animation → Track Shimmer for a backlit-glass effect that follows the user's selection.

### Shimmer color (per button)

Open **Animation → Shimmer Color → FX**. Combined with **Shimmer Mode = Wave**, the sweep band changes color mid-pass as it crosses each button — useful for marketing dashboards where each value's "feel" matters (red for late, green for on-time, blue for in-progress).

---

## Settings

The format pane is organized into 12 cards. Most cards have an **Apply to** dropdown — set defaults under "All toggles" or override per bound field independently. Per-toggle overrides survive field reordering via an internal slot map.

### Five settings you'll touch most

1. **Thumb → Accent Color** — the dominant brand color of the visual; drives thumb gradient + active symbol + glow
2. **Sizing → Size Mode** — `Fixed` (default 31 px) for a consistent pill, `Fit Container` to stretch into available space
3. **Track Fill → Track Radius (%)** — `100` for a full pill, `0` for a rectangular slicer feel
4. **Animation → Track Shimmer** — turn ON for the sweeping highlight effect; pair with **Shimmer Mode** for per-value vs wave sweep
5. **Selection Mode → Multi Select** — turn ON when users should be able to select multiple values at once

### Fields Label

Title (label text) shown next to each toggle.

- **Apply to** — `All toggles` or pick a specific bound field to override
- **Show Title** — toggle the label on/off (default ON)
- **Title Text** — text to display (default `"label"`); overrides on a slot can leave this empty to inherit the All-toggles value
- **Title Position** — 8 positions: top-left / top-center / top-right / left / right / bottom-left / bottom-center / bottom-right (default `Left`)
- **Title Color** — hex color (default `#334155`)
- **Title Font Size** — pixels (default `16`)

### Sizing

How big the toggle renders.

- **Size Mode** — `Fit Container` (toggle stretches to fill its area, buttons share equal width) or `Fixed` (default — uses an explicit pixel size)
- **Fixed Size (px)** — toggle height; padding, gap, thumb spread all scale from this (default `31`). Hidden in Fit Container mode
- **Equal-Width Buttons** — when ON, every button shares the toggle's width equally regardless of label length; when OFF, each button takes its natural width (default OFF)

### Capsule

Outer capsule shape and the gap around the thumb.

- **Capsule Radius (px)** — fixed corner radius for the outer capsule only. `0` (default) = follow **Track Fill → Track Radius (%)**
- **Track Padding (px)** — gap between thumb and track edge. `0` = thumb fills edge-to-edge; higher = thinner thumb floating in a larger capsule (default `3`)

### Track Fill

The glass surface beneath the buttons.

- **Track Radius (%)** — corner radius as a percentage of toggle height, used by the track, thumb and buttons (and the capsule when Capsule Radius is `0`). `0` = sharp, `100` = full pill (default `100`)
- **Background Color** — tint of the track gradient (default `#FFFFFF`)
- **Background Top α (×1000)** — top of the track's vertical gradient. Default `40` = `0.040`
- **Background Bottom α (×1000)** — bottom of the gradient (default `15` = `0.015`). Top + bottom together create the glass-curve illusion
- **Border α (×1000)** — 1px outline around the capsule (default `60` = `0.060`)
- **Edge Line Color** — thin line along the capsule's top and bottom edges (default `#000000`)
- **Edge Line α (×100)** — edge line opacity (default `40` = 0.40)
- **Edge Line Blur (px)** — softens the edge line; `0` = crisp (default `0`)

### Thumb Style

Shape and fill of the sliding thumb.

- **Fill Style** — `Glass` (default, translucent accent gradient) or `Solid` (opaque accent fill)
- **Shape** — `Pill` (default) or `Parallelogram`
- **Angle Direction** — `Right (/)` (default) or `Left (\)`; shown only for Parallelogram
- **Skew Amount (%)** — slant of the parallelogram, 4–25 (default `10`); shown only for Parallelogram
- **Floating Thumb** — when ON, the thumb overhangs the track top and bottom (default OFF)
- **Overhang (px)** — how far the floating thumb extends past the track, 0–16 (default `6`); shown only when Floating Thumb is ON

### Content

Optional symbols (small mono character before each label) and label visibility.

- **Apply to** — All toggles or per-field override
- **Show Symbols** — show/hide the symbol prefix (default ON)
- **Symbol A / B / C** — text per side (defaults `$` `D` `M`); Symbol C only renders when the field has 3 distinct values; sides D+ render label-only
- **Symbol Font Size (px)** — default `12`
- **Show Labels** — show/hide the value labels themselves; labels come from the bound field's distinct values and are not editable here (default ON)
- **Label Font Size (px)** — default `12`

### Text

Label and symbol colors per state. Every color exposes the **FX lightning bolt** — bind a DAX measure for per-value coloring (see [Conditional formatting with DAX](#conditional-formatting-with-dax-advanced)).

- **Apply to** — All toggles or per-field override
- **Label Color (Active)** — color on the currently selected button (default `#F1F5F9`, FX-enabled)
- **Label Color (Inactive)** — color on non-selected buttons (default `#94A3B8`, FX-enabled)
- **Symbol Color (Active)** — symbol on the active button (default `#60A5FA`, FX-enabled). Independent of Thumb → Accent Color
- **Symbol Color (Inactive)** — symbol on inactive buttons (default `#94A3B8`, FX-enabled)
- **Inactive Symbol α (×100)** — extra opacity multiplier on inactive symbols (default `55` = 0.55)

### Thumb

The sliding "selection pill" on top of the capsule, plus its glow.

- **Apply to** — All toggles or per-field override
- **Accent Color** — drives the thumb's tinted gradient, the active symbol color, and the glow ring + bloom (default `#60A5FA`, FX-enabled). The dominant brand color of the visual
- **Ring α (×100)** — opacity of the 1px tinted ring tightly hugging the thumb (default `18` = 0.18)
- **Bloom α (×100)** — opacity of the soft glow bleeding from beneath the thumb — the main "backlit" effect (default `45` = 0.45)
- **Bloom Spread (px)** — how far the bloom extends. `0` = no bloom; larger = more diffuse (default `14`)
- **Inner Highlight α (×100)** — the 1px white highlight along the top inside edge — the glassy 3D feel (default `18`)

### Animation

Thumb-slide timing and the optional shimmer band.

- **Apply to** — All toggles or per-field override
- **Transition Duration (ms)** — how long the thumb takes to slide. `0` = instant snap, `350` = smooth glide (default), `600+` = slow-mo
- **Transition Easing** — `Smooth (default)` / `Material` / `Overshoot` / `Ease Out` / `Linear`. Overshoot bounces slightly past the target before settling
- **Track Shimmer** — sweeping highlight band over the toggle; uses `mix-blend-mode: screen` so it lights up whatever it crosses (default OFF)
- **Shimmer Mode** — `Per Value` (every button shimmers in its own FX-resolved color simultaneously) or `Wave` (one band sweeps the toggle, picking up each value's color as it crosses that button)
- **Shimmer Color** — band tint (default `#FFFFFF`, FX-enabled). Bind a DAX measure to give each value its own shimmer color
- **Shimmer Duration (ms)** — time for one full pass; the band ping-pongs left↔right (default `2500`)
- **Shimmer Transparency (%)** — overall band opacity (default `100`)

### Orientation

Layout direction when multiple fields are bound, and the layout of values inside one toggle.

- **Layout Direction** — `Auto` (vertical when any title is positioned left/right, horizontal otherwise) / `Vertical` / `Horizontal`. Default `Auto`
- **Vertical Alignment** — `Stretch` / `Top` / `Center` (default) / `Bottom`. Stretch makes all toggles share the tallest height; the others use natural height. Hidden in Fit Container mode
- **Horizontal Alignment** — `Stretch` / `Left` / `Center` (default) / `Right`. Same logic on the horizontal axis. Hidden in Fit Container mode
- **Values Layout** — how buttons inside ONE toggle arrange. `Horizontal` (default) places them side-by-side; `Vertical` stacks them top-to-bottom. Wave shimmer follows this axis; Per-Value shimmer stays horizontal regardless

### Spacing

Gap between buttons inside a toggle (per-field) and gap between toggles (global).

- **Apply to** — All toggles or per-field override
- **Spacing Between Values (px)** — gap between buttons inside a toggle. `0` = buttons touch (default `0`)
- **Spacing Between Fields (px)** — gap between toggles when 2+ fields are bound. Applied along whichever axis the toggles arrange on (default `8`). Always visible regardless of Apply to

### Selection Mode

Per-field selection behavior.

- **Apply to** — All toggles or per-field override
- **Force Selection** — when ON, clicking the active button does nothing instead of deselecting. Guarantees one value is always selected (default OFF)
- **Multi Select** — when ON, clicking toggles a value's membership in the active set instead of replacing it. The thumb hides when 2+ values are active; selected buttons are styled directly. The downstream filter sends an `In` array (OR-match); cascade toggles evaluate against the union (default OFF)

---

## Accessibility

- **Keyboard navigation** — Tab moves focus through buttons; Enter or Space activates the focused button (same effect as click). Each toggle has an `aria-label` of the form `"<column name> slicer"` for screen readers; each button reports `aria-pressed` for selected state
- **Focus indicator** — a 2 px outline tinted with the Thumb Accent Color appears on keyboard focus only (mouse clicks don't show the outline)
- **High-contrast mode** — both Windows 11 Contrast themes (`forced-colors: active` media query) and legacy Windows High Contrast (`isHighContrast` palette flag) are supported. The thumb becomes the system Highlight color, text uses CanvasText/HighlightText, and the focus indicator uses Highlight — fully readable + interactive without the custom palette
- **Reduced-motion mode** — when the user has the OS-level "reduce motion" setting enabled, the shimmer animation and the thumb-slide transition are disabled; selection still works, just without the glide
- **Screen-reader announcements** — selection changes announce via `aria-pressed` flips on the buttons; the bound field name is announced via the toggle group's `aria-label`

---

## Common gotchas

- **"My default selection isn't appearing — only one button shows up."** → The Default Selection measure is returning `BLANK()` for non-default rows. Always return `0`; see [Default Selection (optional)](#default-selection-optional)
- **"Format pane changes don't reflect live."** → Click the visual once to give it focus, then change the setting. Some live updates require a click on the report canvas to reach the visual's update cycle
- **"Two toggles bound to the same field stop responding after a while."** → Multi-instance same-field binding is supported, but selection state is per-instance. Don't bind the same field to two toggles on the same page unless that's what you want
- **"Map / chart cross-filtered me but my pill still shows all values."** → External filter propagation works in current builds; if you see stale buttons, force a refresh of the visual by clicking elsewhere then back. The visual handles BOTH PBI cross-filter modes (filter mode = reduced rows; highlight mode = all rows + highlight overlay), so most cases just work
- **"Cascade with Year + Month + Day shows wrong day count after switching months."** → If you see 31 day-buttons after switching from December to February, you're on an old build. Current builds rebuild the downstream toggle whenever an upstream selection changes — update to the latest `.pbiviz`
- **"Visual has the wrong column display name as the title."** → The toggle title is editable: open the **Fields Label** card, set Apply to your toggle, and type the desired text in **Title Text**

---

## Tips

- **Pair with date hierarchies** — bind Year + Month + Day in cascade order for a slicer-style chained filter strip; each downstream toggle hides values that aren't in the upstream selection
- **FX everything for theme support** — bind Accent Color, Label Color, and Shimmer Color to a DAX color measure that switches by selected value; the visual instantly themes to whatever palette your status/category column maps to
- **Wave shimmer + per-value FX color** — set Shimmer Mode to Wave, bind Shimmer Color FX to a per-value DAX measure; the band changes color mid-sweep as it crosses each button. Polished marketing-dashboard look
- **Force Selection for KPIs** — turn it on when the visual drives a KPI card that must always have a value (no empty-state handling needed)
- **Drillthrough** — right-click the active selection to drill through; the active value (or active set in multi-select) becomes the drillthrough filter
- **Fixed mode + many values** — the toggle scrolls horizontally with hidden scrollbar, edge fades, click-and-drag, and mouse-wheel-as-horizontal. Useful for 8+ value toggles in tight layouts
- **Date / currency / percent fields render correctly** — bind a date column with a `MMMM yyyy` format and the labels render as "January 2024", not the raw string. Same for `$#,0.00`, `0.00%`, and any other Power BI format string
- **Sync Slicers** — Halo Slicer participates in PBI's Sync Slicers feature; selections made on one page can drive other pages bound to the same field

---

## Support

- **Email**: [support@danbistudio.com](mailto:support@danbistudio.com)
- **Repository**: [github.com/daniel-abdel-sater/pbi-toggle-button](https://github.com/daniel-abdel-sater/pbi-toggle-button)
- **Response time**: within 2 business days
