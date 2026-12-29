---
name: "Editorial Newspaper Highlighter Motion"
rounded: "none"
colors:
  warm_archival_newsprint: "#F4EFE3"
  aged_rag_margin: "#E8DFCC"
  letterpress_carbon_ink: "#191714"
  graphite_column_ink: "#595248"
  translucent_amber_marker: "#F5B82E"
  vermilion_editorial_marker: "#E24A2B"
  archival_hairline_rule: "#C7BAA3"
  documentary_spotlight_umber: "#211C16"
  studio_slate_capsule: "#26221D"
  signal_moss_confirm: "#15803D"
typography:
  broadsheet_masthead_editorial_headline: { family: "Playfair Display", weights: [600, 700, 800] }
  featured_newspaper_column_pull_quote: { family: "Newsreader", weights: [400, 500, 600] }
  controls_popover_labels_preset_buttons: { family: "Inter", weights: [400, 500, 600] }
  timeless_edition_folio_marginal_callout_badge_code_drawer: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Full-bleed 100vw x 100dvh warm archival newsprint (#F4EFE3) stage with zero page scroll and zero permanent top/side/bottom chrome. On 1440x900 desktop, the subtly 3D-tilted broadsheet editorial sheet fills ~86% width x ~84% height with refined newsprint breathing room and a clean multi-column newspaper hierarchy (featured focal column + subtle contextual flanking column + right marginal callout zone); on 390x844 mobile and 9:16 portrait mode, the canvas switches seamlessly to a crisp vertical single-column newspaper clipping occupying ~90% width x ~82% height with oversized Playfair Display headline (>= 28px effective) and spacious Newsreader body (>= 16px effective), placing the marginal callout badge cleanly below the lead quote with zero clipping, zero overlap, and zero empty dead bands. Single collapsed bottom-right floating capsule sits 16px inset from viewport edges (<= 40px tall)."
radius: "4px sharp archival paper-clipping corner edge on the broadsheet sheet; 6px crisp stamp badge corners on the vermilion marginal callout pill; 999px full-pill bottom-right floating action capsule; 16px on the warm-slate Controls/Export popover; 10px on palette swatches, live quote inputs, and code tabs."
---

# Editorial Newspaper Highlighter Motion — Design System

## Overview
A pure-stage, zero-chrome full-bleed warm textured archival newsprint (#F4EFE3) 60fps deterministic documentary broadsheet motion block with subtle 3D camera tilt and soft depth-of-field edge vignette. Right from t = 0.00s, a timeless fictional editorial newspaper column ([BRAND] 'The Meridian Ledger', headline [HEADLINE] 'Why Focused Teams Outbuild Giants' — zero calendar dates or years) is framed in crisp letterpress serif typography while a glowing translucent chisel-tip amber highlighter (#F5B82E) is already actively sweeping across the first key phrase ([HIGHLIGHT_1] 'ship ten times faster'), followed smoothly by a vermilion editorial highlighter (#E24A2B) across [HIGHLIGHT_2] ('zero design debt'), subtle dim-spotlight focus isolating the lead quote, a crisp marginal callout bracket badge ([MARGIN_NOTE] 'KEY FINDING · 01'), gesture-gated soft felt-marker swoosh Web Audio SFX (mute toggle), live custom quote input, and deterministic window.__vfSeek(t) time control. On initial load, only the live looping 60fps archival newsprint stage occupying >= 80% dead-center and ONE collapsed bottom-right floating capsule (<= 40px tall, carrying data-vf-stage-chrome) appear; Controls/Export popover and slide-over React/Motion, GSAP, and Plain HTML Code drawer open strictly on demand.

- Audience: Video essayists, documentary filmmakers, indie newsletter authors, product marketers, and social creators producing tactile editorial broadsheet quote highlights without heavyweight video editors.
- Tone: Archival, authoritative, documentary, tactile, and warm — letterpress carbon ink on rag newsprint illuminated by luminous translucent amber and vermilion felt-marker strokes.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Warm Archival Newsprint** `#F4EFE3` — Full-bleed 100dvh textured rag newsprint backdrop and broadsheet column stock
- **Aged Rag Margin** `#E8DFCC` — Subtle paper fiber grain, outer archival edge tint, and subtle folded column crease shading
- **Letterpress Carbon Ink** `#191714` — High-contrast serif headline, masthead banner, and primary featured editorial paragraph ink
- **Graphite Column Ink** `#595248` — Secondary surrounding newspaper body text, drop-cap detail, and timeless folio typography
- **Translucent Amber Marker** `#F5B82E` — First organic chisel-tip felt-marker highlighter stroke painted with multiply ink-bleed transparency
- **Vermilion Editorial Marker** `#E24A2B` — Second vivid highlighter sweep, marginal callout accent pill, and hand-drawn margin bracket
- **Archival Hairline Rule** `#C7BAA3` — Crisp 1px broadsheet column dividers, masthead double-rules, and marginal note stem line
- **Documentary Spotlight Umber** `#211C16` — Soft translucent radial dim-spotlight vignette gently isolating the active highlighted quote
- **Studio Slate Capsule** `#26221D` — Refined dark warm-charcoal bottom-right floating action capsule and popover contrasting cleanly on newsprint
- **Signal Moss Confirm** `#15803D` — Crisp Code Drawer copied check indicator and active playback confirmation dot

## Typography
- **Broadsheet Masthead & Editorial Headline** — Playfair Display (OFL), weights 600/700/800. Self-host the font files.
- **Featured Newspaper Column & Pull Quote** — Newsreader (OFL), weights 400/500/600. Self-host the font files.
- **Controls Popover Labels & Preset Buttons** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **Timeless Edition Folio, Marginal Callout Badge & Code Drawer** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Full-bleed 100vw x 100dvh warm archival newsprint (#F4EFE3) stage with zero page scroll and zero permanent top/side/bottom chrome. On 1440x900 desktop, the subtly 3D-tilted broadsheet editorial sheet fills ~86% width x ~84% height with refined newsprint breathing room and a clean multi-column newspaper hierarchy (featured focal column + subtle contextual flanking column + right marginal callout zone); on 390x844 mobile and 9:16 portrait mode, the canvas switches seamlessly to a crisp vertical single-column newspaper clipping occupying ~90% width x ~82% height with oversized Playfair Display headline (>= 28px effective) and spacious Newsreader body (>= 16px effective), placing the marginal callout badge cleanly below the lead quote with zero clipping, zero overlap, and zero empty dead bands. Single collapsed bottom-right floating capsule sits 16px inset from viewport edges (<= 40px tall).
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% procedural high-DPI HTML5 Canvas 2D warm archival newsprint broadsheet (#F4EFE3): deterministic seeded rag-paper fiber noise and subtle newsprint halftone speckling cached to an offscreen texture pattern, crisp double-rule editorial masthead and column hairlines (zero dates/years), sharp Playfair Display and Newsreader letterpress typography, multi-pass organic chisel-tip felt-marker highlighter polygons with multiply ink transparency and end-cap pooling, archival hand-drawn margin bracket + badge, and soft documentary optical vignette. Zero external images, bitmaps, or real newspaper trademarks.

## Shapes
- Border radius: 4px sharp archival paper-clipping corner edge on the broadsheet sheet; 6px crisp stamp badge corners on the vermilion marginal callout pill; 999px full-pill bottom-right floating action capsule; 16px on the warm-slate Controls/Export popover; 10px on palette swatches, live quote inputs, and code tabs. (token: `none`)

## Components
- Full-Bleed Archival Newsprint 60fps Highlighter Stage (Fixed 100vw x 100dvh warm archival newsprint (#F4EFE3) container (overflow-hidden) centering the DPR-scaled HTML5 Canvas at >= 80% focal dominance across 1440x900 desktop and 390x844 portrait mobile with zero scroll and zero permanent chrome.)
- Collapsed Bottom-Right Floating Action Capsule (Fixed bottom-4 right-4 z-30 wrapper with data-vf-stage-chrome, inline-flex items-center gap-1 h-9 sm:h-10 px-1.5 rounded-full, strictly <= 40px height and zero horizontal overflow on 390x844 mobile.)
- On-Demand Editorial Quote, Ink & Export Popover (Fixed bottom-16 right-4 z-40 warm charcoal glass panel (bg-[#26221D]/95 backdrop-blur-2xl border border-[#F4EFE3]/16 rounded-2xl p-4 shadow-2xl text-[#F4EFE3]) wrapped in data-vf-stage-chrome with >= 36px touch targets.)
- On-Demand Multi-Engine Slide-Over Code Drawer (Fixed inset-y-0 right-0 z-40 flex flex-col bg-[#1C1915]/96 backdrop-blur-2xl border-l border-[#F4EFE3]/14 text-[#F4EFE3] with sticky tab switcher header and independently scrollable JetBrains Mono code viewport.)

## Do's and Don'ts
- Don't: NO permanent top header, NO permanent sidebar, NO permanent heavy bottom timeline deck, and NO page footer on initial load; the full-bleed warm archival newsprint (#F4EFE3) 100dvh stage must center the broadsheet highlighter animation at >= 80% focal dominance with only ONE collapsed bottom-right floating capsule (<= 40px tall) tagged with data-vf-stage-chrome.
- Don't: NEVER open on a blank, faded, or unhighlighted page at t = 0.00s–0.80s: the archival broadsheet column must already be razor-sharp and framed while the translucent amber highlighter (#F5B82E) is already visibly sweeping across [HIGHLIGHT_1] ('ship ten times faster') from frame 0.
- Don't: NEVER display ANY calendar dates, months, weekdays, or years (no 2024/2025/2026) anywhere on the broadsheet masthead, folio, margin badge, or copy — use timeless volume and edition numbering only (e.g. 'VOL. XIV · EDITION NO. 42').
- Don't: Render ZERO 'VibeFather' or 'Template by VibeFather' strings anywhere in the UI, floating capsule, canvas, popover, or copyable code snippets (omit [CREDIT] visually in this pure motion stage), and never use the phrase 'Vibe Motion' anywhere.
- Don't: Never use real newspaper, publisher, or competitor brand names (no New York Times, Wall Street Journal, Washington Post, Bloomberg, Economist, Financial Times).
- Don't: No backend, remote API endpoints, analytics scripts, or external HTTP requests at runtime.
- Don't: Never include external CDN URLs (no fonts.googleapis, fonts.gstatic, unpkg, jsdelivr, or cdnjs links) anywhere in index.html, TypeScript source, or the copyable React/Motion, GSAP, and Plain HTML code tabs.
- Don't: Never use href='./' or bare directory links anywhere; use button elements or href='#' only for interactive actions.
- Don't: No source maps in production builds (set build.sourcemap: false in vite.config.ts) and keep dist/ well under 20 MB.
- Don't: Never autoplay Web Audio on initial page load; initialize AudioContext strictly after an explicit user click on the Audio Mute/Unmute toggle, with zero external .mp3/.wav files.
- Don't: Never hide elements with clip-path: inset(...) paired with IntersectionObserver; ensure bespoke spacious single-column vertical mobile framing on 390x844 (all body text >= 16px effective, zero overlap with margin badge or corner capsule, zero console errors, zero horizontal overflow).

## Motion
- Pure deterministic 60fps seamless 7.5-second documentary cycle (450 frames, speed-scalable 0.5x–2.0x) computed strictly from elapsed seconds t via renderBroadsheetFrame(ctx, w, h, t, config) and externally controllable via window.__vfSeek(t) so every chisel-tip highlighter polygon, paper camera micro-pan, spotlight dim falloff, and marginal badge slide is 100% reproducible.
- CRITICAL FRAME-0 PRESENCE (0.00s–0.80s): The textured archival broadsheet column, masthead ('THE MERIDIAN LEDGER · VOL. XIV · EDITION NO. 42'), bold Playfair Display headline ('Why Focused Teams Outbuild Giants'), and crisp Newsreader featured paragraph are ALREADY 100% sharp and balanced at t = 0.00s under a subtle -2.0° documentary camera tilt, AND the glowing translucent amber highlighter (#F5B82E) is already ~55% swept across [HIGHLIGHT_1] ('ship ten times faster') so frame 0 reads instantly as an active documentary highlighter animation.
- Amber Sweep & Spotlight Lock (0.00s–2.20s): The organic chisel-tip amber marker finishes sweeping cleanly across [HIGHLIGHT_1] with deterministic Mulberry32-seeded feathered bristle edges, natural 18° angled chisel ends, subtle pooled ink density at the start and stop caps, and real Canvas multiply blending so the carbon letterpress letters stay 100% crisp underneath while the documentary camera eases subtly forward (1.00x -> 1.045x) and a warm umber spotlight vignette softly dims peripheral columns.
- Vermilion Second Sweep & Marginal Callout Reveal (2.20s–4.50s): A vivid translucent vermilion highlighter (#E24A2B) sweeps dynamically left-to-right across [HIGHLIGHT_2] ('zero design debt') while a crisp hand-ruled archival margin bracket draws in and slides the [MARGIN_NOTE] ('KEY FINDING · 01') pill badge cleanly into position beside the paragraph (or cleanly anchored beneath the quote in portrait mobile).
- Editorial Hold & Seamless Return (4.50s–7.50s): From 4.50s–6.30s both glowing highlights, the crisp serif column, and the marginal badge hold steadily with ultra-subtle 3px documentary camera drift; from 6.30s–7.50s the vermilion stroke lifts gently and camera eases seamlessly back to the opening t = 0.00s active amber-sweep state. Under prefers-reduced-motion: reduce, pause deterministically on the peak dual-highlighted editorial frame (t = 4.90s) while keeping live quote editing, scrubbing, and exports fully interactive.

## Imagery
100% procedural high-DPI HTML5 Canvas 2D warm archival newsprint broadsheet (#F4EFE3): deterministic seeded rag-paper fiber noise and subtle newsprint halftone speckling cached to an offscreen texture pattern, crisp double-rule editorial masthead and column hairlines (zero dates/years), sharp Playfair Display and Newsreader letterpress typography, multi-pass organic chisel-tip felt-marker highlighter polygons with multiply ink transparency and end-cap pooling, archival hand-drawn margin bracket + badge, and soft documentary optical vignette. Zero external images, bitmaps, or real newspaper trademarks.

## Tone
Archival, authoritative, documentary, tactile, and warm — letterpress carbon ink on rag newsprint illuminated by luminous translucent amber and vermilion felt-marker strokes.

---
— Prompt by VibeFather · https://vibefather.ai/t/editorial-newspaper-highlighter-motion · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
