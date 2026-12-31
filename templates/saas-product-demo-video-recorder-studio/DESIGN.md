---
name: "SaaS Product Demo Video Studio"
rounded: "full"
colors:
  obsidian_cinema_ground: "#07090E"
  frosted_carbon_glass: "#111520"
  titanium_studio_ink: "#F1F4FA"
  cool_slate_mist: "#8B95AB"
  electric_cyan_spotlight: "#22D3EE"
  cinema_amber_coral: "#F97316"
  render_ready_emerald: "#10B981"
typography:
  cinema_studio_display: { family: "Space Grotesk", weights: [500, 600, 700] }
  interface_body_sans: { family: "Plus Jakarta Sans", weights: [400, 500, 600] }
  timecode_telemetry_mono: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "Tight pro-creator studio layout on a 4px grid: 56px sticky top cinema deck, 12px stage framing gutters, 148px bottom multi-track timeline console, 368px desktop glass inspector rail with 16px internal padding, and 64px–80px editorial showcase rhythm below the fold."
radius: "Refined glassmorphic studio curvature: 14px on primary cinema stage bezel and recipe cards, 10px on inspector cards and timeline track lanes, 8px on controls and keyframe blocks, and 9999px on aspect switcher pills, scene chips, and status LEDs."
---

# SaaS Product Demo Video Studio — Design System

## Overview
Build a high-conversion, zero-backend browser SaaS product demo cinema and smooth auto-zoom video studio for [BRAND] featuring [DEMO_PROJECT]. The application runs a true 60fps deterministic HTML5 Canvas compositor preloaded with 4 crisp procedural SaaS UI mock-scenes (Analytics Dashboard, AI Code Workspace, Billing Checkout, Mobile CRM) plus drag-and-drop custom PNG/JPG screenshot upload. Users choreograph spring-eased zoom-spotlight keyframes on a multi-track timeline or directly on the stage, animate physics-smoothed cursor trajectories with click ripple shockwaves, dial in subtle 3D perspective window tilt, desktop window chrome, studio backdrops, and 16:9 / 9:16 / 1:1 framing, audition procedural Web Audio UI click foley, and export real 60fps MediaRecorder .webm video or crisp 2x PNG frames completely offline in the browser.

- Audience: SaaS founders, indie hackers, product marketers, developer-tool teams, and UI designers creating launch trailers, changelog clips, and feature spotlights.
- Tone: Cinematic, precision-crafted, creator-studio technical, and high-contrast—like a modern motion-grading desk built for makers shipping flagship launches.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Obsidian Cinema Ground** `#07090E` — Primary full-bleed dark studio backdrop and deep canvas frame container.
- **Frosted Carbon Glass** `#111520` — Translucent glassmorphic studio header, inspector rail, timeline console, and recipe cards (paired with 1px white/9% specular rims).
- **Titanium Studio Ink** `#F1F4FA` — Primary display typography, active tab labels, playhead timecodes, and crisp high-contrast UI icons.
- **Cool Slate Mist** `#8B95AB` — Secondary studio metadata, timeline ruler ticks, inspector hints, and keyboard shortcut badges (WCAG AA on carbon glass).
- **Electric Cyan Spotlight** `#22D3EE` — Signature strong accent visible in the hero stage: zoom-spotlight keyframe blocks, focal crosshair reticle, spring-curve spline, playhead needle, and primary cursor ripple.
- **Cinema Amber Coral** `#F97316` — Secondary strong color visible in the hero stage: click-burst shockwave accents, live recording tally indicator, active 3D tilt axis highlight, and primary Export WebM CTA button.
- **Render Ready Emerald** `#10B981` — Live 60fps badge dot, Web Audio foley active state, and export download confirmation pill.

## Typography
- **Cinema Studio Display** — Space Grotesk (OFL), weights 500/600/700. Self-host the font files.
- **Interface Body Sans** — Plus Jakarta Sans (OFL), weights 400/500/600. Self-host the font files.
- **Timecode & Telemetry Mono** — JetBrains Mono (OFL), weights 400/500. Self-host the font files.

## Layout
- Spacing system: Tight pro-creator studio layout on a 4px grid: 56px sticky top cinema deck, 12px stage framing gutters, 148px bottom multi-track timeline console, 368px desktop glass inspector rail with 16px internal padding, and 64px–80px editorial showcase rhythm below the fold.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% code-rendered visuals: 4 high-DPI (2x) procedural offscreen HTML5 Canvas SaaS UI mock-scenes (Kestrel Metrics Analytics Dashboard, SynthForge AI Code Workspace, Veltro Pay Billing Checkout, Cinder Field Mobile CRM), live canvas-generated studio mesh gradients and architectural desk backdrops, dynamic canvas-rendered recipe thumbnails, Lucide vector icons, and custom geometric SVG brand shutter emblem. Zero external raster assets or remote CDNs.

## Shapes
- Border radius: Refined glassmorphic studio curvature: 14px on primary cinema stage bezel and recipe cards, 10px on inspector cards and timeline track lanes, 8px on controls and keyframe blocks, and 9999px on aspect switcher pills, scene chips, and status LEDs. (token: `full`)

## Components
- Top Cinema Studio Deck (Sticky 56px full-width dark-glass header (#111520/85, backdrop-blur-xl, 1px bottom hairline rgba(255,255,255,0.09)). On mobile (<768px), preserves brand + aspect switcher + Export WebM cleanly without overflow by placing secondary PNG/Foley actions in a tidy sub-row.)
- Live 60fps Cinema Stage & Scene Selector Bar (Primary left/center studio bay occupying ~70% width on 1440x900 desktop inside a balanced full-viewport workspace (desktop min-height calc(100vh - 56px)) so both the entire cinema canvas AND the multi-track keyframe timeline below fit completely above the fold with zero cramped overlap. On 390x844 mobile, stacks full-width with crisp auto-fitted canvas height (~240px–340px depending on aspect ratio) and horizontally scrollable scene pills.)
- Multi-Track Keyframe Choreography Timeline (148px fixed height dark-glass console directly beneath the stage canvas on desktop, full-width responsive strip on mobile with touch-friendly playhead scrubbing and readable >= 11px monospace time ticks.)
- Frosted-Glass Studio Inspector Rail (Sticky 3-Tab Controls) (Fixed 368px right glass rail on desktop (1440x900) matching the full height of stage + timeline, with sticky tab bar at top and compact cleanly grouped controls fitting comfortably above the fold. On mobile (<1024px), renders full-width directly beneath the timeline with the same 3 crisp tabs.)
- Choreography Preset Recipes (Live Canvas Preview Gallery) (Max-width 1380px centered showcase on #07090E separated by a subtle 1px hairline (rgba(255,255,255,0.08)), 4-column glass card grid on desktop (2x2 tablet, 1 column mobile) with generous spacing.)
- Local Cinema Engine Architecture & Spring Physics Telemetry (Max-width 1380px centered 3-column glass bento strip (1 column on mobile) with 1px specular borders and crisp Space Grotesk headings.)

## Do's and Don'ts
- Don't: No backend, cloud video transcoding APIs, authentication, analytics, or external CDN scripts, fonts, images, or audio files.
- Don't: No source maps in production output (build.sourcemap: false) and always use relative asset paths (base: './').
- Don't: Never mention real screen-recorder apps, operating-system trademarks, or real SaaS brands anywhere in the UI, mock scenes, window URLs, or export filenames.
- Don't: Never draw recognizable commercial hardware silhouettes (such as branded laptop lids or phone notches); keep framing pure desktop window chrome and glassmorphic stage bezels.
- Don't: Never hardcode calendar years or dates (such as 2025, 2026, 2027, or copyright years) anywhere in the interface, mock analytics charts, billing invoices, terminal logs, or footer.
- Don't: Never mention VibeFather inside the site copy except the optional [CREDIT] link in the footer.
- Don't: Never use broken external images or tainted canvas draws that break MediaRecorder.captureStream() or canvas.toDataURL() 2x PNG export.
- Don't: Never hide sections with clip-path or opacity:0 waiting for IntersectionObserver, and ensure zero console errors and zero horizontal overflow at both 1440x900 desktop and 390x844 mobile.

## Motion
- Continuous 60fps deterministic HTML5 Canvas cinema playback loop driving spring-eased auto-zoom camera scale (1.0x to 2.4x) and smooth focal pan across choreographed SaaS UI targets.
- Physics-smoothed cursor spline with dynamic velocity-based directional tilt (±14 deg), crisp press detent (scale 0.86) on click moments, and expanding dual-ring cyan + amber-coral click ripples.
- Subtle reactive 3D perspective window tilt and specular glass glare sweep shifting naturally as the virtual camera zooms and pans across the product frame.
- Interactive timeline playhead scrubbing and click-on-stage crosshair placement updating the canvas composition instantaneously on every pointer move.
- Respect prefers-reduced-motion: open paused on the dramatic hero spotlight zoom frame (t = 2.4s) with crisp instant scrubbing while still allowing manual Play and full WebM/PNG export.

## Imagery
100% code-rendered visuals: 4 high-DPI (2x) procedural offscreen HTML5 Canvas SaaS UI mock-scenes (Kestrel Metrics Analytics Dashboard, SynthForge AI Code Workspace, Veltro Pay Billing Checkout, Cinder Field Mobile CRM), live canvas-generated studio mesh gradients and architectural desk backdrops, dynamic canvas-rendered recipe thumbnails, Lucide vector icons, and custom geometric SVG brand shutter emblem. Zero external raster assets or remote CDNs.

## Tone
Cinematic, precision-crafted, creator-studio technical, and high-contrast—like a modern motion-grading desk built for makers shipping flagship launches.

---
— Prompt by VibeFather · https://vibefather.ai/t/saas-product-demo-video-studio · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
