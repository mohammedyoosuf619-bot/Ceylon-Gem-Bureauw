---
name: "Ceylon Gem Bureau — Heritage Luxury Design System"
description: "Editorial luxury e-commerce design system for Ceylon Gem Bureau in Beruwala, Sri Lanka, uniting Midnight Sapphire, Champagne Gold, and warm Ivory."
---

## Overview

Ceylon Gem Bureau's digital flagship pairs high-fashion editorial restraint (inspired by Farfetch, Saks Fifth Avenue, Coach, and Pandora) with the heritage of Sri Lankan lapidary mastery in Beruwala. The interface uses generous Ivory whitespace, deep Midnight Sapphire authority, and measured Champagne Gold accents so the natural brilliance of Ceylon gemstones remains the undisputed focal point.

Target audience: discerning international collectors, bespoke engagement ring buyers, and fine jewellery connoisseurs seeking certified natural Sri Lankan sapphires and gemstones.

## Colors

The palette anchors on five signature brand colours—**Midnight Sapphire Blue** (`#071629`), **Champagne Gold** (`#D6B16A`), **Ivory** (`#F7F3EC`), **Charcoal** (`#191919`), and **White** (`#FFFFFF`)—supported by subtle neutral container tiers and high-contrast semantic roles.

- **Midnight Sapphire (`primary`)**: Commands primary actions, dark editorial bands, and luxury header/footer anchors.
- **Champagne Gold (`secondary`)**: Reserved for prestige highlights, active indicators, and refined metallic accents.
- **Ivory (`surface`) & White (`surface-container-low`)**: Warm, gallery-like backdrops that let gemstone saturation and studio lighting breathe.
- **Charcoal (`on-surface`)**: Crisp editorial ink for headings, specifications, and body copy.

```yaml
colors:
  midnight-sapphire: "#071629"
  champagne-gold: "#D6B16A"
  ivory: "#F7F3EC"
  charcoal: "#191919"
  white: "#FFFFFF"
  sapphire-deep: "#0D1C2F"
  sapphire-tint: "#EBF1FF"
  gold-deep: "#5C4203"
  gold-tint: "#FFEFD6"
  primary: "#071629"
  on-primary: "#FFFFFF"
  secondary: "#D6B16A"
  on-secondary: "#191919"
  surface: "#F7F3EC"
  on-surface: "#191919"
  surface-container-low: "#FFFFFF"
  surface-container: "#F4F0E9"
  surface-container-high: "#E6E2DB"
  on-surface-variant: "#605E59"
  outline: "#93908B"
  outline-variant: "#E6E2DB"
  error: "#BA1A1A"
  on-error: "#FFFFFF"
  success: "#1B5E20"
  on-success: "#FFFFFF"
```

## Typography

**Cormorant Garamond** delivers classical editorial poise for display headlines and collection titles, paired with **Lato** for crisp, legible product specifications, navigation, and checkout flows, and **Spline Sans Mono** for carat weights, certificate IDs, and tabular LKR pricing.

```yaml
typography:
  display-lg:
    fontFamily: "Cormorant Garamond"
    fontSize: 56px
    fontWeight: 500
    lineHeight: 62px
    letterSpacing: -0.5px
  display-lg-mobile:
    fontFamily: "Cormorant Garamond"
    fontSize: 32px
    fontWeight: 500
    lineHeight: 38px
    letterSpacing: -0.25px
  display-md:
    fontFamily: "Cormorant Garamond"
    fontSize: 40px
    fontWeight: 500
    lineHeight: 46px
    letterSpacing: -0.25px
  display-md-mobile:
    fontFamily: "Cormorant Garamond"
    fontSize: 28px
    fontWeight: 500
    lineHeight: 34px
    letterSpacing: 0px
  headline-lg:
    fontFamily: "Cormorant Garamond"
    fontSize: 32px
    fontWeight: 600
    lineHeight: 38px
    letterSpacing: 0px
  headline-md:
    fontFamily: "Cormorant Garamond"
    fontSize: 24px
    fontWeight: 600
    lineHeight: 30px
    letterSpacing: 0px
  title-lg:
    fontFamily: "Lato"
    fontSize: 18px
    fontWeight: 700
    lineHeight: 26px
    letterSpacing: 0.2px
  title-md:
    fontFamily: "Lato"
    fontSize: 16px
    fontWeight: 700
    lineHeight: 24px
    letterSpacing: 0.15px
  body-lg:
    fontFamily: "Lato"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 26px
    letterSpacing: 0.1px
  body-md:
    fontFamily: "Lato"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 22px
    letterSpacing: 0.15px
  label-lg:
    fontFamily: "Lato"
    fontSize: 13px
    fontWeight: 700
    lineHeight: 18px
    letterSpacing: 1.2px
  label-sm:
    fontFamily: "Lato"
    fontSize: 12px
    fontWeight: 700
    lineHeight: 16px
    letterSpacing: 1.4px
  mono-md:
    fontFamily: "Spline Sans Mono"
    fontSize: 13px
    fontWeight: 500
    lineHeight: 20px
    letterSpacing: 0.2px
```

## Layout & Spacing

A **Fixed-Max-Width Grid** (1280px–1440px max container) on desktop with a 12-column structure and generous vertical section rhythm (`64px`–`96px`), collapsing cleanly to 2-column product grids on tablet and 1-column / 2-column compact cards on mobile.

```yaml
spacing:
  gutter-xs: 4px
  gutter-sm: 8px
  gutter-md: 16px
  gutter-lg: 24px
  gutter-xl: 32px
  section: 64px
  page-margin: 32px
```

## Elevation & Depth

Hierarchy relies on **tonal surface shifts** (`surface` Ivory `#F7F3EC` vs `surface-container-low` White `#FFFFFF` vs `primary` Midnight Sapphire `#071629`) and ultra-fine `1px` `outline-variant` hairlines rather than heavy drop shadows. Subtle ambient shadows are reserved exclusively for floating drawers, modals, and lightbox controls.

## Shapes

Sharp, architectural tailoring with minimal corner radii—echoing precision-cut gemstone facets and luxury fashion houses.

```yaml
rounded:
  none: 0px
  sm: 2px
  DEFAULT: 4px
  md: 6px
  lg: 8px
  full: 9999px
```

## Motion & Micro-interaction

Motion is poised, unhurried, and tactile: slow-ease image zooms on product hover, smooth slide-over cart drawer transitions, and subtle staggered editorial entrances. All transitions animate only `transform` and `opacity` and honour `prefers-reduced-motion`.

```yaml
motion:
  state-change:
    duration: 180ms
    delay: 0ms
    timingFunction: ease-out
  surface-enter:
    duration: 320ms
    delay: 0ms
    timingFunction: cubic-bezier(0.22, 1, 0.36, 1)
  surface-exit:
    duration: 220ms
    delay: 0ms
    timingFunction: cubic-bezier(0.4, 0, 1, 1)
  image-reveal:
    duration: 600ms
    delay: 0ms
    timingFunction: cubic-bezier(0.22, 1, 0.36, 1)
```

## Voice & Content Strategy

- **Tone**: Authoritative, poetic, and transparent—speaking with the quiet confidence of a third-generation Beruwala gemmologist. Avoids hype or discount clichés.
- **Capitalisation**: Editorial title case for display headlines; uppercase with wide tracking (`label-sm` / `label-lg`) for category eyebrows, navigation links, and primary CTAs; sentence case for descriptions.
- **Currency & Specs**: All prices formatted as `LKR 425,000` with `tabular-nums`; carat weights to two decimals (`12.45 Carat`); cut and origin clearly stated.

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Badge** → `@components/badge.html` — `badge-numeric`, `badge-dot`
- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Drawer** → `@components/drawer.html` — `drawer-left`
- **Input Field** → `@components/input-field.html` — `input-field-text`, `input-field-icon`
