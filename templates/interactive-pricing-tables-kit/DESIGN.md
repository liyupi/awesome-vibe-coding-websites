---
name: "Interactive Pricing Tables Kit"
rounded: "full"
colors:
  porcelain_paper: "#F8FAFC"
  deep_ink: "#0B1120"
  slate_text: "#0F172A"
  emerald_trust: "#059669"
  warm_gold: "#D97706"
typography:
  display: { family: "Plus Jakarta Sans", weights: [600, 700] }
  body: { family: "Inter", weights: [400, 500, 600] }
  mono: { family: "JetBrains Mono", weights: [500, 600] }
spacing: "32px section separation between patterns, 28px tier card internal padding, clean single-row toolbar."
radius: "18px pricing cards, 10px CTA buttons, 999px billing toggle."
---

# Interactive Pricing Tables Kit — Design System

## Overview
Build an immediately usable **8-Pattern Interactive SaaS Pricing Component Gallery** for '[BRAND_NAME]' (Pro tier anchored at '[PRO_PRICE]' with '[ANNUAL_DISCOUNT]' badge). Top studio bar lets users switch patterns via crisp tabs (`All 8 / 3-Tier Classic / Usage Slider / Dark Flagship / Add-on Builder / Comparison Matrix / Credit Packs / Indie Split / Enterprise Split`), toggle Light/Dark mode, switch currency (`USD $ / EUR € / GBP £`), and toggle Monthly vs Annual with **animated rolling odometer digits** across every pricing pattern. All 8 patterns are fully interactive (draggable seat/API-call sliders updating totals in real time, selectable add-on checkboxes, expandable feature category rows, interactive plan selection state) and each includes an `Inspect & Copy TSX` drawer with clean React/Tailwind source and AI prompt.

- Audience: SaaS founders, indie makers, and growth engineers optimizing checkout conversion.
- Tone: High-trust conversion clarity: crisp hierarchy, zero gimmicks, unmistakable visual emphasis on the recommended plan.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Porcelain Paper** `#F8FAFC` — Light mode gallery background
- **Deep Ink** `#0B1120` — Dark mode background and high-contrast featured tier
- **Slate Text** `#0F172A` — Primary price numerals and plan headings
- **Emerald Trust** `#059669` — Recommended plan border, checkmarks, and savings badge
- **Warm Gold** `#D97706` — Enterprise & lifetime highlight accent

## Typography
- **Display** — Plus Jakarta Sans (OFL), weights 600/700. Self-host the font files.
- **Body** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **Mono** — JetBrains Mono (OFL), weights 500/600. Self-host the font files.

## Layout
- Spacing system: 32px section separation between patterns, 28px tier card internal padding, clean single-row toolbar.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: Pure crisp vector icons, checkmarks, subtle radial spotlight behind featured tiers; zero external images.

## Shapes
- Border radius: 18px pricing cards, 10px CTA buttons, 999px billing toggle. (token: `full`)

## Components
- Interactive Pricing Control Header (Sticky compact studio header)
- 8 Playable Pricing Pattern Showcases (Centered 1280px stacked showcase frames)
- Code & Prompt Copy Modal (Centered modal)

## Do's and Don'ts
- Don't: Never include external CDN links (no unpkg, jsdelivr, cdnjs, or Google Fonts URLs) even inside display-only code snippets.
- Don't: Never use real company, OS, or commercial hardware brand names or calendar years.
- Don't: Never emit <a href='./'> or broken relative routes; keep every interactive state self-contained.
- Don't: No fake scarcity timers or cluttered badge overload; keep conversion hierarchy dignified and razor-sharp.

## Motion
- Spring-animated pill indicator on Monthly/Annual toggle
- Smooth vertical rolling digits on currency and billing-cycle changes

## Imagery
Pure crisp vector icons, checkmarks, subtle radial spotlight behind featured tiers; zero external images.

## Tone
High-trust conversion clarity: crisp hierarchy, zero gimmicks, unmistakable visual emphasis on the recommended plan.

---
— Prompt by VibeFather · https://vibefather.ai/t/interactive-pricing-tables-kit · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
