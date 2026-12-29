---
name: "Kinetic Number Counter Milestone FX"
rounded: "none"
colors:
  carbon_void: "#06070A"
  stark_grid_ink: "#151923"
  crosshair_steel: "#272F42"
  volt_acid: "#C8FF2E"
  plasma_cyan: "#38BDF8"
  kinetic_white: "#F8FAFC"
  obsidian_glass: "#0F121A"
  telemetry_mist: "#8B95A8"
typography:
  massive_kinetic_tabular_counter_numerals_clip_timecode_code_export: { family: "JetBrains Mono", weights: [500, 600, 700] }
  bold_uppercase_milestone_label_eyebrow_stamp_caption: { family: "Space Grotesk", weights: [500, 600, 700] }
  studio_drawer_controls_sliders_preset_labels: { family: "Inter", weights: [400, 500, 600] }
spacing: "Pure full-viewport studio canvas (100vw × 100dvh, overflow hidden) with 85%+ active motion area. Centerpiece counter uses dynamic canvas ctx.measureText auto-scaling inside safe horizontal margins (width - 44px on 390px mobile, max 1180px on 1440px desktop) so any target number length stays razor-sharp, centered, and completely uncropped with zero horizontal overflow. Collapsible studio pill pinned 16px from bottom-right on desktop (12px inset bottom floating bar on <640px mobile)."
radius: "Stark coordinate grid frame and ruler ticks stay razor-sharp (0px–2px); eyebrow milestone badge uses 6px chamfered precision corners; bottom-right studio pill uses 9999px radius and collapsible drawer uses 14px dark glass corners."
---

# Kinetic Number Counter Milestone FX — Design System

## Overview
A pure full-viewport 60fps viral milestone and traction counter slam motion studio for [BRAND] on a stark architectural coordinate grid over carbon obsidian. Massive auto-fitting tabular numerals ([TARGET_FIGURE]) accelerate exponentially with vertical motion blur and slam into lock with damped micro camera shake, triple radial volt-acid shockwave rings illuminating grid crosshairs, 72 seeded confetti/spark shards, optional procedural Web Audio tick ramp and sub-bass impact boom, solid/transparent backdrop toggle, local 60fps WebM and 2x PNG export, and live Web / HyperFrames / Remotion code generation.

- Audience: Startup founders, indie hackers, growth marketers, and motion engineers creating punchy 60fps milestone celebration clips and transparent alpha metric overlays.
- Tone: Stark Swiss-grid precision, electric volt-fintech punch, kinetic, bold, and hyper-crisp.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Carbon Void** `#06070A` — Deep stark obsidian studio canvas maximizing numeral impact and shockwave glow
- **Stark Grid Ink** `#151923` — Precision 1px architectural coordinate grid hairlines and framing registration marks
- **Crosshair Steel** `#272F42` — Subtle grid intersection plus-ticks and calibrated horizontal scale ruler marks
- **Volt Acid** `#C8FF2E` — Primary electric volt-fintech shockwave ring, prefix/suffix highlight, spark core, and active studio pill accent
- **Plasma Cyan** `#38BDF8` — Secondary shockwave echo ring, cyan diamond spark shards, and specular sweep edge
- **Kinetic White** `#F8FAFC` — Massive high-contrast locked tabular numerals and punchy [MILESTONE_LABEL] headline
- **Obsidian Glass** `#0F121A` — Compact bottom-right studio control pill and collapsible drawer surface
- **Telemetry Mist** `#8B95A8` — Eyebrow tag, subtle [CAPTION], clip timecode, and secondary control labels

## Typography
- **Massive kinetic tabular counter numerals, clip timecode & code export** — JetBrains Mono (OFL), weights 500/600/700. Self-host the font files.
- **Bold uppercase [MILESTONE_LABEL], eyebrow stamp & [CAPTION]** — Space Grotesk (OFL), weights 500/600/700. Self-host the font files.
- **Studio drawer controls, sliders & preset labels** — Inter (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Pure full-viewport studio canvas (100vw × 100dvh, overflow hidden) with 85%+ active motion area. Centerpiece counter uses dynamic canvas ctx.measureText auto-scaling inside safe horizontal margins (width - 44px on 390px mobile, max 1180px on 1440px desktop) so any target number length stays razor-sharp, centered, and completely uncropped with zero horizontal overflow. Collapsible studio pill pinned 16px from bottom-right on desktop (12px inset bottom floating bar on <640px mobile).
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% procedurally rendered in HTML5 Canvas 2D with zero external raster assets: stark architectural micro-grid with reactive intersection crosshairs, crisp calibrated horizontal framing ticks, massive auto-fitting tabular numerals with multi-sample vertical motion blur and diagonal specular glint, triple expanding additive shockwave rings, and 72 seeded geometric volt-acid, cyan, and white confetti sparks.

## Shapes
- Border radius: Stark coordinate grid frame and ruler ticks stay razor-sharp (0px–2px); eyebrow milestone badge uses 6px chamfered precision corners; bottom-right studio pill uses 9999px radius and collapsible drawer uses 14px dark glass corners. (token: `none`)

## Components
- Full-Viewport Kinetic Counter Slam Stage (Fixed 100vw × 100dvh viewport (overflow: hidden). Dynamic ctx.measureText auto-fit guarantees crisp, centered, uncropped typography on both 1440×900 desktop and 390×844 mobile regardless of figure length, with strict 0px horizontal overflow. Supports Full Bleed, 16:9 Widescreen, and 9:16 Vertical safe-frame guides.)
- Compact Bottom-Right Studio Pill & Collapsible Drawer (Pinned bottom-right (bottom: 16px, right: 16px, z-index: 30) with data-vf-stage-chrome on the outer wrapper. Compact single row (<= 46px tall) on desktop; adapts cleanly to a bottom-docked floating bar (left: 12px, right: 12px, bottom: 12px) on mobile (< 640px) with zero horizontal overflow. Expanded drawer floats cleanly above the pill (max-width: min(360px, calc(100vw - 24px)), max-height: 62dvh with internal scroll) and closes via toggle button, Escape key, or outside click.)

## Do's and Don'ts
- Don't: Do not include any real startup, SaaS, fintech, social platform, or proprietary video-editing software brand names anywhere in the stage, presets, code, or exported snippets.
- Don't: Do not display any calendar dates, years, quarters (such as Q4), or wall-clock timestamps anywhere on the frontend UI — show only milestone metrics and clip playback timecode (03.5s / 06.5s).
- Don't: Do not add any top navigation bar, persistent sidebar, marketing copy sections, or visible page footers outside the collapsible studio drawer — the motion canvas must occupy 85%+ of the viewport.
- Don't: Do not omit data-vf-stage-chrome on the outer wrapper of the bottom-right control pill and collapsible drawer.
- Don't: Do not place any VibeFather branding or credit directly on the motion stage; tuck the optional [CREDIT] link strictly inside the collapsible drawer footer.
- Don't: Do not mention any competitor platforms or external video-tool brands anywhere in the UI, comments, or exported snippets.
- Don't: Do not load any external fonts, images, audio files, scripts, or CDN assets; bundle everything locally into dist/ with Vite base: './' and sourcemap: false.
- Don't: Do not use Math.random() inside renderAt(elapsedSec) — keep numeric spin-up, motion blur, camera shake, shockwave rings, and all 72 confetti sparks 100% deterministic.
- Don't: Do not autoplay Web Audio on page load; initialize AudioContext strictly on the user's explicit audio toggle click.
- Don't: Do not allow clipped numerals, overlapping captions, or horizontal overflow at 390×844 mobile or 1440×900 desktop.

## Motion
- Deterministic 60fps 6.5-second seamless milestone slam sequence via renderAt(ctx, width, height, elapsedSec, state): plays continuously across calibration pre-charge, hyper-velocity blurred count-up, impact slam & shockwave explosion, and hero hold.
- Act I (0.00s–0.55s) Stark Grid Calibration: eyebrow tag ([BRAND] · [BADGE_TAG]) locks into place, crisp symmetric horizontal scale ticks sweep outward from center, and the counter awakens at 0 with taut rising tension.
- Act II (0.55s–2.65s) Hyper-Velocity Tabular Spin-Up & Motion Blur: massive tabular numerals race exponentially from 0 toward the parsed target of [TARGET_FIGURE] (preserving decimal precision and comma grouping cleanly) while multi-sample vertical directional motion-blur ghosts streak behind fast-changing right-hand digits and the stage subtly pushes in (scale 0.94 -> 1.05).
- Act III (2.65s–3.25s) Impact Slam, Shockwave Rings & Confetti Sparks: exact target figure ([TARGET_FIGURE]) slams into center lock with calibrated impact punch (scale 1.18 -> 0.97 -> 1.0) and deterministic 220ms damped micro camera shake; three staggered expanding radial shockwave rings (Volt Acid #C8FF2E and Plasma Cyan #38BDF8) surge across the stark grid lighting up crosshair nodes on contact as 72 seeded geometric confetti/spark shards burst outward with realistic drag and arc.
- Act IV (3.25s–5.80s) Hero Milestone Hold & Specular Sweep: bold [MILESTONE_LABEL] and tracked [CAPTION] stamp smoothly beneath the locked numerals while a bright diagonal specular light glint travels cleanly across the figure and sparks drift gracefully away.
- Act V (5.80s–6.50s) Seamless Loop Reset: clean opacity/scale shutter transition back into Act I; prefers-reduced-motion opens directly paused on the iconic post-impact hero frame (elapsedSec = 3.55s) displaying the sharp locked milestone figure, glowing shockwave halo, suspended spark shards, and bold [MILESTONE_LABEL].

## Imagery
100% procedurally rendered in HTML5 Canvas 2D with zero external raster assets: stark architectural micro-grid with reactive intersection crosshairs, crisp calibrated horizontal framing ticks, massive auto-fitting tabular numerals with multi-sample vertical motion blur and diagonal specular glint, triple expanding additive shockwave rings, and 72 seeded geometric volt-acid, cyan, and white confetti sparks.

## Tone
Stark Swiss-grid precision, electric volt-fintech punch, kinetic, bold, and hyper-crisp.

---
— Prompt by VibeFather · https://vibefather.ai/t/kinetic-number-counter-milestone-fx · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
