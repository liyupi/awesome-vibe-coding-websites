---
name: "Code Diff Ship Feature Reel FX"
rounded: "full"
colors:
  deep_obsidian_stage: "#05070A"
  editor_slate_glass: "#0B0F17"
  surface_hairline_border: "#1E293B"
  emerald_ship_glow: "#10B981"
  rose_diff_removal: "#FB7185"
  syntax_cyan_token: "#38BDF8"
  syntax_violet_keyword: "#C084FC"
  crisp_terminal_ivory: "#F8FAFC"
  muted_telemetry_slate: "#94A3B8"
typography:
  shipped_feature_preview_card_headline_hero_latency_numeral_magnetic_cta_button: { family: "Space Grotesk Variable", weights: [500, 600, 700] }
  syntax_highlighted_code_diff_lines_gutter_indices_n_m_diff_badge_regional_latency_pills_timecode_code_export: { family: "JetBrains Mono Variable", weights: [400, 500, 600, 700] }
  collapsed_studio_drawer_form_labels_snippet_textarea_controls_export_buttons: { family: "Inter Variable", weights: [400, 500, 600] }
spacing: "Full-viewport locked zero-scroll studio canvas (`h-[100dvh] w-screen overflow-hidden flex items-center justify-center p-3 pb-24 sm:px-6 sm:py-20`). On 1440x900 landscape desktop, fits the 16:9 stage symmetrically inside `calc(100dvh - 160px)` so it sits optically centered while clearing the bottom-right pill by >= 72px. On 390x844 portrait mobile, auto-switches to 9:16 filling the vertical frame cleanly with 14px top margin and >= 76px clearance above the bottom control pill. Inside `renderAt()`, maintain clean 5.5% outer breathing margins around the centered editor/preview card and generous 20–24px inner card padding with zero clipped lines or overlapping pills."
radius: "16px sleek minimal window & live feature preview card border radius, 9999px magnetic 'Merge & Ship' button, status badges, and floating bottom-right control pill, 16px frosted Studio popover drawer."
---

# Code Diff Ship Feature Reel FX — Design System

## Overview
A pure zero-chrome minimalist obsidian studio-stage 60fps deterministic developer changelog and launch reel motion effect for [BRAND] showcasing '[FEATURE_TITLE]' (diff file '[FILE_PATH]', magnetic CTA '[CTA_LABEL]', primary ship accent [ACCENT_COLOR]) powered by an exported renderAt(ctx, width, height, tSeconds, config) Canvas 2D engine and window.__VF_RENDER_AT__(t). Streams crisp syntax-highlighted red-removal / green-addition code diff lines with exact live +N / -M counts, glides a sleek pointer cursor onto the magnetic '[CTA_LABEL]' button, fires a glowing emerald radial sweep, and cleanly reveals a live shipped feature preview card with mathematically consistent telemetry sparkline, latency delta, and merged diff lineage pill. Automatically defaults to 9:16 on portrait mobile and 16:9 on landscape desktop, and folds live editable diff snippet, title, color presets, watermark-free 60fps WebM & 2x PNG export, and Web / HyperFrames / Remotion code inside one bottom-right data-vf-stage-chrome pill and collapsible Studio drawer.

- Audience: Developer-tool founders, AI engineering teams, open-source maintainers, product marketers, and technical video creators producing crisp 60fps changelog and launch announcement clips.
- Tone: Minimal dark futuristic developer craft: pitch-obsidian precision, razor-crisp monospace syntax legibility, subtle surgical diff washes, magnetic spring micro-detents, and luminous emerald ship radiance.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Deep Obsidian Stage** `#05070A` — Full-viewport zero-chrome minimalist studio backdrop framing the centered 16:9 or 9:16 motion canvas
- **Editor Slate Glass** `#0B0F17` — Primary surface of the crisp code diff editor frame, shipped feature preview card, and frosted floating control pill
- **Surface Hairline Border** `#1E293B` — Precision 1px structural window borders, gutter dividers, and subtle gridlines inside the sparkline plot
- **Emerald Ship Glow** `#10B981` — Default [ACCENT_COLOR] powering '+' diff additions, magnetic CTA glow, radial transformation ring, and live shipped telemetry
- **Rose Diff Removal** `#FB7185` — Crisp '-' removed code gutter bar, subtle tinted deletion wash, and negative diff counter text
- **Syntax Cyan Token** `#38BDF8` — Function identifiers, TypeScript type annotations, and subtle code accent highlights
- **Syntax Violet Keyword** `#C084FC` — Language keywords (`export`, `async`, `const`, `return`) for unmistakable developer syntax clarity
- **Crisp Terminal Ivory** `#F8FAFC` — High-contrast feature preview headline, active code identifiers, and primary metric numerals
- **Muted Telemetry Slate** `#94A3B8` — Line numbers, file paths, subtle comments, and secondary metric captions

## Typography
- **Shipped Feature Preview Card Headline, Hero Latency Numeral & Magnetic CTA Button** — Space Grotesk Variable (OFL), weights 500/600/700. Self-host the font files.
- **Syntax-Highlighted Code Diff Lines, Gutter Indices, +N/-M Diff Badge, Regional Latency Pills, Timecode & Code Export** — JetBrains Mono Variable (OFL), weights 400/500/600/700. Self-host the font files.
- **Collapsed Studio Drawer Form Labels, Snippet Textarea Controls & Export Buttons** — Inter Variable (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Full-viewport locked zero-scroll studio canvas (`h-[100dvh] w-screen overflow-hidden flex items-center justify-center p-3 pb-24 sm:px-6 sm:py-20`). On 1440x900 landscape desktop, fits the 16:9 stage symmetrically inside `calc(100dvh - 160px)` so it sits optically centered while clearing the bottom-right pill by >= 72px. On 390x844 portrait mobile, auto-switches to 9:16 filling the vertical frame cleanly with 14px top margin and >= 76px clearance above the bottom control pill. Inside `renderAt()`, maintain clean 5.5% outer breathing margins around the centered editor/preview card and generous 20–24px inner card padding with zero clipped lines or overlapping pills.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% procedural high-DPI HTML5 Canvas 2D developer motion graphics: subtle technical dot-grid dark stage, minimalist glass-obsidian code editor window with syntax-highlighted red/green diff gutters, vector cursor with magnetic button spring aura, luminous emerald radial transformation sweep ring, and live shipped feature preview card with crisp animated area sparkline and node status indicators. Zero external images.

## Shapes
- Border radius: 16px sleek minimal window & live feature preview card border radius, 9999px magnetic 'Merge & Ship' button, status badges, and floating bottom-right control pill, 16px frosted Studio popover drawer. (token: `full`)

## Components
- Full-Viewport Code Diff to Live Feature Stage (Fixed full-viewport optically centered stage (`h-[100dvh] w-screen overflow-hidden flex items-center justify-center p-3 pb-24 sm:px-6 sm:py-20`). Landscape desktop centers 16:9 symmetrically inside `calc(100dvh - 160px)`; portrait 390x844 mobile auto-defaults to 9:16 filling the vertical screen cleanly between a 14px top margin and >= 76px clearance above the bottom control pill, with zero horizontal scrollbars or clipped glyphs.)
- Corner Floating Playhead Pill & Collapsible Studio Drawer (Pinned `fixed bottom-4 right-4 z-30` on desktop and `fixed bottom-3 right-3 left-3 sm:left-auto z-30` on 390x844 mobile with crisp 1px slate hairline border, compact single-row pill layout showing both `16:9` and `9:16` cleanly, and strict 0px horizontal overflow.)

## Do's and Don'ts
- Don't: Do NOT default to 16:9 on portrait 390x844 mobile viewports; auto-detect portrait orientation and default to 9:16 on portrait screens (keeping both 16:9 and 9:16 clearly visible in a two-segment pill toggle) so the motion stage fills mobile cleanly with legible >= 11px CSS-pixel code and label typography.
- Don't: Do NOT render a blank, empty, or half-sliced headline frame at initial load (start cleanly at t = 2.35s) or during settled Phase 3 (t = 3.45s–7.35s); keep the radial sweep transition brisk (0.55s) with clean cross-transition so code and feature preview text never double-print or clip mid-word.
- Don't: Do NOT allow mathematical mismatches anywhere on the canvas: '+N -M' diff counts must strictly match the parsed '+' and '-' lines of the active snippet, latency reduction % must match `(before - after) / before`, and regional node latency pills must average strictly to the displayed headline latency.
- Don't: Do NOT mention any real IDE, code editor, Git platform, cloud host, AI coding brand, or competitor name anywhere in the UI, code snippet, alt case, or comments.
- Don't: Do NOT display any calendar years (no 2023/2024/2025/2026/2027), commit dates, or release dates anywhere on the editor, preview card, or default inputs.
- Don't: Do NOT add permanent sidebars, top navbars, marketing copy blocks, or visible page footers outside the full-viewport motion stage.
- Don't: Do NOT omit the `data-vf-stage-chrome` attribute on the bottom-right playhead pill and collapsible Studio drawer wrapper, and keep `[CREDIT]` ('Template by VibeFather') strictly inside the expanded Studio drawer footer.
- Don't: Do NOT omit `window.__VF_RENDER_AT__(t)` or exported `renderAt(ctx, width, height, tSeconds, config)`, and never call non-deterministic `Math.random()` inside `renderAt(t)`.
- Don't: Do NOT rely on WebGL or external syntax-highlight stylesheets that taint canvas export; keep the renderer 100% pure Canvas 2D so local 60fps WebM and 2x PNG export work reliably.
- Don't: Do NOT emit source maps (`build.sourcemap: false`), break relative paths (`base: './'`), make external network requests, or embed any CDN URLs (no fonts.googleapis, fonts.gstatic, unpkg.com, jsdelivr.net, or cdnjs) even inside copyable Web/HyperFrames/Remotion code strings.

## Motion
- Deterministic 60fps renderAt(ctx, width, height, tSeconds, config) seamless 8.0-second loop mirrored on window.__VF_RENDER_AT__(t). Initial live load starts crisply at the signature code-diff showcase frame t = 2.35s (and locks cleanly at t = 2.35s when prefers-reduced-motion is active), presenting the complete syntax-highlighted red/green diff window, exact '+6 -3' badge, and glowing magnetic '[CTA_LABEL]' button hovered by the animated pointer cursor.
- Phase 1 (t = 0.00s to 2.90s — Line-by-Line Code Diff Stream & Magnetic Merge Press): Opens ALREADY populated with context and initial diff lines (never an empty black editor!) and smoothly streams remaining red '-' and green '+' lines into place from t = 0.00s to 1.80s with crisp left-to-right token reveal and ticking '+N -M' counters. From t = 1.80s to 2.60s, all diff lines sit 100% sharp and settled as the sleek pointer cursor glides smoothly onto the '[CTA_LABEL]' pill button, pulling it subtly toward the cursor with an emerald halo, before executing a crisp tactile button press detent from t = 2.62s to 2.90s.
- Phase 2 (t = 2.90s to 3.45s — Luminous Emerald Radial Sweep Transformation): A razor-crisp glowing emerald radial shockwave ring expands briskly outward from the pressed '[CTA_LABEL]' button across 0.55s, cleanly dismissing the code diff pane (t = 2.90s -> 3.16s) and smoothly scaling the live Shipped Feature Preview Card into crisp full opacity (t = 3.16s -> 3.45s) with zero overlapping half-cut text.
- Phase 3 (t = 3.45s to 7.35s — Live Shipped Feature Preview Card Hold): Showcases the fully settled, ultra-legible '[FEATURE_TITLE]' live preview card for 3.90s with glowing 'SHIPPED · LIVE ON EDGE' pill, animated smooth emerald p99 latency area sparkline drawing cleanly across the card (`148ms -> 14ms · -90.5%`), three regional edge node latency pills (`US-EAST 12ms`, `EU-WEST 16ms`, `AP-EAST 14ms` averaging 14ms), and a bottom merged-diff lineage bar displaying '[FILE_PATH] · +6 -3 · MERGED'.
- Phase 4 (t = 7.35s to 8.00s — Clean Seamless Loop Return): Smoothly morphs the card back to the already-populated Phase 1 code diff state at t = 8.00s === 0.00s with zero blank gap or dark frame.

## Imagery
100% procedural high-DPI HTML5 Canvas 2D developer motion graphics: subtle technical dot-grid dark stage, minimalist glass-obsidian code editor window with syntax-highlighted red/green diff gutters, vector cursor with magnetic button spring aura, luminous emerald radial transformation sweep ring, and live shipped feature preview card with crisp animated area sparkline and node status indicators. Zero external images.

## Tone
Minimal dark futuristic developer craft: pitch-obsidian precision, razor-crisp monospace syntax legibility, subtle surgical diff washes, magnetic spring micro-detents, and luminous emerald ship radiance.

---
— Prompt by VibeFather · https://vibefather.ai/t/code-diff-ship-feature-reel-fx · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
