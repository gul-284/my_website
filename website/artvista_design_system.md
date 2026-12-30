---
name: "ARTVISTA Editorial Gallery"
description: "A warm, expressive, editorial design system for a contemporary online art gallery and artist marketplace."
---

## Overview

ARTVISTA is a contemporary online art gallery and artist marketplace designed with the sensibility of a fine-art print publication and curatorial monograph. Rather than a generic ecommerce grid, the interface pairs generous warm-ivory negative space with oversized Scotch serif display typography, museum-grade artwork framing, and bold, joyful pigment accents.

The target audience includes art collectors, interior stylists, and emerging contemporary artists. The emotional tone is curated, tactile, vibrant, and culturally grounded—inviting unhurried discovery while celebrating bold chromatic expression.

## Colors

The palette is anchored by a warm archival ivory canvas (`#FFF9F0`) paired with deep charcoal-ink typography (`#1D1B16`) for effortless editorial readability. Five signature pigment accents—Coral Orange, Cobalt Blue, Mustard Yellow, Emerald Green, and Blush Pink—bring gallery-wall energy to categories, artist backdrops, and featured calls to action.

- **Background & Surface:** Warm ivory (`#FFF9F0`) and subtle tonal paper steps (`#F9F3EA`, `#F3EDE4`) create tactile depth without heavy drop shadows.
- **Primary:** Deep terracotta-coral (`#B52603`) for high-contrast primary interactive labels, paired with vibrant Coral Orange (`#FF5A36`) for expressive gallery banners and highlights.
- **Editorial Accents:** Cobalt Blue (`#1D4ED8`), Mustard Yellow (`#F4B41A`), Emerald Green (`#047857`), and Blush Pink (`#F7C5CC`) distinguish art categories, artist portrait frames, and decorative geometric accents.

```yaml
colors:
  coral-orange: "#FF5A36"
  on-coral-orange: "#1D1B16"
  cobalt-blue: "#1D4ED8"
  on-cobalt-blue: "#FFFFFF"
  mustard-yellow: "#F4B41A"
  on-mustard-yellow: "#1D1B16"
  emerald-green: "#047857"
  on-emerald-green: "#FFFFFF"
  blush-pink: "#F7C5CC"
  on-blush-pink: "#1D1B16"
  light:
    primary: "#B52603"
    on-primary: "#FFFFFF"
    primary-container: "#FF5A36"
    on-primary-container: "#1D1B16"
    secondary: "#1D4ED8"
    on-secondary: "#FFFFFF"
    secondary-container: "#DBEAFE"
    on-secondary-container: "#1E3A8A"
    tertiary: "#047857"
    on-tertiary: "#FFFFFF"
    tertiary-container: "#D1FAE5"
    on-tertiary-container: "#064E3B"
    error: "#BA1A1A"
    on-error: "#FFFFFF"
    error-container: "#FFDAD6"
    on-error-container: "#93000A"
    background: "#FFF9F0"
    on-background: "#1D1B16"
    surface: "#FFF9F0"
    surface-dim: "#DFD9D1"
    surface-bright: "#FFF9F0"
    surface-container-lowest: "#FFFFFF"
    surface-container-low: "#F9F3EA"
    surface-container: "#F3EDE4"
    surface-container-high: "#EDE7DF"
    surface-container-highest: "#E7E2D9"
    on-surface: "#1D1B16"
    surface-variant: "#F7C5CC"
    on-surface-variant: "#494640"
    outline: "#7A776F"
    outline-variant: "#CBC6BD"
    inverse-surface: "#1D1B16"
    inverse-on-surface: "#FFF9F0"
    inverse-primary: "#FFB4A3"
  dark:
    primary: "#FFB4A3"
    on-primary: "#630F00"
    primary-container: "#FF5A36"
    on-primary-container: "#1D1B16"
    secondary: "#93C5FD"
    on-secondary: "#1E3A8A"
    secondary-container: "#1D4ED8"
    on-secondary-container: "#FFFFFF"
    tertiary: "#6EE7B7"
    on-tertiary: "#064E3B"
    tertiary-container: "#047857"
    on-tertiary-container: "#FFFFFF"
    error: "#FFB4AB"
    on-error: "#690005"
    error-container: "#93000A"
    on-error-container: "#FFDAD6"
    background: "#15130E"
    on-background: "#E7E2D9"
    surface: "#15130E"
    surface-dim: "#15130E"
    surface-bright: "#3B3933"
    surface-container-lowest: "#100E09"
    surface-container-low: "#1D1B16"
    surface-container: "#211F1A"
    surface-container-high: "#2C2A24"
    surface-container-highest: "#37352F"
    on-surface: "#E7E2D9"
    surface-variant: "#494640"
    on-surface-variant: "#CBC6BD"
    outline: "#949089"
    outline-variant: "#494640"
    inverse-surface: "#FFF9F0"
    inverse-on-surface: "#1D1B16"
    inverse-primary: "#B52603"
```

## Typography

ARTVISTA uses **Faustina**, a refined Scotch-style serif, for oversized editorial headlines, exhibition titles, and artwork names. **Poppins** provides clean geometric clarity for navigation, descriptions, and actions. **Spline Sans Mono** handles catalog numbers, dimensions, and PKR pricing with crisp tabular alignment.

```yaml
typography:
  display-xl:
    fontFamily: "Faustina"
    fontSize: 72px
    fontWeight: 600
    lineHeight: 76px
    letterSpacing: -1.5px
  display-xl-mobile:
    fontFamily: "Faustina"
    fontSize: 32px
    fontWeight: 600
    lineHeight: 38px
    letterSpacing: -0.5px
  display-lg:
    fontFamily: "Faustina"
    fontSize: 56px
    fontWeight: 600
    lineHeight: 62px
    letterSpacing: -1px
  display-lg-mobile:
    fontFamily: "Faustina"
    fontSize: 30px
    fontWeight: 600
    lineHeight: 36px
    letterSpacing: -0.5px
  headline-lg:
    fontFamily: "Faustina"
    fontSize: 40px
    fontWeight: 500
    lineHeight: 46px
    letterSpacing: -0.5px
  headline-lg-mobile:
    fontFamily: "Faustina"
    fontSize: 28px
    fontWeight: 500
    lineHeight: 34px
    letterSpacing: -0.25px
  headline-md:
    fontFamily: "Faustina"
    fontSize: 28px
    fontWeight: 500
    lineHeight: 34px
    letterSpacing: -0.2px
  headline-sm:
    fontFamily: "Faustina"
    fontSize: 22px
    fontWeight: 500
    lineHeight: 28px
    letterSpacing: 0px
  title-lg:
    fontFamily: "Poppins"
    fontSize: 18px
    fontWeight: 600
    lineHeight: 26px
    letterSpacing: 0px
  title-md:
    fontFamily: "Poppins"
    fontSize: 16px
    fontWeight: 500
    lineHeight: 24px
    letterSpacing: 0px
  body-lg:
    fontFamily: "Poppins"
    fontSize: 17px
    fontWeight: 400
    lineHeight: 28px
    letterSpacing: 0px
  body-md:
    fontFamily: "Poppins"
    fontSize: 15px
    fontWeight: 400
    lineHeight: 24px
    letterSpacing: 0px
  body-sm:
    fontFamily: "Poppins"
    fontSize: 13px
    fontWeight: 400
    lineHeight: 20px
    letterSpacing: 0.1px
  label-lg:
    fontFamily: "Poppins"
    fontSize: 14px
    fontWeight: 600
    lineHeight: 20px
    letterSpacing: 0.2px
  label-md:
    fontFamily: "Poppins"
    fontSize: 12px
    fontWeight: 500
    lineHeight: 16px
    letterSpacing: 0.4px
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
    letterSpacing: 0.5px
```

## Layout & Spacing

The desktop layout uses a generous 12-column editorial grid bounded at `1360px` max width with `32px` column gutters and `48px` page margins. Asymmetric splits (7/5 or 5/7) create gallery-like visual rhythm, while generous `80px`–`96px` vertical section spacing ensures every artwork has room to breathe.

```yaml
spacing:
  gutter-xs: 4px
  gutter-sm: 8px
  gutter-md: 16px
  gutter-lg: 24px
  gutter-xl: 32px
  section: 80px
  page-margin: 48px
```

## Elevation & Depth

Hierarchy relies on tonal paper shifts (`surface` to `surface-container-low` and `surface-container`), crisp 1px architectural rules (`outline-variant`), and museum-style mat framing around artwork rather than generic drop shadows. Framed paintings may use a subtle, warm-tinted ambient shadow to suggest physical canvas depth on a gallery wall.

## Shapes

The shape language balances architectural precision with organic gallery warmth: sharp or subtly softened corners (`2px`–`4px`) for artwork frames and editorial blocks, `8px` for interactive cards, and `9999px` pill radii for primary editorial buttons and category tags.

```yaml
rounded:
  none: 0px
  sm: 4px
  DEFAULT: 8px
  md: 12px
  lg: 20px
  xl: 28px
  full: 9999px
```

## Motion & Micro-interaction

Interactions feel deliberate and tactile—like turning heavy exhibition catalog pages. Hover states on artwork cards gently scale the inner canvas (`scale-[1.02]`) while keeping the frame steady, and buttons respond with crisp color shifts.

```yaml
motion:
  state-change:
    duration: 150ms
    delay: 0ms
    timingFunction: ease-out
  surface-enter:
    duration: 300ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
  artwork-hover:
    duration: 400ms
    delay: 0ms
    timingFunction: cubic-bezier(0.22, 1, 0.36, 1)
```

## Voice & Content Strategy

- **Tone of voice:** Cultured, warm, and inviting—like a knowledgeable gallery curator speaking to a collector. Avoid generic ecommerce urgency ("Buy Now!", "Limited Time!").
- **Capitalisation:** Title Case for primary navigation, exhibition headings, and artwork titles; sentence case for editorial subtitles and artist biographies.
- **Currency & Pricing:** All artwork prices are formatted in Pakistani Rupees (`PKR 48,000`, `PKR 125,000`) using `tabular-nums` in `Spline Sans Mono`.
- **Action labels:** Verb-led, inviting labels such as "Explore Art", "Meet Artists", "Upload Artwork", and "View Piece".

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Typography** → `@components/typography.html` — `typography-display`, `typography-body`, `typography-label`
