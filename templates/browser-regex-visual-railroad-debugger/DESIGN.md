---
name: "Browser Regex Railroad Visual Debugger"
rounded: "full"
colors:
  obsidian_void: "#06080D"
  instrument_surface: "#0B1018"
  control_slate: "#111927"
  hairline_grid: "#1C2738"
  alabaster_ink: "#EDF2FA"
  steel_slate: "#8B9BB4"
  photonic_cyan: "#22D3EE"
  phosphor_emerald: "#34D399"
  solar_amber: "#F59E0B"
  pulse_magenta: "#F43F8E"
  prism_violet: "#A78BFA"
typography:
  display_headings_modal_titles_and_brand_wordmark: { family: "Space Grotesk", weights: [500, 600, 700] }
  ui_controls_descriptions_badges_and_tables: { family: "Inter", weights: [400, 500, 600] }
  regex_pattern_editor_svg_railroad_node_labels_match_corpus_trace_steps_and_exported_code: { family: "JetBrains Mono", weights: [400, 500, 600, 700] }
spacing: "Dense precision workbench scale on a 4px base grid: 56px top command bar, 52px pattern bar, 12px panel gutters, 14px internal card padding, 1px hairline dividers with subtle top-edge luminance."
radius: "Crisp instrument geometry: 10px for primary workbench panels and drawers, 8px for SVG railroad literal/class pills and buttons, 6px for flag toggles and capture-group badges, 999px for status indicator pills and terminal start/end nodes."
---

# Browser Regex Railroad Visual Debugger — Design System

## Overview
A flagship, zero-backend browser regular expression railroad syntax diagram visualizer, real-time match and replace inspector, step-count ReDoS backtracking risk analyzer, 12-recipe production library, and one-click TypeScript/Python/Go/Rust validator exporter for [BRAND].

- Audience: Software engineers, security auditors, platform developers, and computer science instructors debugging, explaining, and hardening regular expressions.
- Tone: Precision optical instrument — crisp, technical, focused, calm under high information density, with zero marketing fluff.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Obsidian Void** `#06080D` — Primary full-viewport background and SVG railroad canvas backdrop
- **Instrument Surface** `#0B1018` — Docked workbench panels, recipe drawer, and export modal background
- **Control Slate** `#111927` — Interactive input bars, segmented tabs, hover surfaces, and diagram node fills
- **Hairline Grid** `#1C2738` — 1px structural borders, subtle dot-matrix canvas grid, and inactive rail tracks
- **Alabaster Ink** `#EDF2FA` — Primary typography, regex tokens, and high-contrast diagram node labels
- **Steel Slate** `#8B9BB4` — Secondary labels, telemetry counters, line numbers, and metadata
- **Photonic Cyan** `#22D3EE` — Primary brand accent, active Bezier rail flow, primary CTA button, and Capture Group 1
- **Phosphor Emerald** `#34D399` — Literal character nodes, matched text highlights, Safe O(n) ReDoS verdict, and Capture Group 2
- **Solar Amber** `#F59E0B` — Quantifier return-loop arcs, character class badges, Guarded O(n^2) warning, and Capture Group 3
- **Pulse Magenta** `#F43F8E` — Capture group dashed frames, Critical ReDoS hazard nodes, syntax error callouts, and Capture Group 4
- **Prism Violet** `#A78BFA` — Lookarounds, anchors, backreferences, and Capture Group 5

## Typography
- **Display headings, modal titles, and brand wordmark** — Space Grotesk (OFL), weights 500/600/700. Self-host the font files.
- **UI controls, descriptions, badges, and tables** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **Regex pattern editor, SVG railroad node labels, match corpus, trace steps, and exported code** — JetBrains Mono (OFL), weights 400/500/600/700. Self-host the font files.

## Layout
- Spacing system: Dense precision workbench scale on a 4px base grid: 56px top command bar, 52px pattern bar, 12px panel gutters, 14px internal card padding, 1px hairline dividers with subtle top-edge luminance.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% code-drawn vector craft: custom inline SVG double-rail brand mark, dynamically computed interactive SVG railroad syntax diagrams on a precision micro-dot coordinate grid, live SVG ReDoS radial risk gauge and step-count growth curve sparkline, and Lucide vector icons. Zero raster photographs or external assets.

## Shapes
- Border radius: Crisp instrument geometry: 10px for primary workbench panels and drawers, 8px for SVG railroad literal/class pills and buttons, 6px for flag toggles and capture-group badges, 999px for status indicator pills and terminal start/end nodes. (token: `full`)

## Components
- Top Command Bar (Fixed 56px height full-width obsidian bar (#0B1018) with a 1px bottom border (#1C2738) and subtle inner top specular highlight. Responsive flex row with compact icon-plus-label pills on 1440px desktop; on 390px mobile hides verbose shortcut hints and groups secondary buttons cleanly without horizontal overflow.)
- Live Syntax-Highlighted Regex Pattern Bar (Full-width 1px-bordered horizontal control strip (#0E1521) immediately beneath the Top Command Bar, spanning 100% width with 16px horizontal padding and zero clipping.)
- Interactive SVG Railroad Syntax Diagram Stage (Hero Visual Anchor) (Full-bleed interactive SVG viewport inside a bordered obsidian frame occupying ~48–52% of the 1440x900 desktop viewport height (minimum 380px on desktop, 300px on mobile). Supports pointer drag-to-pan, Ctrl/wheel zoom (35% to 240%), double-click Fit-to-View, and automatic auto-fit whenever a recipe changes so the entire diagram is immediately framed and legible on first load.)
- Lower Split Workbench — Left Pane: Live Match, Replace & Trace Playground (Left 58% column of the lower two-column CSS grid on desktop (>= 1024px) inside an #0B1018 panel with 1px #1C2738 border and 10px radius; stacked full-width with clean mobile tab switcher ('Matches' | 'ReDoS Audit') on 390px screens.)
- Lower Split Workbench — Right Pane: Step-Count Complexity & ReDoS Risk Analyzer (Right 42% column of the lower two-column grid on desktop, matching the height of the Left Pane cleanly with structured internal cards and zero overflow.)
- Curated 12-Recipe Production Library Drawer (440px wide right slide-over sheet on desktop (full-screen bottom/side sheet on 390px mobile) with backdrop blur, sticky search/filter header, and smoothly scrollable card list.)

## Do's and Don'ts
- Don't: Do NOT make any backend calls, API fetches, analytics beacons, or external CDN requests (no fonts.googleapis.com, no unpkg, no remote images or scripts).
- Don't: Do NOT hardcode any calendar years or calendar dates (no 2024, 2025, 2026, 2027, no YYYY-MM-DD strings) anywhere in the UI, recipes, ISO time payload, log lines, code export comments, or footer.
- Don't: Do NOT reference any real software company names, cloud vendors, competing regex websites, or commercial trademarks anywhere in code, recipes, or sample text; use fictional domains ending in .example.
- Don't: Do NOT use fake static mockup SVGs for the railroad diagram — the SVG railroad flowchart MUST be dynamically parsed and laid out live from whatever regex the user types or selects.
- Don't: Do NOT let catastrophic backtracking patterns freeze the browser tab — all execution tracing and ReDoS stress benchmarks must run through a bounded step-capped simulator (e.g. max 40,000 steps) and safe execution guards.
- Don't: Do NOT ship source maps (build.sourcemap must be false), do NOT omit base: './' in Vite config, and do NOT leave console errors at 1440x900 desktop or 390x844 mobile.
- Don't: Do NOT hide primary content behind clip-path or opacity: 0 scroll reveals; every pane and the initial railroad diagram must render immediately visible on first paint.
- Don't: Do NOT use commercial fonts or restricted UI libraries; list bundled Fontsource fonts and Lucide icons in ASSETS.md at the project root.

## Motion
- Active SVG railroad paths animate a subtle traveling photonic-cyan dash pulse when hovering a node or stepping through the execution trace.
- Smooth cubic-bezier(0.22, 1, 0.36, 1) 180ms transitions for bidirectional token highlights, drawer slide-overs, and ReDoS gauge arc interpolation.
- Tactile 98% scale press detent on toolbar pills, flag toggles, and trace stepper buttons, paired with optional soft Web Audio tick synthesis.
- Full prefers-reduced-motion support disables traveling rail dash pulses and collapses transitions to crisp instant state updates.

## Imagery
100% code-drawn vector craft: custom inline SVG double-rail brand mark, dynamically computed interactive SVG railroad syntax diagrams on a precision micro-dot coordinate grid, live SVG ReDoS radial risk gauge and step-count growth curve sparkline, and Lucide vector icons. Zero raster photographs or external assets.

## Tone
Precision optical instrument — crisp, technical, focused, calm under high information density, with zero marketing fluff.

---
— Prompt by VibeFather · https://vibefather.ai/t/browser-regex-railroad-visual-debugger · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
