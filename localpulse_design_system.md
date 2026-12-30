---
name: "LocalPulse Directory System"
description: "Warm, high-trust local search and business directory design system built for fast scanning, verified trust cues, and direct merchant contact."
---

## Overview

LocalPulse is a hyperlocal discovery and business directory designed for Tier-2 Indian cities such as Rajkot. The visual language blends a warm, approachable marketplace energy with crisp, scannable density. Instead of cluttered yellow-pages noise, LocalPulse pairs clean white listing cards against a soft, warm ivory canvas, anchoring primary actions in burnt terracotta and trust/verification signals in deep cobalt and emerald green.

The target audience ranges from homeowners needing an urgent plumber or clinic to families comparing cafes, gyms, and coaching centers. Every surface prioritizes immediate legibility, transparent pricing and hours, and one-click contact via phone reveal or WhatsApp.

## Colors

The palette pairs a grounded **Burnt Terracotta** primary (`#9B2F00` / `#C2410C`) for primary CTAs and active search states with a **Cobalt Trust Blue** tertiary (`#0051AF`) reserved for verified badges and fast-response SLA indicators. Semantic `success` and `warning` tokens are mode-agnostic and strictly carry operational status ("Open Now", WhatsApp inquiry, star ratings).

```yaml
colors:
  success: "#15803D"
  on-success: "#FFFFFF"
  success-container: "#DCFCE7"
  on-success-container: "#14532D"
  warning: "#B45309"
  on-warning: "#FFFFFF"
  warning-container: "#FEF3C7"
  on-warning-container: "#78350F"
  light:
    primary: "#9B2F00"
    on-primary: "#FFFFFF"
    primary-container: "#C2410C"
    on-primary-container: "#FFECE7"
    secondary: "#924A31"
    on-secondary: "#FFFFFF"
    secondary-container: "#FEA182"
    on-secondary-container: "#78351E"
    tertiary: "#0051AF"
    on-tertiary: "#FFFFFF"
    tertiary-container: "#E0ECFF"
    on-tertiary-container: "#002E69"
    error: "#BA1A1A"
    on-error: "#FFFFFF"
    error-container: "#FFDAD6"
    on-error-container: "#93000A"
    background: "#FFF8F6"
    on-background: "#261814"
    surface: "#FFF8F6"
    surface-dim: "#EED5CD"
    surface-bright: "#FFF8F6"
    surface-container-lowest: "#FFFFFF"
    surface-container-low: "#FFF1ED"
    surface-container: "#FFE9E3"
    surface-container-high: "#FCE3DB"
    surface-container-highest: "#F7DDD6"
    on-surface: "#261814"
    surface-variant: "#FFDBD0"
    on-surface-variant: "#59413A"
    outline: "#8D7168"
    outline-variant: "#E1BFB5"
    inverse-surface: "#3C2D28"
    inverse-on-surface: "#FFEDE8"
    inverse-primary: "#FFB59D"
  dark:
    primary: "#FFB59D"
    on-primary: "#5D1800"
    primary-container: "#C2410C"
    on-primary-container: "#FFECE7"
    secondary: "#FFB59D"
    on-secondary: "#581E08"
    secondary-container: "#75331C"
    on-secondary-container: "#FA9E7F"
    tertiary: "#ADC6FF"
    on-tertiary: "#002E69"
    tertiary-container: "#004494"
    on-tertiary-container: "#D8E2FF"
    error: "#FFB4AB"
    on-error: "#690005"
    error-container: "#93000A"
    on-error-container: "#FFDAD6"
    background: "#1D100C"
    on-background: "#F7DDD6"
    surface: "#1D100C"
    surface-dim: "#1D100C"
    surface-bright: "#463631"
    surface-container-lowest: "#170B08"
    surface-container-low: "#261814"
    surface-container: "#2A1C18"
    surface-container-high: "#352722"
    surface-container-highest: "#41312C"
    on-surface: "#F7DDD6"
    surface-variant: "#59413A"
    on-surface-variant: "#E1BFB5"
    outline: "#A88A81"
    outline-variant: "#59413A"
    inverse-surface: "#F7DDD6"
    inverse-on-surface: "#3C2D28"
    inverse-primary: "#AC3400"
```

## Typography

LocalPulse uses **Wix Madefor Display** for geometric, confident section and business headlines, **Radio Canada Big** for high-legibility directory metadata, addresses, and reviews, and **Source Code Pro** for phone numbers, GST/license IDs, and tabular pricing. Numeric metrics (ratings, review counts, distances, prices) always use `tabular-nums`.

```yaml
typography:
  display-lg:
    fontFamily: "Wix Madefor Display"
    fontSize: 44px
    fontWeight: 700
    lineHeight: 52px
    letterSpacing: -0.75px
  display-lg-mobile:
    fontFamily: "Wix Madefor Display"
    fontSize: 30px
    fontWeight: 700
    lineHeight: 36px
    letterSpacing: -0.5px
  headline-lg:
    fontFamily: "Wix Madefor Display"
    fontSize: 32px
    fontWeight: 700
    lineHeight: 40px
    letterSpacing: -0.5px
  headline-md:
    fontFamily: "Wix Madefor Display"
    fontSize: 24px
    fontWeight: 700
    lineHeight: 32px
    letterSpacing: -0.25px
  headline-sm:
    fontFamily: "Wix Madefor Display"
    fontSize: 20px
    fontWeight: 600
    lineHeight: 28px
    letterSpacing: -0.15px
  title-lg:
    fontFamily: "Radio Canada Big"
    fontSize: 18px
    fontWeight: 600
    lineHeight: 26px
    letterSpacing: 0px
  title-md:
    fontFamily: "Radio Canada Big"
    fontSize: 16px
    fontWeight: 600
    lineHeight: 24px
    letterSpacing: 0px
  body-lg:
    fontFamily: "Radio Canada Big"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 24px
    letterSpacing: 0px
  body-md:
    fontFamily: "Radio Canada Big"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 20px
    letterSpacing: 0px
  body-sm:
    fontFamily: "Radio Canada Big"
    fontSize: 13px
    fontWeight: 400
    lineHeight: 18px
    letterSpacing: 0px
  label-lg:
    fontFamily: "Radio Canada Big"
    fontSize: 14px
    fontWeight: 600
    lineHeight: 20px
    letterSpacing: 0.1px
  label-md:
    fontFamily: "Radio Canada Big"
    fontSize: 12px
    fontWeight: 600
    lineHeight: 16px
    letterSpacing: 0.2px
  label-sm:
    fontFamily: "Radio Canada Big"
    fontSize: 12px
    fontWeight: 600
    lineHeight: 14px
    letterSpacing: 0.3px
  mono-md:
    fontFamily: "Source Code Pro"
    fontSize: 14px
    fontWeight: 500
    lineHeight: 20px
    letterSpacing: 0px
```

## Layout & Spacing

Desktop layouts target **1440px** viewports using a centered **max-w-7xl (1280px)** container with **24px** horizontal page margins and a **12-column** responsive grid. A strict **4px/8px** spacing scale keeps dense directory cards, filter sidebars, and sticky action panels aligned.

```yaml
spacing:
  gutter-xs: 4px
  gutter-sm: 8px
  gutter-md: 16px
  gutter-lg: 24px
  gutter-xl: 32px
  section: 48px
  page-margin: 24px
```

## Elevation & Depth

LocalPulse uses **tonal layering paired with crisp 1px low-contrast outlines** (`outline-variant`). Cards sit on `surface-container-lowest` (`#FFFFFF`) against the warm `surface` (`#FFF8F6`) background, with subtle ambient shadow reserved only for sticky headers, floating action cards, and modal overlays. Avoid heavy drop shadows on repeating list cards.

## Shapes

Friendly, structured geometry: **12px (`md`)** for listing cards and sticky action panels, **8px (`DEFAULT`)** for buttons, inputs, and thumbnails, **6px (`sm`)** for category tiles and badges, and **9999px (`full`)** for filter pills, trending tags, and status chips.

```yaml
rounded:
  sm: 6px
  DEFAULT: 8px
  md: 12px
  lg: 16px
  xl: 24px
  full: 9999px
```

## Motion & Micro-interaction

Interactions are crisp and immediate. Button hovers, phone-number reveals, and filter toggles settle in `120ms` (`ease-out`), while modals and drawers enter in `220ms`. Nothing loops or bounces.

```yaml
motion:
  state-change:
    duration: 120ms
    delay: 0ms
    timingFunction: ease-out
  surface-enter:
    duration: 220ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
  surface-exit:
    duration: 150ms
    delay: 0ms
    timingFunction: cubic-bezier(0.3, 0, 1, 1)
```

## Voice & Content Strategy

- **Tone of voice:** Direct, helpful, locally grounded. Never use hype words or generic filler.
- **Capitalisation:** Title Case for business names and category headings; Sentence case for filter labels, descriptions, and review copy.
- **Action labels:** Verb-led and specific (`Show Number`, `WhatsApp`, `Get Best Deal`, `Get Directions`, `Send Inquiry`).
- **Local authenticity:** Use real Rajkot neighborhoods (Kalawad Road, 150 Feet Ring Road, Yagnik Road, University Road, Raiya Road), Indian phone formatting (`+91 98250 XXXXX`), and INR (`₹`) pricing.

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Badge** → `@components/badge.html` — `badge-numeric`, `badge-dot`
- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Input Field** → `@components/input-field.html` — `input-field-text`, `input-field-icon`
