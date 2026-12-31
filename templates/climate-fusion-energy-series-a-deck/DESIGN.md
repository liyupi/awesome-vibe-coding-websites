---
name: "Fusion Energy Series A Scientific Deck"
rounded: "sm"
colors:
  vacuum_void: "#04050A"
  chamber_obsidian: "#090B14"
  cryostat_slate: "#111524"
  coil_hairline: "#222A42"
  plasma_gold: "#FF8A1F"
  ionized_magenta: "#F43F8E"
  cryo_field_cyan: "#38BDF8"
  parity_emerald: "#2DD4A0"
  laboratory_ivory: "#F6F7FB"
  instrument_slate: "#9DA8C4"
typography:
  display_scientific_headlines: { family: "Sora", weights: [500, 600, 700] }
  executive_body_technical_copy: { family: "Plus Jakarta Sans", weights: [400, 500, 600] }
  physics_constants_financial_readouts: { family: "IBM Plex Mono", weights: [400, 500, 600] }
spacing: "Desktop 1280x720 logical slide canvas maintains 52px horizontal padding, 38px top/bottom safe padding, 24px grid gutters, and >= 28% negative space so every scientific slide reads effortlessly. Mobile uses 16px outer margins, 16px card gaps, and >= 12px minimum caption sizes."
radius: "Precision instrumentation geometry: 12px for primary panels and mobile slide cards, 8px for interactive tabs and diagnostic readouts, 4px for keycap badges, and crisp 1px borders."
---

# Fusion Energy Series A Scientific Deck — Design System

## Overview
Build a flagship 12-slide 16:9 institutional Series A scientific and commercial fundraising presentation deck for [BRAND], a compact high-field magnetic fusion energy venture raising [TARGET_RAISE] in its [ROUND_NAME] to deliver 24/7 carbon-free baseload electricity for [TARGET_MARKET]. On desktop (>= 768px), each slide renders cleanly inside a proportionally scaled 16:9 cinema stage with zero vertical page scroll and a sleek minimal presenter bar; on mobile (< 768px), all 12 slides render as a touch-friendly vertical scrolling card stack with scroll-synced bottom navigation. Full keynote controls (Arrow keys, Space, Home, End, G overview grid, N speaker notes drawer with live timer, F fullscreen, and clean one-slide-per-page print-to-PDF) surround genuinely interactive plasma physics cutaways, log-scale Q-gain charts, and a real-time LCOE $/MWh grid-parity calculator.

- Audience: Deep-tech climate venture partners, sovereign energy transition funds, industrial power offtakers, and technical scientific diligence committees evaluating fusion engineering readiness.
- Tone: Scientifically rigorous, luminous, institutional, precision-engineered, and visually dramatic with restrained slide text density and concrete physics and financial proof.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Vacuum Void** `#04050A` — Outer presenter matte backdrop surrounding the 16:9 stage
- **Chamber Obsidian** `#090B14` — Primary 16:9 slide surface with faint magnetic coordinate micro-grid
- **Cryostat Slate** `#111524` — Elevated lab diagnostic panels, chart frames, and solid high-contrast chips
- **Coil Hairline** `#222A42` — 1px precision borders, CAD ticks, and structural dividers
- **Plasma Gold** `#FF8A1F` — Primary glowing hero accent for toroidal plasma core, ignition curves, and active LCOE markers
- **Ionized Magenta** `#F43F8E` — Secondary strong hero accent for core plasma filaments, Q-gain threshold bands, and heat flux peaks
- **Cryo Field Cyan** `#38BDF8` — Superconducting REBCO toroidal field coils, cryogenic cooling lines, and magnetic flux paths
- **Parity Emerald** `#2DD4A0` — Grid-parity LCOE confirmation, tritium breeding ratio, and passive safety badges
- **Laboratory Ivory** `#F6F7FB` — Primary slide headlines, monumental physics metrics, and active UI labels
- **Instrument Slate** `#9DA8C4` — Secondary copy, axis labels, and speaker notes maintaining WCAG AA contrast

## Typography
- **Display & Scientific Headlines** — Sora (OFL), weights 500/600/700. Self-host the font files.
- **Executive Body & Technical Copy** — Plus Jakarta Sans (OFL), weights 400/500/600. Self-host the font files.
- **Physics Constants & Financial Readouts** — IBM Plex Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Desktop 1280x720 logical slide canvas maintains 52px horizontal padding, 38px top/bottom safe padding, 24px grid gutters, and >= 28% negative space so every scientific slide reads effortlessly. Mobile uses 16px outer margins, 16px card gaps, and >= 12px minimum caption sizes.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% original code-drawn HTML5 Canvas magnetic plasma confinement simulations, precision CAD-style SVG tokamak cutaways and thermodynamic loops, log-scale scientific plots, and Lucide icons. Zero external image files, zero stock photography, zero real reactor silhouettes.

## Shapes
- Border radius: Precision instrumentation geometry: 12px for primary panels and mobile slide cards, 8px for interactive tabs and diagnostic readouts, 4px for keycap badges, and crisp 1px borders. (token: `sm`)

## Components
- Keynote Stage Shell, Presenter HUD, Overview Grid, Speaker Notes & Print Mode (Full-viewport #04050A container (h-dvh overflow-hidden on desktop; natural vertical document scroll with 16px margins and 16px card gaps on mobile < 768px). Print stylesheet enforces @page { size: 16in 9in; margin: 0; } and break-after: page.)
- Slide 01 — Cover Hero: Compact High-Field Fusion for Firm Baseload Power (Full-bleed 16:9 stage on desktop with a live 60fps HTML5 Canvas magnetic plasma torus rendering on the right 58% and a smooth dark radial scrim extending to 56% width behind the left editorial column for >= 12:1 text contrast. On mobile (< 768px), keep the compact Canvas render cleanly framed (~200px tall) between the headline/CTA and a crisp high-legibility 3-metric KPI block (>= 12px captions) so all 3 proof KPIs remain immediately readable above or right at the fold with zero cramped overlap.)
- Slide 02 — Global Firm Power Imperative: 24/7 Clean Baseload Deficit (5:7 two-column split inside the 16:9 frame; scenario toggle top-right, 3 thesis cards left, framed 24-hour SVG dispatch stability chart right.)
- Slide 03 — Compact Physics: The B⁴ High-Field Scaling Advantage (Left 6.5 columns present the interactive concentric/side-by-side SVG vessel scale comparator with glowing magnetic field intensity rings; right 5.5 columns display the 4-step Tesla selector and 3 dynamic physics scaling cards.)
- Slide 04 — Live Magnetic Tokamak Plasma Confinement Cutaway (Left 7.5 columns frame the interactive animated cutaway viewport with clickable glowing callout pins; right 4.5 columns display the live subsystem telemetry spec sheet and 5-pill subsystem selector.)
- Slide 05 — Superconducting Magnet Engineering: Demountable REBCO Coils (6:6 balanced split inside the 16:9 frame; detailed SVG magnet cross-section left, tabbed engineering telemetry and compact cost-down chart right.)

## Do's and Don'ts
- Don't: Do not include any hardcoded four-digit calendar years, calendar dates, or fiscal year timestamps anywhere in slides, charts, footnotes, or speaker notes — use relative milestones only (M1 to M4, Stage 01 to 04, Gen-A to Gen-C, Months 0 to 60).
- Don't: Do not mention any real fusion energy companies, national laboratories, utilities, superconducting tape suppliers, or competitor brand names, nor copy proprietary reactor CAD silhouettes.
- Don't: Do not repeat the company name inside the Slide 01 main headline (keep the brand name cleanly in the top-left lockup) and always place Slide 01 status chips and legends on solid #111524/95 backgrounds with 1px #222A42 borders.
- Don't: Do not duplicate the slide counter or chapter title in both the desktop slide header and bottom Presenter HUD, and never place the template credit inside the bottom Presenter HUD bar (keep it solely as a quiet caption on Slide 12).
- Don't: Do not render mobile (< 768px) as a single locked viewport slide — render all 12 slides as a touch-friendly vertically scrolling card stack with >= 12px captions, >= 44px touch controls, and zero horizontal overflow at 390x844.
- Don't: Do not load any external fonts, scripts, stylesheets, or images from CDNs, and do not ship backend code or source maps (build.sourcemap must be false, base must be './').
- Don't: Do not hide slide content behind clip-path or opacity:0 intersection traps; every slide must render immediately visible without clipping or colliding with the presenter dock at 1440x900.
- Don't: Do not forget ASSETS.md documenting every installed font and icon package with exact permissive licenses.

## Motion
- Slide transition on desktop: smooth 240ms directional crossfade (16px shift) disabled cleanly under prefers-reduced-motion.
- Cover Slide 01 live HTML5 Canvas animates rotating 3D-projected helical cryogenic-cyan (#38BDF8) toroidal field lines wrapping a luminous swirling plasma-gold (#FF8A1F) and magenta (#F43F8E) torus with drifting deuterium-tritium ion sparks at 60fps.
- Slide 04 Magnetic Tokamak Cutaway continuously animates confined plasma stream swirls and helical flux pulses inside the vacuum vessel, with Play/Pause toggle and glowing hotspot isolation.
- Slide 08 LCOE Grid-Parity Calculator dynamically recalculates $/MWh, overnight capex, IRR, and horizontal benchmark comparison bars instantaneously at 60fps on slider drag.
- All interactive diagnostics, log-scale chart nodes, and thermodynamic loop selectors transition in 180ms cubic-bezier(0.22, 1, 0.36, 1) and render immediately visible without scroll-clipping.

## Imagery
100% original code-drawn HTML5 Canvas magnetic plasma confinement simulations, precision CAD-style SVG tokamak cutaways and thermodynamic loops, log-scale scientific plots, and Lucide icons. Zero external image files, zero stock photography, zero real reactor silhouettes.

## Tone
Scientifically rigorous, luminous, institutional, precision-engineered, and visually dramatic with restrained slide text density and concrete physics and financial proof.

---
— Prompt by VibeFather · https://vibefather.ai/t/fusion-energy-series-a-scientific-deck · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
