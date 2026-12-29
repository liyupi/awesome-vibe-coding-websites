---
name: "Mid-Century Modern Hi-Fi Showroom"
rounded: "full"
colors:
  warm_linen_cream: "#F6F1E5"
  parchment_sand: "#ECE3D0"
  walnut_teak: "#5C3D2E"
  deep_espresso_ink: "#2B1B14"
  mustard_ochre: "#D99B26"
  avocado_olive: "#556B2F"
  burnt_terracotta: "#D45B2A"
  brushed_brass: "#C8A252"
typography:
  modernist_geometric_display: { family: "Jost", weights: [400, 500, 600, 700] }
  warm_editorial_accents: { family: "Fraunces", weights: [500, 600, 700] }
  acoustic_specs_rpm_dimensions: { family: "IBM Plex Mono", weights: [400, 500, 600] }
spacing: "Crisp cantilevered architectural grid inside max-w-[1320px] separated by walnut hairline rules and inline SVG boomerang/starburst bands, with 24px–32px card padding and 68px–92px desktop section rhythm (44px on 390px mobile)."
radius: "Softened modernist furniture geometry: 16px–22px gently contoured credenza frames (rounded-[20px]), 4px crisp architectural spec sheets, circular brass dials, and tactile pill selectors."
---

# Mid-Century Modern Hi-Fi Showroom — Design System

## Overview
A warm golden-age Mid-Century Modern acoustic furniture and hi-fi audio showroom website for [BRAND] in [SHOWROOM_DISTRICT]. Anchored in warm linen cream (#F6F1E5), walnut teak (#5C3D2E), mustard ochre (#D99B26), avocado olive (#556B2F), and burnt terracotta (#D45B2A), the showroom pairs crisp inline SVG atomic starbursts, boomerang curves, and splayed-leg furniture schematics with a playable interactive wooden hi-fi console turntable featuring tonearm drop animation, spinning LP grooves, live Web Audio API warm jazz-chord and vinyl crackle synthesis (with visible header mute switch), real-time wood veneer switcher, filterable credenza catalog, and an interactive listening-room acoustic curve tuner.

- Audience: Acoustic furniture makers, industrial design studios, analog audio collectors, and web designers looking for an authentic, joyful Mid-Century Modern editorial and showroom aesthetic.
- Tone: Warm, measured, architectural, and inviting—focused on timber grain, acoustic resonance, speaker baffle weave, and listening-room calm, with strictly zero calendar years or decade dates.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Warm Linen Cream** `#F6F1E5` — Primary architectural showroom wall ground evoking sunlit travertine and woven linen
- **Parchment Sand** `#ECE3D0` — Secondary elevated specification trays, catalog schematic frames, and listening card surfaces
- **Walnut Teak** `#5C3D2E` — Signature hand-rubbed timber cabinetry, crisp 2px architectural dividers, and structural legs
- **Deep Espresso Ink** `#2B1B14` — Primary display headlines, technical body text, and closing colophon ground (WCAG AAA on #F6F1E5)
- **Mustard Ochre** `#D99B26` — Golden-age modernist focal accent for active vinyl indicators, starburst accents, and VU needles
- **Avocado Olive** `#556B2F` — Woven acoustic speaker cloth baffles, cabinet badges, and secondary geometric accents
- **Burnt Terracotta** `#D45B2A` — Warm high-energy primary CTAs, tonearm counterweight rings, and boomerang divider highlights
- **Brushed Brass** `#C8A252` — Turntable platter rim, tapered leg ferrules, and rotary amplifier dial bezels

## Typography
- **Modernist Geometric Display** — Jost (OFL), weights 400/500/600/700. Self-host the font files.
- **Warm Editorial Accents** — Fraunces (OFL), weights 500/600/700. Self-host the font files.
- **Acoustic Specs, RPM & Dimensions** — IBM Plex Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Crisp cantilevered architectural grid inside max-w-[1320px] separated by walnut hairline rules and inline SVG boomerang/starburst bands, with 24px–32px card padding and 68px–92px desktop section rhythm (44px on 390px mobile).
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% bespoke code-crafted architectural SVG and CSS textures: interactive mid-century wooden hi-fi console turntable perched on splayed tapered brass-tipped legs, procedural walnut/teak/ash grain fills, woven olive speaker grille patterns, atomic starburst and cantilevered boomerang dividers, elevation furniture schematics, and an interactive SVG room frequency-response curve—zero external images or paid raster generation.

## Shapes
- Border radius: Softened modernist furniture geometry: 16px–22px gently contoured credenza frames (rounded-[20px]), 4px crisp architectural spec sheets, circular brass dials, and tactile pill selectors. (token: `full`)

## Components
- Brass-Rule Modernist Header (Sticky 74px architectural bar inside max-w-[1320px]; cleanly collapses into a warm linen-and-walnut mobile menu drawer on 390px viewports while keeping brand and Vinyl Audio toggle directly visible with zero horizontal overflow.)
- Hero & Interactive Wooden Hi-Fi Console Turntable (12-column balanced modernist split (5 cols typography / 7 cols interactive console credenza stage) inside max-w-[1320px]; stacks cleanly at 390px mobile with full-width proportional SVG turntable and wrap-friendly wood-veneer and LP controls.)
- Architectural Credenza & Speaker Collection (2×2 architectural grid (24px gutters) inside max-w-[1320px] with crisp elevation drawings; collapses neatly to 1 column on 390px mobile.)
- Atomic Geometry, Timber Craft & Color Harmony (3-column craft panels over a 5-chip horizontal swatch strip inside max-w-[1320px]; stacks cleanly to 1-column cards and responsive swatch grid on 390px mobile.)
- Listening Room Acoustics & Private Audition Desk (12-column split (7 cols interactive frequency schematic / 5 cols audition card) inside max-w-[1320px]; stacks cleanly on 390px mobile.)
- Deep Walnut Colophon & Showroom Footer (3-column balanced footer inside max-w-[1320px] on #2B1B14; stacks gracefully on 390px mobile.)

## Do's and Don'ts
- Don't: Strictly zero calendar years or decade numbers (never write 1950s, 1960s, 1958, 2024, 2025, 2026) anywhere in visible front-end copy or labels.
- Don't: No external font CDNs, remote .mp3/.wav audio files, third-party APIs, stock photo hotlinks, or paid raster image generation.
- Don't: No real mid-century furniture designers, real audio brands, or trademarked hardware silhouettes anywhere in code or copy.
- Don't: No auto-playing audio before user interaction; Web Audio synthesis must start strictly after a user click and expose an immediately visible top-bar Audio On/Off mute toggle.
- Don't: No washed-out low-contrast beige-on-cream text; maintain high WCAG contrast using #2B1B14 espresso ink and #5C3D2E walnut on #F6F1E5 warm linen.
- Don't: No hidden sections gated by opacity: 0 or clip-path IntersectionObserver traps; all sections must render visible on initial paint and respect prefers-reduced-motion.
- Don't: No source maps in dist/ (build.sourcemap: false) and always configure Vite with base: './'.
- Don't: Centralize all showroom furniture, veneers, vinyl voicings, acoustic presets, and copy in src/content.ts with zero horizontal overflow at 1440x900 desktop and 390x844 mobile.

## Motion
- Smooth mechanical tonearm pivot (520ms cubic-bezier(0.25, 1, 0.5, 1)) lowering the brushed-brass stylus onto the spinning 12-inch vinyl record whenever playback starts.
- Continuous vinyl platter rotation (calibrated visually to 33⅓ RPM vs 45 RPM) paired with softly swaying twin backlit VU meters driven by live Web Audio envelope data.
- Instantaneous smooth timber veneer re-skinning across the credenza cabinet and catalog schematics (260ms color and wood-grain transition).
- All sections render immediately visible on initial paint (never hidden behind opacity: 0 or clip-path reveal traps), and prefers-reduced-motion halts LP rotation and VU bounce while keeping all playback, audio, and veneer controls fully functional.

## Imagery
100% bespoke code-crafted architectural SVG and CSS textures: interactive mid-century wooden hi-fi console turntable perched on splayed tapered brass-tipped legs, procedural walnut/teak/ash grain fills, woven olive speaker grille patterns, atomic starburst and cantilevered boomerang dividers, elevation furniture schematics, and an interactive SVG room frequency-response curve—zero external images or paid raster generation.

## Tone
Warm, measured, architectural, and inviting—focused on timber grain, acoustic resonance, speaker baffle weave, and listening-room calm, with strictly zero calendar years or decade dates.

---
— Prompt by VibeFather · https://vibefather.ai/t/mid-century-modern-hi-fi-showroom · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
