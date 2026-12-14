---
name: "BESAN WATER Design System"
description: "Clean, water-inspired mobile design system for BESAN WATER field maintenance and customer management in Arabic RTL and English LTR, with full Light and Dark modes."
---

## Overview

BESAN WATER is a professional Android field-service and business management application for water filter maintenance technicians and service businesses. The visual language balances **Corporate / Modern** clarity with **Clean Water & Technology** precision: crisp white and soft ice-blue surfaces in Light Mode, deep navy nocturnal surfaces in Dark Mode, clear typographic hierarchy for Arabic RTL, and high-contrast status indicators built for one-handed outdoor and indoor field use.

- **Target Audience:** Water filter maintenance technicians, field supervisors, and small-to-medium water purification service owners.
- **Core Principles:** Instant scannability, zero decorative clutter, one-handed bottom navigation, and equal polish across Light and Dark modes.
- **Directionality & Localization:** Primary layout is Arabic Right-to-Left (`dir="rtl"`), designed cleanly so switching to English Left-to-Right (`dir="ltr"`) preserves alignment and spacing. Currency is Egyptian Pounds (`EGP` / `ج.م`).

## Colors

The palette draws from deep ocean navy, clear filtration blue, and pure water cyan. Brand anchor colors are preserved at the top level, while adaptive surface, text, and interactive roles are defined separately under `light:` and `dark:` so Dark Mode uses deep navy surfaces rather than pure black or inverted light values.

- **Deep Navy (`#102A43`):** Brand anchor for authority, splash/brand moments, and high-contrast light-mode ink.
- **Ocean Blue (`#1677D2`):** Primary brand action color, active navigation indicators, and key interactive highlights.
- **Water Cyan (`#20B8D5`):** Secondary water-tech accent for freshness, filtration stages, and subtle visual highlights.
- **Semantic Status:** Green (`success`) for completed visits and active filters, amber (`warning`) for upcoming or due maintenance, and red (`error`) for overdue maintenance or outstanding balances.

```yaml
colors:
  deep-navy: "#102A43"
  ocean-blue: "#1677D2"
  water-cyan: "#20B8D5"
  light:
    primary: "#0E64B8"
    on-primary: "#FFFFFF"
    primary-container: "#DCEBFB"
    on-primary-container: "#083A6E"
    secondary: "#00738A"
    on-secondary: "#FFFFFF"
    secondary-container: "#D6F4FA"
    on-secondary-container: "#004654"
    background: "#F4F8FC"
    on-background: "#102A43"
    surface: "#FFFFFF"
    on-surface: "#102A43"
    surface-container-low: "#EEF4FA"
    surface-container: "#E4EEF7"
    surface-container-high: "#DAE7F3"
    on-surface-variant: "#486581"
    outline: "#627D98"
    outline-variant: "#D9E2EC"
    success: "#0E7C47"
    on-success: "#FFFFFF"
    success-container: "#DCFCE7"
    on-success-container: "#065F46"
    warning: "#B45309"
    on-warning: "#FFFFFF"
    warning-container: "#FEF3C7"
    on-warning-container: "#92400E"
    error: "#BA1A1A"
    on-error: "#FFFFFF"
    error-container: "#FEE2E2"
    on-error-container: "#991B1B"
  dark:
    primary: "#63B3ED"
    on-primary: "#00284D"
    primary-container: "#164E87"
    on-primary-container: "#E0F2FE"
    secondary: "#20B8D5"
    on-secondary: "#002B36"
    secondary-container: "#0D3B4C"
    on-secondary-container: "#A5F3FC"
    background: "#0B1220"
    on-background: "#F0F4F8"
    surface: "#151F30"
    on-surface: "#F0F4F8"
    surface-container-low: "#101928"
    surface-container: "#1B283D"
    surface-container-high: "#23334D"
    on-surface-variant: "#9FB3C8"
    outline: "#829AB1"
    outline-variant: "#273852"
    success: "#34D399"
    on-success: "#022C22"
    success-container: "#064E3B"
    on-success-container: "#A7F3D0"
    warning: "#FBBF24"
    on-warning: "#451A03"
    warning-container: "#451A03"
    on-warning-container: "#FDE68A"
    error: "#F87171"
    on-error: "#450A0A"
    error-container: "#7F1D1D"
    on-error-container: "#FECACA"
```

## Typography

BESAN WATER pairs **Cairo** for headlines, screen titles, and prominent numeric KPIs with **IBM Plex Sans Arabic** for body copy, form labels, and navigation items. Both are hosted on Google Fonts with full Arabic and Latin glyph coverage. All numeric figures, currency amounts (`ج.م` / `EGP`), and dates use `tabular-nums` for vertical alignment.

```yaml
typography:
  display-lg:
    fontFamily: "Cairo"
    fontSize: 36px
    fontWeight: 700
    lineHeight: 44px
    letterSpacing: 0px
  display-lg-mobile:
    fontFamily: "Cairo"
    fontSize: 28px
    fontWeight: 700
    lineHeight: 36px
    letterSpacing: 0px
  headline-lg:
    fontFamily: "Cairo"
    fontSize: 24px
    fontWeight: 700
    lineHeight: 32px
    letterSpacing: 0px
  headline-md:
    fontFamily: "Cairo"
    fontSize: 20px
    fontWeight: 700
    lineHeight: 28px
    letterSpacing: 0px
  headline-sm:
    fontFamily: "Cairo"
    fontSize: 18px
    fontWeight: 700
    lineHeight: 26px
    letterSpacing: 0px
  title-lg:
    fontFamily: "Cairo"
    fontSize: 16px
    fontWeight: 600
    lineHeight: 24px
    letterSpacing: 0px
  title-md:
    fontFamily: "IBM Plex Sans Arabic"
    fontSize: 15px
    fontWeight: 600
    lineHeight: 22px
    letterSpacing: 0px
  title-sm:
    fontFamily: "IBM Plex Sans Arabic"
    fontSize: 14px
    fontWeight: 600
    lineHeight: 20px
    letterSpacing: 0px
  body-lg:
    fontFamily: "IBM Plex Sans Arabic"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 24px
    letterSpacing: 0px
  body-md:
    fontFamily: "IBM Plex Sans Arabic"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 22px
    letterSpacing: 0px
  body-sm:
    fontFamily: "IBM Plex Sans Arabic"
    fontSize: 12px
    fontWeight: 400
    lineHeight: 18px
    letterSpacing: 0px
  label-lg:
    fontFamily: "IBM Plex Sans Arabic"
    fontSize: 14px
    fontWeight: 600
    lineHeight: 20px
    letterSpacing: 0px
  label-md:
    fontFamily: "IBM Plex Sans Arabic"
    fontSize: 12px
    fontWeight: 600
    lineHeight: 16px
    letterSpacing: 0px
  label-sm:
    fontFamily: "IBM Plex Sans Arabic"
    fontSize: 11px
    fontWeight: 500
    lineHeight: 16px
    letterSpacing: 0px
```

## Layout & Spacing

Designed mobile-first for Android viewports (`390px` baseline width) using a fluid single-column and 2-column grid model with `16px` horizontal page margins and a strict `4px` / `8px` spacing scale. Bottom navigation occupies a fixed `72px` height at the bottom edge with safe-area padding, and scrollable content carries matching bottom clearance so no card is ever obscured.

```yaml
spacing:
  gutter-xs: 4px
  gutter-sm: 8px
  gutter-md: 12px
  gutter-lg: 16px
  gutter-xl: 24px
  section: 24px
  page-margin: 16px
```

## Elevation & Depth

Hierarchy relies on tonal surface stepping paired with subtle hairline borders (`outline-variant`) rather than heavy drop shadows. In Light Mode, pure white cards (`surface`) rest cleanly over the soft `#F4F8FC` ice-blue `background`, using a 1px `outline-variant` border and a very light ambient shadow on primary KPIs and floating bars. In Dark Mode, `#151F30` cards step up from the `#0B1220` deep navy canvas with crisp `#273852` hairline borders and zero neon glow.

## Shapes

Modern, approachable Android Material 3-inspired geometry: `16px` (`lg`) for primary cards and panels, `12px` (`md`) for buttons, input fields, and quick-action tiles, `8px` (`DEFAULT`) for nested containers and list badges, and `9999px` (`full`) for status pills, avatars, and active navigation indicators.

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

Motion is crisp, purposeful, and understated. Interactive press states and tab switches respond immediately (`120ms`), while screen transitions and modal sheets decelerate smoothly (`240ms`). No decorative looping animations except for the subtle splash loading indicator.

```yaml
motion:
  state-change:
    duration: 120ms
    delay: 0ms
    timingFunction: ease-out
  surface-enter:
    duration: 240ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
  surface-exit:
    duration: 160ms
    delay: 0ms
    timingFunction: cubic-bezier(0.3, 0, 1, 1)
```

## Voice & Content Strategy

- **Tone of Voice:** Warm, professional, trustworthy, and practical. Speaks to field technicians and business owners in natural, modern Arabic (never literal machine translations).
- **Terminology:** Consistently use `العملاء` (Customers), `الأجهزة` (Devices), `الزيارات` (Visits), `التقارير` (Reports), `المزيد` (More), `الصيانة القادمة` (Upcoming Maintenance), and `ج.م` (EGP).
- **Action Labels:** Clear Arabic verb phrases (`تسجيل زيارة`, `إضافة عميل`, `تسجيل الدخول باستخدام Google`).
- **Numbers & Dates:** Use standard Western/Arabic numerals (`1,240 ج.م` or `14 ديسمبر`) with `tabular-nums` for clean alignment in financial and schedule cards.

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Badge** → `@components/badge.html` — `badge-numeric`, `badge-dot`
- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Input Field** → `@components/input-field.html` — `input-field-text`, `input-field-icon`
- **Tabs** → `@components/tabs.html` — `tabs-horizontal`, `tabs-with-icon`
- **Typography** → `@components/typography.html` — `typography-display`, `typography-body`, `typography-label`
