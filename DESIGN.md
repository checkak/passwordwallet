---
version: alpha
name: Inkwell Orbit
description: "A calm, monochrome control-panel style: a near-white ground, pale borderless grey tiles, and a black squircle core orbited by up to eight glossy gradient item squircles on hairline spokes. Switch tiles hide one cropped ghost glyph behind an ink switch. Colour lives only in the squircles, plus one green 'all good' tick."
colors:
  primary: "#0B0B0C"
  accent: "#2FA36B"
  light:
    ground: "#F8F8F9"
    tile: "#EFEFF1"
    ghost: "#E3E3E7"
    hairline: "#E4E4E8"
    track-off: "#D2D2D8"
    bar-idle: "#D6D6DA"
    ink: "#0B0B0C"
    secondary: "#6E6E73"
    tertiary: "#A8A8AE"
    on-ink: "#FFFFFF"
    knob: "#FFFFFF"
    core: "#0B0B0C"
    ok: "#2FA36B"
    sq-amber: "#FFCB4D→#FF9A1F"
    sq-coral: "#FF8168→#EE423C"
    sq-sky: "#62CCFF→#2A8BF2"
    sq-pink: "#FF7FA8→#EC3F7A"
    sq-violet: "#A98BFF→#6A4CF0"
    sq-teal: "#4FDCC4→#16A99A"
    sq-leaf: "#7EDC6A→#33AE48"
    sq-graphite: "#5A5A60→#2A2A2E"
  dark:
    ground: "#0E0E10"
    tile: "#1A1A1D"
    ghost: "#242428"
    hairline: "#2A2A2E"
    track-off: "#3A3A40"
    bar-idle: "#333338"
    ink: "#F4F4F6"
    secondary: "#9A9AA0"
    tertiary: "#66666C"
    on-ink: "#0B0B0C"
    knob: "#FFFFFF"
    core: "#F4F4F6"
    ok: "#3DBA7E"
typography:
  title: { fontFamily: SF Pro Rounded, fontSize: 30px, fontWeight: 600, lineHeight: 1.1, letterSpacing: -0.6px }
  detail-title: { fontFamily: SF Pro Rounded, fontSize: 26px, fontWeight: 600, lineHeight: 1.1, letterSpacing: -0.5px }
  hero-figure: { fontFamily: SF Pro Condensed, fontSize: 76px, fontWeight: 600, lineHeight: 1.0, letterSpacing: -1.5px }
  micro-stat: { fontFamily: SF Pro Condensed, fontSize: 38px, fontWeight: 600, lineHeight: 1.0, letterSpacing: -0.6px }
  stat-figure: { fontFamily: SF Pro Condensed, fontSize: 24px, fontWeight: 600, lineHeight: 1.0, letterSpacing: -0.3px }
  row-figure: { fontFamily: SF Pro Condensed, fontSize: 17px, fontWeight: 600, lineHeight: 1.0, letterSpacing: 0px }
  tile-title: { fontFamily: SF Pro Rounded, fontSize: 16px, fontWeight: 600, lineHeight: 1.2, letterSpacing: -0.2px }
  row-label: { fontFamily: SF Pro Rounded, fontSize: 15px, fontWeight: 500, lineHeight: 1.2, letterSpacing: -0.1px }
  subline: { fontFamily: SF Pro Rounded, fontSize: 12.5px, fontWeight: 500, lineHeight: 1.25, letterSpacing: 0px }
  label: { fontFamily: SF Pro Rounded, fontSize: 13px, fontWeight: 500, lineHeight: 1.2, letterSpacing: 0px }
  caption: { fontFamily: SF Pro Rounded, fontSize: 11px, fontWeight: 500, lineHeight: 1.0, letterSpacing: 0.2px }
rounded:
  row-icon: 7px
  bar: 9999px
  tile: 24px
  squircle-sm: 16px
  squircle: 22px
  squircle-hero: 40px
  capsule: 9999px
  round-button: 9999px
spacing:
  margin: 24px
  tile-padding: 18px
  tile-gap: 8px
  section-gap: 28px
  field-height: 48px
  half-tile: 66px
  switch-tile: 86px
  round-button: 42px
---

# Design System: Inkwell Orbit (iOS)

All dimensions are iOS points (front matter writes px; 1px = 1pt). Reference device: iPhone 17 Pro, 402pt wide.

## 1. Visual Theme & Atmosphere

Inkwell Orbit reads like a quiet hardware panel printed in ink on near-white paper. The ground is `#F8F8F9` — never pure white — and every control is a pale borderless tile (`#EFEFF1`) one step darker, separated by tone alone. The interface is strictly black, white and grey.

The signature anchor is **the orbit**: a black squircle core with a white socket glyph, ringed by up to eight glossy item squircles on 1pt hairline spokes. Item squircles are the only colour in the product — two-stop vertical gradient, white glyph, glow in their own hue — and scale from a 156pt edge-cropped carousel hero down to a 20pt row icon.

The second anchor is the **ghost glyph**: each switch tile holds one oversized shape (disc, cross, dome, ring) in `#E3E3E7`, cropped by the tile's right edge, with the ink switch inside it. Numbers use a condensed Semibold cut with grey units at ⅓ size.

**Key Characteristics:**
- Black 76pt core + up to 8 50pt squircles on 1pt `#E4E4E8` spokes
- Squircle glow `hue 35% / r16 / y8`, white glyph
- One ~110pt `#E3E3E7` ghost glyph per switch tile
- Switch 52×32: ink track on, `#D2D2D8` off, white knob — never coloured
- Condensed figures 76 / 38 / 24 / 17
- Bottom nav: three bare glyphs, no bar
- One green `#2FA36B` for ok ticks only

**Mode:** light-led; dark is derived, and the core inverts to near-white.

## 2. Color Palette & Roles

### Ink
- **Ink** `#0B0B0C`: titles, figures, on-track, the one ink bar, selected nav glyph, core.
- **Secondary** `#6E6E73`: sublines, stat labels, row values, units.
- **Tertiary** `#A8A8AE`: hints, axis letters, `see details`, chevrons, idle page dots.
- Contrast: Ink/Tile 17.4:1; Secondary/Tile 4.6:1; Tertiary is hint-only.

### Surfaces
- **Ground** `#F8F8F9` — the only background; bottom nav sits directly on it.
- **Tile** `#EFEFF1` — tiles, fields, chart panel, grouped list, round buttons, capsules.
- **Ghost** `#E3E3E7` — cropped shapes in switch tiles.
- **Hairline** `#E4E4E8` — spokes, inset dividers, stat column dividers.
- **Track off** `#D2D2D8`; **Bar idle** `#D6D6DA`.

### Accent discipline
- Colour lives **only inside item squircles** (gradients in front matter); one hue per item, consistent across hub, hero and row icon.
- **Ok green** `#2FA36B`: the 12pt shield-tick on status/delta lines and the ring of the confirm button. Nothing else.

## 3. Typography & Hierarchy

| Role | Font | Size | Weight | Tracking | Use |
|---|---|---|---|---|---|
| Title | SF Pro Rounded | 30pt | 600 | −0.6 | Screen title, left aligned |
| Detail Title | SF Pro Rounded | 26pt | 600 | −0.5 | Item name on detail |
| Hero Figure | SF Pro Condensed | 76pt | 600 | −1.5 | Headline stat; unit 30pt tertiary |
| Micro-stat | SF Pro Condensed | 38pt | 600 | −0.6 | Centred carousel stat |
| Stat Figure | SF Pro Condensed | 24pt | 600 | −0.3 | Detail stat columns |
| Row Figure | SF Pro Condensed | 17pt | 600 | 0 | List durations |
| Tile Title | SF Pro Rounded | 16pt | 600 | −0.2 | Tile titles |
| Row Label | SF Pro Rounded | 15pt | 500 | −0.1 | List rows, fields |
| Subline | SF Pro Rounded | 12.5pt | 500 | 0 | One-line secondary |
| Label | SF Pro Rounded | 13pt | 500 | 0 | Stat labels, status |
| Caption | SF Pro Rounded | 11pt | 500 | +0.2 | Axis, bar value |

Principles: rounded sans for words, condensed cut for numbers (`.monospacedDigit()` in rows); sentence case; units are separate grey runs; sublines truncate, never wrap. **Chinese:** PingFang SC Semibold for titles, Regular for sublines (+0.5pt size, lineHeight 1.35); figures and units stay in the condensed Latin cut.

## 4. Component & Surface Craft

- **Orbit hub**: 76pt black core (r22), shadow `black 25% / r20 / y10`; eight 50pt squircles (r16) on a 116pt radius at 45° steps, 1pt spokes behind. Below: tick + status (Label ink) + tertiary hint.
- **Confirm button**: 32pt circle, 1.5pt green ring + check, top-right.
- **Field capsule**: 48pt Tile, glyph + placeholder, trailing scan glyph.
- **Power chip**: 32pt Tile capsule, bolt + wattage (Label 600).
- **Carousel**: 156pt hero (r40) centred, neighbours peek 50pt per edge; micro-stat stack above (label → figure → `see details ›`); 28pt status capsule below; 4pt dots, active = 12×4 ink capsule.
- **Switch tile**: 86pt, r24, 18pt padding; title + subline left; ghost cropped right; 52×32 switch inside it.
- **Half tiles**: paired 66pt, 8pt gap, 18pt glyph + title.
- **Grouped list**: Tile r24, 56pt rows, value + chevron right, 0.5pt divider inset 18pt.
- **Round buttons**: 42pt Tile circles; period selector = 36pt Tile capsule with chevron.
- **Bottom nav**: three 22pt glyphs on the ground; selected filled ink, others outlined secondary.

## 5. Layout, Spacing & Rhythm

- Margin 24pt; tile padding 18pt; tile gap 8pt; section gap 28pt.
- Title 32pt below the status bar; content 24pt below the title row.
- Detail: 108pt hero (r30), title 20pt below, location 4pt, status 10pt, stats row 48pt.
- Stats row: three equal columns, 36pt hairline dividers, label 6pt above figure.
- Bottom content inset ≥ 96pt so the last tile clears the glyph nav.
- 4pt grid; the orbit owns the top 55% of the cover screen.

## 6. Data, Media & Interactive States

- **Bar chart**: Tile panel (r24, 16pt padding), header title ··· average. Seven 30pt capsule bars `#D6D6DA`, one ink bar with its value above; 1pt dotted `#A8A8AE` average line; axis letters tertiary, selected ink.
- **Usage rows**: 30pt — 20pt squircle, Row Label, 4pt `#E4E4E8` track with ink fill, Row Figure right.
- **Delta**: green tick + secondary Label; never coloured text.
- **Switch**: on = ink track; off = `#D2D2D8`; knob shadow `black 15% / r4 / y2`; 0.2s spring.
- **Pressed**: tiles 0.97 + `#E7E7EA`; squircles 0.94.
- **Selected**: ink fill or glyph, never a tint.
- **Offline**: squircle goes graphite at 40% opacity; tertiary hint.

## 7. Do's & Don'ts

**Do**
- Keep chrome monochrome; squircles carry all colour.
- One cropped ghost glyph per switch tile.
- Condensed cut for every number, grey unit.
- One squircle language: 50 / 156 / 108 / 20pt.

**Don't**
- Never put colour on controls, text or charts.
- Never use a pure white ground.
- Never add borders or shadows to tiles.
- Never use an accent-coloured switch.
- Never show more than one ink bar in a chart.
- Never allow two-line sublines.
- Never use a labelled tab bar (or any bar behind the nav glyphs).
