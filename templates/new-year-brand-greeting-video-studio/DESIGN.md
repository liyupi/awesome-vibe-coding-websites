---
name: "New Year Brand Greeting Video Studio"
rounded: "full"
colors:
  obsidian_stage: "#07080D"
  smoked_slate: "#11131C"
  elevated_graphite: "#181B27"
  hairline_bronze: "#2E271E"
  champagne_gold: "#E8C476"
  imperial_vermilion: "#DC3522"
  warm_ivory: "#F6F1E6"
  muted_pewter: "#9E9688"
  emerald_signal: "#2FD49B"
typography:
  editorial_display_canvas_greeting: { family: "Cormorant Garamond", weights: [500, 600, 700] }
  studio_ui_body_copy: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  broadcast_timecode_spec_labels: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Compact precision studio rhythm: 56px top command bar on desktop (52px on mobile), 16px outer studio padding on desktop (12px on mobile), 1px structural hairlines separating stage and right 392px inspector rail, and 24px-32px vertical cadence for the Theme Presets and Technical Spec bands below the main studio fold."
radius: "Crisp architectural radii: 12px for the main cinema stage frame and preset cards, 8px for segmented controls, inputs, and action buttons, and 9999px for chapter indicator pills and status badges."
---

# New Year Brand Greeting Video Studio — Design System

## Overview
Build a production-grade New Year brand and personal greeting video studio for [BRAND] using a deterministic 60fps renderAt(t) Canvas 2D engine. Visitors immediately see a breathtaking, fully composed celebratory hero video playing live on load, customize their brand name, monogram SVG/Canvas emblem, greeting headline, tagline, and edition caption, switch across five cinema-grade New Year visual themes (Champagne Gold Fireworks, Obsidian Silk Ribbon, Vermilion Foil, Editorial Swiss, Starlight Burst), toggle between 16:9 widescreen and 9:16 vertical social formats with safe-zone overlays, hear a procedural Web Audio orchestral chime score with an instant mute toggle, share state via #wish= URL hashes, and export watermark-free 60fps WebM videos and crisp 2x PNG posters entirely offline in the browser. All copy must remain evergreen with zero calendar years or specific dates.

- Audience: Design studios, luxury houses, agencies, founders, independent creators, and marketing teams producing polished New Year video greetings for social feeds, newsletters, and client sends.
- Tone: Haute editorial, serene, architectural, celebratory, and precision-engineered like a Swiss color-grading suite.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Obsidian Stage** `#07080D` — Primary full-viewport cinema canvas floor and studio backdrop
- **Smoked Slate** `#11131C` — Inspector rail, transport deck, and theme preset card surfaces
- **Elevated Graphite** `#181B27` — Interactive input wells, segmented pill tracks, and hover surfaces
- **Hairline Bronze** `#2E271E` — Precision 1px structural borders, timeline ticks, and subtle gilded dividers
- **Champagne Gold** `#E8C476` — Primary celebratory accent, active selection states, firework trails, and gilded highlights
- **Imperial Vermilion** `#DC3522` — Secondary celebratory accent, live recording indicator, Vermilion Foil theme silk, and Swiss grid rules
- **Warm Ivory** `#F6F1E6` — High-contrast primary UI copy and headline typography on dark cinema surfaces
- **Muted Pewter** `#9E9688` — Secondary metadata, monospace timecodes, and inspector field hints (WCAG AA compliant)
- **Emerald Signal** `#2FD49B` — Export-complete confirmation states and Starlight Burst aurora accent

## Typography
- **Editorial Display & Canvas Greeting** — Cormorant Garamond (OFL), weights 500/600/700. Self-host the font files.
- **Studio UI & Body Copy** — Plus Jakarta Sans (OFL), weights 400/500/600/700. Self-host the font files.
- **Broadcast Timecode & Spec Labels** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Compact precision studio rhythm: 56px top command bar on desktop (52px on mobile), 16px outer studio padding on desktop (12px on mobile), 1px structural hairlines separating stage and right 392px inspector rail, and 24px-32px vertical cadence for the Theme Presets and Technical Spec bands below the main studio fold.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% deterministic procedural Canvas 2D cinema visuals and crisp inline vector SVG monogram emblems: multi-stage golden willow fireworks with additive ember sparks, layered iridescent silk Bezier ribbons, stamped 24k gold-foil guilloche rosettes over deep vermilion lacquer, Swiss typographic architectural blinds on alabaster paper, and orbital astrolabe starburst comets. Zero external bitmaps, zero stock photos, zero emoji.

## Shapes
- Border radius: Crisp architectural radii: 12px for the main cinema stage frame and preset cards, 8px for segmented controls, inputs, and action buttons, and 9999px for chapter indicator pills and status badges. (token: `full`)

## Components
- Top Broadcast Command Bar (Sticky full-width 56px top header (#07080D/95 with backdrop blur and 1px bottom border #2E271E). On 390px mobile, condenses cleanly into a single 52px bar displaying the monogram + compact title on the left and icon-labeled Audio Mute, Share, and Export buttons (>=44px tap targets) on the right with zero horizontal overflow.)
- Live Cinema Stage & Deterministic Timeline Deck (Left/center primary column (~66% width on 1440px desktop) inside an obsidian cinema bay with subtle radial bronze spotlight vignette and hairline drafting-grid corners. In 16:9 mode the canvas fills the stage width cleanly at 16:9; in 9:16 mode it centers gracefully at vertical portrait proportions (max-h-[640px] on desktop, max-h-[420px] on mobile) with optional dashed Reels/Shorts safe-zone guides. On 390px mobile, stacks at the top of the page above the tabbed inspector.)
- Studio Director Inspector Rail (Fixed 396px right rail on desktop (>=1024px) styled in Smoked Slate (#11131C) with 1px Hairline Bronze (#2E271E) left divider, internal scroll if needed, and clear 14px–16px vertical rhythm. On mobile (<1024px), transforms seamlessly into a full-width panel directly beneath the canvas stage with sticky 4-tab bar (>=44px tap targets) so users switch controls effortlessly without long scrolling.)
- Curated Studio Scenarios & Five-Theme Gallery (5-column responsive grid on 1440px desktop (2-column on tablet, 1-column horizontal snap or clean vertical stack on 390px mobile) within a max-w-[1400px] container with generous 24px padding and crisp 1px #2E271E card borders.)
- Export Architecture Strip & Studio Footer (4-column grid on desktop collapsing to 2x2 on tablet and 1-column on mobile, separated by 1px Hairline Bronze borders above a compact 64px footer.)

## Do's and Don'ts
- Don't: NEVER include hardcoded calendar years (such as 2024, 2025, 2026, 2027, 2028) or specific calendar dates (such as Jan 1, Dec 31, January 1) anywhere in UI labels, starter presets, canvas drawings, default variables, or export filenames. Keep all copy strictly evergreen ('Happy New Year', 'New Year Edition', 'Midnight Greetings').
- Don't: NEVER open on a blank, black, or faded-out canvas frame. Initialize playback at t = 3.20s (and keep t = 0.00s visibly composed with atmospheric backdrop, frame, and illuminated emblem) so frame zero and every screenshot look museum-grade.
- Don't: NEVER use real commercial brand names, trademarks, or VibeFather branding inside the studio UI or starter presets (except the optional [CREDIT] footer link).
- Don't: NEVER make network requests, load CDN scripts/fonts (no fonts.googleapis.com), or use external video/audio/image files.
- Don't: NEVER ship source maps (set build.sourcemap: false in vite.config.ts) and always use base: './' with relative asset paths.
- Don't: NEVER use generic blue-purple AI gradients, heavy blurry glassmorphism boxes, or emoji icons in buttons or labels.
- Don't: NEVER allow horizontal overflow on 390x844 mobile or clip text inside either 16:9 or 9:16 canvas aspect ratios.
- Don't: NEVER start Web Audio AudioContext automatically before a user gesture, and never throw console errors if MediaRecorder or AudioContext is restricted in headless environments.
- Don't: NEVER hide sections with clip-path or opacity: 0 waiting for IntersectionObserver triggers; keep all sections visible immediately.
- Don't: Always write ASSETS.md at the project root listing all self-hosted fonts, icon library licenses, and procedural Canvas/Web Audio engines.

## Motion
- Deterministic 60fps Canvas 2D renderAt(t) loop running across an 8.0-second cycle (selectable 6s, 8s, 10s), initialized at t = 3.20s so frame zero immediately displays the full forged monogram, illuminated greeting typography, and peak celebratory fireworks or ribbons.
- Smooth chapter easing (cubic-bezier 0.22, 1, 0.36, 1) for monogram foil sheen sweeps, headline tracking settle, silk ribbon parametric phase waves, and firework burst gravity decay.
- Tactile 160ms transitions on theme swatches, aspect ratio stage morphing (16:9 widescreen to 9:16 vertical container scaling), and subtle hover elevation on brand preset cards.
- Full prefers-reduced-motion compliance: when reduced motion is active, the studio pauses automatically at the iconic t = 3.20s hero composition while keeping manual timeline scrubbing, theme switching, and PNG/WebM export fully functional.

## Imagery
100% deterministic procedural Canvas 2D cinema visuals and crisp inline vector SVG monogram emblems: multi-stage golden willow fireworks with additive ember sparks, layered iridescent silk Bezier ribbons, stamped 24k gold-foil guilloche rosettes over deep vermilion lacquer, Swiss typographic architectural blinds on alabaster paper, and orbital astrolabe starburst comets. Zero external bitmaps, zero stock photos, zero emoji.

## Tone
Haute editorial, serene, architectural, celebratory, and precision-engineered like a Swiss color-grading suite.

---
— Prompt by VibeFather · https://vibefather.ai/t/new-year-brand-greeting-video-studio · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
