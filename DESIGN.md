# Concord Visa — Design System

Visual specification for the Concord Visa brand and product surfaces. Sections:

1. [Design Tokens](#1-design-tokens)
2. [Component Specs](#2-component-specs)
3. [Brand Visual Identity](#3-brand-visual-identity)

Source assets: `logos/`, `assets/backgrounds/`, `assets/flags/`, `assets/country images/`, `fonts/Instrument_Serif/`, `fonts/DM_Sans/`.

---

## 1. Design Tokens

Tokens are the atomic, named values that compose every UI surface. Treat names as the contract; raw values may shift, names should not.

### 1.1 Color

Primary palette sampled from concordvisa.com CSS tokens (`--dark-green`, `--green`, `--light-green`, `--yellow`, `--color-scheme-1--background`) and decorative SVG gradients in `assets/backgrounds/`.

| Token | Hex | Usage |
|---|---|---|
| `color.brand.green.900` | `#0E542C` | Wordmark, primary text on light, dark UI surfaces |
| `color.brand.green.700` | `#06A357` | Hover/active state, links, focused border, secondary outlines |
| `color.brand.green.500` | `#06BA63` | Primary action (CTA), key brand accent |
| `color.brand.green.300` | `#8ADEAA` | Decorative accents, illustration stops |
| `color.brand.green.100` | `#D8F2E1` | Soft surfaces, background tints, badges |
| `color.brand.cream.50`  | `#FDFAF7` | Warm page background for marketing surfaces |
| `color.brand.cream.100` | `#FFF5DA` | Soft yellow surface, callout block |
| `color.brand.cream.200` | `#FFF0AB` | Highlight, gradient warm stop, illustration |

Neutrals.

| Token | Hex | Usage |
|---|---|---|
| `color.neutral.0` | `#FFFFFF` | Page background, inverse text |
| `color.neutral.50` | `#F7F8F7` | App background, subtle fill |
| `color.neutral.100` | `#EDEFEE` | Dividers, hairlines |
| `color.neutral.300` | `#C8CDC9` | Disabled border, placeholder |
| `color.neutral.500` | `#7C847F` | Secondary text, icon default |
| `color.neutral.700` | `#3D423F` | Body text |
| `color.neutral.900` | `#141816` | Headings on light |

Semantic.

| Token | Hex | Usage |
|---|---|---|
| `color.success` | `#06A357` | Confirmed, approved status |
| `color.warning` | `#C98A12` | Pending, attention |
| `color.danger` | `#B3261E` | Error, destructive |
| `color.info` | `#2563EB` | Informational notice |

Accessibility: every text/background pair must meet WCAG AA (4.5:1 body, 3:1 large/UI). `color.brand.green.900` on `color.neutral.0` and `cream.50` passes body; `color.brand.green.700` clears large/UI only — restrict to button hover, focus rings, and ≥18px text. `color.brand.green.500` is a fill color, not a text color — pair with `neutral.900` text on it. `color.brand.green.300` is decorative only.

### 1.2 Typography

Two-family pairing: **Instrument Serif** for display and headings (italic for emphasis), **DM Sans** for everything else.

```
font.family.serif:   "Instrument Serif", "Iowan Old Style", Georgia, serif
font.family.sans:    "DM Sans", "Helvetica Neue", Arial, sans-serif
font.family.mono:    ui-monospace, "SF Mono", Menlo, monospace
```

Both families are self-hosted from the `fonts/` folder at the repo root — never load from a CDN, never `@import` from Google Fonts in production. Files on disk:

```
fonts/
├── Instrument_Serif/
│   ├── InstrumentSerif-Regular.ttf
│   ├── InstrumentSerif-Italic.ttf
│   └── OFL.txt                                 // SIL Open Font License
└── DM_Sans/
    ├── DMSans-VariableFont_opsz,wght.ttf       // preferred: variable axis 100–1000
    ├── DMSans-Italic-VariableFont_opsz,wght.ttf
    ├── static/                                 // static cuts for legacy targets
    │   ├── DMSans-Regular.ttf
    │   ├── DMSans-Medium.ttf
    │   └── DMSans-Bold.ttf
    ├── OFL.txt
    └── README.txt
```

Reference them via `@font-face` with `font-display: swap`:

```css
@font-face {
  font-family: "Instrument Serif";
  src: url("/fonts/Instrument_Serif/InstrumentSerif-Regular.ttf") format("truetype");
  font-weight: 400; font-style: normal; font-display: swap;
}
@font-face {
  font-family: "Instrument Serif";
  src: url("/fonts/Instrument_Serif/InstrumentSerif-Italic.ttf") format("truetype");
  font-weight: 400; font-style: italic; font-display: swap;
}
@font-face {
  font-family: "DM Sans";
  src: url("/fonts/DM_Sans/DMSans-VariableFont_opsz,wght.ttf") format("truetype-variations");
  font-weight: 100 1000; font-style: normal; font-display: swap;
}
@font-face {
  font-family: "DM Sans";
  src: url("/fonts/DM_Sans/DMSans-Italic-VariableFont_opsz,wght.ttf") format("truetype-variations");
  font-weight: 100 1000; font-style: italic; font-display: swap;
}
```

Production builds should subset and convert to `woff2` (preserve the variable axes for DM Sans). Keep the original `.ttf` and `OFL.txt` files in `fonts/` as the source of truth — the OFL license requires the license file to ship with any redistribution.

Instrument Serif ships at weight 400 only — never synthesize bold; use italic (`font-style: italic`) for emphasis. DM Sans uses weights 400 / 500 / 700 (pull from the variable axis or fall back to `static/` cuts).

Scale (1.250 ratio, 16px base).

| Token | Family | Size | Line height | Weight | Use |
|---|---|---|---|---|---|
| `font.display.xl` | serif | 56 / 3.5rem | 60 | 400 | Hero headline |
| `font.display.lg` | serif | 44 / 2.75rem | 50 | 400 | Page hero |
| `font.heading.xl` | serif | 32 / 2rem | 38 | 400 | H1 |
| `font.heading.lg` | serif | 24 / 1.5rem | 30 | 400 | H2 |
| `font.heading.md` | serif | 20 / 1.25rem | 26 | 400 | H3 |
| `font.heading.sm` | sans  | 18 / 1.125rem | 26 | 600 | H4 (sub-heading; sans for density) |
| `font.body.lg` | sans | 18 | 28 | 400 | Lead paragraph |
| `font.body.md` | sans | 16 | 24 | 400 | Default body |
| `font.body.sm` | sans | 14 | 20 | 400 | Secondary, captions |
| `font.label.md` | sans | 14 | 20 | 500 | Form labels, button text |
| `font.label.sm` | sans | 12 | 16 | 500 | Eyebrow, badge |
| `font.mono.sm` | mono | 13 | 20 | 400 | Reference numbers, IDs |

Letter spacing: `-0.015em` on serif display/headings (Instrument Serif sets tight by default), `0` on body sans, `0.08em` on uppercase eyebrow. Italic Instrument Serif is the *only* approved emphasis style for headings — never bold a heading, never italicize body sans.

#### Eyebrow / section emphasis

Subtitles, eyebrows, and section labels above a serif headline use a single recipe — small, uppercase, tracked-out DM Sans in a muted color. This is the brand's section-marker pattern.

| Property | Value |
|---|---|
| Family | DM Sans |
| Token | `font.label.sm` (12 / 500) for default; `font.label.md` (14 / 500) for hero |
| Case | `text-transform: uppercase` |
| Letter spacing | `0.08em` (default), `0.12em` (hero) |
| Color | `neutral.500` on light surfaces; `rgba(255,255,255,0.7)` on dark/green surfaces |
| Spacing | `space.2` below to its companion serif headline |

Rules: always paired with a serif headline directly beneath — never use as a standalone heading. Keep to ≤4 words. Never italicize, never bold beyond 500, never apply to body copy.

### 1.3 Spacing

4px base grid.

| Token | Px |
|---|---|
| `space.0` | 0 |
| `space.1` | 4 |
| `space.2` | 8 |
| `space.3` | 12 |
| `space.4` | 16 |
| `space.5` | 24 |
| `space.6` | 32 |
| `space.7` | 48 |
| `space.8` | 64 |
| `space.9` | 96 |
| `space.10` | 128 |

Section vertical rhythm: `space.8` mobile, `space.9`–`space.10` desktop.

### 1.4 Radius

| Token | Px | Use |
|---|---|---|
| `radius.none` | 0 | Tables, full-bleed |
| `radius.sm` | 4 | Inputs, tags |
| `radius.md` | 8 | Buttons, cards |
| `radius.lg` | 16 | Modals, panels |
| `radius.xl` | 24 | Marketing surfaces |
| `radius.pill` | 999 | Pills, avatars |

### 1.5 Shadow

Layered, low-saturation greens for warmth.

| Token | Value |
|---|---|
| `shadow.xs` | `0 1px 2px rgba(14, 84, 44, 0.06)` |
| `shadow.sm` | `0 2px 4px rgba(14, 84, 44, 0.08)` |
| `shadow.md` | `0 6px 16px rgba(14, 84, 44, 0.10)` |
| `shadow.lg` | `0 16px 32px rgba(14, 84, 44, 0.12)` |
| `shadow.focus` | `0 0 0 3px rgba(6, 186, 99, 0.35)` |

### 1.6 Motion

| Token | Value | Use |
|---|---|---|
| `motion.duration.fast` | 120ms | Hover, focus |
| `motion.duration.base` | 200ms | Default transition |
| `motion.duration.slow` | 320ms | Modal, drawer |
| `motion.ease.standard` | `cubic-bezier(0.2, 0, 0, 1)` | Most UI |
| `motion.ease.emphasized` | `cubic-bezier(0.3, 0, 0, 1)` | Entrances |

Honor `prefers-reduced-motion`: disable non-essential transforms, keep opacity.

### 1.7 Breakpoints

| Token | Min width |
|---|---|
| `bp.sm` | 480 |
| `bp.md` | 768 |
| `bp.lg` | 1024 |
| `bp.xl` | 1280 |
| `bp.2xl` | 1536 |

Container max-width `1200px`, gutter `space.5` mobile / `space.6` desktop.

### 1.8 Z-index

| Token | Value |
|---|---|
| `z.base` | 0 |
| `z.dropdown` | 100 |
| `z.sticky` | 200 |
| `z.overlay` | 300 |
| `z.modal` | 400 |
| `z.toast` | 500 |
| `z.tooltip` | 600 |

---

## 2. Component Specs

Each component lists anatomy, sizes, states, accessibility, and rules. All references use tokens above.

### 2.1 Button

Anatomy: container, label, optional leading icon, optional trailing icon.

Variants.

| Variant | Background | Label | Border | Use |
|---|---|---|---|---|
| `primary` | `green.500` | `neutral.0` | none | Primary CTA, one per view |
| `secondary` | `neutral.0` | `green.900` | `1px green.700` | Secondary action |
| `tertiary` | transparent | `green.700` | none | Inline, low emphasis |
| `danger` | `danger` | `neutral.0` | none | Destructive |
| `ghost` | transparent | `neutral.700` | none | Toolbar, table row |

Sizes.

| Size | Height | Padding-x | Font | Radius | Icon |
|---|---|---|---|---|---|
| `sm` | 32 | 12 | `label.sm` | `radius.sm` | 14 |
| `md` | 40 | 16 | `label.md` | `radius.md` | 16 |
| `lg` | 48 | 20 | `label.md` | `radius.md` | 18 |

States: `hover` shift `primary` bg from `green.500` to `green.700` (other variants darken 8%); `active` darken 12%; `focus` add `shadow.focus`; `disabled` `neutral.300` bg, `neutral.500` label, no shadow; `loading` swap label for spinner, retain width.

Rules: minimum tap target 44×44 on touch; never wrap label to 2 lines; never put two `primary` buttons in the same row.

Accessibility: native `<button>`, `aria-busy` while loading, `aria-disabled` not `disabled` when needed for focus.

### 2.2 Input (Text, Select, Textarea)

Anatomy: label, optional helper, field, optional leading icon, optional trailing affix, error/success message slot.

Field metrics.

| Property | Value |
|---|---|
| Height (single line) | 44 |
| Padding-x | `space.3` |
| Border | `1px neutral.300` |
| Radius | `radius.sm` |
| Font | `body.md` |
| Label gap | `space.2` |
| Helper gap | `space.2` |

States: `hover` border `neutral.500`; `focus` border `green.700` + `shadow.focus`; `error` border `danger`, helper `danger`; `disabled` bg `neutral.50`, text `neutral.500`.

Rules: label always visible (no placeholder-only); required marked with `*` and screen-reader text; helper or error appears below, never both.

### 2.3 Card

| Property | Value |
|---|---|
| Background | `neutral.0` |
| Border | `1px neutral.100` |
| Radius | `radius.lg` |
| Padding | `space.5` mobile / `space.6` desktop |
| Shadow | `shadow.sm` (interactive: `shadow.md` on hover) |

Slots: media (top, full bleed, clip to radius), eyebrow (`label.sm` uppercase), title (`heading.md`), body (`body.md`), action row (bottom, `space.4` gap).

### 2.4 Form

Layout: single column, max field width `560px`. Labels above field. Group related fields with a `space.5` gap; section breaks `space.7`.

Validation: validate on blur for individual fields, on submit for the form. Surface the first error inline AND focus its field. Summary banner appears above the form when there are 2+ errors.

### 2.5 Badge / Tag

| Variant | Bg | Text |
|---|---|---|
| Neutral | `neutral.100` | `neutral.700` |
| Brand | `green.100` | `green.900` |
| Success | `#E6F4EC` | `success` |
| Warning | `#FBEFD3` | `warning` |
| Danger | `#FBE5E3` | `danger` |

Height 24, padding-x `space.2`, radius `radius.pill`, font `label.sm`.

### 2.6 Modal / Dialog

Container: max width `560px`, radius `radius.lg`, shadow `shadow.lg`, padding `space.6`. Overlay `rgba(20, 24, 22, 0.5)`. Trap focus, restore on close, dismiss via `Esc` and overlay click (unless destructive). Title `heading.lg`, primary action right-aligned.

### 2.7 Navigation — Top Bar

Height 72 desktop / 64 mobile. Logo left (`logo-dark-green.png` on light surfaces, `logo-white.png` on green/dark). Nav links `label.md` weight 500, `neutral.700` default, `green.900` on hover, underline `2px green.700` on active. Right cluster: locale flag, secondary CTA, primary CTA.

Locale flags: use `assets/flags/*.png`, render at 20×20, radius `radius.sm`, with country name as `aria-label`.

### 2.8 Footer

Background `green.900`, text `neutral.0`. Logo white. Columns separated by `space.7`. Bottom legal row separated by `1px rgba(255,255,255,0.15)`.

### 2.9 Hero Section

Background: `cream.50` (marketing) or `neutral.50` (product) with **one decorative line from `assets/backgrounds/` rendered full-width** — `width: 100%; height: auto`, absolutely positioned, parent `overflow: hidden` so the curve bleeds beyond the viewport edges. Default pick is `line-4.svg` or one of the `line-16` variants for hero contexts. Headline `display.lg`, subhead `body.lg`, CTA cluster (`primary` + `tertiary`). The line sits at `z-index: 0` behind imagery or whitespace only — never directly behind the headline.

### 2.10 Table

Row height 56, padding `space.4`, divider `1px neutral.100`, header `label.sm` uppercase `neutral.500` on `neutral.50`. Selected row `green.100`. Sticky header on scroll.

### 2.11 Toast

Width 360, padding `space.4`, radius `radius.md`, shadow `shadow.lg`. Auto-dismiss 5s for success/info, persistent for error until acknowledged. Stack bottom-right desktop, bottom-center mobile.

---

## 3. Brand Visual Identity

### 3.1 Brand Essence

Concord Visa helps people move across borders with confidence. The visual language should feel **trustworthy, calm, and forward-moving** — the opposite of bureaucratic stress. Visual hallmarks: deep verdant green, generous white space, soft organic curves (the `assets/backgrounds/line-*.svg` family, used full-width), official-but-warm typography.

### 3.2 Logo

Files in `logos/`:

- `logo-dark-green.png` — primary mark on white, cream, or pale green surfaces.
- `logo-white.png` — reversed mark on `green.900`, photography, or dark surfaces.

Construction: globe-meridian symbol + `CONCORD` wordmark, set tight.

Usage rules.

- Clear space: minimum padding equal to the cap-height of the `C` on all sides.
- Minimum width: 96px digital, 24mm print.
- Do not recolor, outline, skew, drop-shadow, or place over busy photography without an overlay.
- Do not separate the symbol from the wordmark unless using the symbol alone as an app icon (export at 1:1 aspect).
- On photography, prefer the white mark over a dark or green-tinted overlay (≥40% opacity).

### 3.3 Color Palette

Primary: Concord Green has two faces. **Deep Green** (`green.900` `#0E542C`) owns the wordmark, headlines, and large brand fields (footer, hero overlays). **Vibrant Green** (`green.500` `#06BA63`) owns the primary CTA and the “go” signal across the product.

Supporting greens (`green.700` `#06A357`, `green.300` `#8ADEAA`, `green.100` `#D8F2E1`) form the interactive and decorative scale — hover/border, illustration midtones, and soft surfaces respectively.

Cream is a three-tier warm scale, all sampled from the live site:

- `cream.50` `#FDFAF7` — warm page background for marketing surfaces (replaces stark white where the brand wants warmth).
- `cream.100` `#FFF5DA` — soft yellow surface for callout blocks and highlight bands.
- `cream.200` `#FFF0AB` — saturated highlight, gradient warm stop, illustration accent.

Never use cream for body text. Reserve cream tones for surfaces, illustration, and emphasis.

Backgrounds: marketing pages default to `cream.50`; product/app surfaces default to `neutral.0` or `neutral.50`. Brand greens own marketing moments and section transitions.

### 3.4 Typography

Two-family system. **Instrument Serif** (regular + italic) sets every display and heading down to H3 — its high-contrast strokes and editorial italic give the brand its calm, confident voice. **DM Sans** carries every other surface: body, UI, labels, captions, navigation, buttons. The contrast between serif headline and clean sans body is the brand's signature pairing.

Rules.

- Italic is the *only* emphasis treatment in headings ("Move *forward* with confidence"). Never bold an Instrument Serif heading; the typeface ships at 400 only.
- Body emphasis uses DM Sans 500 or 700 — never italic, never serif.
- Headlines lean tight (`-0.015em`); body stays neutral.
- Avoid all-caps beyond eyebrows and badges. Eyebrows are the brand's section-marker pattern: small, uppercase, tracked DM Sans (`font.label.sm` 12/500, `letter-spacing: 0.08em`, color `neutral.500`) sitting directly above a serif headline. Hero variant uses `font.label.md` (14/500) with `0.12em` tracking.
- Numerals: tabular for tables and reference numbers, proportional for prose.
- Mixing serif and sans inside a single sentence is forbidden — switch only at element boundaries (heading vs paragraph).

### 3.5 Imagery

Photography: real people in transit, settled moments after arrival, document-handling close-ups. Natural light, shallow depth of field, warm white balance. Avoid stock-cliché passport-on-flag composition and any imagery that depicts queuing or distress.

Country imagery — `assets/country images/`. Five cityscape photographs, one per market, used as destination cues across marketing and product surfaces. WebP format, landscape orientation.

| File | Market | Use as the visual stand-in for |
|---|---|---|
| `auckland.webp` | New Zealand | NZ visa flows, NZ market pages |
| `london.webp` | United Kingdom | UK visa flows, UK market pages |
| `san-francisco.webp` | United States | US visa flows, US market pages |
| `sydney.webp` | Australia | AU visa flows, AU market pages |
| `toronto.webp` | Canada | CA visa flows, CA market pages |

Usage rules.

- One photo per country — pair 1:1 with the matching flag in `assets/flags/` (sydney ↔ australia.png, etc.). Never mix a country's photo with a different country's flag.
- Always serve the WebP directly (`<img src="…webp">` or `<picture>` with WebP first); supply a JPEG fallback via `<picture>` only if a target browser truly lacks WebP support.
- Treat as **bleed/full-bleed assets**: render edge-to-edge of their container. Use `object-fit: cover` to fill bands, hero backgrounds, and country cards without letterboxing. Avoid placing them inside a 1200px boxed container with visible gutters — break to viewport width whenever the layout allows.
- Acceptable crops: 21:9 (cinematic banner), 16:9 (default hero/section), 4:3 (card), 1:1 (avatar/grid tile). Keep the city's signature landmark visible in any crop.
- Apply a `green.900` overlay at 30–50% opacity when placing white text or the white logo on top. Without an overlay, reserve the photo for image-only use (no text).
- Do not desaturate, duotone, sepia, blur, or stylize. The photographs ship as the canonical look — recolor/restyle is forbidden.
- Provide meaningful `alt` text naming the city *and* the country ("Sydney Harbour, Australia"), never just the city.
- Path note: the folder is `assets/country images/` (with a space). Quote/encode in CSS `url("assets/country%20images/sydney.webp")` and HTML `src="assets/country%20images/sydney.webp"`. If the folder is renamed in future, prefer `assets/country-images/`.

Illustration: organic line work, rounded caps, three-stop linear gradients drawn from cream `#FFF0AB` → pale green `#D8F2E1` → mid green `#8ADEAA`. The gradient is fixed across the system — do not invent new stops or palettes for decorative shapes.

Decorative line library — `assets/backgrounds/`. Six SVG paths, all share the same brand gradient and stroke language (round caps, 32–40px stroke, ~480–540 viewBox height):

| File | Shape character | Stroke | Suggested placement |
|---|---|---|---|
| `line-4.svg` | Loose S-curve, swooping right then back | 36 | Hero, marketing band |
| `line-8.svg` | Wide figure-8 sweep | 32 | Section divider, mid-page interlude |
| `line-13.svg` | Tight closed-loop knot | 36 | Stat block backdrop, callout corner |
| `line-16.svg` | Open arc with hook return | 40 | Footer lead-in, CTA section |
| `line-16 (1).svg` | Variant of `line-16` (mirror/recolor source) | 40 | Alternate hero, A/B option |
| `line-16 (2).svg` | Second variant of `line-16` | 40 | Alternate hero, A/B option |

Usage rules.

- **Render full-width whenever possible.** The lines are designed to bleed edge-to-edge; set `width: 100%`, `height: auto`, and let the parent section clip overflow. Avoid boxing them inside a 1200px container — the curve is intentionally larger than the viewport so part of it sits off-canvas.
- One decorative line per section maximum. Two on a single page is acceptable; three is noise.
- Position the line *behind* whitespace or imagery, never directly behind headline copy. Use `position: absolute; z-index: 0;` and place content at `z-index: 1`.
- Keep the original gradient — do not recolor, do not flatten to solid, do not add drop-shadow, do not animate the stops.
- Strokes can be rotated or flipped (`transform: scaleX(-1)`) to fit a section, but never warped (no non-uniform `scale`, no `skew`).
- On dark/green sections (`green.900` background), invert by using only the cream-to-light-green portion at reduced opacity (≤40%) — the mid-green stop disappears against the bg.

Iconography: 24×24 grid, 1.5px stroke, rounded joins and caps. Match `green.900` on light, `neutral.0` on dark. Prefer outline icons; reserve filled icons for selected/active states.

Iconography: 24×24 grid, 1.5px stroke, rounded joins and caps. Match `green.900` on light, `neutral.0` on dark. Prefer outline icons; reserve filled icons for selected/active states.

### 3.6 Flags

Country flags live in `assets/flags/` and represent the markets Concord serves: Australia, Canada, New Zealand, United Kingdom, United States. Render at consistent height (20px UI, 32px hero), with `radius.sm` corners. Always pair with the country name (visible or `aria-label`) — never use a flag as the sole identifier.

For larger surfaces — hero bands, country cards, market landing pages — pair the flag with its matching cityscape from `assets/country images/` (e.g. `australia.png` + `sydney.webp`). The flag is the icon, the photograph is the canvas; never substitute one for the other at scale.

### 3.7 Voice in Visual Form

When type and image meet copy, the rules:

- Confidence over jargon. Short sentences, active voice.
- Numbers > adjectives ("12,400 visas approved" beats "many").
- Headlines under 10 words; subheads under 20.
- Never set legal copy in green; use `neutral.500` on white.

### 3.8 Don'ts

- No gradients on text.
- No drop shadows on the logo.
- No stock photography of stamps slamming on passports.
- No red/yellow alarm colors outside the `danger`/`warning` semantic tokens.
- No mixing more than two type weights in a single block.
- No bold or synthesized weights on Instrument Serif — italic is the only heading emphasis.
- No serif body, no sans headings — keep the family split clean.

---

## Maintenance

Source of truth: this file plus `logos/`, `assets/`, and `fonts/` (`fonts/Instrument_Serif/` + `fonts/DM_Sans/`, each with their `OFL.txt` license file intact). When tokens change, update the table here first, then propagate to code (`tokens.json`, Tailwind config, `@font-face` block, etc.). Open a PR titled `tokens:` for any palette, type, spacing, or radius change. Font binaries land in `fonts/`; PRs that touch them must keep the OFL license file alongside.
