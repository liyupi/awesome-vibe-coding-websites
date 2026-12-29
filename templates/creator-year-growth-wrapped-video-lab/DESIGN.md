---
name: "Creator Year Growth Wrapped Video Lab"
rounded: "full"
colors:
  cinema_obsidian: "#07060D"
  velvet_booth: "#110F1D"
  studio_graphite: "#1A172B"
  electric_magenta: "#FF2E93"
  luminous_cyan: "#00E5FF"
  solar_gold: "#FFC93C"
  ultra_violet: "#7C4DFF"
  stage_white: "#F8F7FF"
  studio_mist: "#A7A2C2"
typography:
  kinetic_video_titles_display_headings: { family: "Syne", weights: [600, 700, 800] }
  studio_ui_storyboard_copy: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  timecodes_rolling_odometers_metrics: { family: "JetBrains Mono", weights: [400, 500, 600, 700] }
spacing: "Precision 8px studio grid; 56px sticky top bar; above-the-fold desktop video lab stage occupies ~calc(100vh - 56px) (min 660px) pairing a fluid 1fr kinetic video screening stage + integrated bottom transport scrubber alongside a collapsible 360px right live-editor drawer; below-the-fold storyboard and analytics capped at max-w-[1380px] with 24px desktop / 16px mobile gutters."
radius: "Modern broadcast console geometry: 18px for the live video viewport frame, 14px for storyboard cards and bento panels, 10px for control groups and drawer sections, 9999px for aspect pills, chapter chips, and transport play button, framed by crisp 1px rgba(167, 162, 194, 0.16) hairline borders."
---

# Creator Year Growth Wrapped Video Lab — Design System

## Overview
[BRAND] is a browser-native annual growth recap dynamic video studio for [CREATOR_NAME] ([CREATOR_HANDLE]), running [CHANNEL_LABEL]. Creators customize audience gained, total views/reads, total likes/bookmarks, top three breakout works, and community milestones to play, scrub, and export a deterministic 60fps kinetic 9:16 vertical or 16:9 horizontal milestone data reel with rolling odometer counters, glowing rising sparkline charts, confetti bursts, procedural Web Audio synth beats, #wrapped= shareable URL hashes, 1-click 60fps WebM video recording, and crisp 2x PNG cover export.

- Audience: Independent creators, newsletter authors, video channel hosts, podcast producers, and indie publishers turning a 52-week audience growth cycle into a broadcast-grade social recap reel.
- Tone: Cinematic kinetic motion lab meets luminous celebration: high-contrast obsidian stage lit by electric magenta, cyan, and solar gold accents—punchy, tactile, data-authentic, zero generic marketing filler.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Cinema Obsidian** `#07060D` — Primary full-bleed studio backdrop and dark screening stage
- **Velvet Booth** `#110F1D` — Elevated transport console, live editor drawer, storyboard cards, and bento panels
- **Studio Graphite** `#1A172B` — Interactive control pills, timeline tracks, slider wells, and secondary buttons
- **Electric Magenta** `#FF2E93` — Primary vibrant accent, kinetic playhead, hero energy ribbons, and primary CTA buttons
- **Luminous Cyan** `#00E5FF` — Secondary energetic accent, glowing rising sparkline curve, audience velocity rings, and rim glow
- **Solar Gold** `#FFC93C` — Odometer peak highlights, #1 breakout work crown, milestone emblems, and confetti shimmer
- **Ultra Violet** `#7C4DFF` — Ambient volumetric stage glow, audio visualizer spectrum gradient, and active card aura
- **Stage White** `#F8F7FF` — High-contrast display typography and rolling odometer numerals
- **Studio Mist** `#A7A2C2` — Secondary telemetry captions, timecode readouts, and helper labels at WCAG AA contrast

## Typography
- **Kinetic Video Titles & Display Headings** — Syne (OFL), weights 600/700/800. Self-host the font files.
- **Studio UI & Storyboard Copy** — Plus Jakarta Sans (OFL), weights 400/500/600/700. Self-host the font files.
- **Timecodes, Rolling Odometers & Metrics** — JetBrains Mono (OFL), weights 400/500/600/700. Self-host the font files.

## Layout
- Spacing system: Precision 8px studio grid; 56px sticky top bar; above-the-fold desktop video lab stage occupies ~calc(100vh - 56px) (min 660px) pairing a fluid 1fr kinetic video screening stage + integrated bottom transport scrubber alongside a collapsible 360px right live-editor drawer; below-the-fold storyboard and analytics capped at max-w-[1380px] with 24px desktop / 16px mobile gutters.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% code-rendered broadcast motion graphics: deterministic HTML5 Canvas 2D kinetic reel with volumetric radial aurora lighting, subtle scanline/film-grain texture, vector badges, rolling odometer drums, glowing sparkline plots, and seeded particle confetti, paired with interactive SVG timeline analytics and custom inline SVG studio emblem. Zero external images or stock videos.

## Shapes
- Border radius: Modern broadcast console geometry: 18px for the live video viewport frame, 14px for storyboard cards and bento panels, 10px for control groups and drawer sections, 9999px for aspect pills, chapter chips, and transport play button, framed by crisp 1px rgba(167, 162, 194, 0.16) hairline borders. (token: `full`)

## Components
- Top Broadcast Studio Bar (Sticky 56px full-width header (z-40) over frosted Cinema Obsidian (rgba(7, 6, 13, 0.88) with backdrop-blur-md) and subtle magenta-cyan hairline border. On 390px mobile, top row keeps brand + Share + Audio + Customize buttons, while the 16:9 / 9:16 switcher and quick Export actions tuck neatly into a compact responsive second strip with >= 44px touch targets and zero horizontal overflow.)
- Kinetic Video Screening Stage, Timeline Transport & Live Editor Drawer (Two-column desktop studio grid (minmax(0, 1fr) 360px when drawer open, 1fr when collapsed) inside max-w-[1440px] centered container with 16px padding. The screening viewport centers the live Canvas cleanly inside a subtle studio frame (wide 16:9 canvas fills viewport width cleanly; switching to 9:16 vertical reel centers a crisp vertical theater frame at max height ~560px with glowing ambient halo matching the active theme so nothing overflows vertically). Transport bar docks flush beneath the canvas. On mobile (< 1024px), canvas and compact transport stack cleanly at full width while the Live Editor opens as a smooth slide-up drawer.)
- 5-Chapter Interactive Storyboard & Timecode Cue Strip (Centered max-w-[1380px] container with 5-column desktop / 2-column tablet / 1-column mobile grid (gap-3), Velvet Booth (#110F1D) cards with active Electric Magenta / Luminous Cyan progress bar along the bottom edge.)
- Audience Growth Sparkline & Breakout Works Ledger (Centered max-w-[1380px] responsive 12-column grid (lg:col-span-7 for sparkline chart card, lg:col-span-5 for Top 3 Breakout Works stack; single-column stack on mobile) with 20px gap and clean tabular typography.)
- Studio Lab Footer (Full-width top-bordered footer inside max-w-[1380px] centered container with clean flex-wrap layout and 28px vertical padding.)

## Do's and Don'ts
- Don't: Never include hardcoded calendar years (four-digit year numbers) or fixed calendar month/day dates anywhere in the UI, video frames, sparkline axes, sample copy, or exported PNG/WebM files; use evergreen labels like 'Annual Growth Wrapped', 'This Cycle', '52 Weeks', and 'C01–C12'.
- Don't: Never mention or render logos, names, or trademarks of real commercial social networks, video sites, newsletter hosts, or streaming apps; use generic labels like 'Video Channel', 'Newsletter', 'Podcast Feed', and 'Community Hub'.
- Don't: Never render a blank, solid-black, or faded-out invisible frame at t = 0 or initial page load; the initial rendered frame must always be a vibrant, fully composed hero milestone frame.
- Don't: Never rely on any backend video encoder, external CDN, remote font, or external media URL; deterministic renderAt(t) playback, #wrapped= URL hash sharing, procedural Web Audio synthesis, 60fps MediaRecorder WebM recording, and 2x PNG cover download must run 100% offline in static dist/.
- Don't: Never load external .mp3/.wav audio assets or autoplay sound before the user's first interaction; synthesize all rhythmic synth pulses and chimes via Web Audio API behind an always-visible mute toggle.
- Don't: Never hide sections with clip-path inset or opacity:0 scroll observers that may leave content invisible; keep all content visible by default and treat animation purely as enhancement.
- Don't: Never output source maps in dist/ (build.sourcemap: false) or exceed 20 MB total dist/ size; ensure zero console errors and zero horizontal overflow on both 1440x900 desktop and 390x844 mobile.
- Don't: Never scatter creator defaults or presets across components; keep all default stats, breakout works, milestones, presets, palettes, and UI copy centralized in src/content.ts.
- Don't: Never mention VibeFather inside the site copy or variable defaults except the optional [CREDIT] footer link.

## Motion
- Deterministic 60fps requestAnimationFrame Canvas playback driven strictly by renderAt(ctx, w, h, t, state) across a 15.0s seamless loop with instant frame-accurate timeline scrubbing.
- Vertical rolling slot-machine odometer digit reels with spring overshoot settling cleanly onto exact customized audience, views/reads, and likes/bookmarks totals.
- Progressive glowing bezier sparkline path draw-in with trailing neon orb, pulsing velocity halo, and animated peak milestone pin.
- Seeded deterministic confetti physics burst in Chapter 5 so both real-time playback and backward/forward timeline scrubbing animate smoothly without jitter.
- Synced procedural Web Audio synth bassline pulse and chapter transition chime with animated micro-spectrum visualizer bars.
- Full prefers-reduced-motion compliance: pauses automatic playback on initial load while keeping the rich composed hero frame crisp and allowing manual chapter jumps, scrubbing, and instant PNG/WebM exports.

## Imagery
100% code-rendered broadcast motion graphics: deterministic HTML5 Canvas 2D kinetic reel with volumetric radial aurora lighting, subtle scanline/film-grain texture, vector badges, rolling odometer drums, glowing sparkline plots, and seeded particle confetti, paired with interactive SVG timeline analytics and custom inline SVG studio emblem. Zero external images or stock videos.

## Tone
Cinematic kinetic motion lab meets luminous celebration: high-contrast obsidian stage lit by electric magenta, cyan, and solar gold accents—punchy, tactile, data-authentic, zero generic marketing filler.

---
— Prompt by VibeFather · https://vibefather.ai/t/creator-year-growth-wrapped-video-lab · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
