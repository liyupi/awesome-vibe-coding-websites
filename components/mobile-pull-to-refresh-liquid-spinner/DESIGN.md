---
name: "Mobile Pull-to-Refresh Liquid Spinner"
rounded: "full"
colors:
  pure_studio_canvas: "#FFFFFF"
  frosted_glass_feed_surface: "#F8FAFC"
  crisp_card_porcelain: "#FFFFFF"
  deep_slate_ink: "#0F172A"
  calibrated_slate_muted: "#64748B"
  liquid_cobalt_core: "#2563EB"
  optical_cyan_glint: "#0EA5E9"
  detent_armed_emerald: "#10B981"
  architectural_hairline_rim: "#E2E8F0"
typography:
  feed_header_title_card_titles_trigger_pull_action_pill_and_controls_code_drawer_headings: { family: "Plus Jakarta Sans", weights: [500, 600, 700] }
  tabular_pull_depth_readout_e_g_66_84_px_tension_percentage_badge_relative_feed_timestamps_and_copyable_tsx_code_viewer: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Full-viewport 100dvh flex-centered studio stage with minimum 24px outer breathing room on mobile and generous gallery whitespace on 1440x900 desktop; standalone mobile feed component fixed at max-w-[380px] w-full with 20px internal header padding and 12px card stack rhythm."
radius: "32px outer floating glass feed surface, 20px inner feed cards, 9999px full pills for the Trigger Pull trigger, status badge, and collapsed bottom-right Controls & Code corner pill."
---

# Mobile Pull-to-Refresh Liquid Spinner — Design System

## Overview
A zero-chrome minimalist studio stage showcasing ONE atomic Mobile Pull-to-Refresh Liquid Droplet Spinner component for [BRAND] ('[FEED_TITLE]', liquid accent [ACCENT_HEX], detachment threshold [PULL_THRESHOLD]px) centered on a pure #FFFFFF white canvas (with optional #07090E obsidian toggle in the collapsed corner drawer). Features a translucent glass floating mobile feed card (no fake phone frame), an SVG gooey metaball liquid meniscus that stretches elastically under pointer/touch drag or one-tap Trigger Pull, rubber-band resistance physics, a tactile threshold tick arc, smooth morph into a spinning precision ring and emerald completion badge, and a collapsed bottom-right Controls & Code corner pill tagged with data-vf-stage-chrome containing copyable React/Tailwind/shadcn TSX.

- Audience: Design engineers, mobile UI specialists, and React developers seeking a production-ready tactile pull-to-refresh micro-interaction with real spring physics and SVG metaball fluid morphing.
- Tone: Optical frosted-glass clarity meets tactile industrial precision: crisp porcelain studio surfaces, specular cobalt-azure fluid highlights, responsive rubber-band spring detents, and uncluttered craftsmanship.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Pure Studio Canvas** `#FFFFFF` — Default zero-chrome full-viewport minimalist gallery canvas (switchable to Obsidian #07090E inside the collapsed corner Controls popover)
- **Frosted Glass Feed Surface** `#F8FAFC` — Translucent glass mobile feed shell and recessed liquid well chamber with subtle inner top specular highlight
- **Crisp Card Porcelain** `#FFFFFF` — Individual interactive mobile dispatch cards with layered soft drop shadow and 1px hairline border
- **Deep Slate Ink** `#0F172A` — Primary feed titles, headline copy, and high-contrast numeric indicators (WCAG AAA on white)
- **Calibrated Slate Muted** `#64748B` — Relative timestamps ('Just now', '3m ago'), subtle drag cue labels, and secondary card summaries
- **Liquid Cobalt Core** `#2563EB` — Primary SVG metaball liquid droplet body, meniscus bridge, and active Trigger Pull emphasis (driven by [ACCENT_HEX])
- **Optical Cyan Glint** `#0EA5E9` — Secondary fluid gradient lobe, droplet specular rim highlight, and spinning precision arc tail
- **Detent Armed Emerald** `#10B981` — Threshold-crossed armed pulse ring, tactile tick lock-in highlight, and 'Synced' completion check burst
- **Architectural Hairline Rim** `#E2E8F0` — 1px glass surface borders, recessed pull-track calibration ruler ticks, and divider rules

## Typography
- **Feed header title, card titles, Trigger Pull action pill, and Controls/Code drawer headings** — Plus Jakarta Sans (OFL), weights 500/600/700. Self-host the font files.
- **Tabular pull-depth readout (e.g. '66 / 84 px'), tension percentage badge, relative feed timestamps, and copyable TSX code viewer** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Full-viewport 100dvh flex-centered studio stage with minimum 24px outer breathing room on mobile and generous gallery whitespace on 1440x900 desktop; standalone mobile feed component fixed at max-w-[380px] w-full with 20px internal header padding and 12px card stack rhythm.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% crisp code-drawn SVG metaball liquid graphics, specular droplet highlights, calibrated hairline pull-ruler ticks, minimalist geometric monogram avatars for fictional feed authors, and lucide-react icons. Zero external bitmap downloads or stock images.

## Shapes
- Border radius: 32px outer floating glass feed surface, 20px inner feed cards, 9999px full pills for the Trigger Pull trigger, status badge, and collapsed bottom-right Controls & Code corner pill. (token: `full`)

## Components
- Pure Zero-Chrome Studio Stage (min-h-[100dvh] w-full flex items-center justify-center p-4 sm:p-8 relative overflow-hidden select-none on pure flat studio background.)
- Floating Mobile Glass Feed & Elastic Liquid Pull-Header (w-full max-w-[380px] rounded-[32px] border border-slate-200/90 bg-slate-50/85 backdrop-blur-xl shadow-[0_24px_64px_-20px_rgba(15,23,42,0.16),0_2px_8px_rgba(15,23,42,0.05)] overflow-hidden relative; top sticky glass bar (px-5 py-4), elastic SVG liquid well container dynamically sized by spring height (0px to 132px), and pointer-draggable feed list (px-3.5 pb-4 space-y-2.5 cursor-grab active:cursor-grabbing touch-none).)
- Collapsed Corner Controls & Code Pill (fixed bottom-4 right-4 z-40 with data-vf-stage-chrome attribute; compact h-10 rounded-full pill bar with 1px hairline border, backdrop-blur-md, and subtle shadow; popover and code drawer open upward from bottom-16 right-4 without ever shifting the centered component.)

## Do's and Don'ts
- Don't: Do not add any top page header, navigation bar, hero marketing headline, descriptive blurb, sidebar, or page footer outside the centered atomic component.
- Don't: Do not draw a fake smartphone bezel, hardware notch, Dynamic Island, battery/signal status bar, or any recognizable commercial device silhouette.
- Don't: Do not hardcode any calendar year (such as 2024, 2025, 2026, or 2027) or calendar date anywhere in UI copy, feed timestamps, code comments, or sample data; use relative times only ('Just now', '3m ago').
- Don't: Do not leave the Controls popover or Code drawer expanded on initial load; both must start strictly collapsed inside the bottom-right corner pill carrying data-vf-stage-chrome.
- Don't: Do not hide the liquid droplet completely at 0px on initial page load; open in the poised showcase pull state (~76% tension) so the signature elastic liquid metaball bridge is immediately visible on first paint and remains seamlessly interactive on drag or click.
- Don't: Do not load external CDN fonts, scripts, stylesheets, or remote images; bundle all Fontsource fonts and SVG graphics locally with zero external network requests.
- Don't: Do not emit source maps in production (sourcemap: false) and do not copy src/ files into dist/.
- Don't: Do not auto-play Web Audio on page load or throw AudioContext errors; synthesize sounds strictly after explicit user toggle.
- Don't: Do not mention real social apps, real brands, or VibeFather anywhere in the UI copy.

## Motion
- Real-time rubber-band drag curve (y = maxPull * (1 - exp(-dy / resistance))) translating pointer or touch vertical drag directly into liquid well expansion and SVG metaball filament elongation
- SVG gooey metaball bridge uniting the top ceiling meniscus and descending cobalt-cyan liquid bead with dynamic neck thinning and clean pinch-off at [PULL_THRESHOLD]px
- Spring-damper release choreography (configurable stiffness/damping via Controls) morphing the detached droplet into a crisp 28px dual-arc precision spinner, then an emerald checkmark pop, then sliding a fresh feed card into index 0
- Initial showcase poised state: opens with the liquid droplet gracefully suspended at 76% pull tension (gentle subtle breathing oscillation) so the elastic liquid bridge and tactile tick ruler are immediately legible at frame 0, releasing smoothly into full interactive control on first drag or click

## Imagery
100% crisp code-drawn SVG metaball liquid graphics, specular droplet highlights, calibrated hairline pull-ruler ticks, minimalist geometric monogram avatars for fictional feed authors, and lucide-react icons. Zero external bitmap downloads or stock images.

## Tone
Optical frosted-glass clarity meets tactile industrial precision: crisp porcelain studio surfaces, specular cobalt-azure fluid highlights, responsive rubber-band spring detents, and uncluttered craftsmanship.

---
— Prompt by VibeFather · https://vibefather.ai/t/mobile-pull-to-refresh-liquid-spinner · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
