---
name: "Mobile App Feature Sizzle Reel FX"
rounded: "full"
colors:
  frosted_daylight_canvas: "#F7F8FA"
  elevated_studio_card: "#FFFFFF"
  expressive_indigo: "#4F46E5"
  vivid_mint_emerald: "#10B981"
  kinetic_coral_punch: "#F43F5E"
  rating_burst_amber: "#F59E0B"
  editorial_charcoal_ink: "#0F172A"
  dark_neon_ground: "#080A10"
  muted_slate_caption: "#64748B"
typography:
  kinetic_hook_headline_feature_cut_titles_finale_cta: { family: "Plus Jakarta Sans Variable", weights: [600, 700, 800] }
  cut_indices_01_02_03_sprint_timer_timecode_code_drawer: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Full-viewport 100vw x 100vh zero-margin kinetic stage occupying 85%+ of viewport; disciplined typographic framing keeping oversized headlines, animated mobile UI micro-cards, and Act 3 star burst cleanly centered inside safe margins on both 1440x900 desktop and 390x844 mobile; compact floating transport/control dock pinned at fixed bottom-4 right-4."
radius: "Floating geometric mobile UI cards 28px (pure minimalist rounded geometry, zero phone hardware notches or side buttons), tonal feature pills and generic Download Free CTA badge 9999px capsule, bottom-right studio chrome pill 9999px, collapsible Controls/Export/Code drawers 20px."
---

# Mobile App Feature Sizzle Reel FX — Design System

## Overview
A full-viewport 60fps fast-paced 3-act mobile app launch sizzle reel motion studio for [BRAND] occupying 85%+ of the viewport with dual Bright Daylight Editorial (#F7F8FA) and Dark Neon (#080A10) themes plus Transparent Alpha compositing. Across a deterministic 9.0-second loop: Act 1 slams the kinetic hook headline [HOOK_HEADLINE] into a spring-bouncing geometric mobile UI card; Act 2 quick-cuts via crisp tonal swipe wipes across three animated feature micro-cards ([FEATURE_ONE], [FEATURE_TWO], [FEATURE_THREE]); Act 3 lands with a bold generic Download Free badge and an animated 4.9-star rating burst with subtle procedural Web Audio whooshes and chimes. Features Play/Pause + timeline scrubber with 3-act ticks, live customization, genuine client-side 60fps WebM and 2x PNG exports, and synchronized Web Canvas / HyperFrames / Remotion code inside a compact bottom-right data-vf-stage-chrome floating dock.

- Audience: Mobile app makers, growth marketers, indie founders, and motion designers creating punchy launch sizzle reels and feature teasers locally in the browser.
- Tone: High-energy daylight editorial clarity, expressive tonal pill color accents, razor-sharp kinetic timing, and tactile launch polish.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Frosted Daylight Canvas** `#F7F8FA` — Primary bright editorial daylight studio stage background occupying 85%+ of viewport in Daylight mode
- **Elevated Studio Card** `#FFFFFF` — Crisp frosted-white floating mobile UI hero and feature micro-cards with soft diffused studio shadows
- **Expressive Indigo** `#4F46E5` — Primary vivid tonal accent ([ACCENT_HEX]) for Act 1 highlight badge, Act 2 first swipe wipe, and primary interactive UI highlights
- **Vivid Mint Emerald** `#10B981` — Tonal secondary accent for Act 2 second swipe cut, focus progress rings, and live sync active dots
- **Kinetic Coral Punch** `#F43F5E` — High-energy accent for Act 2 third swipe wipe, speed tag badges, and spark accents
- **Rating Burst Amber** `#F59E0B` — Warm golden five-star rating pop burst and celebratory geometric confetti sparks in Act 3
- **Editorial Charcoal Ink** `#0F172A` — Razor-sharp kinetic hook headlines, oversized cut numbers, and generic Download Free pill fill in Daylight mode
- **Dark Neon Ground** `#080A10` — Deep matte obsidian backdrop when switched to Dark Neon dual-theme mode
- **Muted Slate Caption** `#64748B` — Secondary feature sub-captions, rating review count ('18.4k Reviews'), and subtle timeline indicators

## Typography
- **Kinetic Hook Headline, Feature Cut Titles & Finale CTA** — Plus Jakarta Sans Variable (OFL), weights 600/700/800. Self-host the font files.
- **Cut Indices (01/02/03), Sprint Timer, Timecode & Code Drawer** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Full-viewport 100vw x 100vh zero-margin kinetic stage occupying 85%+ of viewport; disciplined typographic framing keeping oversized headlines, animated mobile UI micro-cards, and Act 3 star burst cleanly centered inside safe margins on both 1440x900 desktop and 390x844 mobile; compact floating transport/control dock pinned at fixed bottom-4 right-4.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% original procedural Canvas 2D kinetic typography, tonal angled swipe wipes, sculpted frosted geometric mobile UI micro-cards (zero real smartphone bezels or hardware cutouts), animated waveform/radial-ring/sync-bar graphics, crisp generic Download Free badge, and golden star-burst particles. Zero external images or brand trademarks.

## Shapes
- Border radius: Floating geometric mobile UI cards 28px (pure minimalist rounded geometry, zero phone hardware notches or side buttons), tonal feature pills and generic Download Free CTA badge 9999px capsule, bottom-right studio chrome pill 9999px, collapsible Controls/Export/Code drawers 20px. (token: `full`)

## Components
- Full-Viewport 60fps 3-Act Sizzle Reel Stage (Fixed 100vw x 100vh canvas scaled sharply with devicePixelRatio (capped at 2x) and 0px horizontal overflow. Adaptive kinetic typography sizing and card scale ensure dramatic full-bleed framing at 1440x900 desktop and crisp centered composition with zero text clipping at 390x844 mobile.)
- Floating Bottom-Right Studio Chrome & 3-Act Transport Pill (data-vf-stage-chrome) (Fixed outer container at fixed bottom-4 right-4 z-50 with exact HTML attribute data-vf-stage-chrome='true'. Adaptive 44px frosted pill (light frosted white/92 in Daylight mode, smoked obsidian/90 in Dark Neon mode) constrained to max-w-[calc(100vw-32px)] so 390px mobile maintains 0px overflow.)
- Collapsible Controls, Export & Code Drawers (Anchored at absolute bottom-14 right-0 above the floating chrome pill with widths w-[min(356px,calc(100vw-32px))] (Controls/Export) and w-[min(520px,calc(100vw-32px))] (Code), max-h-[72vh] overflow-y-auto, adaptive Daylight/Dark frosted glass styling, 0px horizontal overflow on 390px mobile.)

## Do's and Don'ts
- Don't: Never mention commercial app store names, smartphone maker brands, mobile operating systems, or payment processors anywhere in titles, slugs, badges, presets, UI copy, or generated code; use only generic 'Download Free' / 'Get the App' wording.
- Don't: Never draw recognizable commercial smartphone hardware silhouettes—no notches, dynamic islands, branded camera bumps, home bars, or simulated OS status bars; render all floating UI screens as pure geometric rounded frosted cards.
- Don't: Do not surround the full-viewport 3-act motion stage with permanent sidebars, top marketing navbars, pricing blocks, hero paragraphs, or stage footers; the motion canvas must occupy 85%+ of the viewport.
- Don't: Always wrap the compact bottom-right floating transport pill and collapsible Controls/Export/Code drawers inside one outer fixed bottom-4 right-4 container bearing data-vf-stage-chrome='true', keeping all drawers collapsed by default on load.
- Don't: Place the optional [CREDIT] link strictly inside the bottom of the collapsible Controls drawer (within data-vf-stage-chrome), never on the motion studio stage.
- Don't: Do not display any calendar dates, years, or dated release notices anywhere on the UI cards, headlines, or code snippets.
- Don't: Do not start Web Audio foley before a user click gesture; keep audio muted by default with an obvious toggle.
- Don't: Do not load external fonts, scripts, images, stock videos, or audio files; maintain zero runtime network requests.
- Don't: Do not mock PNG or WebM exports; implement genuine 2x high-DPI Canvas toBlob PNG downloads and real 60fps captureStream MediaRecorder WebM loop exports honoring Solid vs Transparent Alpha mode.
- Don't: No competitor names anywhere in copy, code, or metadata, and no source maps in production build (base: './', build.sourcemap: false).

## Motion
- Deterministic 9.0-second 3-act seamless loop driven purely by elapsed time t in renderSizzleFrame(t): Act 1 (t=0.00s..2.70s) snaps [HOOK_HEADLINE] into view with staggered 120ms word slams and cubic overshoot while a sculpted geometric mobile UI hero card springs upward from the bottom edge with elastic settle and live animated progress bars.
- Act 2 Cut A (t=2.70s..3.85s): a crisp angled Expressive Indigo tonal swipe curtain slices left-to-right across the canvas, revealing oversized index '01', bold kinetic title [FEATURE_ONE], and an animated voice-capture waveform micro-card with popping task chips.
- Act 2 Cut B (t=3.85s..5.00s): a Vivid Emerald diagonal swipe wipe slices right-to-left revealing index '02', [FEATURE_TWO], and an animated radial focus-sprint ring card with ticking tabular countdown ('24:59', zero calendar dates).
- Act 2 Cut C (t=5.00s..6.20s): a Kinetic Coral vertical wipe unveils index '03', [FEATURE_THREE], and an animated live team presence card featuring geometric initials pills and a sweeping sync progress indicator.
- Act 3 Finale (t=6.20s..9.00s): a snappy radial reveal settles onto the [BRAND] geometric monogram, compact floating UI preview chip, bold generic 'Download Free' pill badge with downward arrow bounce, and a 4.9-star rating burst where 5 golden stars (#F59E0B) pop sequentially (80ms stagger) launching 16 subtle geometric radial sparks before easing smoothly back to t=0.00s.
- Under prefers-reduced-motion: reduce, auto-playback pauses neatly at t=7.40s displaying the complete Act 3 brand lockup, Download Free badge, and 4.9-star rating burst cleanly while keeping timeline scrubbing and exports fully operational.

## Imagery
100% original procedural Canvas 2D kinetic typography, tonal angled swipe wipes, sculpted frosted geometric mobile UI micro-cards (zero real smartphone bezels or hardware cutouts), animated waveform/radial-ring/sync-bar graphics, crisp generic Download Free badge, and golden star-burst particles. Zero external images or brand trademarks.

## Tone
High-energy daylight editorial clarity, expressive tonal pill color accents, razor-sharp kinetic timing, and tactile launch polish.

---
— Prompt by VibeFather · https://vibefather.ai/t/mobile-app-feature-sizzle-reel-fx · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
