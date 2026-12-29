---
name: "Industrial Machinery Spec Portal"
rounded: "none"
colors:
  brushed_gunmetal_steel: "#171A1F"
  cast_iron_slate_plate: "#20252D"
  milled_deck_steel: "#2A303B"
  industrial_safety_yellow: "#F5B700"
  anodized_bevel_rim: "#424B5A"
  machined_alloy_silver: "#C5CDD8"
  blueprint_chalk_white: "#F2F4F7"
  coolant_interlock_green: "#22C55E"
  thermal_overload_red: "#EF4444"
typography:
  industrial_nameplate_display_condensed: { family: "Barlow Condensed", weights: [600, 700, 800] }
  technical_specification_body_sans: { family: "IBM Plex Sans", weights: [400, 500, 600, 700] }
  tabular_metric_tolerances_g_code_mono: { family: "JetBrains Mono", weights: [400, 500, 600, 700] }
spacing: "Strict 12-column industrial panel grid inside max-w-[1280px] with tight 16px–24px steel-plate gutters, crisp 20px–28px bolted module padding, and disciplined 64px–88px section cadence (44px on 390px mobile)."
radius: "Heavy machined geometry: crisp 2px stamped panel corners and 0px–2px chamfered control buttons with beveled top/bottom metallic seams—never soft consumer pill cards."
---

# Industrial Machinery Spec Portal — Design System

## Overview
A heavy-duty German-inspired precision CNC machining and industrial hardware showcase portal for [BRAND] located at [PLANT_ADDRESS]. Built on brushed gunmetal steel (#171A1F), cast-iron slate chassis plates (#20252D), anodized milled borders (#424B5A), and industrial safety yellow (#F5B700), the portal features stamped steel-plate bevel framing, subtle SVG hex-bolt corner details, crisp caution diagonal hazard stripe trim bands, tabular metric tolerances (±0.002 mm), a live hero 5-axis trunnion billet preview, a centerpiece Interactive 5-Axis Spindle RPM / Feed-Rate / Alloy-Cutting Simulator with Live HTML5 Canvas Toolpath Preview (5 alloys, live spindle speed, feed rate, axial depth of cut, 3 toolpath modes, through-spindle coolant toggle, real-time chip-load / MRR / thermal telemetry, scrolling G-code monitor, localStorage persistence, and offline PNG engineering sheet export), a 4-module machine architecture & ISO metric tolerance matrix with inline SVG cutaway schematics, a 3-part Industrial Machinery design grammar section with click-to-copy hardware palette swatches, and a Web Audio mechanical relay click audio toggle in the top header.

- Audience: CNC machining center builders, industrial robotics & precision tooling engineers, manufacturing R&D buyers, industrial UI designers, and frontend developers building rugged hardware control interfaces.
- Tone: Unflinching, exact, mechanical, and engineering-first—rooted in German DIN machine-plate clarity, verifiable metric tolerances, and rugged workshop honesty with strictly zero calendar years or marketing fluff.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Brushed Gunmetal Steel** `#171A1F` — Primary heavy-duty chassis background with subtle brushed linear metal texture
- **Cast-Iron Slate Plate** `#20252D` — Stamped steel module plates, simulator housing, and specification matrix cards
- **Milled Deck Steel** `#2A303B` — Recessed instrument wells, table headers, alloy selector surfaces, and control housings
- **Industrial Safety Yellow** `#F5B700` — Primary signal accent, caution diagonal stripe bands, active Canvas toolpath vector, primary CTA fills (with #111317 ink), and selected switches
- **Anodized Bevel Rim** `#424B5A` — Stamped steel-plate 1px bevel highlight borders, technical rule dividers, and SVG hex-bolt outlines
- **Machined Alloy Silver** `#C5CDD8` — Readable secondary engineering documentation, axis scale ticks, and metric unit labels (WCAG AA+ on #171A1F and #20252D)
- **Blueprint Chalk White** `#F2F4F7` — Maximum-contrast display headlines, critical tabular tolerance numbers, and nameplate labels (WCAG AAA on #171A1F)
- **Coolant Interlock Green** `#22C55E` — Machine-ready status LED, safe chip-load badge, and optimal thermal operating band
- **Thermal Overload Red** `#EF4444` — Spindle overload warning LED and excessive cutting-temperature threshold alert

## Typography
- **Industrial Nameplate Display Condensed** — Barlow Condensed (OFL), weights 600/700/800. Self-host the font files.
- **Technical Specification Body Sans** — IBM Plex Sans (OFL), weights 400/500/600/700. Self-host the font files.
- **Tabular Metric Tolerances & G-Code Mono** — JetBrains Mono (OFL), weights 400/500/600/700. Self-host the font files.

## Layout
- Spacing system: Strict 12-column industrial panel grid inside max-w-[1280px] with tight 16px–24px steel-plate gutters, crisp 20px–28px bolted module padding, and disciplined 64px–88px section cadence (44px on 390px mobile).
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% pure code-crafted industrial CAD artwork: a live hero 5-axis trunnion & impeller billet animated elevation blueprint, a 60fps interactive HTML5 Canvas CNC toolpath simulator with offline PNG blueprint export, 4 inline SVG mechanical cutaway schematics (Mineral-Cast Bed, Torque Trunnion, Linear Glass Scale, Thermal Jacket), hex-bolt corner plates, caution stripe trims, and 3 industrial design-grammar engineering plates—zero external photos or paid images.

## Shapes
- Border radius: Heavy machined geometry: crisp 2px stamped panel corners and 0px–2px chamfered control buttons with beveled top/bottom metallic seams—never soft consumer pill cards. (token: `none`)

## Components
- Stamped Chassis Navigation & Relay Audio Header (Sticky 72px industrial control bar inside max-w-[1280px]; collapses cleanly on 390px mobile with brand emblem, Relay Audio toggle, and compact drawer button aligned in one row with zero horizontal overflow.)
- Hero Heavy-Duty Machine Plate & Live 5-Axis Trunnion Preview (12-column bolted industrial split (5 cols nameplate typography & metric strip / 7 cols recessed 5-axis trunnion hardware viewport) inside max-w-[1280px]; stacks cleanly on 390px mobile with the 5-axis preview crisp and full-width.)
- Interactive 5-Axis Spindle RPM, Feed-Rate & Alloy-Cutting Simulator (Full-width alloy strip over a 12-column CNC operator desk (7 cols live Canvas toolpath stage / 5 cols precision sliders, LED load meters, and G-code block monitor) inside max-w-[1280px]; stacks cleanly to a vertical workshop stack on 390px mobile.)
- Machine Architecture Subsystems & ISO Metric Tolerance Matrix (2x2 desktop (1-col mobile) stamped blueprint cards over a full-width horizontally-safe responsive ISO specification matrix inside max-w-[1280px].)
- Industrial Machinery Design Grammar & Hardware Palette Swatches (3-column beveled plate grid over a 6-swatch horizontal palette strip inside max-w-[1280px]; wraps cleanly to 2x3 swatches and 1-col essays on 390px mobile.)
- Stamped Factory Nameplate & Technical Footer (3-column industrial nameplate footer inside max-w-[1280px]; collapses cleanly on 390px mobile with zero horizontal overflow.)

## Do's and Don'ts
- Don't: No real CNC or machine-tool brand names, controller trademarks, or recognizable commercial hardware silhouettes anywhere in code, copy, or SVG art.
- Don't: No calendar years (no 2023, 2024, 2025, 2026) or dates anywhere in visible front-end copy, serial numbers, or footer.
- Don't: No external font CDNs, external audio files, remote stock images, third-party APIs, or paid raster image generation.
- Don't: No generic purple/cyan cyberpunk glows, bubbly rounded pill cards, or frosted consumer glassmorphism—commit strictly to brushed gunmetal steel (#171A1F), cast-iron slate (#20252D), stamped bevel borders, and restrained safety-yellow (#F5B700) signal accents.
- Don't: No hidden sections gated by opacity: 0 or clip-path IntersectionObserver traps; every section must render immediately visible on first paint and honor prefers-reduced-motion.
- Don't: No Web Audio playback before an explicit user gesture; keep the Relay Audio toggle immediately visible in the top navigation bar.
- Don't: No source maps in dist/ (build.sourcemap: false) and always configure Vite with base: './'.
- Don't: Centralize all CNC alloy physics profiles, ISO metric tolerance tables, cutaway descriptions, and copy in src/content.ts with zero horizontal overflow at 1440x900 desktop and 390x844 mobile.

## Motion
- Crisp mechanical 160ms cubic-bezier(0.2, 0, 0, 1) detent snaps on alloy selectors, coolant interlock toggles, and machine-mode buttons.
- Continuous 60fps HTML5 Canvas 2D 5-axis toolpath animation driven directly by real spindle RPM, feed rate, and depth-of-cut physics, pausing cleanly or showing a crisp static schematic under prefers-reduced-motion.
- Synthesized Web Audio mechanical relay click and detent snap when Relay Audio is enabled in the top bar.
- All sections render immediately visible on initial load with zero opacity: 0 or clip-path scroll-reveal traps.

## Imagery
100% pure code-crafted industrial CAD artwork: a live hero 5-axis trunnion & impeller billet animated elevation blueprint, a 60fps interactive HTML5 Canvas CNC toolpath simulator with offline PNG blueprint export, 4 inline SVG mechanical cutaway schematics (Mineral-Cast Bed, Torque Trunnion, Linear Glass Scale, Thermal Jacket), hex-bolt corner plates, caution stripe trims, and 3 industrial design-grammar engineering plates—zero external photos or paid images.

## Tone
Unflinching, exact, mechanical, and engineering-first—rooted in German DIN machine-plate clarity, verifiable metric tolerances, and rugged workshop honesty with strictly zero calendar years or marketing fluff.

---
— Prompt by VibeFather · https://vibefather.ai/t/industrial-machinery-spec-portal · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
