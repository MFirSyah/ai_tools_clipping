---
name: "Islamic AI Clipping Studio"
description: "Cinematic dark-mode desktop production studio combining AI lecture analysis, precision 9:16 video editing, and verified Islamic reference publishing."
---

## Overview

**Islamic AI Clipping Studio** is a local-first Windows desktop production application designed for Islamic content creators, da'wah video editors, and educational producers. The interface merges the precision of a non-linear video editor, the intelligence of an AI content analyzer, and the editorial authority of an Islamic publishing suite.

The visual direction is **Cinematic Technical Editorial**: deep forest-charcoal surfaces (`#101714` to `#202E27`), disciplined emerald accents (`#237A59`), and restrained muted gold (`#C3A66B`) reserved strictly for verified Islamic references, active timeline playheads, and key selection states.

### Do's and Don'ts
- **Do** preserve high information density with crisp 1px borders (`#2B3A32`) and tonal surface stepping rather than heavy drop shadows.
- **Do** use Bahasa Indonesia across all UI labels, navigation, tooltips, and status indicators, with proper `dir="rtl"` and `Amiri` typography for Arabic Quran/Hadith previews.
- **Do** reserve muted gold (`#C3A66B`) for subtle highlights, selected Dalil/Quran/Hadith cards, and active editorial markers.
- **Don't** use generic SaaS light-mode cards, rainbow gradients, neon glows, excessive gold, or decorative Islamic geometric patterns/crescents.
- **Don't** fabricate Quranic verses, Hadith text, narrators, or reference numbers; always use clearly marked verified-database placeholder entries when demonstrating Dalil data.

## Colors

The palette is built on deep, low-glare forest-charcoal neutrals that reduce eye fatigue during long editing sessions, paired with emerald primary actions and muted gold editorial highlights.

- **Backgrounds & Surfaces:** Step outward from `#101714` (`surface`) to `#151F1B` (`surface-low`), `#1B2721` (`surface-container`), and `#202E27` (`surface-elevated`).
- **Primary & Secondary Emerald:** `#237A59` (`primary`) drives primary CTAs and active states; `#164E3A` (`secondary`) supports subtle active navigation pills and secondary badges.
- **Muted Gold:** `#C3A66B` (`gold`) marks verified Dalil indicators, selected reference frames, and subtle timeline accents.

```yaml
colors:
  surface: "#101714"
  surface-low: "#151F1B"
  surface-container: "#1B2721"
  surface-elevated: "#202E27"
  on-surface: "#F1F5F2"
  on-surface-muted: "#9AA9A1"
  border: "#2B3A32"
  border-strong: "#3F4943"
  primary: "#237A59"
  on-primary: "#F1F5F2"
  primary-hover: "#318563"
  secondary: "#164E3A"
  on-secondary: "#F1F5F2"
  gold: "#C3A66B"
  on-gold: "#101714"
  gold-subtle: "#261A00"
  on-gold-subtle: "#E2C385"
  success: "#237A59"
  on-success: "#F1F5F2"
  warning: "#C3A66B"
  on-warning: "#101714"
  error: "#93000A"
  on-error: "#FFDAD6"
  error-text: "#FF897D"
  info: "#18503C"
  on-info: "#B6EFD3"
```

## Typography

A three-family system balances technical precision with editorial reverence:
- **Inter** (`headline`, `body`, `label`) delivers crisp legibility at dense desktop sizes (11px–28px).
- **Source Code Pro** (`mono`) formats timecodes (`00:14:32:08`), FPS, bitrates, and system metrics with `tabular-nums`.
- **Amiri** (`arabic`) renders Quranic verses and Hadith matan with traditional Naskh proportions and `dir="rtl"`.

```yaml
typography:
  display-lg:
    fontFamily: "Inter"
    fontSize: 24px
    fontWeight: 600
    lineHeight: 32px
    letterSpacing: -0.4px
  headline-lg:
    fontFamily: "Inter"
    fontSize: 20px
    fontWeight: 600
    lineHeight: 28px
    letterSpacing: -0.25px
  headline-md:
    fontFamily: "Inter"
    fontSize: 16px
    fontWeight: 600
    lineHeight: 24px
    letterSpacing: -0.1px
  title-md:
    fontFamily: "Inter"
    fontSize: 14px
    fontWeight: 600
    lineHeight: 20px
    letterSpacing: 0px
  body-md:
    fontFamily: "Inter"
    fontSize: 13px
    fontWeight: 400
    lineHeight: 20px
    letterSpacing: 0px
  body-sm:
    fontFamily: "Inter"
    fontSize: 12px
    fontWeight: 400
    lineHeight: 18px
    letterSpacing: 0px
  label-lg:
    fontFamily: "Inter"
    fontSize: 13px
    fontWeight: 500
    lineHeight: 18px
    letterSpacing: 0px
  label-md:
    fontFamily: "Inter"
    fontSize: 12px
    fontWeight: 500
    lineHeight: 16px
    letterSpacing: 0.1px
  label-sm:
    fontFamily: "Inter"
    fontSize: 11px
    fontWeight: 500
    lineHeight: 14px
    letterSpacing: 0.2px
  mono-sm:
    fontFamily: "Source Code Pro"
    fontSize: 11px
    fontWeight: 500
    lineHeight: 16px
    letterSpacing: 0px
  arabic-lg:
    fontFamily: "Amiri"
    fontSize: 26px
    fontWeight: 700
    lineHeight: 46px
    letterSpacing: 0px
  arabic-md:
    fontFamily: "Amiri"
    fontSize: 20px
    fontWeight: 400
    lineHeight: 36px
    letterSpacing: 0px
```

## Layout & Spacing

Designed natively for **1440 × 900** Windows desktop viewports with a persistent `240px` left navigation rail, a `52px` top context bar, and a fluid main workspace (`gap-4` / `16px` grid gutters, `12px` compact panel padding).

```yaml
spacing:
  xs: 4px
  sm: 8px
  md: 12px
  lg: 16px
  xl: 24px
  2xl: 32px
```

## Elevation & Depth

Hierarchy relies on **tonal surface stepping** (`surface` → `surface-low` → `surface-container` → `surface-elevated`) combined with crisp `1px` structural borders (`#2B3A32`). Avoid heavy drop shadows; reserve subtle elevation shadows only for floating modal dialogs and dropdown menus.

## Shapes

Subtle, utilitarian corner radii keep the workspace feeling like a precision desktop tool rather than a consumer mobile app.

```yaml
rounded:
  sm: 4px
  DEFAULT: 6px
  md: 8px
  lg: 10px
  xl: 12px
  full: 9999px
```

## Motion & Micro-interaction

Transitions are immediate and restrained (`100ms`–`150ms`), using `ease-out` for hover/selection feedback and timeline scrubbing without distracting bounce or looping animations.

```yaml
motion:
  state-change:
    duration: 100ms
    delay: 0ms
    timingFunction: ease-out
  panel-enter:
    duration: 180ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
```

## Voice & Content Strategy

All interface copy uses clear, professional **Bahasa Indonesia** tailored to Indonesian da'wah creators and video editors (e.g., *Proyek Baru*, *Kandidat Klip*, *Tinjau Dalil*, *Antrean Render*, *Terverifikasi*). Action buttons use concise verb phrases (*Ekspor Semua Klip*, *Generate Kandidat Klip*, *Setujui Referensi*). Numeric metrics, timestamps, and hardware telemetry use `tabular-nums` monospace formatting.

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Badge** → `@components/badge.html` — `badge-numeric`, `badge-dot`
- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Input Field** → `@components/input-field.html` — `input-field-text`, `input-field-icon`
- **Tabs** → `@components/tabs.html` — `tabs-horizontal`, `tabs-with-icon`
