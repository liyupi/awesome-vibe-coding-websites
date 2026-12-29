---
name: "Creator Subscribe Bell CTA Overlay FX"
rounded: "full"
colors:
  studio_obsidian: "#080B12"
  refractive_glass_surface: "#182032"
  porcelain_ink: "#F8FAFC"
  signal_coral: "#FF4D5A"
  chime_amber: "#F59E0B"
  verified_mint: "#10B981"
  cobalt_rim: "#3B82F6"
  chroma_broadcast_green: "#00B140"
typography:
  display_ui: { family: "Plus Jakarta Sans", weights: [500, 600, 700, 800] }
  tabular_numbers_code: { family: "JetBrains Mono", weights: [500, 600, 700] }
spacing: "Full-viewport 100vw x 100vh lock with zero scrollbars; the 16:9 logical motion stage (1920x1080) fills 85%+ of the viewport centered cleanly, while the compact corner control dock sits 16px inset from the bottom-right viewport edge."
radius: "Outer lower-third glass card uses 32px pill-rounded corners; internal Subscribe and Like buttons use full capsule 999px radius; avatar emblem uses a soft 24px squircle; corner studio dock uses 16px glass radius."
---

# Creator Subscribe Bell CTA Overlay FX — Design System

## Overview
A pure studio-stage 60fps motion overlay generator for video creators featuring a tactile Subscribe pill morph, ringing notification bell with damped-pendulum physics, tabular odometer counter roll, synthesized Web Audio foley, live customization, offline 60fps WebM and 2x PNG export, and copyable Web, HyperFrames, and Remotion code.

- Audience: Video creators, indie filmmakers, educators, podcast producers, and motion designers seeking clean, watermark-free lower-third CTA overlays without platform trademarks.
- Tone: Refined studio hardware craft: crisp frosted optical glass, tactile micro-physics, high contrast legibility, zero visual clutter.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Studio Obsidian** `#080B12` — Primary full-viewport studio canvas background with subtle radial vignette to #04060A
- **Refractive Glass Surface** `#182032` — Base translucent tint (at 74% alpha) for the default Frosted Glass lower-third pill with crisp white specular rim
- **Porcelain Ink** `#F8FAFC` — Primary high-contrast channel title and active icon ink on dark surfaces
- **Signal Coral** `#FF4D5A` — Default primary Subscribe CTA fill, cursor tap ripple, and celebratory confetti shard accent
- **Chime Amber** `#F59E0B` — Active ringing notification bell fill, acoustic soundwave arcs, and geometric avatar emblem highlight
- **Verified Mint** `#10B981` — Subscribed checkmark draw stroke, active subscribed badge border tint, and floating +1 odometer delta pill
- **Cobalt Rim** `#3B82F6` — Secondary geometric avatar orbital gradient and subtle specular edge tint on the frosted glass container
- **Chroma Broadcast Green** `#00B140` — Broadcast chroma-key backdrop mode for instant keying in video editors

## Typography
- **Display & UI** — Plus Jakarta Sans (OFL), weights 500/600/700/800. Self-host the font files.
- **Tabular Numbers & Code** — JetBrains Mono (OFL), weights 500/600/700. Self-host the font files.

## Layout
- Spacing system: Full-viewport 100vw x 100vh lock with zero scrollbars; the 16:9 logical motion stage (1920x1080) fills 85%+ of the viewport centered cleanly, while the compact corner control dock sits 16px inset from the bottom-right viewport edge.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% pure Canvas 2D vector geometry and code-drawn iconography (geometric concentric monogram avatar derived from BRAND initials, tactile frosted-glass refraction layers with multi-stop gradients and crisp bevel highlights, custom vector pointer cursor, animated bell with separate clapper pivot, seeded confetti shards). Zero raster photos, zero stock images, and zero third-party platform logos.

## Shapes
- Border radius: Outer lower-third glass card uses 32px pill-rounded corners; internal Subscribe and Like buttons use full capsule 999px radius; avatar emblem uses a soft 24px squircle; corner studio dock uses 16px glass radius. (token: `full`)

## Components
- Full-Viewport 60fps Studio Stage (Occupies 100vw x 100vh with zero top header, zero permanent sidebar, zero marketing copy, and zero footer. Canvas scales responsively to fill 85%+ of desktop (1440x900) and mobile (390x844) viewports cleanly without clipping or horizontal overflow. On initial load, playback begins near the high-recognition hero cadence (or loops immediately with the card clearly visible from frame 0) so the primary visual anchor is crisp at any instant.)
- Corner Transport & Studio Chrome Dock (Pinned cleanly 16px inset from the bottom-right corner on desktop (wrapping gracefully to a compact bottom-docked bar on 390px mobile without overlapping the centered CTA pill). Closed drawers keep viewport chrome under 6% of screen area.)
- Collapsible Live Customization Drawer (320px floating glass panel docked above the bottom-right corner toolbar (full-width bottom sheet on mobile) with clean grouped controls and live zero-latency canvas updates.)
- Offline 60fps WebM & 2x PNG Export Panel (Compact floating action popover anchored above the bottom-right dock with clear format badges (VP9 WebM 60fps, 4K PNG 2x) and progress track.)
- Copyable Web / HyperFrames / Remotion Code Drawer (460px floating dark monospace code card anchored above the bottom-right dock (responsive sheet on mobile) with tab switcher and vertical scroll inside the code block only.)

## Do's and Don'ts
- Don't: Do NOT include any real video platform names, play-button trademarks, red rectangular badges, or proprietary NLE brand names anywhere in titles, UI copy, code snippets, or comments.
- Don't: Do NOT display any calendar dates, years, or copyright stamps anywhere in the UI or exported canvas artwork.
- Don't: Do NOT add a top navigation bar, permanent side panel, hero marketing paragraph, feature grid, pricing table, or page footer — keep the pure studio stage presentation with controls folded into a corner data-vf-stage-chrome container.
- Don't: Do NOT leave the canvas blank or invisible at frame 0 (t = 0.00s); the frosted-glass lower-third pill must be clearly visible and crisp immediately on load.
- Don't: Do NOT load external fonts, CDN scripts, remote audio files, or remote images — synthesize all Web Audio foley and vector art locally with zero network requests.
- Don't: Do NOT enable source maps in production (build.sourcemap must be false) and do not hard-code root-absolute asset URLs (always use Vite base: './').
- Don't: Do NOT use non-deterministic Math.random() inside renderAt(t); use a pure deterministic hash/PRNG so scrubbing and 60fps WebM export are frame-exact.
- Don't: Do NOT mention VibeFather or any third-party template marketplace anywhere inside the generated app.

## Motion
- 6.00-second seamless deterministic timeline (360 frames at 60fps) driven strictly by pure renderAt(t) math with zero mutable frame accumulation.
- 0.00s-0.45s: Lower-third pill is already prominently visible on frame 0 (92% scale, slight y-offset) and springs briskly into crisp rest while a 28-degree diagonal specular light beam sweeps across the frosted glass rim.
- 0.55s-1.25s: Custom vector pointer cursor glides smoothly along a cubic Bezier arc with slight velocity-coupled rotation toward the Signal Coral Subscribe pill.
- 1.25s-1.45s: Tactile press detent compresses the Subscribe button to 0.91 scale with an expanding circular press ring and triggers the synthesized Web Audio click.
- 1.45s-2.15s: Button springs into a frosted emerald-tinted Subscribed capsule with an animated stroke-draw checkmark, erupts 24 seeded geometric confetti sparks radially, and rolls the subscriber odometer vertically (+1 digit slot transition with floating +1 mint badge).
- 2.15s-2.95s: Notification bell capsule smoothly expands beside Subscribed; cursor glides across and presses the bell, triggering a dual-harmonic Web Audio chime.
- 2.95s-3.90s: Notification bell swings with damped-pendulum physics (+/-24 deg decay) plus phase-lagged inner clapper motion, fills with luminous Chime Amber, radiates three concentric pulsing acoustic ripple arcs, and reveals a crisp Alerts On micro-badge.
- 3.95s-4.55s: Cursor glides to the companion appreciation counter pill and clicks, bouncing the geometric heart-spark emblem and rolling the count up by +1 with a soft Web Audio pop.
- 4.55s-6.00s: Cursor glides gracefully out of frame while a slow secondary specular sheen passes across the glass pill before a subtle spring settle loops seamlessly back to 0.00s.
- Respect prefers-reduced-motion by pausing autoplay on initial load at the peak high-recognition keyframe (t = 3.40s showing Subscribed state, ringing amber bell with acoustic arcs, and incremented odometer) while keeping manual scrubbing and export fully functional.

## Imagery
100% pure Canvas 2D vector geometry and code-drawn iconography (geometric concentric monogram avatar derived from BRAND initials, tactile frosted-glass refraction layers with multi-stop gradients and crisp bevel highlights, custom vector pointer cursor, animated bell with separate clapper pivot, seeded confetti shards). Zero raster photos, zero stock images, and zero third-party platform logos.

## Tone
Refined studio hardware craft: crisp frosted optical glass, tactile micro-physics, high contrast legibility, zero visual clutter.

---
— Prompt by VibeFather · https://vibefather.ai/t/creator-subscribe-bell-cta-overlay-fx · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
