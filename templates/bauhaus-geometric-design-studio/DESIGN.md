---
name: "Bauhaus Geometric Design Studio"
rounded: "none"
colors:
  drafting_paper: "#F5F2EA"
  architectural_ink: "#111111"
  chalk_surface: "#FAF8F3"
  signal_crimson: "#D62828"
  bauhaus_cobalt: "#1D4ED8"
  cadmium_yellow: "#EAB308"
  graphite_muted: "#4A4945"
  drafting_rule: "#D8D3C7"
typography:
  display: { family: "Jost", weights: [500, 600, 700] }
  body: { family: "DM Sans", weights: [400, 500, 700] }
  mono: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "Strict 8px modular drafting baseline inside a 1440px max-width 12-column exposed architectural grid; 2px solid #111111 section dividers and 1px #D8D3C7 column hairlines; 64px–96px vertical section cadence on desktop, 48px on 390px mobile."
radius: "Strict 0px architectural corners across every button, card, input, modal, badge, and poster canvas — zero border-radius everywhere."
---

# Bauhaus Geometric Design Studio — Design System

## Overview
A living, museum-grade Bauhaus functionalist design studio and kinetic poster foundry website for [BRAND] in [CITY]. Grounded on warm ivory drafting paper (#F5F2EA) and pitch-black (#111111) structural rules with razor-sharp 0px corners and bold geometric blocks of signal crimson (#D62828), cobalt (#1D4ED8), and cadmium yellow (#EAB308). Combines an interactive geometric hero composition, a full browser-based Bauhaus Poster Composer with local 2x high-DPI PNG export, an interactive kinetic typographic specimen plate, a primary color-form philosophy matrix, a filterable studio works archive with inspection drawer, and subtle gesture-gated Web Audio mechanical click feedback with a persistent mute toggle.

- Audience: Design directors, independent graphic designers, architectural curators, creative technologists, and design-system teams commissioning modernist identity systems or studying primary-color grid craft.
- Tone: Architectural, decisive, disciplined, and intellectually lucid—concrete grid measurements, geometric ratios, and workshop precision with zero marketing fluff or calendar years.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Drafting Paper** `#F5F2EA` — Primary warm ivory page canvas background
- **Architectural Ink** `#111111` — Primary pitch black foreground, display headlines, 2px structural borders, and body text
- **Chalk Surface** `#FAF8F3` — Elevated card surface, interactive composer control panel, and specification drawer
- **Signal Crimson** `#D62828` — Primary brand accent, active CTA fill, circle motif, and focal geometric block
- **Bauhaus Cobalt** `#1D4ED8` — Secondary geometric accent, triangle motif, active filter tab, and drafting highlight
- **Cadmium Yellow** `#EAB308` — Tertiary primary-triad accent, square motif, architectural markers, and key metric block
- **Graphite Muted** `#4A4945` — Secondary body copy, coordinate indices, and technical captions (WCAG AA contrast on #F5F2EA)
- **Drafting Rule** `#D8D3C7` — Exposed 1px background grid lines and hairline internal table dividers

## Typography
- **Display** — Jost (OFL), weights 500/600/700. Self-host the font files.
- **Body** — DM Sans (OFL), weights 400/500/700. Self-host the font files.
- **Mono** — JetBrains Mono (OFL), weights 400/500. Self-host the font files.

## Layout
- Spacing system: Strict 8px modular drafting baseline inside a 1440px max-width 12-column exposed architectural grid; 2px solid #111111 section dividers and 1px #D8D3C7 column hairlines; 64px–96px vertical section cadence on desktop, 48px on 390px mobile.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% vector-sharp code-drawn geometric Bauhaus art: interlocking signal crimson circles, cobalt right triangles, cadmium yellow squares, diagonal black structural bars, exposed drafting coordinate ticks, and real-time HTML5 Canvas poster rendering with zero photographs or stock imagery.

## Shapes
- Border radius: Strict 0px architectural corners across every button, card, input, modal, badge, and poster canvas — zero border-radius everywhere. (token: `none`)

## Components
- Structural Grid Header (Full-width 68px bar on #F5F2EA with a 2px solid #111111 bottom border; left brand cell separated by a 1px vertical rule, center navigation links, right utility switches in square 0px bordered buttons. On 390px mobile, collapses nav links into a crisp 0px slide-down menu bar while keeping brand and SFX toggle immediately accessible.)
- Asymmetric Architectural Hero (12-column asymmetric split (7 cols typography ledger / 5 cols interactive geometric stage) divided by a 2px solid #111111 vertical rule on desktop; stacks cleanly with full-width geometric stage visible near the fold on 390px mobile.)
- Interactive Geometric Poster Composer (Exposed 12-column split inside a 2px #111111 framed studio block: 5-column stacked control grid on #FAF8F3 left, 7-column centered 3:4 live canvas display mat on #F5F2EA right; stacks neatly vertically on 390px mobile with full-width canvas.)
- Kinetic Typographic Specimen Lab (Full-width 2px #111111 banded laboratory on #111111 pitch-black or high-contrast #FAF8F3 drafting surface with crisp rule-separated control cells and responsive overflow-safe display stage.)
- Color, Form & Material Philosophy Matrix (Strict 3-column top triad matrix separated by 2px #111111 rules above a 4-column material specification strip; collapses to 1-column stacked architectural plates on 390px mobile.)
- Studio Works Archive & Plate Drawer (Filter bar with 0px square tabs above a 3-column × 2-row exposed-border grid (2px outer frame, 1px inner cell rules); 1-column clean stack on 390px mobile.)

## Do's and Don'ts
- Don't: No calendar years (no 1919, 1925, 2024, 2025, 2026) or copyright year strings anywhere in the rendered site copy or footer.
- Don't: No rounded corners (border-radius > 0px), soft blurred drop shadows, frosted glassmorphism, or pastel/neon gradients anywhere in the interface.
- Don't: No real brand names, historical school trademarks, commercial furniture silhouettes, or competitor names anywhere in code or copy.
- Don't: No external network requests at runtime: no Google Fonts CDN, no analytics, no remote images, no backend form submissions.
- Don't: No source maps in dist/ (build.sourcemap: false) and always set base: './' in vite.config.ts.
- Don't: Never hide sections with opacity: 0 or clip-path waiting for IntersectionObserver; all content must render visibly on initial paint and respect prefers-reduced-motion.
- Don't: Never auto-play Web Audio before a user click or keypress; always provide an immediately accessible Mute/Unmute toggle in the top bar.
- Don't: Zero console errors and zero horizontal overflow on both 1440x900 desktop and 390x844 mobile viewports.

## Motion
- Crisp mechanical transitions (180ms–260ms cubic-bezier(0.2, 0.9, 0.2, 1)) snapping geometric primitives onto grid intersections without soft bounce.
- Hero geometric poster composition animates shapes smoothly between three structural presets (Equilibrium, Diagonal, Modular) on button click with optional subtle pointer parallax.
- Hard-offset 4px solid #111111 tectonic press shift on primary buttons and interactive plate cards (translate(-2px, -2px) on hover, translate(0, 0) on active press).
- All content is 100% visible on initial load; never hide sections behind opacity: 0 or clip-path reveal traps; respect prefers-reduced-motion globally.

## Imagery
100% vector-sharp code-drawn geometric Bauhaus art: interlocking signal crimson circles, cobalt right triangles, cadmium yellow squares, diagonal black structural bars, exposed drafting coordinate ticks, and real-time HTML5 Canvas poster rendering with zero photographs or stock imagery.

## Tone
Architectural, decisive, disciplined, and intellectually lucid—concrete grid measurements, geometric ratios, and workshop precision with zero marketing fluff or calendar years.

---
— Prompt by VibeFather · https://vibefather.ai/t/bauhaus-geometric-design-studio · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
