---
name: "Newspaper Headline Highlight Zoom FX"
rounded: "none"
colors:
  warm_rag_newsprint: "#F2E9DA"
  darkroom_studio_desk: "#14110E"
  pressroom_carbon_ink: "#181512"
  fluorescent_canary_marker: "#FACC15"
  vermilion_signal_stamp: "#EF4444"
  fold_crease_ochre: "#DFD1B8"
  lead_column_charcoal: "#4A423A"
  aged_ledger_rule: "#8B7E6E"
typography:
  broadsheet_masthead_highlighted_focal_headline: { family: "Playfair Display Variable", weights: [600, 700, 800] }
  editorial_deck_subhead_pull_stat_broadsheet_body_columns: { family: "Newsreader Variable", weights: [400, 500, 600] }
  edition_ledger_stamp_diagram_telemetry_timecode_code_export: { family: "JetBrains Mono Variable", weights: [500, 600] }
spacing: "Full-viewport locked zero-scroll studio canvas (`h-[100dvh] w-screen overflow-hidden flex items-center justify-center p-2 sm:p-5 bg-[#14110E]`). Canvas container strictly honors 16:9 or 9:16 aspect ratio centered on stage with zero horizontal overflow on 1440x900 desktop and 390x844 mobile. Inside renderAt(), 16:9 desktop displays the broadsheet masthead banner across top 9%-18%, the prominent focal headline + subhead + highlighted key statistic across the center-left main two-column span (22%-84%), and a crisp procedural halftone schematic diagram + sidebar brief in the right column; 9:16 vertical reel crops tightly into a macro investigative column where the masthead rule sits cleanly at 10%-17%, oversized crisp headline at 21%-42%, italicized subhead at 44%-53%, glowing highlighted key statistic callout at 56%-66%, and readable lead body paragraph at 69%-86% leaving generous clearance above the compact bottom-right corner pill."
radius: "Razor-sharp 0px traditional letterpress column rules and masthead hairlines, subtle 2px chisel-tip organic marker corners, 9999px darkroom frosted floating corner pill, 16px Controls/Code popover drawer."
---

# Newspaper Headline Highlight Zoom FX — Design System

## Overview
A zero-chrome studio-stage 60fps deterministic documentary newspaper highlight zoom motion effect for [BRAND] (headline '[HEADLINE]', key statistic '[KEY_STAT]', deck subhead '[SUBHEAD]', primary highlighter ink [HIGHLIGHT_COLOR]) exposing renderAt(ctx, width, height, tSeconds, config) and window.__VF_RENDER_AT__(t). Renders a tactile warm cotton-newsprint broadsheet article layout with authentic serif typography, masthead ledger rule, procedural halftone column diagram, soft fold crease, and deterministic paper grain while a smooth macro camera pushes in with subtle shallow depth-of-field tilt, gentle handheld camera breathing, and organic chisel-tip glowing highlighter marker sweeps painting across the headline and key statistic phrase. Opens directly on the hero climax frame (t = 2.40s) with crisp focus and zero blank intro frames. Supports 16:9 widescreen and 9:16 vertical reels, live editing of headline/stat/body text, 4 marker ink presets, watermark-free local 60fps MediaRecorder WebM & 2x PNG export, and Web / HyperFrames / Remotion code tabs inside a discreet bottom-right data-vf-stage-chrome pill and collapsible drawer.

- Audience: YouTube documentary filmmakers, explainer channel editors, journalists, educators, and social video creators who need authentic animated newsprint highlight push-ins without heavy desktop compositing suites.
- Tone: Tactile investigative documentary cinema: warm archival newsprint paper, crisp lead-press carbon ink, luminous fluorescent yellow and vermilion felt-tip emphasis, shallow macro-lens depth, and disciplined editorial broadsheet authority.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Warm Rag Newsprint** `#F2E9DA` — Primary tactile archival broadsheet paper surface overlaid with deterministic fibrous cotton grain
- **Darkroom Studio Desk** `#14110E` — Outer zero-chrome documentary studio stage framing the broadsheet canvas and optical corner vignette tone
- **Pressroom Carbon Ink** `#181512` — High-contrast letterpress black ink for masthead, Playfair Display headline, key statistic, and column rules
- **Fluorescent Canary Marker** `#FACC15` — Default [HIGHLIGHT_COLOR] glowing translucent chisel-tip highlighter sweep across the focal headline and statistic
- **Vermilion Signal Stamp** `#EF4444` — Secondary bold investigative editorial accent for the 'SPECIAL REPORT' section flag, pull-quote rule, and alternate crimson highlighter preset
- **Fold Crease Ochre** `#DFD1B8` — Subtle warm broadsheet center-fold shadow gradient and aged editorial schematic tint
- **Lead Column Charcoal** `#4A423A` — Readable secondary newsprint ink for body columns, editorial byline, and diagram labels
- **Aged Ledger Rule** `#8B7E6E` — Fine column hairline dividers, masthead metadata ledger stamps, and halftone diagram gridlines

## Typography
- **Broadsheet Masthead & Highlighted Focal Headline** — Playfair Display Variable (OFL), weights 600/700/800. Self-host the font files.
- **Editorial Deck Subhead, Pull-Stat & Broadsheet Body Columns** — Newsreader Variable (OFL), weights 400/500/600. Self-host the font files.
- **Edition Ledger Stamp, Diagram Telemetry, Timecode & Code Export** — JetBrains Mono Variable (OFL), weights 500/600. Self-host the font files.

## Layout
- Spacing system: Full-viewport locked zero-scroll studio canvas (`h-[100dvh] w-screen overflow-hidden flex items-center justify-center p-2 sm:p-5 bg-[#14110E]`). Canvas container strictly honors 16:9 or 9:16 aspect ratio centered on stage with zero horizontal overflow on 1440x900 desktop and 390x844 mobile. Inside renderAt(), 16:9 desktop displays the broadsheet masthead banner across top 9%-18%, the prominent focal headline + subhead + highlighted key statistic across the center-left main two-column span (22%-84%), and a crisp procedural halftone schematic diagram + sidebar brief in the right column; 9:16 vertical reel crops tightly into a macro investigative column where the masthead rule sits cleanly at 10%-17%, oversized crisp headline at 21%-42%, italicized subhead at 44%-53%, glowing highlighted key statistic callout at 56%-66%, and readable lead body paragraph at 69%-86% leaving generous clearance above the compact bottom-right corner pill.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% procedural high-DPI HTML5 Canvas 2D warm newsprint broadsheet rendering: deterministic fibrous cotton-rag paper texture tile, soft vertical center-fold crease shadow, crisp letterpress double-ruled masthead, Vermilion Signal 'SPECIAL REPORT' stamp flag, realistic concrete investigative text columns, procedural halftone dot-engraved urban microgrid schematic diagram, textured chisel-tip translucent marker strokes, and optical macro depth-of-field vignette. Zero external images.

## Shapes
- Border radius: Razor-sharp 0px traditional letterpress column rules and masthead hairlines, subtle 2px chisel-tip organic marker corners, 9999px darkroom frosted floating corner pill, 16px Controls/Code popover drawer. (token: `none`)

## Components
- Full-Viewport Documentary Newsprint Macro Stage (Fixed full-viewport centered zero-scroll stage (`h-[100dvh] w-screen overflow-hidden flex items-center justify-center p-2 sm:p-5`). Respects 16:9 or 9:16 frame proportions cleanly with crisp legibility and zero clipping or pill collision on 1440x900 desktop and 390x844 mobile.)
- Corner Floating Control Pill & Collapsible Controls/Code Drawer (Pinned discreetly in the bottom-right corner (`fixed bottom-4 right-4 z-30` on desktop, `fixed bottom-3 right-3 z-30` compact pill on 390x844 mobile — never full-width spanning left-to-right), with crisp 1px warm-zinc border and 0px horizontal overflow.)

## Do's and Don'ts
- Don't: Do NOT render a blank, black, or un-highlighted initial frame; default live playback and prefers-reduced-motion must open directly at hero peak frame t = 2.40s with the macro-zoomed headline and both glowing highlighter marker passes clearly painted, crisp, and legible.
- Don't: Do NOT fluctuate or randomize any printed numbers or statistics across timestamps; all article figures and [KEY_STAT] values must stay 100% consistent at every timestamp t.
- Don't: Do NOT use any real newspaper names, wire services, real journalists, or lorem ipsum filler paragraphs; keep all masthead and article copy 100% original, concrete, and fictional.
- Don't: Do NOT display any calendar years (no 2024/2025/2026/2027), publication dates, or days of the week anywhere on the masthead or body copy; use neutral edition stamps like 'VOL. XLII · SPECIAL REPORT · DESK B'.
- Don't: Do NOT span the bottom-right control pill across the full width of 390px mobile screens; keep mobile collapsed chrome strictly a discreet compact bottom-right corner pill (Play/Pause + Controls) while housing the scrubber and toggles inside the drawer.
- Don't: Do NOT omit window.__VF_RENDER_AT__(t) or renderAt(ctx, width, height, tSeconds, config), and never call non-deterministic Math.random() inside renderAt(t).
- Don't: Do NOT add permanent sidebars, top navbars, marketing copy paragraphs, or visible page footers outside the full-viewport documentary stage.
- Don't: Do NOT omit the data-vf-stage-chrome attribute on the bottom-right control pill and collapsible drawer container, and keep [CREDIT] ('Template by VibeFather') strictly inside the expanded drawer footer.
- Don't: Do NOT let headline lines, highlighter strokes, or article columns clip awkwardly or collide with the bottom-right control pill on 1440x900 desktop or 390x844 mobile in either 16:9 or 9:16 mode.
- Don't: Do NOT emit source maps (build.sourcemap: false), break relative paths (base: './'), make external network requests, or embed CDN URLs (no fonts.googleapis, unpkg.com, jsdelivr.net, or cdnjs) even inside copyable Web/HyperFrames/Remotion code strings.

## Motion
- Deterministic 60fps renderAt(ctx, width, height, tSeconds, config) seamless 6.0-second loop mirrored on window.__VF_RENDER_AT__(t). Initial default live load opens directly on the signature documentary hero climax frame at t = 2.40s (macro camera pushed cleanly into 1.16x with -2.8deg editorial tilt, BOTH the glowing headline highlighter stroke and key statistic highlight stroke fully painted and luminous, shallow depth-of-field edge vignette framing the razor-sharp headline). When prefers-reduced-motion is active, hold crisply at t = 2.40s.
- Phase 1 (t = 0.00s to 1.05s — Macro Camera Push-In & Headline Marker Sweep): Starting from an already-clear, legible broadsheet establishing view (`scale 1.03`, tilt `-1.0deg` — zero blank or black frames), the macro camera pushes smoothly inward (`cubic-bezier(0.22, 1, 0.36, 1)`) toward the focal headline while the first textured chisel-tip highlighter stroke paints briskly left-to-right across the main headline lines with subtle warm fluorescent halo.
- Phase 2 (t = 1.05s to 2.10s — Key Statistic Highlight Pass & Shallow DOF Lock): Camera eases deeper into macro focus (`scale 1.12 -> 1.18`, tilt `-2.2deg -> -3.0deg`) as the second glowing highlighter pass sweeps cleanly across `[KEY_STAT]` (`68% LOWER PEAK DEMAND`) while outer top/bottom broadsheet margins gently soften into cinematic macro depth-of-field falloff.
- Phase 3 (t = 2.10s to 4.85s — Documentary Hold & Living Handheld Micro-Drift): Camera holds at peak documentary macro scrutiny (`scale 1.18 -> 1.21`) with subtle deterministic multi-harmonic handheld breathing (`+/- 3px` x/y, `+/- 0.25deg` roll), gentle subtle paper-grain shimmer, and steady luminous highlight glow while every printed figure and headline letter stays 100% consistent and crystal clear.
- Phase 4 (t = 4.85s to 6.00s — Smooth Optical Pull-Back Reset): Camera smoothly glides back from `scale 1.21` to `1.03` and `-3.0deg` to `-1.0deg` while the highlighter strokes retract cleanly in reverse transparency without any hard cut or dark flash, looping seamlessly into t = 6.00s === 0.00s.

## Imagery
100% procedural high-DPI HTML5 Canvas 2D warm newsprint broadsheet rendering: deterministic fibrous cotton-rag paper texture tile, soft vertical center-fold crease shadow, crisp letterpress double-ruled masthead, Vermilion Signal 'SPECIAL REPORT' stamp flag, realistic concrete investigative text columns, procedural halftone dot-engraved urban microgrid schematic diagram, textured chisel-tip translucent marker strokes, and optical macro depth-of-field vignette. Zero external images.

## Tone
Tactile investigative documentary cinema: warm archival newsprint paper, crisp lead-press carbon ink, luminous fluorescent yellow and vermilion felt-tip emphasis, shallow macro-lens depth, and disciplined editorial broadsheet authority.

---
— Prompt by VibeFather · https://vibefather.ai/t/newspaper-headline-highlight-zoom-fx · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
