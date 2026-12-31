---
name: "3D Swiss Mechanical Music Box Atelier"
rounded: "full"
colors:
  vellum_parchment: "#F5EFE4"
  linen_bench: "#EAE0CE"
  ivory_cardstock: "#FDFBF6"
  walnut_ink: "#221812"
  umber_muted: "#5E5146"
  burnished_gilt_brass: "#C59338"
  billiard_emerald: "#165242"
  burgundy_wax: "#8C2F39"
  blued_spring_steel: "#566370"
typography:
  display_headings_atelier_wordmark_lid_plaque_engraving_and_keepsake_title: { family: "Cormorant Garamond", weights: [500, 600, 700] }
  ui_controls_camera_pills_composer_tabs_finish_cards_and_body_text: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  musical_pitch_labels_g3_g6_bpm_readout_cylinder_degrees_mainspring_percentage_and_share_hash: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Full-viewport desktop split workspace (100dvh, zero body scroll bleed) with a 60px top atelier bar, 64% unobstructed 3D workbench stage on the left, and a 36% (440–490px) warm-ivory composer desk on the right separated by a 1px gilt hairline (#D9CBB4); generous 16–20px internal card padding and 8px tactile pill gaps. On viewports below 1024px, switch cleanly to a vertical scroll workspace with a 350–400px tall 3D hero viewport above a tabbed composer and cabinet sheet with 16px outer gutters."
radius: "Soft heirloom geometry: 12px for cards and drawer sheets, 999px pills for camera and melody selectors, 4px crisp chamfered tiles for the 18x32 pin-drum cells."
---

# 3D Swiss Mechanical Music Box Atelier — Design System

## Overview
Build a museum-grade interactive Three.js 3D Swiss cylinder mechanical music box and live melody pin composer for [BRAND], a fictional horological sound workshop in [WORKSHOP_CITY]. Visitors inspect and orbit an heirloom inlaid hardwood cabinet with a hinged beveled-crystal viewing lid, watch a rotating pinned brass cylinder pluck eighteen individually vibrating brushed-steel comb teeth alongside a spinning governor fan and brass winding key, compose or edit melodies on an interactive 18-by-32 pin-drum piano roll synced 1-to-1 with real Web Audio metallic bell synthesis, customize wood and velvet finishes with custom brass lid engraving, export an offline keepsake PNG card, and copy a shareable #melody= URL.

- Audience: Designers, creative developers, music enthusiasts, and collectors exploring interactive 3D craft and tactile Web Audio toys.
- Tone: Refined horological craft, warm parchment editorial precision, calm sensory delight — never cluttered or gimmicky.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Vellum Parchment** `#F5EFE4` — Primary warm-paper studio canvas, workbench backdrop, and light page surface
- **Linen Bench** `#EAE0CE` — Recessed drafting panels, piano-roll inactive cells, pill tracks, and subtle dividers
- **Ivory Cardstock** `#FDFBF6` — Elevated composer card, floating telemetry strip, modals, and legible footer credit chip
- **Walnut Ink** `#221812` — Primary high-contrast headings, body text, and deep walnut cabinet tone
- **Umber Muted** `#5E5146` — Secondary technical annotations, note labels, and captions (WCAG AA on parchment)
- **Burnished Gilt Brass** `#C59338` — 3D pinned brass cylinder, gears, winding key, active piano-roll pins, and inlaid borders
- **Billiard Emerald** `#165242` — Velvet cabinet lining, hero desk blotter accent, primary Play CTA, and active states
- **Burgundy Wax** `#8C2F39` — Playhead sweep needle, plucked tooth highlight glint, wax-seal stamp, and active indicators
- **Blued Spring Steel** `#566370` — 18-tooth acoustic steel comb, machined screws, and horological hairline accents

## Typography
- **Display headings, atelier wordmark, lid plaque engraving, and keepsake title** — Cormorant Garamond (OFL), weights 500/600/700. Self-host the font files.
- **UI controls, camera pills, composer tabs, finish cards, and body text** — Plus Jakarta Sans (OFL), weights 400/500/600/700. Self-host the font files.
- **Musical pitch labels (G3–G6), BPM readout, cylinder degrees, mainspring percentage, and share hash** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Full-viewport desktop split workspace (100dvh, zero body scroll bleed) with a 60px top atelier bar, 64% unobstructed 3D workbench stage on the left, and a 36% (440–490px) warm-ivory composer desk on the right separated by a 1px gilt hairline (#D9CBB4); generous 16–20px internal card padding and 8px tactile pill gaps. On viewports below 1024px, switch cleanly to a vertical scroll workspace with a 350–400px tall 3D hero viewport above a tabbed composer and cabinet sheet with 16px outer gutters.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% procedural Three.js 3D sculpture and high-resolution CanvasTexture surface craft with zero external bitmaps, HDRIs, or CDNs. Generate rich 512px–1024px procedural CanvasTextures in code for burled walnut, alpine cherry, and macassar ebony wood figure with inlaid marquetry pinstriping; circular watchmaker perlage graining on the gilt-brass bedplate; radial lathe-turned brushed brass on the cylinder; directional brushed spring steel on the 18 comb teeth; micro-nap billiard emerald and claret velvet felt inside the cabinet and on the workbench blotter; and a dynamically redrawn engraved brass nameplate mounted inside the hinged lid.

## Shapes
- Border radius: Soft heirloom geometry: 12px for cards and drawer sheets, 999px pills for camera and melody selectors, 4px crisp chamfered tiles for the 18x32 pin-drum cells. (token: `full`)

## Components
- Top Atelier Ledger Bar (Fixed 60px top strip on desktop (#FDFBF6 at 94% opacity with backdrop-blur and 1px #D9CBB4 bottom hairline), flex row with balanced left/center/right clusters. On 390px mobile, cleanly wrap into a compact 2-row header without overflowing horizontally or hiding button labels behind unlabeled icons.)
- Interactive 3D Mechanical Music Box Stage (Full-bleed responsive WebGL canvas sized via ResizeObserver with soft 5-light horological studio lighting (warm key DirectionalLight with 2048px PCFSoftShadowMap, skylight HemisphereLight, warm brass rim light, emerald velvet bounce light, specular comb fill light). Camera automatically adapts distance and FOV on narrow portrait viewports so the full cabinet, open lid, and winding key remain cleanly centered without clipping behind any overlay.)
- Horological Pin-Drum Composer & Cabinet Atelier Panel (Elevated Ivory Cardstock panel (#FDFBF6) with subtle linen sub-cards (#EAE0CE/55), crisp 1px borders (#D9CBB4), comfortable >=36px touch controls, and horizontally scrollable piano roll on mobile with sticky note-label column so every cell stays easy to tap on 390px screens.)
- Offline Keepsake Card Exporter & Atelier Footer Credit (Centered ivory modal sheet with backdrop dim on export trigger, containing live rendered keepsake preview, 'Download PNG (1600×1000)' primary emerald CTA, 'Copy Share Link' secondary brass CTA, and Close button. Footer credit sits in a dedicated padded footer strip with high contrast.)

## Do's and Don'ts
- Don't: Do NOT use real Swiss horology or music-box brand names, trademarks, crests, or copyrighted modern melodies.
- Don't: Do NOT hardcode any calendar years, foundation dates, or copyright years (such as 1865, 2025, 2026, or 2027) anywhere in the UI, brass plaque, keepsake export, or footer.
- Don't: Do NOT use PMREMGenerator, HalfFloatType/FloatType WebGL render targets, EffectComposer, or MeshPhysicalMaterial.transmission passes that risk black-screen WebGL crashes under software/headless Chromium.
- Don't: Do NOT load external CDNs, Google Fonts links, external HDRIs/EXRs, external audio MP3/WAV files, or third-party scripts/images — keep 100% of assets procedural or bundled locally.
- Don't: Do NOT create or resume Web Audio AudioContext before a user gesture; ensure zero browser console errors or autoplay warnings on initial load.
- Don't: Do NOT leave unlabeled cryptic icon-only buttons or unreadable low-contrast footer text floating over the 3D canvas, especially on 390x844 mobile.
- Don't: Do NOT include backend APIs, forms that submit externally, analytics, or source maps in the production dist/ build.
- Don't: Do NOT mention VibeFather anywhere in the UI or copy except the optional [CREDIT] slot in the subtle footer credit.

## Motion
- Continuous physics-driven cylinder rotation strictly synchronized to the 32-step playhead angle (0 to 2*PI radians per bar cycle).
- Per-tooth damped harmonic spring vibration on all 18 brushed-steel comb teeth whenever a protruding brass pin crosses the strike line, accompanied by a brief warm gilt/burgundy tip glint.
- Proportional angular velocity on the interlocking brass gear train and spinning twin-blade air-brake governor fan, with smooth inertia spin-down when paused or when mainspring reserve depletes.
- Smooth eased hinge articulation for the beveled-crystal viewing lid (74 degrees open by default; glides smoothly to 0 degrees closed with a subtle wooden latch settle).
- Animated quarter-turn butterfly winding key rotation synced with 3 tactile Web Audio ratchet clicks each time the user clicks Wind Key.
- Smooth cubic-eased camera transitions between Showcase, Comb Macro, Clockwork, and Top Bench presets while preserving full OrbitControls drag and zoom.
- Respect prefers-reduced-motion by disabling idle micro-sway, snapping camera preset changes immediately, and showing clean crisp tooth highlight pulses instead of rapid oscillation.

## Imagery
100% procedural Three.js 3D sculpture and high-resolution CanvasTexture surface craft with zero external bitmaps, HDRIs, or CDNs. Generate rich 512px–1024px procedural CanvasTextures in code for burled walnut, alpine cherry, and macassar ebony wood figure with inlaid marquetry pinstriping; circular watchmaker perlage graining on the gilt-brass bedplate; radial lathe-turned brushed brass on the cylinder; directional brushed spring steel on the 18 comb teeth; micro-nap billiard emerald and claret velvet felt inside the cabinet and on the workbench blotter; and a dynamically redrawn engraved brass nameplate mounted inside the hinged lid.

## Tone
Refined horological craft, warm parchment editorial precision, calm sensory delight — never cluttered or gimmicky.

---
— Prompt by VibeFather · https://vibefather.ai/t/3d-swiss-mechanical-music-box-atelier · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
