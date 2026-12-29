# Solarpunk Live Energy Widget

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A Pure Studio Stage standalone UI component for [BRAND] centered on a uniform pure sunlit parchment solid canvas (#F7F4EA) with zero permanent headers, navbars, hero marketing copy, sidebars, or footers. Presents ONE serene Solarpunk ecological home clean-energy telemetry widget titled '[WIDGET_TITLE]' ('[BRAND] · [SITE_BADGE]') built in botanical emerald (`#15614C`) and sunlit solar brass (`#D99B26`) on warm cream stationery (`#FCFBF5`). Features an animated SVG power-flow arc diagram connecting three sculpted nodes — 'Solar Canopy' (`+4.8 kW`), 'Home Battery' (`92%` with animated circular emerald charge ring), and 'Living Load' (`1.6 kW`) — where flowing energy pulses and directional arrows dynamically rebalance live when clicking the 3 interactive weather/time pills ('High Sun', 'Dappled Cloud', 'Evening Dusk'): High Sun streams surplus brass-emerald energy from Solar Canopy into BOTH Home Battery (`+3.2 kW Charging`) and Living Load (`1.6 kW`); Dappled Cloud balances Solar (`+1.9 kW`) across Living Load (`1.6 kW`) with a soft `+0.3 kW` trickle to Battery (`84%`); Evening Dusk dims Solar (`0.2 kW`) and visibly REVERSES the animated SVG conduit flow from Home Battery (`-1.9 kW Discharging`, `71%`) directly into Living Load (`2.1 kW`). Includes a prominent botanical carbon-saved pill (`18.4 kg [CARBON_LABEL]`) and soft gesture-gated Web Audio organic marimba chime feedback. Mute toggle, Controls popover (Pulse Speed selector, Grid Export Surplus toggle, Reset to High Sun), and copyable shadcn/Tailwind + React TypeScript Code drawer sit neatly inside ONE collapsed bottom-right floating corner capsule carrying data-vf-stage-chrome on its outer fixed wrapper.

- Audience: Clean-tech founders, smart-home sustainability apps, Solarpunk design-system enthusiasts, and frontend engineers building warm ecological data widgets in React and Tailwind CSS.
- Goal: Present one serene, hopeful Solarpunk live energy telemetry widget centered on a pure #F7F4EA sunlit parchment canvas where botanical emerald and solar brass animated SVG power-flow arcs dynamically shift direction and battery telemetry across High Sun, Dappled Cloud, and Evening Dusk.
- Tone: Sunlit Solarpunk optimism, warm organic botanical craft, heirloom brass instrumentation, and calm readable clean-energy telemetry.

## Stack
- Framework: Vite 6 + React 19 + TypeScript
- Styling: Tailwind CSS 4
- Libraries: react (MIT), react-dom (MIT), lucide-react (ISC), tailwindcss (MIT), @tailwindcss/vite (MIT), @fontsource/fraunces (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './', plugins: [react(), tailwindcss()], and build: { sourcemap: false }.
  - Import self-hosted @fontsource/fraunces (500, 600, 700), @fontsource/plus-jakarta-sans (400, 500, 600), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx; zero external CDN links.
  - Structure into clean modular files: src/content.ts, src/types/energy.ts, src/lib/organicAudio.ts, src/lib/exportTsx.ts, src/hooks/useReducedMotion.ts, src/components/EnergyFlowCanvas.tsx, src/components/SolarpunkEnergyWidget.tsx, src/components/StageCornerChrome.tsx, src/components/ControlsPopover.tsx, src/components/CodeDrawer.tsx, src/App.tsx, src/main.tsx, and src/index.css.
  - CRITICAL: Pin the outer bottom-right floating corner chrome container (holding the Mute toggle, Controls trigger/popover, and Code drawer trigger/slide-over) at fixed bottom-4 right-4 (16px inset) and ALWAYS put the exact HTML attribute data-vf-stage-chrome on that outer fixed wrapper so thumbnails and hover videos cleanly hide corner chrome while keeping it 100% interactive in the live demo.
  - Keep the outer 100dvh studio viewport strictly pure uniform solid #F7F4EA sunlit parchment with zero edge-bleeding botanical borders, outer vignettes, or page-wide grain overlays.
  - Define the 3 rich interactive solar/weather condition states in src/content.ts: (1) 'High Sun' (default on load): solarKw = +4.8, batteryPct = 92, batteryFlowKw = +3.2 ('Charging'), loadKw = 1.6, co2SavedKg = 18.4, selfPoweredPct = 100, solarToBattery = true, batteryToLoad = false, solarToLoad = true; (2) 'Dappled Cloud': solarKw = +1.9, batteryPct = 84, batteryFlowKw = +0.3 ('Balanced'), loadKw = 1.6, co2SavedKg = 11.2, selfPoweredPct = 100, solarToBattery = true, batteryToLoad = false, solarToLoad = true; (3) 'Evening Dusk': solarKw = +0.2, batteryPct = 71, batteryFlowKw = -1.9 ('Discharging'), loadKw = 2.1, co2SavedKg = 14.6, selfPoweredPct = 94, solarToBattery = false, batteryToLoad = true, solarToLoad = true (weak trickle). Also allow clicking any of the 3 telemetry nodes to highlight its quiet breakdown caption directly inside the card!
  - Craft src/components/EnergyFlowCanvas.tsx as a razor-crisp responsive SVG diagram (`viewBox='0 0 560 220'`) showing 3 delicately bordered botanical-brass telemetry medallions arranged in a balanced organic arch (left: Solar Canopy in sunlit brass `#D99B26`, center-elevated: Home Battery with animated SVG radial charge ring in deep botanical emerald `#15614C`, right: Living Load in warm terracotta-sage `#4A6B5D`), joined by smooth cubic Bezier energy conduits with animated dashed/glowing SVG stroke-dashoffset & moving orb particles (`<animateMotion>` or smooth CSS/rAF path dots) whose direction, stroke color, and speed visibly transform when switching between High Sun, Dappled Cloud, and Evening Dusk (notably reversing the Battery -> Living Load flow under Evening Dusk!).
  - Render a prominent tactile Carbon-Saved Pill in the card header (`bg-[#E7F3EE] border-[#B7DBCD] text-[#15614C]`) displaying a crisp botanical leaf icon, live tabular offset (`18.4 kg [CARBON_LABEL]`), and subtle net status (`100% Clean`), smoothly interpolating numbers over 360ms when weather conditions change.
  - Render the 3 interactive weather/time pills along the bottom footer of the card (`High Sun` with Sun icon, `Dappled Cloud` with CloudSun icon, `Evening Dusk` with MoonStar icon): active pill illuminates in botanical emerald (`#15614C`) with warm sunlit brass accent ring and ivory text (`#FCFBF5`), while inactive pills sit on warm sand `#EFEAD9` with `#1D3A30` ink.
  - Build src/lib/organicAudio.ts using pure Web Audio API (zero external audio files, strictly gesture-gated on first user interaction): synthesize a gentle, serene organic wood-marimba chime on weather-pill switches (warm fundamental sine + soft 2nd harmonic with natural 160ms exponential decay: High Sun -> bright G5/B5, Dappled Cloud -> calm E5/G5, Evening Dusk -> warm C5/G4) so every condition shift sounds calm and botanical.
  - Keep SolarpunkEnergyWidget.tsx cleanly decoupled from StageCornerChrome so the Code drawer exports a copy-ready standalone shadcn/Tailwind + React TypeScript snippet with 1-click Copy TSX.

## Variables
- [BRAND] — Fictional Ecological Home System Name (default: "Verge Canopy"). Invented clean-energy home platform name shown in the document title, eyebrow, and exported TSX header.
- [WIDGET_TITLE] — Energy Widget Heading (default: "Courtyard Solar Flow"). Warm Fraunces editorial heading displayed at the top-left of the energy widget.
- [SITE_BADGE] — Home Microgrid Tag (default: "MICROGRID · LIVE"). Compact monospace status badge (zero calendar years).
- [CARBON_LABEL] — Carbon Offset Pill Suffix (default: "CO₂ Saved"). Short label paired with the live daily carbon-saved figure inside the emerald pill.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/solarpunk-live-energy-widget in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

## Design
### Colors
- Sunlit Parchment Canvas `#F7F4EA` — Default uniform 100dvh pure solid studio stage canvas
- Botanical Cream Card `#FCFBF5` — Centered organic clean-energy widget card and corner chrome capsule
- Warm Sand Recessed Well `#EFEAD9` — Energy diagram subtle inner ground, inactive weather pills, and telemetry wells
- Parchment Hairline `#DDD5BF` — 1px architectural card border, inner flow frame border, and fine dividers
- Botanical Emerald Primary `#15614C` — Home Battery charge ring, active weather pill fill, carbon-saved ink, and emerald energy conduits (>7.2:1 on cream)
- Deep Canopy Ink `#142923` — Fraunces display title, kW tabular numerals, and primary node labels (>14:1 contrast)
- Sage Moss Secondary `#4A645B` — Node captions, inactive pill copy, and telemetry metadata (>5.8:1 contrast)
- Solar Brass Accent `#D99B26` — Solar Canopy node highlight, sunlit energy conduit strokes, and animated power orbs
- Warm Honey Glow `#F4DFAD` — Soft sunlit fill halo inside the Solar Canopy medallion and brass pulse accents
- Mint Canopy Tint `#E6F3EE` — Botanical carbon-saved pill background and Home Battery inner aura

### Typography
- Widget title & calm Solarpunk narrative accents: Fraunces (OFL), weights 500/600/700
- Node titles, weather/time pills & Controls popover UI: Plus Jakarta Sans (OFL), weights 400/500/600
- Live kW figures (+4.8 kW, 92%, 1.6 kW), carbon saved & TSX code: JetBrains Mono (OFL), weights 400/500/600

### Layout & motion
- Spacing: Full-bleed 100dvh centered flexbox studio stage presenting ONE serene Solarpunk clean-energy widget over generous #F7F4EA sunlit parchment whitespace. Desktop widget width clamp(520px, 46vw, 620px) with 24px internal padding, balanced top bar (title + carbon-saved emerald pill), generous 220px tall framed SVG power-flow conduit stage connecting all 3 nodes with clear tabular kW metrics, concise 3-stat summary strip, and bottom 3-pill weather/time selector (`High Sun`, `Dappled Cloud`, `Evening Dusk`). Mobile 390x844 spans calc(100vw - 24px) with cleanly scaled SVG conduits, wrapping weather pills (>=44px tap targets), and 0px horizontal overflow. Outer bottom-right corner chrome pins strictly at 16px inset (bottom-4 right-4).
- Radius: 26px organic cream card shell with subtle double-hairline botanical brass/parchment edge; 18px recessed energy-flow diagram frame; 9999px carbon-saved pill, weather/time condition pills, circular node emblems, and corner chrome capsule.
- Motion: Continuous SVG energy conduit flow: smooth looping brass (`#D99B26`) and emerald (`#15614C`) power pulses glide along Bezier arcs at velocity proportional to live kW load, reversing physical direction from Battery -> Load under Evening Dusk.
- Motion: Live battery ring & tabular morph: switching between High Sun, Dappled Cloud, and Evening Dusk smoothly animates the circular SVG battery arc (92% -> 84% -> 71%) and interpolates kW readouts over 420ms cubic-bezier(0.22, 1, 0.36, 1).
- Motion: Weather pill switch chime: 200ms botanical emerald fill transition paired with a soft gesture-gated Web Audio organic marimba tone.
- Motion: Reduced-motion compliance: under prefers-reduced-motion: reduce, moving conduit orbs rest as crisp directional arrowheads while live numbers and battery arcs still update cleanly.
- Imagery: 100% pure code Solarpunk botanical-brass animated SVG power-flow conduits, radial battery charge ring, custom minimal sun/leaf/home emblems, and Lucide vector icons — zero external images, audio files, or CDN requests.

## Pages & Sections
### [BRAND] — Solarpunk Live Energy Widget (`index.html`)
1. **Sunlit Parchment Pure Studio Stage** — Full-viewport uniform solid pure sunlit parchment canvas (#F7F4EA) with zero permanent navbar, zero marketing hero copy, zero sidebar, zero footer, and zero VibeFather credit text. Centers the singular Solarpunk Live Energy Widget with serene warm whitespace.
   Layout: min-h-[100dvh] w-full bg-[#F7F4EA] flex items-center justify-center p-3 sm:p-8 overflow-x-hidden relative.
   Motion: Static uniform solid #F7F4EA sunlit parchment backdrop with zero outer edge textures.
2. **Botanical Telemetry Header & Carbon-Saved Pill** — Upper band inside the `#FCFBF5` organic cream widget pairing '[BRAND] · [SITE_BADGE]' and Fraunces title '[WIDGET_TITLE]' on the left with the prominent botanical emerald carbon-saved pill (`18.4 kg [CARBON_LABEL]` with crisp leaf icon and `100% Clean` micro-tag) on the right.
   Layout: flex flex-wrap items-center justify-between gap-3 pb-4 border-b border-[#E8E1CE].
   Motion: Smooth tabular CO2 counter update and subtle emerald pill tint transition on weather shifts.
3. **Animated SVG Power-Flow Conduit Diagram** — Centerpiece framed inside a warm sunlit sand stage (`#F3EFE2`, border `#E3DBC5`) showing 3 sculpted clean-energy medallions joined by sweeping botanical emerald (`#15614C`) and solar brass (`#D99B26`) SVG Bezier arcs with continuously flowing luminous power pulses: 'Solar Canopy (+4.8 kW)' on the left, elevated 'Home Battery (92% · +3.2 kW Charging)' in the center with an animated circular charge gauge, and 'Living Load (1.6 kW)' on the right. Clicking any node reveals a concise single-line live telemetry note beneath the diagram, and switching to Evening Dusk visibly reverses the glowing conduit flow from Home Battery directly into Living Load.
   Layout: my-4 rounded-[18px] bg-[#F3EFE2] border border-[#E3DBC5] px-3 py-4 sm:px-5 sm:py-5 overflow-hidden.
   Motion: Continuous 60fps SVG energy pulses reversing direction live between daytime charging and evening discharging, plus 420ms battery ring sweep.
4. **Interactive Weather & Time Condition Pills** — Tactile bottom control bar offering 3 selectable ecological condition pills — 'High Sun' (default active), 'Dappled Cloud', and 'Evening Dusk' — alongside a quiet live grid-balance badge (`Net +3.2 kW Surplus` / `Balanced` / `Battery Powered`).
   Layout: mt-4 flex flex-wrap items-center justify-between gap-2.5 pt-3.5 border-t border-[#E8E1CE].
   Motion: 200ms botanical emerald active pill transition paired with soft gesture-gated Web Audio organic marimba chime.
5. **Corner Stage Chrome Pill, Controls & Copyable TSX Drawer (data-vf-stage-chrome)** — Pinned strictly to fixed bottom-4 right-4 (16px inset) inside an outer fixed wrapper carrying the exact HTML attribute data-vf-stage-chrome. Collapsed by default as ONE minimal cream parchment capsule pill (height 38px, border #DDD5BF, bg-[#FCFBF5]/95 backdrop-blur-md) containing three triggers: Audio Mute/Unmute (Volume2/VolumeX), 'Controls' (SlidersHorizontal), and 'Code' (Code2). Clicking 'Controls' opens a botanical popover letting users adjust 'Conduit Pulse Speed' (`Calm` / `Lively`), toggle 'Community Grid Share' bonus flow, or 'Reset to High Sun'. Clicking 'Code' slides open a right-edge drawer displaying a clean, copyable shadcn/Tailwind + React TypeScript snippet (SolarpunkEnergyWidget.tsx) with 1-click Copy TSX.
   Layout: Outer wrapper carries data-vf-stage-chrome with fixed bottom-4 right-4 z-30; Controls popover fixed bottom-[62px] right-4 w-[296px] max-w-[calc(100vw-24px)]; Code drawer fixed inset-y-0 right-0 w-full max-w-[540px] z-50.
   Motion: 180ms popover scale-fade and 240ms Code drawer slide-over; Escape and outside-click dismiss.

## Assets
- icon: lucide-react (ISC license) installed via npm for solar, battery, home load, weather pills, carbon leaf, mute, and corner chrome (Sun, CloudSun, MoonStar, Leaf, BatteryCharging, Home, Zap, RotateCcw, Volume2, VolumeX, SlidersHorizontal, Code2, Copy, Check, X).
- font: Self-hosted via @fontsource/fraunces (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), and @fontsource/jetbrains-mono (OFL-1.1) imported in src/main.tsx; zero external font requests.

## Don'ts
- Do NOT omit the exact HTML attribute data-vf-stage-chrome on the outer fixed bottom-right floating corner chrome wrapper (pinned at fixed bottom-4 right-4).
- Do NOT render any permanent top navbar, smart-home sidebar, marketing hero copy, or page footer outside the centered Solarpunk Live Energy Widget.
- Do NOT paint outer botanical frames or dark vignettes touching the viewport perimeter; keep the outer 100dvh studio canvas strictly uniform solid #F7F4EA.
- Do NOT render any 'VibeFather' or 'Template by VibeFather' credit text, badge, or link anywhere in the live UI — omit [CREDIT] rendering on this pure-stage standalone component.
- Do NOT display any calendar years (e.g. 2024, 2025, 2026) or absolute dates anywhere on the telemetry widget.
- Do NOT mention real solar or battery hardware trademarks (no Tesla, Powerwall, Enphase, Sunrun, Nest).
- Do NOT load external audio files, images, CDN fonts, or external network requests; synthesize gentle organic chimes strictly via gesture-gated Web Audio API with Vite base: './' and build.sourcemap: false.
- Do NOT allow clipped SVG text or horizontal overflow at 390x844 mobile or 1440x900 desktop.
- Do NOT import demo chrome inside SolarpunkEnergyWidget.tsx or the exported Copy TSX snippet.

---
— Prompt by VibeFather · https://vibefather.ai/t/solarpunk-live-energy-widget · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
