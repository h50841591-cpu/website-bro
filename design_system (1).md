---
name: "გეზი — Gezi Design System"
description: "Warm, scholarly, tactile design system for an AI-powered Georgian university entrance exam preparation app."
---

## Overview

**გეზი (Gezi)** is an AI-powered educational companion for 10th, 11th, and 12th-grade Georgian students preparing for the Unified National Exams (ეროვნული გამოცდები). The visual language is **Terracotta Studio**: warm parchment surfaces, grounded terracotta primary actions, and scholarly teal accents that feel encouraging, focused, and calm rather than clinical or gamified-loud.

The interface uses **Soft Tactile** geometry (16px cards, 12px interactive controls, 1px hairline borders) with **Airy & Calm** density so students can focus on one decision at a time—choosing their future profession, university, and faculty, then immediately seeing the exact subjects and AI study plan tailored to them.

## Colors

The palette pairs a rich terracotta primary (`#932C17` / `#B4432C`) with a scholarly teal secondary (`#176967` / `#1F6E6C`) over warm ivory surfaces (`#FFF8F6` and `#FFFFFF` elevated cards). Semantic roles adapt cleanly across light and dark modes while preserving WCAG AA contrast.

- **Primary (Terracotta):** Drives primary calls to action, active step indicators, and selected goal states.
- **Secondary (Scholarly Teal):** Highlights AI insights, required subject badges, and progress indicators.
- **Surfaces:** Warm cream canvas (`surface`) with crisp white elevated cards (`surface-container-lowest`) and subtle blush-tinted containers (`surface-container-low`).

```yaml
colors:
  brand-terracotta: "#B4432C"
  brand-teal: "#1F6E6C"
  success: "#176967"
  warning: "#B45309"
  light:
    primary: "#932C17"
    on-primary: "#FFFFFF"
    primary-container: "#B4432C"
    on-primary-container: "#FFE2DC"
    secondary: "#176967"
    on-secondary: "#FFFFFF"
    secondary-container: "#A6F0EC"
    on-secondary-container: "#206F6D"
    tertiary: "#005869"
    on-tertiary: "#FFFFFF"
    tertiary-container: "#007288"
    on-tertiary-container: "#C1EFFF"
    error: "#BA1A1A"
    on-error: "#FFFFFF"
    error-container: "#FFDAD6"
    on-error-container: "#93000A"
    background: "#FFF8F6"
    on-background: "#241916"
    surface: "#FFF8F6"
    surface-dim: "#EBD5D1"
    surface-bright: "#FFF8F6"
    surface-container-lowest: "#FFFFFF"
    surface-container-low: "#FFF0EE"
    surface-container: "#FFE9E5"
    surface-container-high: "#FAE3DF"
    surface-container-highest: "#F4DED9"
    on-surface: "#241916"
    surface-variant: "#FCDBD5"
    on-surface-variant: "#58423D"
    outline: "#8B716C"
    outline-variant: "#DFC0B9"
    inverse-surface: "#3B2D2B"
    inverse-on-surface: "#FFEDE9"
    inverse-primary: "#FFB4A4"
  dark:
    primary: "#FFB4A4"
    on-primary: "#640D00"
    primary-container: "#B4432C"
    on-primary-container: "#FFE2DC"
    secondary: "#8BD3D0"
    on-secondary: "#003736"
    secondary-container: "#005D5B"
    on-secondary-container: "#8AD3D0"
    tertiary: "#80D2EB"
    on-tertiary: "#003641"
    tertiary-container: "#007288"
    on-tertiary-container: "#C1EFFF"
    error: "#FFB4AB"
    on-error: "#690005"
    error-container: "#93000A"
    on-error-container: "#FFDAD6"
    background: "#1B110E"
    on-background: "#F4DED9"
    surface: "#1B110E"
    surface-dim: "#1B110E"
    surface-bright: "#443633"
    surface-container-lowest: "#160C09"
    surface-container-low: "#241916"
    surface-container: "#291D1A"
    surface-container-high: "#342724"
    surface-container-highest: "#3F322F"
    on-surface: "#F4DED9"
    surface-variant: "#58423D"
    on-surface-variant: "#DFC0B9"
    outline: "#A68A85"
    outline-variant: "#58423D"
    inverse-surface: "#F4DED9"
    inverse-on-surface: "#3B2D2B"
    inverse-primary: "#A73923"
```

## Typography

Headlines pair **Mulish** (for Latin and crisp numerals) with **Noto Sans Georgian** for Georgian script legibility, while body copy pairs **Instrument Sans** with **Noto Sans Georgian**. Monospace metrics and test codes use **Source Code Pro**. Every screen must load `Mulish`, `Instrument Sans`, `Noto Sans Georgian`, and `Source Code Pro` from Google Fonts.

```yaml
typography:
  display-lg:
    fontFamily: "Mulish"
    fontSize: 40px
    fontWeight: 700
    lineHeight: 48px
    letterSpacing: -0.5px
  display-lg-mobile:
    fontFamily: "Mulish"
    fontSize: 28px
    fontWeight: 700
    lineHeight: 36px
    letterSpacing: -0.25px
  headline-lg:
    fontFamily: "Mulish"
    fontSize: 28px
    fontWeight: 700
    lineHeight: 36px
    letterSpacing: -0.25px
  headline-lg-mobile:
    fontFamily: "Mulish"
    fontSize: 22px
    fontWeight: 700
    lineHeight: 28px
    letterSpacing: 0px
  headline-md:
    fontFamily: "Mulish"
    fontSize: 20px
    fontWeight: 700
    lineHeight: 28px
    letterSpacing: 0px
  title-lg:
    fontFamily: "Mulish"
    fontSize: 18px
    fontWeight: 600
    lineHeight: 26px
    letterSpacing: 0px
  title-md:
    fontFamily: "Instrument Sans"
    fontSize: 16px
    fontWeight: 600
    lineHeight: 24px
    letterSpacing: 0px
  body-lg:
    fontFamily: "Instrument Sans"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 24px
    letterSpacing: 0px
  body-md:
    fontFamily: "Instrument Sans"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 22px
    letterSpacing: 0px
  label-lg:
    fontFamily: "Instrument Sans"
    fontSize: 14px
    fontWeight: 600
    lineHeight: 20px
    letterSpacing: 0px
  label-md:
    fontFamily: "Instrument Sans"
    fontSize: 12px
    fontWeight: 600
    lineHeight: 16px
    letterSpacing: 0.25px
  label-sm:
    fontFamily: "Instrument Sans"
    fontSize: 11px
    fontWeight: 600
    lineHeight: 16px
    letterSpacing: 0.25px
  mono-md:
    fontFamily: "Source Code Pro"
    fontSize: 13px
    fontWeight: 500
    lineHeight: 18px
    letterSpacing: 0px
```

## Layout & Spacing

Desktop uses a **Fixed-Max-Width Grid** (`max-w-6xl`, 12 columns, 24px gutters) with a **Guided Split Flow**: goal selection controls on the left (7 columns) and a live AI preview panel on the right (5 columns). Mobile (`390px`) collapses into a single-column **Fluid Grid** with 16px page margins and a sticky bottom summary/action dock. All spacing follows a 4px/8px base rhythm.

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

Depth is conveyed through **Tonal Layers** and **Low-Contrast Hairline Outlines** (`1px` `outline-variant`) rather than heavy drop shadows. Primary cards sit on `surface-container-lowest` (`#FFFFFF`) over a warm `surface` (`#FFF8F6`) canvas; nested interactive options use `surface-container-low` (`#FFF0EE`) when unselected and crisp `primary` border + tinted container when active. Avoid glassmorphism (`backdrop-blur`) and heavy shadows.

## Shapes

**Soft Tactile** corner radii balance approachable warmth with clean academic structure. Cards use `16px` (`md`), buttons and input controls use `12px` (`DEFAULT`), chips and badges use `9999px` (`full`), and nested inner cards step down proportionally (`12px` inside `16px` containers).

```yaml
rounded:
  sm: 6px
  DEFAULT: 12px
  md: 16px
  lg: 20px
  xl: 24px
  full: 9999px
```

## Motion & Micro-interaction

Motion is crisp and understated: state transitions (chip selection, radio cards, hover states) settle in `120ms`, while new AI preview panels and step expansions decelerate smoothly over `240ms`. Nothing loops or pulses decoratively.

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
    duration: 150ms
    delay: 0ms
    timingFunction: cubic-bezier(0.3, 0, 1, 1)
```

## Voice & Content Strategy

- **Language:** Natural, clear, modern Georgian (`ქართული`) tailored to 10th–12th grade students.
- **Tone:** Encouraging, direct, and mentor-like — never bureaucratic or overly formal.
- **Terminology:** Use consistent terms across all screens: *პროფესია* (Profession), *უნივერსიტეტი* (University), *ფაკულტეტი* (Faculty), *საჭირო საგნები* (Required Subjects), *სასწავლო გეგმა* (Study Plan).
- **Actions:** Verb-first labels naming the outcome (e.g., *სასწავლო გეგმის შექმნა*, *ცოდნის შემოწმება*), never generic *გაგრძელება* or *OK* alone.
- **Numbers:** Tabular numerals (`tabular-nums`) for percentages, exam scores, and weekly study hours.

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Chip** → `@components/chip.html` — `chip-action`, `chip-input`, `chip-with-icon`
- **Input Field** → `@components/input-field.html` — `input-field-text`, `input-field-icon`
- **Typography** → `@components/typography.html` — `typography-display`, `typography-body`, `typography-label`
