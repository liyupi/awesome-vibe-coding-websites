---
name: "3D Glass Browser Stage Reveal Motion"
rounded: "full"
colors:
  abyssal_indigo: "#060814"
  smoked_glass_panel: "#0E1326"
  optical_hairline: "#253052"
  refracted_cyan: "#22D3EE"
  prism_violet: "#A855F7"
  magenta_glint: "#F472B6"
  starlight_white: "#F8FAFC"
  cool_mist: "#94A3B8"
typography:
  display_viewport_headline: { family: "Outfit", weights: [500, 600, 700] }
  studio_ui_body: { family: "Inter", weights: [400, 500, 600] }
  url_bar_frame_counter_code: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Full-viewport darkroom studio layout (100dvh on desktop): 56px top bar, centered flexible cinema stage with 24px breathing margin and 68px timeline dock underneath, paired with a 352px right inspector panel; adapts cleanly below 1024px into a single-column vertical flow with stage and playhead above full-width inspector tabs."
radius: "22px frameless 3D glass viewport corners, 12px inner floating glass UI cards, 10px studio control sections, 8px toolbar buttons and segmented aspect switches, full pill (9999px) frosted URL capsule and stage badge."
---

# 3D Glass Browser Stage Reveal Motion — Design System

## Overview
A standalone atomic 60fps motion studio for [BRAND] focused exclusively on one signature 3D translucent glass browser reveal. On load, a frameless optical glass viewport featuring [VIEWPORT_URL] and [STAGE_HEADLINE] sweeps seamlessly through 3D perspective space at 60fps with traveling glossy specular light, layered parallax UI cards, and subtle floor caustics. Users customize the in-viewport UI scene, copy, glass chromatic palette, and 3D sweep physics, export real offline 60fps WebM video or 2x transparent PNG frames, and copy clean multi-engine motion code.

- Audience: Product designers, SaaS founders, motion creators, and indie developers crafting 3D hero browser reveals for launch films, social promos, and pitch decks.
- Tone: Optical darkroom cinema instrument — luminous glass refraction, razor-clean studio ergonomics, zero landing-page bloat.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Abyssal Indigo** `#060814` — Primary darkroom workspace backdrop and deep stage void
- **Smoked Glass Panel** `#0E1326` — Top studio bar, timeline dock, and right parameter inspector surfaces
- **Optical Hairline** `#253052` — 1px architectural glass seams, divider rules, and inactive control borders
- **Refracted Cyan** `#22D3EE` — Primary optical glass bevel glow, traveling specular sheen tint, active playhead, and primary WebM export button
- **Prism Violet** `#A855F7` — Secondary hero accent: volumetric ambient stage beam, glass edge iridescence, and highlighted in-viewport UI nodes
- **Magenta Glint** `#F472B6` — Chromatic dispersion micro-highlight at the peak of the diagonal glossy reflection sweep
- **Starlight White** `#F8FAFC` — High-contrast browser viewport headline, primary studio labels, and specular core streak
- **Cool Mist** `#94A3B8` — Frosted URL capsule text, frame counter telemetry, and secondary inspector descriptions

## Typography
- **Display & Viewport Headline** — Outfit (OFL), weights 500/600/700. Self-host the font files.
- **Studio UI Body** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **URL Bar, Frame Counter & Code** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Full-viewport darkroom studio layout (100dvh on desktop): 56px top bar, centered flexible cinema stage with 24px breathing margin and 68px timeline dock underneath, paired with a 352px right inspector panel; adapts cleanly below 1024px into a single-column vertical flow with stage and playhead above full-width inspector tabs.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% original code-generated 3D optical graphics via WebGL2 shaders + offscreen 2x Canvas2D UI texture painting (with automatic Canvas2D projective fallback): translucent beveled glass slab, neutral frameless browser chrome with three monochrome geometric status pips (never colored OS traffic lights), four selectable code-drawn UI scene layouts, glossy diagonal light sheen, volumetric ambient beams, and Lucide vector UI icons.

## Shapes
- Border radius: 22px frameless 3D glass viewport corners, 12px inner floating glass UI cards, 10px studio control sections, 8px toolbar buttons and segmented aspect switches, full pill (9999px) frosted URL capsule and stage badge. (token: `full`)

## Components
- Compact Studio Top Bar (Fixed 56px full-width top bar in #0E1326 with 1px #253052 bottom border, flex space-between, 16px horizontal padding on 390px mobile and 24px on desktop; secondary button labels collapse gracefully to icon-only on narrow screens so zero elements overflow.)
- Centered 3D Glass Cinema Stage (Centered inside the primary left studio viewport (flex-1 min-w-0) over Abyssal Indigo #060814 with subtle ambient vignette; stage container preserves exact aspect ratios at up to 2x devicePixelRatio so 16:9, 9:16, and 1:1 fit within 1440x900 desktop and 390x844 mobile without clipping.)
- Deterministic Timeline Scrubber Dock (Full-width dock matching stage bounds in #0E1326 with 1px #253052 border, 12px radius, and >= 44px touch targets on mobile.)
- Live Parameter Inspector Sidebar (Fixed 352px scrollable right sidebar on desktop (>= 1024px) bordered by 1px #253052; stacks cleanly beneath the timeline dock on mobile/tablet (< 1024px) with full-width sliders and zero horizontal overflow.)
- Multi-Engine Code Export Drawer (Slide-over drawer (max-width 640px on desktop, full-viewport overlay on 390px mobile) in #0A0E1D with JetBrains Mono 13px code view, line numbers, isolated horizontal code scroll, and Escape key dismissal.)

## Do's and Don'ts
- Don't: Do not include any external CDN URLs (no cdn.jsdelivr.net, unpkg.com, cdnjs.cloudflare.com, esm.sh, or fonts.googleapis.com) anywhere in HTML, CSS, TypeScript, or generated HTML+GSAP / Remotion TSX / React Motion code snippets.
- Don't: Do not draw recognizable commercial OS window traffic-light buttons (red/yellow/green dots), commercial browser icons, or patented laptop/monitor hardware silhouettes; use an original frameless translucent architectural glass pane with neutral monochrome geometric status pips.
- Don't: Do not use href="./" or bare directory links; use href="#" with preventDefault or semantic button elements.
- Don't: Do not mention VibeFather (except the optional [CREDIT] footer slot), never use the phrase 'Vibe Motion', and never mention any third-party motion tool or competitor.
- Don't: Do not include real SaaS brand names, external website screenshots, stock photography, or calendar dates and years inside the 3D browser UI or studio presets.
- Don't: Do not build a multi-section marketing homepage; keep the app strictly an atomic single-effect 60fps 3D motion stage and studio workspace.
- Don't: Do not fake video or PNG exports: implement genuine offline 60fps WebM recording via canvas.captureStream(60) + MediaRecorder (deterministic single-cycle t=0..1 pass with vp9/vp8 codec fallback) and genuine 2x transparent PNG capture via WebGL2 preserveDrawingBuffer/offscreen alpha render.
- Don't: Do not ship source maps in dist/ (sourcemap: false) and keep total dist/ output well under 20 MB.
- Don't: Do not start Web Audio before user interaction, do not ignore prefers-reduced-motion, and guarantee zero console errors and zero horizontal overflow at both 1440x900 desktop and 390x844 mobile.

## Motion
- Deterministic t in [0, 1] 60fps clock running via requestAnimationFrame with adjustable cycle length (2.0s to 5.5s, default 3.4s) and seamless looping.
- 3D perspective camera sweep (t = 0.06 to 0.64): frameless translucent glass viewport ascends from below the lower horizon while unwinding from dramatic oblique pitch (+42deg to +7deg), yaw (-26deg to -4deg), and subtle roll (+6deg to 0deg) along a tunable cinematic spring or expo curve.
- Layered Z-axis UI parallax (t = 0.14 to 0.72): foreground glass widgets inside the browser float subtly forward in Z-space and settle with a 90ms secondary lag behind the main glass slab, emphasizing optical thickness.
- Traveling diagonal glossy specular sweep (t = 0.34 to 0.80): a razor-bright angled light band with cyan-to-magenta edge dispersion glides from upper-left to lower-right across the translucent glass face, catching the outer Fresnel bevel and floor caustic glow.
- Gentle settled hover (t = 0.76 to 1.00): serene micro-levitation and pulsing live activity dots inside the browser scene so transparent 2x PNG frames and looped WebM clips look crisp and dimensional; respects prefers-reduced-motion by pausing on the composed hero frame (t = 0.88) while preserving manual scrubbing and Replay.

## Imagery
100% original code-generated 3D optical graphics via WebGL2 shaders + offscreen 2x Canvas2D UI texture painting (with automatic Canvas2D projective fallback): translucent beveled glass slab, neutral frameless browser chrome with three monochrome geometric status pips (never colored OS traffic lights), four selectable code-drawn UI scene layouts, glossy diagonal light sheen, volumetric ambient beams, and Lucide vector UI icons.

## Tone
Optical darkroom cinema instrument — luminous glass refraction, razor-clean studio ergonomics, zero landing-page bloat.

---
— Prompt by VibeFather · https://vibefather.ai/t/3d-glass-browser-stage-reveal-motion · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
