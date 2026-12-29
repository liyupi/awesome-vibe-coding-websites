---
name: "Floating 3D Social Comment Pop FX"
rounded: "full"
colors:
  daylight_porcelain_mist: "#EEF3FA"
  periwinkle_glass_wash: "#D4E2FF"
  warm_apricot_bloom: "#FFE0CC"
  frosted_acrylic_white: "#FFFFFF"
  deep_cobalt_ink: "#121B2E"
  cool_slate_caption: "#5B6B85"
  electric_iris: "#5B5CE6"
  coral_heart_pulse: "#FF4D6D"
  sunburst_highlighter: "#FFE066"
  obsidian_smoked_glass: "#0B0F1A"
typography:
  comment_body_author_names: { family: "Plus Jakarta Sans", weights: [500, 600, 700] }
  corner_dock_editor_controls: { family: "Inter", weights: [400, 500, 600] }
  author_handles_counters_code_export: { family: "JetBrains Mono", weights: [500, 700] }
spacing: "Zero-chrome 100vw x 100vh full-viewport studio stage (overflow-hidden). The responsive high-DPI canvas occupies at least 90% of the viewport with generous optical padding around the 3-card floating glass cluster so soft volumetric shadows never clip; the bottom-right corner dock sits 16px from viewport edges."
radius: "Generous tactile 28px squircle radii on the hero frosted card, 20px on floating reply cards, full 9999px pills on reaction badges and corner studio dock."
---

# Floating 3D Social Comment Pop FX — Design System

## Overview
A pure-stage 60fps 3D perspective floating frosted acrylic comment and reply thread motion FX studio with spring overshoot physics, animated keyword highlighter sweep, live reaction counter ticks, 16:9 and 9:16 framing, Light/Dark/Transparent stages, synthesized Web Audio bubble foley, real local 60fps WebM and 2x PNG export, and copyable Web, HyperFrames, and Remotion code snippets.

- Audience: Short-form video editors, podcast producers, founder storytellers, and SaaS marketing teams who need crisp, platform-neutral animated comment overlays ready to drop over footage without external desktop plugins.
- Tone: Luminous frosted-daylight editorial glass meets playful tactile studio motion — airy, crisp, optically layered, zero platform clutter.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Daylight Porcelain Mist** `#EEF3FA` — Primary Frosted Daylight studio canvas backdrop
- **Periwinkle Glass Wash** `#D4E2FF` — Upper-left luminous ambient refraction orb behind translucent acrylic cards
- **Warm Apricot Bloom** `#FFE0CC` — Lower-right warm tonal refraction orb adding expressive daylight depth
- **Frosted Acrylic White** `#FFFFFF` — Layered translucent card bodies (78%–88% opacity) and crisp 1.5px specular bevel highlights
- **Deep Cobalt Ink** `#121B2E` — Primary comment typography and high-contrast author display headings (WCAG AAA)
- **Cool Slate Caption** `#5B6B85` — Author @handles, secondary reply counts, and muted metadata pills
- **Electric Iris** `#5B5CE6` — Verified sparkle badge, procedural avatar ring gradient, and active upvote highlight
- **Coral Heart Pulse** `#FF4D6D` — Animated heart reaction pill fill, counter burst badge, and buoyant micro-heart particles
- **Sunburst Highlighter** `#FFE066` — Kinetic marker highlight stroke sweeping cleanly behind the key phrase inside the primary comment
- **Obsidian Smoked Glass** `#0B0F1A` — Alternate Dark Stage backdrop option toggled live from the studio dock

## Typography
- **Comment Body & Author Names** — Plus Jakarta Sans (OFL), weights 500/600/700. Self-host the font files.
- **Corner Dock & Editor Controls** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **Author Handles, Counters & Code Export** — JetBrains Mono (OFL), weights 500/700. Self-host the font files.

## Layout
- Spacing system: Zero-chrome 100vw x 100vh full-viewport studio stage (overflow-hidden). The responsive high-DPI canvas occupies at least 90% of the viewport with generous optical padding around the 3-card floating glass cluster so soft volumetric shadows never clip; the bottom-right corner dock sits 16px from viewport edges.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% procedural code-drawn HTML5 Canvas 2D frosted acrylic glass layers, soft multi-pass drop shadows, radial tonal ambient orbs, diagonal glass sheen reflections, abstract geometric gradient avatars (zero real human photos or real social brand logos), curved thread arcs, highlighter strokes, and buoyant heart particles. Zero external images or CDN requests.

## Shapes
- Border radius: Generous tactile 28px squircle radii on the hero frosted card, 20px on floating reply cards, full 9999px pills on reaction badges and corner studio dock. (token: `full`)

## Components
- Pure Full-Viewport 3D Frosted Comment Motion Stage (Full-screen locked viewport (w-screen h-screen overflow-hidden relative bg-[#EEF3FA] flex items-center justify-center transition-colors duration-300). The canvas adapts crisply to 16:9 or 9:16 logical frames scaled via devicePixelRatio so every frosted edge, highlight sweep, and comment line stays razor-sharp at both 1440x900 desktop and 390x844 mobile.)
- Corner Studio Control Dock (data-vf-stage-chrome) (Compact adaptive frosted pill bar (max-h-11 on desktop, crisp translucent surface with hairline border and backdrop-blur-md), folding neatly into two compact rows on 390px mobile without horizontal overflow.)
- Collapsible Live Comment & Style Drawer (inside data-vf-stage-chrome) (Fixed floating panel (w-[340px] max-w-[calc(100vw-32px)] max-h-[calc(100vh-96px)] overflow-y-auto right-4 bottom-16) with high-contrast adaptive surfaces and tidy field grouping.)
- Copyable Web / HyperFrames / Remotion Code Drawer (inside data-vf-stage-chrome) (Floating panel (w-[580px] max-w-[calc(100vw-32px)] max-h-[75vh]) with segmented framework tabs, JetBrains Mono scrollable code pane, and copy confirmation state.)

## Do's and Don'ts
- Don't: Do NOT surround the floating comment stage with top navigation headers, marketing sections, feature grids, or footers — keep at least 90% of the viewport dedicated to the pure frosted 3D motion stage.
- Don't: Do NOT forget data-vf-stage-chrome='true' on the corner control dock and its collapsible customization/code drawers so automated cover thumbnails and hover videos remain 100% chrome-free.
- Don't: Do NOT use or depict any real social media, messaging, video, or podcast platform names or logos anywhere in defaults, UI, canvas cards, or code snippets.
- Don't: Do NOT render any calendar dates, years, or date timestamps anywhere in the UI or comment cards (use neutral status pills such as 'FEATURED' or 'TOP REPLY' only).
- Don't: Do NOT make any external network requests — zero CDN fonts, zero remote avatars, zero remote images, zero external audio files.
- Don't: Do NOT fake PNG or WebM exports — 2x PNG must genuinely render and download a 2x resolution PNG (preserving true transparent alpha in Alpha mode) and 60fps WebM must genuinely record all 360 frames via MediaRecorder and download a playable .webm clip.
- Don't: Do NOT emit source maps in production (build.sourcemap: false) and always configure Vite with base: './'.
- Don't: Do NOT open on an empty blank stage — launch initial live playback at t = 0.64 so all three 3D frosted cards, the yellow highlight sweep, and rising micro-hearts are immediately visible, and freeze on crisp frame t = 0.72 under prefers-reduced-motion.

## Motion
- Deterministic 6.0-second (360-frame at 60fps) renderAt(t) timeline cycle with smooth drift-free scrubbing and clean loop return.
- Start initial live mount playback at t = 0.64 (and freeze at crisp showcase frame t = 0.72 under prefers-reduced-motion) so the first rendered view immediately presents all three tilted 3D acrylic cards, the swept yellow keyword highlight, and rising micro-hearts before cycling cleanly from t = 0.00.
- t = 0.00 to 0.20: Primary frosted hero card springs upward into center plane with damped elastic overshoot, slight 3D perspective skew/tilt settling, soft dynamic shadow expansion, and a diagonal white specular glass sheen sweeping across the bevel.
- t = 0.16 to 0.34: Two secondary reply cards (@devon_k upper-right and @sora_labs lower-left) pop into staggered background depth planes with delicate curved connecting thread hairlines and subtle inverse 3D tilt parallax.
- t = 0.30 to 0.50: Organic slightly slanted Sunburst Highlighter (#FFE066) sweeps left-to-right behind every wrapped line fragment matching [HIGHLIGHT_PHRASE] without shifting text layout.
- t = 0.46 to 0.80: Heart reaction pill bounces with spring pop, tabular counter rolls smoothly from 76% to 100% of [REACTION_COUNT] while buoyant coral hearts and iris sparkles drift upward along deterministic sine curves; continuous gentle 3D hover float breathes across all depth planes.

## Imagery
100% procedural code-drawn HTML5 Canvas 2D frosted acrylic glass layers, soft multi-pass drop shadows, radial tonal ambient orbs, diagonal glass sheen reflections, abstract geometric gradient avatars (zero real human photos or real social brand logos), curved thread arcs, highlighter strokes, and buoyant heart particles. Zero external images or CDN requests.

## Tone
Luminous frosted-daylight editorial glass meets playful tactile studio motion — airy, crisp, optically layered, zero platform clutter.

---
— Prompt by VibeFather · https://vibefather.ai/t/floating-3d-social-comment-pop-fx · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
