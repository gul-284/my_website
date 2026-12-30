---
name: "ARTVISTA Burgundy Editorial"
description: "A refined, luxury contemporary art gallery design system anchored in soft warm white, dusty rose, deep burgundy, muted terracotta, and dark espresso."
---

## Overview

ARTVISTA's luxury editorial direction draws inspiration from independent European and South Asian art monographs, gallery catalogues, and tactile interior design houses. The system prioritizes architectural restraint, generous warm-white breathing room, and expressive serif typography paired with a disciplined tonal palette.

## Colors

- **Background (`#F8F4F1`)**: Soft warm white—clean and gallery-lit without yellow creaminess.
- **Primary / Burgundy (`#783F4B`)**: Deep burgundy for primary headings, key actions, and brand accents.
- **Dusty Rose (`#D9B8B5`)**: Soft rose for subtle architectural shapes and layered editorial framing.
- **Muted Terracotta (`#C77C68`)**: Restrained warm accent for fine metadata and curatorial details.
- **Dark Espresso (`#39302F`)**: Rich neutral ink for body copy, navigation, and hairline rules.

```yaml
colors:
  warm-white: "#F8F4F1"
  dusty-rose: "#D9B8B5"
  on-dusty-rose: "#39302F"
  burgundy: "#783F4B"
  on-burgundy: "#F8F4F1"
  terracotta: "#C77C68"
  on-terracotta: "#2F2727"
  espresso: "#39302F"
  light:
    primary: "#783F4B"
    on-primary: "#F8F4F1"
    primary-container: "#D9B8B5"
    on-primary-container: "#39302F"
    secondary: "#C77C68"
    on-secondary: "#2F2727"
    background: "#F8F4F1"
    on-background: "#39302F"
    surface: "#F8F4F1"
    surface-container-lowest: "#FFFFFF"
    surface-container-low: "#F3ECE8"
    surface-container: "#EDE4DF"
    on-surface: "#39302F"
    on-surface-variant: "#665A58"
    outline: "#766967"
    outline-variant: "#DDD3CE"
  dark:
    primary: "#D9B8B5"
    on-primary: "#39302F"
    background: "#1E1918"
    on-background: "#F8F4F1"
    surface: "#1E1918"
    on-surface: "#F8F4F1"
    on-surface-variant: "#C9BDBB"
    outline: "#8C7F7D"
    outline-variant: "#3D3332"
```

## Typography

**Cormorant Garamond** brings poetic, high-contrast serif elegance to the hero headline, artwork title, and wordmark. **Plus Jakarta Sans** provides clean, airy modern geometry for navigation, descriptions, and buttons. **Spline Sans Mono** handles tabular PKR pricing and subtle editorial captions.

```yaml
typography:
  display-hero:
    fontFamily: "Cormorant Garamond"
    fontSize: 72px
    fontWeight: 500
    lineHeight: 76px
    letterSpacing: -1.2px
  display-hero-mobile:
    fontFamily: "Cormorant Garamond"
    fontSize: 32px
    fontWeight: 500
    lineHeight: 38px
    letterSpacing: -0.5px
  headline-lg:
    fontFamily: "Cormorant Garamond"
    fontSize: 36px
    fontWeight: 600
    lineHeight: 42px
    letterSpacing: -0.4px
  headline-lg-mobile:
    fontFamily: "Cormorant Garamond"
    fontSize: 28px
    fontWeight: 600
    lineHeight: 34px
    letterSpacing: -0.2px
  headline-md:
    fontFamily: "Cormorant Garamond"
    fontSize: 26px
    fontWeight: 600
    lineHeight: 32px
    letterSpacing: 0px
  headline-sm:
    fontFamily: "Cormorant Garamond"
    fontSize: 22px
    fontWeight: 600
    lineHeight: 28px
    letterSpacing: 0px
  body-lg:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 17px
    fontWeight: 400
    lineHeight: 28px
    letterSpacing: 0px
  body-md:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 15px
    fontWeight: 400
    lineHeight: 24px
    letterSpacing: 0px
  body-sm:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 13px
    fontWeight: 400
    lineHeight: 20px
    letterSpacing: 0.1px
  label-lg:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 14px
    fontWeight: 500
    lineHeight: 20px
    letterSpacing: 0.3px
  label-md:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 12px
    fontWeight: 500
    lineHeight: 16px
    letterSpacing: 0.8px
  mono-md:
    fontFamily: "Spline Sans Mono"
    fontSize: 14px
    fontWeight: 500
    lineHeight: 20px
    letterSpacing: 0.2px
  mono-sm:
    fontFamily: "Spline Sans Mono"
    fontSize: 12px
    fontWeight: 400
    lineHeight: 16px
    letterSpacing: 1.4px
```

## Layout & Spacing

Designed specifically for a fixed `1440 × 900` desktop viewport above the fold, using a 12-column grid with `48px` horizontal margins and balanced vertical rhythm so the header, asymmetric hero, and bottom scroll cue sit comfortably within `900px`.

```yaml
spacing:
  gutter-xs: 4px
  gutter-sm: 8px
  gutter-md: 16px
  gutter-lg: 24px
  gutter-xl: 36px
  page-margin: 64px
```

## Elevation & Depth

Quiet architectural layering: subtle `1px` borders in `outline-variant`, a soft dusty rose backdrop plane behind the framed artwork, and a refined floating artwork placard with a gentle, warm-espresso ambient shadow.

## Shapes

Restrained architectural corners (`2px`–`4px`) for frames, cards, and buttons—avoiding excessive rounded pills or bubbly shapes.

```yaml
rounded:
  none: 0px
  xs: 2px
  sm: 4px
  DEFAULT: 6px
  full: 9999px
```

## Motion & Micro-interaction

Unruffled, gallery-like transitions (`200ms` ease-out) on navigation links and buttons.

```yaml
motion:
  state-change:
    duration: 200ms
    delay: 0ms
    timingFunction: ease-out
```

## Voice & Content Strategy

Poetic, understated, and curatorial—letting the artwork and typography speak without promotional clutter.
