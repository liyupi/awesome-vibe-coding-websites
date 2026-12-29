# Mini Map Pin Drop Zoom FX

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A pure full-viewport 60fps editorial vector city map push-in and elastic crimson pin-drop callout motion studio for [BRAND]. The camera glides smoothly over procedural geometric city blocks, parks, and a waterfront canal into a target plaza, an elastic crimson pin slams down with concentric expanding radar ripples, and a frosted-glass editorial venue card blooms open with a procedural architectural thumbnail, [BRAND] title, [PLACE_SUBTITLE], [DISTRICT_TAG], and star [RATING]. Includes Light Daylight and Midnight Atlas map themes, Transparent PiP Mini-Map overlay mode, synthesized Web Audio pop foley, local 60fps WebM and 2x PNG export, and live Web / HyperFrames / Remotion code generation.

- Audience: Travel vloggers, real-estate video editors, hospitality marketers, editorial filmmakers, and motion developers needing trademark-free 60fps map pin-drop callouts and transparent overlay exports.
- Goal: Open directly into an airy, magazine-grade 60fps vector city map push-in and pin-drop sequence filling 85%+ of the viewport, delivering elastic bounce tactility and one-click WebM, 2x PNG, and code exports with zero external requests.
- Tone: Editorial sunlit cartography, frosted daylight calm, architectural minimal, tactile, and crisp.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/instrument-serif (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure Vite with base: './' and build.sourcemap: false for clean relative static deployment with no source maps.
  - Import @fontsource/instrument-serif (400, 400-italic), @fontsource/plus-jakarta-sans (400, 500, 600, 700), and @fontsource/jetbrains-mono (400, 500) in src/main.tsx and await document.fonts.ready before painting Canvas 2D map labels and callout typography.
  - Centralize all default editable copy, variable bindings ([BRAND], [PLACE_SUBTITLE], [DISTRICT_TAG], [RATING], [COORDINATES]), procedural city district geometry (blocks, canal path, park polygons, arterial roads, fictional street names), palette presets, venue vignette types, and parameterized code-export templates in src/content.ts.
  - Implement the deterministic 60fps Canvas 2D cartography renderer in src/engine/mapPinRenderer.ts exporting renderAt(ctx, width, height, elapsedSec, state): render multi-layer stylized city blocks with subtle architectural offset drop shadows, smooth camera zoom/pan/rotation interpolation, animated dashed approach route path, squash-and-stretch elastic teardrop pin drop with expanding concentric radar rings, and a frosted-glass venue card containing a 100% procedural architectural thumbnail illustration (Sunlit Cafe Arch, Harbour Gallery, Botanical Pavilion, Alpine Loft) — zero external map tiles, zero external photos, zero Math.random() per frame.
  - Implement client-side 60fps WebM video recording (deterministic 60fps canvas capture via captureStream(60) + MediaRecorder with vp9/vp8 codec fallback) and 2x PNG snapshot download (preserving genuine alpha transparency around the floating rounded mini-map overlay card when transparent backdrop mode is active) in src/engine/exporter.ts.
  - Implement a procedural Web Audio foley synthesizer in src/engine/mapAudio.ts triggering a soft filtered breeze sweep during camera push-in, a crisp tactile damped pop-thump on crimson pin impact, a gentle resonant radar ping on ripple expansion, and a bright glass chime when the frosted venue callout blooms open — strictly initialized inside the user's explicit audio toggle click handler.
  - Expose window.__MOTION_STUDIO__ with renderAt(tNorm), setPlaying(bool), and getState() for deterministic frame scrubbing and automated verification.

## Variables
- [BRAND] — Featured venue or landmark name (default: "Atelier Solis Roastery"). Invented venue, cafe, hotel, or architectural landmark displayed as the frosted callout headline
- [PLACE_SUBTITLE] — Single-line venue subtitle (default: "Courtyard Espresso & Pastry House"). Concise architectural or neighborhood descriptor directly under the place name
- [DISTRICT_TAG] — Neighborhood & walking distance kicker (default: "CANAL QUARTER · 0.4 KM"). Short uppercase district and proximity label (never include calendar dates or years)
- [RATING] — Editorial venue star rating (default: "4.9"). Crisp numeric rating rendered inside the warm amber star pill
- [COORDINATES] — Stylized map coordinate readout (default: "43.296° N · 5.369° E"). Fictional or generic map telemetry coordinates shown in subtle monospace
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/mini-map-pin-drop-zoom-fx in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/mini-map-pin-drop-zoom-fx?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/mini-map-pin-drop-zoom-fx · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
