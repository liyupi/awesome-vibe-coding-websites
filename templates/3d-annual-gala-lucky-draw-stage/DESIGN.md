---
name: "3D Annual Gala Lucky Draw Stage"
rounded: "full"
colors:
  obsidian_velvet_stage: "#080608"
  smoked_bronze_glass: "#130F12"
  gilded_slate_card: "#1C161A"
  brushed_champagne_gold: "#E6C27A"
  luminous_ivory_foil: "#F7E7C4"
  festive_gala_crimson: "#C4243B"
  warm_porcelain_ink: "#F5EFE6"
  muted_travertine: "#A99C8E"
  verified_emerald: "#34C785"
typography:
  ceremonial_gala_display_winner_headlines: { family: "Cormorant Garamond", weights: [600, 700] }
  stage_controls_drawers_readable_ui: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  tabular_counters_employee_ids_hotkeys: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Full-viewport zero-scroll stage shell (100vw x 100dvh) with 16px-24px outer stage margin for floating HUD bars, 12px-16px internal card padding, and generous breathing room around the central 3D sphere so at least 70% of the viewport showcases unobstructed WebGL motion; slide-over drawers are 440px wide on desktop and full-width bottom sheets on mobile with >=44px tap targets."
radius: "Refined architectural geometry: 16px on the floating command dock and winner showcase frame, 12px on drawer cards and tier pills, 9999px on telemetry status chips and hotkey pills, with subtle 1px rgba(230, 194, 122, 0.24) gilded hairlines and inner specular top borders."
---

# 3D Annual Gala Lucky Draw Stage — Design System

## Overview
A full-bleed B2B corporate annual gala 3D lucky draw big-screen stage application for [BRAND], hosted for [HOST_ORG] at [VENUE_SUBTITLE]. It displays an interactive Three.js 3D Fibonacci-sphere nebula of luminous champagne-gold and ivory employee plaques surrounded by volumetric gala spotlights and brass orbital rings, complete with CSV/paste roster import, configurable Grand/First/Second/Third prize tiers, strict duplicate-exclusion draw logic, live winners ledger with CSV/JSON/2x PNG poster and 60fps WebM clip exports, procedural Web Audio drumroll and brass fanfare, localStorage persistence, fullscreen Stage Focus hotkeys, and single-file src/content.ts branding.

- Audience: Corporate event producers, HR and people operations teams, startup founders, and live gala MCs projecting onto banquet hall LED walls or operating draws from laptops and phones.
- Tone: Ceremonial, gilded, authoritative, and theatrical without casino clutter—warm banquet hospitality fused with precision broadcast stagecraft.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Obsidian Velvet Stage** `#080608` — Primary full-bleed stage background and deep banquet hall canvas void
- **Smoked Bronze Glass** `#130F12` — Translucent header, command dock, and slide-over drawer panel background (with backdrop-blur and 1px champagne hairline)
- **Gilded Slate Card** `#1C161A` — Elevated prize tier cards, roster rows, and winner ledger plaques
- **Brushed Champagne Gold** `#E6C27A` — Signature luxury accent for 3D plaque borders, astrolabe gimbal rings, active tier outlines, and hero tabular numbers
- **Luminous Ivory Foil** `#F7E7C4` — Bright specular gold-ivory highlight for winner names, active spotlights, and metallic button rim
- **Festive Gala Crimson** `#C4243B` — Theatrical secondary accent for primary Launch Draw CTA, Grand Prize badge, volumetric stage uplights, and celebratory foil confetti
- **Warm Porcelain Ink** `#F5EFE6` — Primary high-contrast readable typography across stage HUD and drawers
- **Muted Travertine** `#A99C8E` — Secondary labels, employee departments, keyboard hotkey hints, and subtle dividers
- **Verified Emerald** `#34C785` — Duplicate-exclusion fairness lock indicator and CSV import confirmation state

## Typography
- **Ceremonial Gala Display & Winner Headlines** — Cormorant Garamond (OFL), weights 600/700. Self-host the font files.
- **Stage Controls, Drawers & Readable UI** — Plus Jakarta Sans (OFL), weights 400/500/600/700. Self-host the font files.
- **Tabular Counters, Employee IDs & Hotkeys** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Full-viewport zero-scroll stage shell (100vw x 100dvh) with 16px-24px outer stage margin for floating HUD bars, 12px-16px internal card padding, and generous breathing room around the central 3D sphere so at least 70% of the viewport showcases unobstructed WebGL motion; slide-over drawers are 440px wide on desktop and full-width bottom sheets on mobile with >=44px tap targets.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% code-drawn real-time 3D WebGL stage, procedural high-DPI CanvasTexture luminous employee name plaques with metallic Art Deco corner filigree, additive volumetric stage spotlight cones, etched brass astrolabe rings, bespoke inline SVG gala crest emblem, and offline Canvas-rendered 2x PNG gala winner posters—zero external bitmap downloads or stock photos.

## Shapes
- Border radius: Refined architectural geometry: 16px on the floating command dock and winner showcase frame, 12px on drawer cards and tier pills, 9999px on telemetry status chips and hotkey pills, with subtle 1px rgba(230, 194, 122, 0.24) gilded hairlines and inner specular top borders. (token: `full`)

## Components
- Floating Gala Stage Header (Fixed top overlay (top: 14px, left: 16px, right: 16px) with max-width 1400px centered, smoked bronze glass surface (rgba(19,15,18,0.72), backdrop-blur-md, 1px champagne border), 60px height on desktop. On 390px mobile, collapses center telemetry pill into a sleek secondary status strip directly beneath the compact 52px header bar so nothing clips or overflows horizontally.)
- Full-Bleed Three.js 3D Gilded Sphere Stage (Full-viewport absolute WebGL canvas (inset: 0, width: 100%, height: 100%) with pixel ratio clamped to min(devicePixelRatio, 2), responsive perspective camera auto-framing the sphere cleanly on both 16:9 widescreen LED walls (1440x900+) and 9:19 portrait phones (390x844), keeping the sphere centered in the optical middle between the top bar and bottom command dock.)
- Floating Stage Command Dock (Fixed bottom floating bar (bottom: 18px, centered, max-width 1180px on desktop) arranged as a 3-zone flex row with 12px gaps. On 390px mobile, stacks into a compact two-row floating console: horizontally scrollable tier pills on row 1, and prominent Launch Draw button + batch stepper + export menu on row 2, keeping touch targets >=44px and zero horizontal page overflow.)
- Winner Spotlight Reveal Overlay (Centered modal overlay (max-width 860px, padding 28px on desktop / 18px on mobile) with subtle radial vignette scrim so the 3D confetti shower and gilded sphere remain visibly shimmering around the frame.)
- Roster, Prize & Brand Studio Drawer (Right-aligned slide-over panel (440px wide, full height on desktop; 86dvh rounded bottom sheet on mobile) styled in smoked bronze glass with sticky tab bar and smooth internal scrolling.)
- Live Winners Board & Export Ledger Drawer (Right-aligned 440px drawer on desktop / bottom sheet on mobile with grouped tier cards, sticky export toolbar, and clear visual hierarchy.)

## Do's and Don'ts
- Don't: Never include any hardcoded four-digit calendar years or specific calendar dates anywhere in headings, default copy, winner ledgers, CSV/JSON exports, or PNG posters—always keep every label evergreen (e.g. 'Annual Gala', 'Grand Finale', 'Round #1').
- Don't: Never reference any real commercial company, hardware trademark, celebrity name, or real brand logo—every employee name, organization, and prize item must be 100% fictional and original.
- Don't: Never mention VibeFather anywhere in the app UI, sample roster, or exported files except the optional discrete [CREDIT] footer link inside the drawer.
- Don't: Never call any backend API, external database, analytics script, external audio file, or font/script CDN—every font, sound effect, 3D geometry, and PNG/WebM export must run 100% locally offline in static files.
- Don't: Never ship source maps (build.sourcemap must be false), never copy src/ into dist/, and always use relative asset paths (base: './') with zero console errors at 1440x900 desktop and 390x844 mobile.
- Don't: Never open the page with an empty roster, a blocking modal overlay, or a flat non-3D fallback when WebGL is available; the luminous 3D gilded name sphere preloaded with 60 fictional employees must animate immediately on first paint.
- Don't: Never use Math.random() alone when crypto.getRandomValues() is available for winner draws, and never allow the same participant to win twice while No-Repeat Lock is enabled.
- Don't: Never use clip-path or zero-height hidden containers waiting for IntersectionObserver to reveal content; all HUD panels and stage visuals must render visibly by default.

## Motion
- Three.js 3D Fibonacci-sphere continuous orbital rotation in idle mode (0.14 rad/s) with smooth pointer-driven parallax tilt and click-drag orbit inspection.
- Dramatic spin acceleration curve (ease-in cubic over 1100ms up to 4.8 rad/s) with widening volumetric crimson/gold spotlight cones and camera pullback (+2.4 units Z) to build stage anticipation.
- Spring-damped deceleration and winner lock-on (1250ms ease-out quintic) where chosen luminous gold plaques glide forward to center stage while a burst of 260 instanced metallic gold and crimson confetti ribbons arcs outward with gravity and flutter physics.
- CSS tactile button press detents (scale 0.97, 120ms cubic-bezier(0.22, 1, 0.36, 1)), champagne specular light sweep across the Launch Draw CTA on hover, and smooth 280ms slide-over drawer transitions.
- Full prefers-reduced-motion compliance: slows ambient stardust and sphere drift, skips heavy camera shake and confetti bursts, and reveals winners with crisp instant opacity transitions.

## Imagery
100% code-drawn real-time 3D WebGL stage, procedural high-DPI CanvasTexture luminous employee name plaques with metallic Art Deco corner filigree, additive volumetric stage spotlight cones, etched brass astrolabe rings, bespoke inline SVG gala crest emblem, and offline Canvas-rendered 2x PNG gala winner posters—zero external bitmap downloads or stock photos.

## Tone
Ceremonial, gilded, authoritative, and theatrical without casino clutter—warm banquet hospitality fused with precision broadcast stagecraft.

---
— Prompt by VibeFather · https://vibefather.ai/t/3d-annual-gala-lucky-draw-stage · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
