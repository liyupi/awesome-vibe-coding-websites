---
name: "Paper Rip Collage Evidence Board FX"
rounded: "full"
colors:
  warm_archival_cork: "#C4A47C"
  aged_newsprint_paper: "#F4ECD8"
  exposed_paper_pulp: "#FDFBF4"
  pressroom_charcoal_ink: "#1A1918"
  investigative_crimson_yarn: "#B91C1C"
  antique_brass_pin: "#C99A3B"
  highlighter_amber_wash: "#F2C94C"
  slate_archival_felt: "#171B22"
  aged_manila_folio: "#E4D4B5"
typography:
  torn_newspaper_clipping_headlines_and_masthead_banners: { family: "Playfair Display", weights: [700, 900] }
  bottom_floating_chrome_pills_customization_drawer_inputs_and_modal_tabs: { family: "Inter", weights: [400, 500, 600] }
  exhibit_captions_file_serial_tags_transcript_excerpts_timecode_and_code_snippets: { family: "IBM Plex Mono", weights: [400, 500, 700] }
spacing: "Full-viewport 100vw x 100vh zero-margin collage stage; clippings and exhibit cards breathe with balanced editorial overlap inside an 84% central safe zone; floating bottom stage chrome inset 16px from the bottom edge."
radius: "Zero rounded corners on torn-paper edges (procedural multi-octave jagged polygon vertices), crisp 2px corners on instant-film print frames, 9999px capsule buttons and 14px frosted floating inspector drawer in the bottom chrome."
---

# Paper Rip Collage Evidence Board FX — Design System

## Overview
A pure-stage 60fps mixed-media torn-paper transition and pinned evidence board motion studio for [BRAND]. It animates a procedural jagged paper rip peeling back to reveal a tactile investigative collage anchored by [HEADLINE], three pinned vector exhibit cards ([CLUE_ONE], [CLUE_TWO], [CLUE_THREE]), brass thumbtacks, and animated catenary yarn threads under a smooth editorial dolly-zoom camera, complete with selectable paper stocks, transparent alpha compositing, synthesized Web Audio paper-tear foley, real 60fps WebM & 2x PNG export, and copyable Web / HyperFrames / Remotion code.

- Audience: Investigative video essayists, documentary editors, motion designers, and creative storytellers seeking broadcast-grade mixed-media collage effects locally in the browser.
- Tone: Tactile archival journalism, crisp broadsheet print typography, warm physical paper craft, and purposeful investigative suspense.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Warm Archival Cork** `#C4A47C` — Primary tactile corkboard ground with subtle mottled organic weave in Warm Archival Cork stock
- **Aged Newsprint Paper** `#F4ECD8` — Primary torn newspaper clipping and instant-film frame paper stock with faint deckled pulp edges
- **Exposed Paper Pulp** `#FDFBF4` — Jagged inner torn-fiber bevel rendered along every procedural paper rip edge
- **Pressroom Charcoal Ink** `#1A1918` — High-contrast broadsheet headlines, vector schematic ink, redaction bars, and mono transcript text
- **Investigative Crimson Yarn** `#B91C1C` — Primary animated catenary string connecting brass pins, red stamp ink, and active evidence callouts
- **Antique Brass Pin** `#C99A3B` — Metallic radial-gradient thumbtack heads pinning clippings and yarn anchors
- **Highlighter Amber Wash** `#F2C94C` — Semi-transparent chisel-tip marker highlight sweeping across key headline phrases
- **Slate Archival Felt** `#171B22` — Alternate high-contrast dark felt board ground for moody investigative sequences
- **Aged Manila Folio** `#E4D4B5` — Alternate warm manila folder backing stock paired with archival cobalt twine (#1D4ED8)

## Typography
- **Torn newspaper clipping headlines and masthead banners** — Playfair Display (OFL), weights 700/900. Self-host the font files.
- **Bottom floating chrome pills, customization drawer inputs, and modal tabs** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **Exhibit captions, file serial tags, transcript excerpts, timecode, and code snippets** — IBM Plex Mono (OFL), weights 400/500/700. Self-host the font files.

## Layout
- Spacing system: Full-viewport 100vw x 100vh zero-margin collage stage; clippings and exhibit cards breathe with balanced editorial overlap inside an 84% central safe zone; floating bottom stage chrome inset 16px from the bottom edge.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% original procedural Canvas 2D mixed-media artwork: offscreen-cached archival paper fiber grain, cork/felt weave noise, deckled multi-vertex torn paper polygons with exposed white pulp rim, translucent angled masking tape strips, halftone-shaded vector architectural/nautical/radio schematics inside instant-film frames, redaction ink bars, metallic brass pins, and dual-pass shadow-cast twisted yarn. Zero external images or scans.

## Shapes
- Border radius: Zero rounded corners on torn-paper edges (procedural multi-octave jagged polygon vertices), crisp 2px corners on instant-film print frames, 9999px capsule buttons and 14px frosted floating inspector drawer in the bottom chrome. (token: `full`)

## Components
- Full-Viewport 60fps Torn-Paper Collage Stage (Fixed 100vw x 100vh stage with crisp devicePixelRatio scaling (capped at 2x). Responsive camera scaling automatically fits the full collage cluster cleanly inside both 1440x900 desktop and 390x844 vertical mobile viewports with balanced framing and zero overflow.)
- Floating Bottom Stage Chrome & Transport Pill (Compact bottom-centered or bottom-right floating frosted pill dock with 40px+ touch targets, gracefully wrapping into two neat rows on 390px mobile viewports without horizontal overflow.)
- Collapsible Live Customization Drawer (Compact 340px floating panel positioned directly above the right side of the bottom dock (full-width sheet on mobile < 640px) with scrollable interior so the live collage canvas stays visible.)
- Collapsible Web / HyperFrames / Remotion Code Drawer (560px floating dark-code drawer anchored above the bottom dock (responsive mobile sheet) using IBM Plex Mono with crisp syntax readability and tab switcher.)

## Do's and Don'ts
- Don't: Do not load external photos, scanned newspapers, CDN fonts, CDN scripts, or external audio files; keep zero runtime network requests.
- Don't: Do not mention real camera brands (never use the word 'Polaroid'), real newspapers, documentary channels, video platforms, or editing software brands anywhere in UI, copy, titles, or code.
- Don't: Do not print any calendar dates, publication dates, timestamps, or copyright years anywhere on the clippings, stamps, or studio UI.
- Don't: Do not frame the collage canvas with permanent sidebars, top marketing navbars, pricing blocks, hero prose, or footers.
- Don't: Do not omit data-vf-stage-chrome='true' from the outer wrapper enclosing all floating controls, transport pills, customization drawer, and code drawer.
- Don't: Do not start Web Audio foley before a user click gesture; keep sound muted by default with an obvious toggle.
- Don't: Do not emit source maps or root-relative asset paths; keep Vite base as './' and build.sourcemap as false.
- Don't: Do not fake PNG or WebM exports; implement authentic high-DPI 2x Canvas toBlob downloads and real 60fps captureStream MediaRecorder WebM loop exports honoring Solid vs Transparent Alpha mode.

## Motion
- Deterministic 8.0-second seamless loop driven strictly by elapsed time t in renderCollageFrame(t): opens at t=0.0s with the textured kraft dossier sheet already parting along a jagged diagonal tear to reveal the center headline clipping, finishing the tactile paper-rip peel with realistic curling shadow by t=1.10s.
- Staggered stop-motion-inspired tactile pin-down of the three exhibit cards ([CLUE_ONE], [CLUE_TWO], [CLUE_THREE]) between t=1.15s and t=2.85s, using stepped subtle posterized micro-rotation paired with crisp brass thumbtack drop-shadow settlement.
- Chisel-tip amber highlighter stroke sweeping beneath [HEADLINE] and rubber ink stamp ('VERIFIED // FILE #408') punching down with damped impact scale.
- Animated multi-strand catenary crimson yarn unspooling smoothly from the center brass pin to each exhibit node between t=2.90s and t=5.20s, tightening with gentle elastic sway and casting soft offset shadows onto the clippings below.
- Smooth editorial camera dolly-zoom glide touring the connected cluster between t=5.20s and t=7.25s before a fresh deckled kraft tear sweeps cleanly across to complete the seamless 8.0s loop.

## Imagery
100% original procedural Canvas 2D mixed-media artwork: offscreen-cached archival paper fiber grain, cork/felt weave noise, deckled multi-vertex torn paper polygons with exposed white pulp rim, translucent angled masking tape strips, halftone-shaded vector architectural/nautical/radio schematics inside instant-film frames, redaction ink bars, metallic brass pins, and dual-pass shadow-cast twisted yarn. Zero external images or scans.

## Tone
Tactile archival journalism, crisp broadsheet print typography, warm physical paper craft, and purposeful investigative suspense.

---
— Prompt by VibeFather · https://vibefather.ai/t/paper-rip-collage-evidence-board-fx · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
