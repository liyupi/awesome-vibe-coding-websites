---
name: "Alpine Single-Malt Whisky Website"
rounded: "none"
colors:
  alpine_basalt: "#0B0D10"
  deep_obsidian: "#07090C"
  vault_slate: "#14181E"
  wet_granite: "#252C36"
  burnished_copper: "#C87A3B"
  liquid_amber: "#E4A85F"
  glacial_dusk: "#6F8DA6"
  warm_parchment: "#F2ECE1"
  weathered_ash: "#A6A095"
typography:
  display: { family: "Cormorant Garamond", weights: [500, 600, 700] }
  body: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  mono: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Generous architectural pacing: max-w-[1320px] editorial container with 32px–64px horizontal desktop margins (20px on 390px mobile), 96px–132px vertical section rhythm, 24px–32px internal card padding, and crisp 1px #252C36 structural hairlines separating ledger zones."
radius: "Sharp architectural restraint: 2px–4px subtle corner radius across photographic plates, specification cards, inputs, and slide-over drawers; 9999px pill radius reserved strictly for compact filter pills, live status dots, and range slider thumbs."
---

# Alpine Single-Malt Whisky Website — Design System

## Overview
A flagship ultra-luxury dark architectural website for a high-altitude Swiss Alpine single-malt whisky distillery. Combines four bespoke full-bleed editorial photographs with an interactive four-stage copper distillation ledger, a custom SVG glacial meltwater mineral-elevation profile, an interactive subterranean cask cellar bay explorer and maturation yield calculator, a curated single-estate release catalog with tasting drawers, an interactive radial SVG spirit flavor wheel, a multi-step private tasting-room reservation drawer, and optional gesture-gated Web Audio tactile feedback.

- Audience: Single-malt whisky collectors, private cask buyers, luxury culinary travelers, spirits importers, and architectural hospitality visitors exploring the stillhouse and booking mountain tastings.
- Tone: Architectural, unhurried, sensory, and authoritative — reading like a Swiss alpine design monograph paired with a master distiller's bonded cellar ledger.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Alpine Basalt** `#0B0D10` — Primary full-bleed page canvas and architectural dark ground
- **Deep Obsidian** `#07090C` — Footer trough, recessed rack bays, and modal backdrop surfaces
- **Vault Slate** `#14181E` — Raised editorial cards, telemetry consoles, tasting flights, and slide-over drawers
- **Wet Granite** `#252C36` — Crisp 1px structural borders, ledger hairlines, and chart grid rules
- **Burnished Copper** `#C87A3B` — Primary accent echoing hand-hammered pot stills, active controls, registration marks, and primary buttons
- **Liquid Amber** `#E4A85F` — Warm luminous highlight for flavor wheel polygons, maturation yield curves, and key numeric callouts
- **Glacial Dusk** `#6F8DA6` — Cool twilight mountain accent for the glacial aquifer elevation profile, water telemetry bars, and evaporation curves
- **Warm Parchment** `#F2ECE1` — High-contrast serif display headings and primary editorial copy exceeding WCAG AAA contrast on #0B0D10
- **Weathered Ash** `#A6A095` — Secondary labels, tasting footnotes, axis captions, and metadata maintaining WCAG AA contrast

## Typography
- **Display** — Cormorant Garamond (OFL), weights 500/600/700. Self-host the font files.
- **Body** — Plus Jakarta Sans (OFL), weights 400/500/600/700. Self-host the font files.
- **Mono** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Generous architectural pacing: max-w-[1320px] editorial container with 32px–64px horizontal desktop margins (20px on 390px mobile), 96px–132px vertical section rhythm, 24px–32px internal card padding, and crisp 1px #252C36 structural hairlines separating ledger zones.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: Four cohesive 16:9 bespoke architectural and craft photographs united by alpine blue-hour shadows, wet dark slate textures, and warm amber illumination: twilight cantilevered stillhouse exterior, twin hammered copper pot stills, subterranean vaulted oak cask cellar, and cut-crystal tasting dram beside a machined brass water pipette on fractured slate. Paired with minimalist inline SVG mountain cross-sections, cellar rack schematics, custom apothecary bottle silhouettes, and radial sensory diagrams.

## Shapes
- Border radius: Sharp architectural restraint: 2px–4px subtle corner radius across photographic plates, specification cards, inputs, and slide-over drawers; 9999px pill radius reserved strictly for compact filter pills, live status dots, and range slider thumbs. (token: `none`)

## Components
- Sticky Architectural Header & Tactile Audio Bar (Fixed 72px full-width bar over #0B0D10/80 backdrop-blur-md with 1px bottom border #252C36; clean single-row alignment on desktop (>=1024px) and compact logo + audio toggle + 44px hamburger menu button opening a full-height dark mobile drawer on 390px viewports.)
- Hero · Twilight Stillhouse & Estate Provenance (Full-bleed min-h-[92vh] hero canvas with sculpted left-to-right dark-basalt scrim (rgba(11,13,16,0.92) at 0% fading to rgba(11,13,16,0.48) at 46% and rgba(11,13,16,0.16) at 100%, plus subtle bottom dissolve to #0B0D10) so the illuminated twilight distillery commands the right 55% cleanly on desktop while stacking gracefully above the copy on mobile.)
- Stillhouse Craft & Direct-Fired Copper Pot Stills (Asymmetric 12-column editorial split (max-w-[1320px]): left 7 columns frame ./images/copper-stills.webp with fine Burnished Copper corner registration ticks and bottom mono plate caption; right 5 columns stack headline, narrative paragraph, 4 interactive tabs, and technical ledger table.)
- Glacial Aquifer & Mineral-Water Elevation Profile (Two-column analytical band (62% interactive SVG alpine cross-section on left with Glacial Dusk #6F8DA6 watershed gradient and Burnished Copper nodes; 38% Vault Slate #14181E mineral telemetry panel on right) resting above a balanced three-column metric strip.)
- Subterranean Stone Vault & Interactive Cask Cellar Explorer (Full-width 21:9 (desktop) / 16:9 (mobile) framed panoramic cellar photograph above a structured 12-column Vault Slate workspace splitting the interactive bay/rack schematic (6 cols) and live maturation yield calculator + SVG curve (6 cols).)
- Single-Estate Releases & Allocation Catalog (Header row with section title and category filter pills above a balanced 4-column desktop grid (2 columns tablet, 1 column mobile) of uniform Vault Slate (#14181E) cards bordered in 1px Wet Granite (#252C36).)

## Do's and Don'ts
- Don't: Do not build a 16:9 slide presentation deck, slide counter, speaker notes drawer, or overview slide grid — build a full scrolling architectural distillery, cellar explorer, and tasting-room hospitality website.
- Don't: Do not include any calendar years, dates, vintage year numbers, or copyright years anywhere in visible copy, bottle labels, tasting booking slots, or footers — use timeless phrasing such as 'Season IV', '12-Year Reserve', '18-Year Vault Edition', and 'Wednesday – Sunday'.
- Don't: Do not reference any real-world Scotch, Swiss, Japanese, or Irish whisky distillery, spirits conglomerate, or recognizable commercial bottle silhouette anywhere in text, alt copy, or SVG graphics.
- Don't: Do not render 'VibeFather', 'Template by VibeFather', or any vibefather.ai URL anywhere in the website header, drawers, or footer chrome.
- Don't: Do not include external hyperlinks, unverified image URLs, stock photo hotlinks, or CDN font/script tags; keep every navigation link to an on-page #section anchor and every placeholder footer/legal link strictly as href='#', loading only the four local ./images/*.webp files.
- Don't: Do not add any backend, server routes, third-party API calls, or external audio files; implement booking, allocation requests, and ledger sign-ups purely in client-side React state, and synthesize optional Web Audio tactile sounds in code strictly after the first user gesture with an immediately visible mute toggle.
- Don't: Do not emit production source maps (build.sourcemap: false) or use absolute /assets/ paths (always set base: './' in vite.config.ts).
- Don't: Do not trap content behind opacity: 0 or clip-path IntersectionObserver reveals that risk blank sections; ensure all sections remain visible by default, work cleanly with zero horizontal overflow at both 1440x900 desktop and 390x844 mobile, and respect prefers-reduced-motion.

## Motion
- Scroll choreography: subtle 380ms cubic-bezier(0.22, 1, 0.36, 1) upward settle (12px translateY) for supporting architectural cards while keeping every section visible by default on initial render (never hiding full sections behind opacity: 0 or clip-path traps).
- Interactive SVG transitions: 280ms ease-out polygon morphing on the Spirit Flavor Wheel, smooth real-time curve recalculation on the Cask Maturation Calculator, and glowing Burnished Copper waypoint rings along the Glacial Aquifer Elevation Profile.
- Slide-over drawers: 300ms cubic-bezier(0.22, 1, 0.36, 1) right-hand panel entrance with subtle #07090C backdrop blur for the Tasting Booking Drawer, Release Detail Drawer, and Private Cask Inquiry Drawer.
- Tactile Web Audio option: subtle browser-synthesized mechanical brass detent click (1.1 kHz bandpassed impulse, 18ms decay) on cask bay and flavor preset changes plus a gentle harmonic crystal glass chime (880 Hz + 1320 Hz sine decay) on reservation confirmation — strictly initialized after the first user gesture with a visible header mute/unmute toggle.
- Accessibility: @media (prefers-reduced-motion: reduce) removes non-essential transitions and renders immediate crisp visual states.

## Imagery
Four cohesive 16:9 bespoke architectural and craft photographs united by alpine blue-hour shadows, wet dark slate textures, and warm amber illumination: twilight cantilevered stillhouse exterior, twin hammered copper pot stills, subterranean vaulted oak cask cellar, and cut-crystal tasting dram beside a machined brass water pipette on fractured slate. Paired with minimalist inline SVG mountain cross-sections, cellar rack schematics, custom apothecary bottle silhouettes, and radial sensory diagrams.

## Tone
Architectural, unhurried, sensory, and authoritative — reading like a Swiss alpine design monograph paired with a master distiller's bonded cellar ledger.

---
— Prompt by VibeFather · https://vibefather.ai/t/alpine-single-malt-whisky-website · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
