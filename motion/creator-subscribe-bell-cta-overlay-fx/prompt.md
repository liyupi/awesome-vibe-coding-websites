# Creator Subscribe Bell CTA Overlay FX

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A pure studio-stage 60fps motion overlay generator for video creators featuring a tactile Subscribe pill morph, ringing notification bell with damped-pendulum physics, tabular odometer counter roll, synthesized Web Audio foley, live customization, offline 60fps WebM and 2x PNG export, and copyable Web, HyperFrames, and Remotion code.

- Audience: Video creators, indie filmmakers, educators, podcast producers, and motion designers seeking clean, watermark-free lower-third CTA overlays without platform trademarks.
- Goal: Let anyone preview, customize, hear, and export a studio-grade 60fps transparent or chroma-keyed subscribe and bell CTA overlay directly in the browser, or copy clean deterministic code into their video pipeline.
- Tone: Refined studio hardware craft: crisp frosted optical glass, tactile micro-physics, high contrast legibility, zero visual clutter.

## Stack
- Framework: Vite 5 + React 18 + TypeScript + Canvas 2D
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build.sourcemap: false in vite.config.ts so dist/ loads from any subpath with zero source maps.
  - Import @fontsource/plus-jakarta-sans (500, 600, 700, 800) and @fontsource/jetbrains-mono (500, 600, 700) locally in src/main.tsx and await document.fonts.ready before painting or exporting the Canvas.
  - Keep all default variable values, surface preset definitions, accent swatches, and code-export template generators centralized in src/content.ts.
  - Implement the entire 60fps motion piece as a pure deterministic function renderAt(ctx, timeSec, config, width, height) in src/engine/renderOverlay.ts with analytical spring equations and seeded particle PRNG so live playback, timeline scrubbing, 2x PNG snapshots, and 60fps WebM recording render identical frames.
  - Implement pure Web Audio API foley synthesis (subscribe click, harmonic bell chime, appreciation pop) in src/audio/foley.ts with zero external audio files; unlock AudioContext strictly on user gesture.
  - Implement offline 2x PNG export (3840x2160 honoring transparent alpha when Alpha backdrop is selected) and deterministic 60fps 1920x1080 WebM export via canvas.captureStream(60) + MediaRecorder (preferring video/webm;codecs=vp9 with safe fallback) in src/engine/exporter.ts.

## Variables
- [BRAND] — Creator or channel name (default: "Atelier Kova"). Displayed in bold inside the lower-third pill and used to derive the geometric avatar monogram.
- [HANDLE] — Creator handle (default: "@atelierkova"). Shown beside the live subscriber odometer counter in tabular monospace.
- [SUBSCRIBERS] — Starting subscriber count (default: "248919"). Integer starting value that rolls smoothly up by +1 on the Subscribe click beat.
- [LIKES] — Starting appreciation count (default: "14208"). Integer starting value for the companion like counter pill that increments during the sequence.
- [ACCENT_HEX] — Primary CTA accent hex (default: "#FF4D5A"). Hex color driving the Subscribe button, press ripple, and confetti accents.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/creator-subscribe-bell-cta-overlay-fx in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

## Design
### Colors
- Studio Obsidian `#080B12` — Primary full-viewport studio canvas background with subtle radial vignette to #04060A
- Refractive Glass Surface `#182032` — Base translucent tint (at 74% alpha) for the default Frosted Glass lower-third pill with crisp white specular rim
- Porcelain Ink `#F8FAFC` — Primary high-contrast channel title and active icon ink on dark surfaces
- Signal Coral `#FF4D5A` — Default primary Subscribe CTA fill, cursor tap ripple, and celebratory confetti shard accent
- Chime Amber `#F59E0B` — Active ringing notification bell fill, acoustic soundwave arcs, and geometric avatar emblem highlight
- Verified Mint `#10B981` — Subscribed checkmark draw stroke, active subscribed badge border tint, and floating +1 odometer delta pill
- Cobalt Rim `#3B82F6` — Secondary geometric avatar orbital gradient and subtle specular edge tint on the frosted glass container
- Chroma Broadcast Green `#00B140` — Broadcast chroma-key backdrop mode for instant keying in video editors

### Typography
- Display & UI: Plus Jakarta Sans (OFL), weights 500/600/700/800
- Tabular Numbers & Code: JetBrains Mono (OFL), weights 500/600/700

### Layout & motion
- Spacing: Full-viewport 100vw x 100vh lock with zero scrollbars; the 16:9 logical motion stage (1920x1080) fills 85%+ of the viewport centered cleanly, while the compact corner control dock sits 16px inset from the bottom-right viewport edge.
- Radius: Outer lower-third glass card uses 32px pill-rounded corners; internal Subscribe and Like buttons use full capsule 999px radius; avatar emblem uses a soft 24px squircle; corner studio dock uses 16px glass radius.
- Motion: 6.00-second seamless deterministic timeline (360 frames at 60fps) driven strictly by pure renderAt(t) math with zero mutable frame accumulation.
- Motion: 0.00s-0.45s: Lower-third pill is already prominently visible on frame 0 (92% scale, slight y-offset) and springs briskly into crisp rest while a 28-degree diagonal specular light beam sweeps across the frosted glass rim.
- Motion: 0.55s-1.25s: Custom vector pointer cursor glides smoothly along a cubic Bezier arc with slight velocity-coupled rotation toward the Signal Coral Subscribe pill.
- Motion: 1.25s-1.45s: Tactile press detent compresses the Subscribe button to 0.91 scale with an expanding circular press ring and triggers the synthesized Web Audio click.
- Motion: 1.45s-2.15s: Button springs into a frosted emerald-tinted Subscribed capsule with an animated stroke-draw checkmark, erupts 24 seeded geometric confetti sparks radially, and rolls the subscriber odometer vertically (+1 digit slot transition with floating +1 mint badge).
- Motion: 2.15s-2.95s: Notification bell capsule smoothly expands beside Subscribed; cursor glides across and presses the bell, triggering a dual-harmonic Web Audio chime.
- Motion: 2.95s-3.90s: Notification bell swings with damped-pendulum physics (+/-24 deg decay) plus phase-lagged inner clapper motion, fills with luminous Chime Amber, radiates three concentric pulsing acoustic ripple arcs, and reveals a crisp Alerts On micro-badge.
- Motion: 3.95s-4.55s: Cursor glides to the companion appreciation counter pill and clicks, bouncing the geometric heart-spark emblem and rolling the count up by +1 with a soft Web Audio pop.
- Motion: 4.55s-6.00s: Cursor glides gracefully out of frame while a slow secondary specular sheen passes across the glass pill before a subtle spring settle loops seamlessly back to 0.00s.
- Motion: Respect prefers-reduced-motion by pausing autoplay on initial load at the peak high-recognition keyframe (t = 3.40s showing Subscribed state, ringing amber bell with acoustic arcs, and incremented odometer) while keeping manual scrubbing and export fully functional.
- Imagery: 100% pure Canvas 2D vector geometry and code-drawn iconography (geometric concentric monogram avatar derived from BRAND initials, tactile frosted-glass refraction layers with multi-stop gradients and crisp bevel highlights, custom vector pointer cursor, animated bell with separate clapper pivot, seeded confetti shards). Zero raster photos, zero stock images, and zero third-party platform logos.

## Pages & Sections
### [BRAND] — Creator Subscribe Bell CTA Overlay FX (`index.html`)
1. **Full-Viewport 60fps Studio Stage** — A centered 16:9 high-DPI Canvas 2D stage displaying the animated lower-third creator overlay for [BRAND] ([HANDLE]), starting at [SUBSCRIBERS] subscribers and [LIKES] appreciations in the [ACCENT_HEX] accent palette. Contains the geometric monogram avatar badge, creator title, handle with rolling tabular odometer counter, companion appreciation pill, morphing Subscribe-to-Subscribed pill, expanding damped-pendulum notification bell with acoustic ripple arcs, seeded confetti burst, and smooth Bezier vector cursor. Supports three surface presets (Frosted Glass default, Matte Obsidian, Clean Porcelain) and three backdrop modes (Studio Solid, Transparent Alpha checkerboard, Chroma Green #00B140), plus optional subtle broadcast title-safe crosshair guides.
   Layout: Occupies 100vw x 100vh with zero top header, zero permanent sidebar, zero marketing copy, and zero footer. Canvas scales responsively to fill 85%+ of desktop (1440x900) and mobile (390x844) viewports cleanly without clipping or horizontal overflow. On initial load, playback begins near the high-recognition hero cadence (or loops immediately with the card clearly visible from frame 0) so the primary visual anchor is crisp at any instant.
   Motion: 60fps requestAnimationFrame loop bound to the pure renderAt(ctx, t, config) timeline engine, firing synchronized Web Audio foley cues when crossing t = 1.30s (click), t = 2.82s (bell chime), and t = 4.18s (like pop) during forward unmuted playback.
2. **Corner Transport & Studio Chrome Dock** — A sleek, compact floating glass toolbar wrapped inside a root element with the attribute data-vf-stage-chrome so thumbnail/video captures stay 100% pure. Includes: Play/Pause button (Space shortcut), scrubbable 0.00s-6.00s timeline slider with three visual beat ticks (Subscribe, Bell, Like) and tabular mono timecode, Replay button, Web Audio Foley toggle (muted by default until user enables or clicks Play with sound), Backdrop switcher pill (Solid / Alpha / Chroma), Customize drawer toggle, Export popover toggle, and Code drawer toggle.
   Layout: Pinned cleanly 16px inset from the bottom-right corner on desktop (wrapping gracefully to a compact bottom-docked bar on 390px mobile without overlapping the centered CTA pill). Closed drawers keep viewport chrome under 6% of screen area.
   Motion: Crisp 180ms spring transitions for active pill highlights, tactile button press scales, and smooth slide-up entrance for collapsible drawers.
3. **Collapsible Live Customization Drawer** — Nested inside data-vf-stage-chrome and collapsed by default on load. Lets creators live-edit Channel Name (default [BRAND]), Handle (default [HANDLE]), Starting Subscribers (default [SUBSCRIBERS]), Starting Likes (default [LIKES]), Surface Preset (Frosted Glass, Matte Obsidian, Clean Porcelain), Accent Color (5 curated tonal swatches: #FF4D5A, #3B82F6, #F59E0B, #8B5CF6, #10B981 plus native hex input), Playback Speed (0.75x, 1.0x, 1.25x), Safe-Zone Guides toggle, and Reset Defaults button.
   Layout: 320px floating glass panel docked above the bottom-right corner toolbar (full-width bottom sheet on mobile) with clean grouped controls and live zero-latency canvas updates.
   Motion: Smooth opacity and 12px vertical slide transition on open/close.
4. **Offline 60fps WebM & 2x PNG Export Panel** — Nested inside data-vf-stage-chrome alongside Customize. Offers two genuine offline local exports: (1) Export 2x PNG (3840x2160 crisp high-DPI snapshot at the current timeline instant, outputting true alpha transparency when Backdrop = Alpha, solid studio dark/light when Solid, or #00B140 when Chroma), and (2) Export 60fps WebM (records a clean 6.00-second 1920x1080 60fps WebM loop from 0.00s to 6.00s with real-time progress bar showing Frame N / 360 and automatic file download). Includes a brief status indicator and safe browser capability fallback.
   Layout: Compact floating action popover anchored above the bottom-right dock with clear format badges (VP9 WebM 60fps, 4K PNG 2x) and progress track.
   Motion: Animated progress bar sweep during WebM render plus brief emerald completion checkmark confirmation.
5. **Copyable Web / HyperFrames / Remotion Code Drawer** — Nested inside data-vf-stage-chrome and collapsed by default. Features three clean tabs: Web (self-contained ES module snippet initializing renderSubscribeOverlay on any HTML5 Canvas), HyperFrames (ready-to-render HTML composition with data-composition-id and deterministic window.__hf.seek(t) frame hook), and Remotion (typed React component using useCurrentFrame and useVideoConfig to drive renderAt(frame / fps)). All three snippets dynamically interpolate the user's currently edited Channel Name, Handle, Subscribers, Likes, Surface Preset, and Accent Color, with a one-click Copy Code button and copied confirmation state.
   Layout: 460px floating dark monospace code card anchored above the bottom-right dock (responsive sheet on mobile) with tab switcher and vertical scroll inside the code block only.
   Motion: Instant tab underline glide and crisp checkmark transition on the Copy button.

## Assets
- font: Self-host Plus Jakarta Sans (500, 600, 700, 800) via @fontsource/plus-jakarta-sans (OFL-1.1) and JetBrains Mono (500, 600, 700) via @fontsource/jetbrains-mono (OFL-1.1); list both in ASSETS.md.
- icon: Use lucide-react (ISC) exclusively for minimal transport/drawer UI controls (Play, Pause, RotateCcw, Volume2, VolumeX, SlidersHorizontal, Download, Code2, Check, Copy, Layers); draw all stage artwork (avatar emblem, bell, clapper, cursor, checkmark, heart-spark, confetti) directly via crisp Canvas 2D vector paths.

## Don'ts
- Do NOT include any real video platform names, play-button trademarks, red rectangular badges, or proprietary NLE brand names anywhere in titles, UI copy, code snippets, or comments.
- Do NOT display any calendar dates, years, or copyright stamps anywhere in the UI or exported canvas artwork.
- Do NOT add a top navigation bar, permanent side panel, hero marketing paragraph, feature grid, pricing table, or page footer — keep the pure studio stage presentation with controls folded into a corner data-vf-stage-chrome container.
- Do NOT leave the canvas blank or invisible at frame 0 (t = 0.00s); the frosted-glass lower-third pill must be clearly visible and crisp immediately on load.
- Do NOT load external fonts, CDN scripts, remote audio files, or remote images — synthesize all Web Audio foley and vector art locally with zero network requests.
- Do NOT enable source maps in production (build.sourcemap must be false) and do not hard-code root-absolute asset URLs (always use Vite base: './').
- Do NOT use non-deterministic Math.random() inside renderAt(t); use a pure deterministic hash/PRNG so scrubbing and 60fps WebM export are frame-exact.
- Do NOT mention VibeFather or any third-party template marketplace anywhere inside the generated app.

---
— Prompt by VibeFather · https://vibefather.ai/t/creator-subscribe-bell-cta-overlay-fx · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
