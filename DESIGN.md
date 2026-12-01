---
version: alpha
name: Fog Stack
description: "A tactile social style: a cool fog-grey canvas, one oversized ghosted grotesk word bleeding off the edge at 8% ink, and frosted-white post cards stacked and fanned behind each other so the front post physically peels forward. Black regular-weight titles, tiny lower-case monospace corner captions, a '//' slash mark, and rounded gradient insets as the only colour."
colors:
  primary: "#1C1D1F"
  accent-glow: "#C9D8CF"
  light:
    canvas: "#E9EBEC"
    fog-deep: "#D9DDDE"
    card: "#FFFFFF"
    card-frost: "#FFFFFFB8"
    card-border: "#FFFFFF"
    hairline: "#E3E5E6"
    ink: "#1C1D1F"
    text: "#3A3C3F"
    secondary: "#8C9093"
    tertiary: "#AEB2B5"
    ghost: "#1C1D1F14"
  dark:
    canvas: "#17181A"
    fog-deep: "#202224"
    card: "#26282B"
    card-frost: "#26282BB8"
    card-border: "#FFFFFF1F"
    hairline: "#2F3235"
    ink: "#F1F2F3"
    text: "#D3D5D7"
    secondary: "#8D9195"
    tertiary: "#62666A"
    ghost: "#FFFFFF0F"
typography:
  ghost-word: { fontFamily: SF Pro, fontSize: 200px, fontWeight: 900, lineHeight: 0.85, letterSpacing: -6px }
  page-title: { fontFamily: SF Pro, fontSize: 32px, fontWeight: 400, lineHeight: 1.1, letterSpacing: -0.8px }
  hero-figure: { fontFamily: SF Pro, fontSize: 64px, fontWeight: 300, lineHeight: 1.0, letterSpacing: -2px }
  card-title: { fontFamily: SF Pro, fontSize: 22px, fontWeight: 500, lineHeight: 1.15, letterSpacing: -0.3px }
  handle: { fontFamily: SF Pro, fontSize: 16px, fontWeight: 500, lineHeight: 1.2 }
  body: { fontFamily: SF Pro, fontSize: 16px, fontWeight: 400, lineHeight: 1.45 }
  meta: { fontFamily: SF Pro, fontSize: 14px, fontWeight: 400, lineHeight: 1.3 }
  mono-caption: { fontFamily: SF Mono, fontSize: 12px, fontWeight: 400, lineHeight: 1.25, letterSpacing: 0.2px }
  mono-figure: { fontFamily: SF Mono, fontSize: 13px, fontWeight: 500, lineHeight: 1.2 }
rounded:
  chip: 9999px
  inset: 22px
  card: 30px
  pane: 26px
  full: 9999px
spacing:
  margin: 20px
  card-padding: 14px
  stack-peek: 18px
  stack-scale: 0.94
  gap: 14px
  section-gap: 28px
---

# Design System: Fog Stack (iOS)

All dimensions are iOS points (front matter writes `px`; 1px = 1pt). Reference device: iPhone 17 Pro, 402pt wide.

## 1. Visual Theme & Atmosphere

Fog Stack is a morning window: a cool, slightly blue fog grey (`#E9EBEC`) fills the screen edge to edge, and behind everything a single enormous word — heavy grotesk at 200pt, 8% ink — is half-cut by the top or side edge, like signage seen through steamed glass. On top of the fog sit **frosted white cards**: `ultraThinMaterial` over a white wash, a crisp 1pt white border, 30pt continuous corners. The cards are never alone: each front card has one or two siblings *behind* it, offset upward by 18pt, scaled to 94% / 88%, and slightly more transparent — so the feed reads as a physical stack you could thumb through.

Type is calm and modern. Titles are black-ish (`#1C1D1F`) in **regular / medium** weight — never heavy. Handles are medium 16pt. Metadata (time, distance) is quiet grey. In the corners of hero screens tiny **lower-case monospace captions** (`cafe log`, `nov_2026`) act like printed registration marks, and a bold `//` slash mark anchors the bottom-right.

Colour is withheld from the UI entirely. The only colour lives inside the **rounded inset** at the bottom of a card: a soft gradient (sage, oat, milk-tea, blush) with a leaf-shadow texture and a single SF Symbol glyph — imagery, not chrome.

**Key Characteristics:**
- Fog canvas `#E9EBEC` edge to edge; no white screens, no dark headers
- One ghosted 200pt black-weight word per hero screen at 8% opacity, bleeding off an edge
- Frosted white cards (material + 72% white + 1pt white border), 30pt radius, soft 24pt-blur shadow at 6%
- The stack: 1–2 ghost cards behind every focal card, −18pt offset, 0.94/0.88 scale, 60%/35% opacity
- Lower-case SF Mono 12pt captions in corners; underscore dates (`nov_2026`, `28_nov`)
- `//` slash motif as the brand mark and section divider
- UI is monochrome ink; colour only inside rounded 22pt gradient insets

## 2. Color Palette & Roles

- **Canvas** `#E9EBEC` — the only background. **Fog Deep** `#D9DDDE` — radius rings, empty dots, pressed fills.
- **Card** `#FFFFFF` at 72% over `ultraThinMaterial`; border pure `#FFFFFF` 1pt (it glows against fog). Back cards drop to 60% / 35%.
- **Ink** `#1C1D1F` — titles, handles, figures, the `//` mark, the one filled pill (save). **Text** `#3A3C3F` — body prose.
- **Secondary** `#8C9093` — time, distance, counts. **Tertiary** `#AEB2B5` — mono captions on cards, chart labels.
- **Ghost** `#1C1D1F` @ 8% — the oversized background word only.
- **Inset gradients** (content colour): Sage `#C9D8CF→#9FB5A8`, Oat `#EFE6D8→#D8C6AC`, Milk Tea `#E8DCCF→#B99A7E`, Blush `#F1E2DE→#D7B9B1`, Mist `#E4EAEE→#B9C6CF`.
- **Accent discipline**: there is no hue accent. Emphasis = Ink fill (one black pill per screen) or a larger size. Liked state = filled Ink heart, never red.

## 3. Typography & Hierarchy

| Role | Font | Size | Weight | Colour | Tracking |
|---|---|---|---|---|---|
| Ghost Word | SF Pro | 200pt | Black | Ghost 8% | −6 |
| Page Title | SF Pro | 32pt | Regular | Ink | −0.8 |
| Hero Figure | SF Pro | 64pt | Light | Ink | −2 |
| Card Title | SF Pro | 22pt | Medium | Ink | −0.3 |
| Handle | SF Pro | 16pt | Medium | Ink | 0 |
| Body | SF Pro | 16pt | Regular | Text | 0, +6 leading |
| Meta | SF Pro | 14pt | Regular | Secondary | 0 |
| Mono Caption | SF Mono | 12pt | Regular | Ink (canvas) / Tertiary (card) | +0.2 |
| Mono Figure | SF Mono | 13pt | Medium | Ink | 0 |

Principles: lower-case for every mono caption; sentence case elsewhere. No bold above Medium except the ghost word and `//`. Digits in meta use `.monospacedDigit()`.

## 4. Component & Surface Craft

- **Post Card**: 30pt radius, 14pt padding. Row 1: 44pt avatar circle (gradient + initial) · handle · trailing `•••` in Tertiary. Gap 22pt. Title (22 Medium) with trailing time (14 Secondary). Distance line (14 Secondary, mono digits). Then the **inset**: 22pt radius, 8pt from card edge, gradient fill, Canvas-drawn soft leaf shadows, centred SF Symbol glyph 44pt in white at 85%.
- **Stack**: render back cards as the same card *header only* (avatar + handle) clipped to 64pt tall, placed above the front card, scaled 0.94 / 0.88, opacity 0.6 / 0.35.
- **Frosted Pane** (stats): same material as card, 26pt radius, 18pt padding, mono caption top-left, `//` or index top-right.
- **Chips**: capsule, 1pt white border, white 55% fill, 13pt mono lower-case, 8×14 padding.
- **Save Pill**: the single Ink-filled capsule per screen, 50pt tall, white 16pt Medium label + `bookmark.fill`.
- **Tab Bar**: floating frosted capsule 64pt tall, 20pt from sides, 4 glyphs; selected glyph sits in a small Ink circle (white glyph); others Secondary.
- **Navigation**: no system nav bar. Top row = mono caption left, round 40pt frosted icon button right.

## 5. Layout, Spacing & Rhythm

- Screen margin 20pt; card inner padding 14pt; inter-card gap 14pt + 18pt stack peek above each card.
- Section gap 28pt. Header block: mono caption → 6pt → Page Title.
- Hero screens are compositional: corner captions pinned 24pt from the safe edges, ghost word anchored behind the stack, stack centred slightly below centre.
- Leave 100pt bottom clearance above home indicator for the floating tab bar.

## 6. Data, Media & Interactive States

- **Metrics**: Hero Figure 64 Light + mono caption unit (`cafes_visited`).
- **Dot grid**: 12 weeks × 7 days, 10pt dots, empty = Fog Deep, visited = Ink at 25/55/100% by count.
- **Radius rings**: concentric 1pt Fog-Deep circles with mono labels (`250m`, `500m`, `1km`), visit pins as small Ink dots, you = Ink dot with white ring.
- **Ranked list**: index in mono (`01`), name 16 Medium, trailing count mono Secondary, hairline between rows.
- **States**: liked = `heart.fill` Ink; saved = Ink pill; empty = ghost word "EMPTY" + one mono line; pressed = scale 0.98.

## 7. Do's & Don'ts

**Do**
- Always show the stack — at least one peeking card edge behind any focal card.
- Keep the ghost word huge, heavy, 8%, and cut by an edge.
- Use mono lower-case with underscores for captions and dates.
- Keep the UI monochrome; let only insets carry colour.

**Don't**
- Don't use a hue accent (no blue links, red hearts, green badges).
- Don't use heavy/bold titles — Regular/Medium only.
- Don't put cards on white; the fog canvas must show between and around them.
- Don't use hard shadows or opaque grey cards; the frost + white border is the edge.
- Don't use system List/Form styling or a default tab bar.
