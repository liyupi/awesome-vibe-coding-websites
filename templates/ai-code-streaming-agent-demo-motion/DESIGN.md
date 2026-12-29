---
name: "AI Code Streaming Agent Demo Motion"
rounded: "full"
colors:
  obsidian_glass_stage: "#080B12"
  frosted_window_surface: "#0F1420"
  editor_well_charcoal: "#0A0E17"
  specular_rim_hairline: "#222C42"
  electric_indigo_accent: "#818CF8"
  mint_emerald_live: "#34D399"
  sky_cyan_token: "#38BDF8"
  warm_amber_value: "#FBBF24"
  crisp_studio_white: "#F8FAFC"
  muted_code_slate: "#8A97B0"
typography:
  rendered_ui_preview_card_headlines_workspace_brand: { family: "Plus Jakarta Sans", weights: [500, 600, 700] }
  prompt_bar_tool_step_pills_checkmarks_controls_ui: { family: "Inter", weights: [400, 500, 600] }
  syntax_highlighted_tsx_code_stream_latency_badge_code_drawer: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Full-bleed 100vw x 100dvh obsidian-glass (#080B12) stage with zero page scroll and zero permanent top/side/bottom website bars. On 1440x900 desktop, the frosted split-pane AI coding workspace sits dead-center occupying ~86% width and ~78% height with a balanced 52% left Code Stream pane and 48% right Live UI Preview pane separated by a crisp 1px specular hairline; on 9:16 and 390x844 mobile, the workspace cleanly reflows into a vertical stacked 2-pane card (compact syntax-colored TSX stream on top, full crisp rendered UI card with checkmarks & '420ms live' badge below) reserving >= 72px bottom safe clearance above the compact floating capsule. Single collapsed bottom-right floating capsule sits 16px inset from viewport edges (<= 40px tall)."
radius: "18px frosted glass corners on the floating split-pane workspace window; 14px on the rendered SaaS preview card inside the right pane; 999px pill corners on agent tool-step chips, the '420ms live' deploy badge, and the bottom-right floating action capsule; 16px on the Controls/Export popover; 10px on inputs and code tabs."
---

# AI Code Streaming Agent Demo Motion — Design System

## Overview
A pure-stage, zero-chrome full-bleed obsidian-glass (#080B12) 60fps deterministic product launch motion block presenting a sleek split-pane AI coding workspace that is ALREADY richly populated, readable, and glowing right from t = 0.00s. Across a seamless 8.0-second loop driven by window.__vfSeek(t), the left pane displays structured autonomous agent tool-call badges and streams crisp syntax-colored TSX tokens smoothly character-by-character with a luminous cyan caret, while the right preview pane live-morphs into a polished rendered SaaS UI card ([CARD_TITLE] 'Edge Compute Tier') featuring crisp green verification checkmarks, a live metric spark bar, and a glowing emerald deploy latency pill ([DEPLOY_BADGE] '420ms live'). Paired with gesture-gated soft keystroke & completion chime Web Audio SFX (with mute toggle), 3 curated prompt presets, live copy editing, real offline 60fps WebM and 2x PNG export, and live React/Motion, GSAP, and Plain HTML code export. On initial load, only the live 60fps split-pane AI workspace stage occupying >= 82% focal dominance and ONE collapsed bottom-right floating capsule (<= 40px tall, carrying data-vf-stage-chrome) appear; Controls/Export popover and slide-over Code drawer open strictly on demand.

- Audience: AI developer-tool founders, SaaS launch marketers, product designers, and indie makers producing crisp coding-agent launch trailers, hero demo loops, and social clips.
- Tone: Minimal, obsidian-glass, precision-engineered, serene, and hyper-capable — frosted dark glass panes with crisp syntax lighting, indigo focus rim, and gratifying emerald ship confirmation.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Obsidian Glass Stage** `#080B12` — Full-bleed 100dvh studio surround and deep obsidian-navy backdrop
- **Frosted Window Surface** `#0F1420` — Main floating split-pane AI workspace window and right-hand preview backdrop surface
- **Editor Well Charcoal** `#0A0E17` — Left code streaming editor surface, prompt chip well, and rendered preview inner card body
- **Specular Rim Hairline** `#222C42` — Crisp 1px luminous glass borders framing the workspace window, split divider, tool pills, and preview card
- **Electric Indigo Accent** `#818CF8` — TSX syntax keywords, active streaming agent beacon, prompt icon tint, and Controls active highlight
- **Mint Emerald Live** `#34D399` — Verification checkmarks, completed agent step badges, '420ms live' deploy pill, and string syntax tokens
- **Sky Cyan Token** `#38BDF8` — JSX prop keys, type tokens, animated streaming caret, and live metric bar highlight
- **Warm Amber Value** `#FBBF24` — Numeric token literals, subtle status tag highlights, and build telemetry counters
- **Crisp Studio White** `#F8FAFC` — Primary UI card headline, active prompt copy, and crisp metric figures
- **Muted Code Slate** `#8A97B0` — Line numbers, syntax punctuation, secondary preview card subtitles, and workspace labels

## Typography
- **Rendered UI Preview Card Headlines & Workspace Brand** — Plus Jakarta Sans (OFL), weights 500/600/700. Self-host the font files.
- **Prompt Bar, Tool Step Pills, Checkmarks & Controls UI** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **Syntax-Highlighted TSX Code Stream, Latency Badge & Code Drawer** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Full-bleed 100vw x 100dvh obsidian-glass (#080B12) stage with zero page scroll and zero permanent top/side/bottom website bars. On 1440x900 desktop, the frosted split-pane AI coding workspace sits dead-center occupying ~86% width and ~78% height with a balanced 52% left Code Stream pane and 48% right Live UI Preview pane separated by a crisp 1px specular hairline; on 9:16 and 390x844 mobile, the workspace cleanly reflows into a vertical stacked 2-pane card (compact syntax-colored TSX stream on top, full crisp rendered UI card with checkmarks & '420ms live' badge below) reserving >= 72px bottom safe clearance above the compact floating capsule. Single collapsed bottom-right floating capsule sits 16px inset from viewport edges (<= 40px tall).
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% procedural high-DPI HTML5 Canvas 2D frosted obsidian-glass split-pane AI workspace illustration on #080B12: subtle overhead indigo-emerald ambient glow, floating dark-glass application shell with minimal mac-neutral traffic dots, crisp prompt header bar, structured agent tool-call pills, syntax-colored JetBrains Mono TSX editor with line-number gutter and glowing streaming caret, and a live rendered glassmorphic SaaS preview card featuring a live metric sparkline bar, three Mint Emerald verification checkmarks, and a glowing '420ms live' deploy badge. Zero external screenshots, zero bitmaps, and zero real IDE trademarks.

## Shapes
- Border radius: 18px frosted glass corners on the floating split-pane workspace window; 14px on the rendered SaaS preview card inside the right pane; 999px pill corners on agent tool-step chips, the '420ms live' deploy badge, and the bottom-right floating action capsule; 16px on the Controls/Export popover; 10px on inputs and code tabs. (token: `full`)

## Components
- Full-Bleed Obsidian-Glass 60fps AI Agent Workspace Stage (Fixed 100vw x 100dvh obsidian-glass (#080B12) container (overflow-hidden) centering the DPR-scaled HTML5 Canvas at >= 82% focal dominance across 1440x900 desktop and 390x844 mobile (vertical split-pane stack on portrait with >= 72px bottom clearance above the compact capsule) and zero scroll.)
- Collapsed Bottom-Right Floating Action Capsule (Fixed bottom-4 right-4 z-30 wrapper with data-vf-stage-chrome, inline-flex items-center gap-1 h-9 sm:h-10 px-1.5 rounded-full, strictly <= 40px tall and compact icon-only width on 390x844 mobile with zero horizontal overflow.)
- On-Demand Agent Demo Controls & Export Popover (Fixed bottom-16 right-4 z-40 obsidian glass panel (bg-[#0F1420]/96 backdrop-blur-2xl border border-[#222C42] rounded-2xl p-4 shadow-2xl) wrapped in data-vf-stage-chrome with >= 36px touch targets.)
- On-Demand Multi-Engine Slide-Over Code Drawer (Fixed inset-y-0 right-0 z-40 flex flex-col bg-[#0A0E17]/96 backdrop-blur-2xl border-l border-[#222C42] with sticky tab switcher header and independently scrollable JetBrains Mono code viewport.)

## Do's and Don'ts
- Don't: NO permanent top header, NO permanent sidebar, NO permanent heavy bottom timeline deck, and NO page footer on initial load; the full-bleed obsidian-glass (#080B12) 100dvh stage must center the split-pane AI coding workspace at >= 82% focal dominance with only ONE collapsed bottom-right floating capsule (<= 40px tall) tagged with data-vf-stage-chrome.
- Don't: NEVER start on an empty black editor or blank right preview pane during t = 0.00s–0.80s: at t = 0.00s, the left pane MUST already display crisp syntax-colored TSX lines and agent step pills while actively streaming new characters, and the right pane MUST already display the luminous rendered SaaS UI card with checkmarks and live deploy badge.
- Don't: NEVER clip code characters mid-glyph; advance streamed TSX strictly at whole character boundaries.
- Don't: Render ZERO 'VibeFather' or 'Template by VibeFather' strings anywhere in the UI, floating capsule, canvas, popover, or copyable code snippets (omit [CREDIT] visually in this pure motion stage), and never use the phrase 'Vibe Motion' anywhere.
- Don't: Never use real AI IDE, coding agent, or LLM brand names or competitors (no Cursor, Claude, OpenAI, Anthropic, Windsurf, Copilot, Lovable, v0, Bolt, Vercel), and never display any calendar dates or years anywhere.
- Don't: No backend, remote API endpoints, analytics scripts, or external HTTP requests at runtime.
- Don't: Never include external CDN URLs (no fonts.googleapis, fonts.gstatic, unpkg, jsdelivr, or cdnjs links) anywhere in index.html, TypeScript source, or the copyable React/Motion, GSAP, and Plain HTML code tabs.
- Don't: Never use href='./' or bare directory links anywhere; use button elements or href='#' only for interactive actions.
- Don't: No source maps in production builds (set build.sourcemap: false in vite.config.ts) and keep dist/ well under 20 MB.
- Don't: Never autoplay Web Audio on initial page load; initialize AudioContext strictly after an explicit user click on the Audio Mute/Unmute toggle, with zero external .mp3/.wav files.
- Don't: Never hide elements with clip-path: inset(...) paired with IntersectionObserver; guarantee zero console errors, clean vertical pane stacking, zero text clipping, and >= 72px bottom safe clearance above the compact floating capsule on 390x844 mobile.

## Motion
- Pure deterministic 60fps seamless 8.0-second cycle (480 frames, speed-scalable 0.5x–2.0x) computed strictly from elapsed seconds t via renderAgentDemoFrame(ctx, w, h, t, config) and externally controllable via window.__vfSeek(t) so every streamed character count, syntax token highlight, card morph opacity/elevation, and deploy pulse is 100% reproducible.
- IMMEDIATE POPULATED HERO OPENING AT FRAME 0: NEVER open on a blank dark code editor! At t = 0.00s, the left pane ALREADY shows 2 completed agent tool pills ('✓ Read design.tokens', '✓ Scaffold EdgeCard.tsx'), 1 active streaming pill ('● Writing metrics & status'), and 11 crisp syntax-colored TSX lines already rendered cleanly on screen while actively streaming lines 12–18 character-by-character; simultaneously, the right pane ALREADY displays the crisp rendered glassmorphic [CARD_TITLE] card with its metric header, animated capacity bar, 2 green checkmarks checked, and live preview glow—so t = 0.00s–0.80s is immediately vivid, balanced, and unmistakably an AI coding agent in motion.
- Strict whole-character TSX token streaming (0.00s–4.60s): characters append strictly at whole-glyph indices (never clipping a glyph mid-character via arbitrary pixel masks), preceded by a crisp 2px Sky Cyan (#38BDF8) glowing caret bar and soft indigo current-line highlight band; as each key code block completes (status badge, sparkline bar, third verification checkmark), the corresponding UI element on the right preview pane smoothly springs into crisp focus with subtle vertical lift (8px -> 0px, easeOutCubic).
- Live deploy confirmation & verification shimmer (4.60s–6.80s): all 3 agent tool pills lock to Mint Emerald (#34D399) checkmarks, the right card sweeps with a delicate diagonal glass specular sheen, and the glowing '[DEPLOY_BADGE]' ('420ms live') pill expands with a subtle emerald halo pulse and live latency ring before a smooth 1.20s deterministic cross-transition (6.80s–8.00s) cycles seamlessly back into the already-populated streaming hero state at t = 0.00s.
- Soft ambient indigo-emerald rim breathing along the workspace top edge; under prefers-reduced-motion: reduce, pause deterministically at the crisp completed hero showcase frame (t = 5.40s) with full code, all 3 checkmarks, and glowing '420ms live' badge visible while scrubbing, preset switching, and exports remain fully interactive.

## Imagery
100% procedural high-DPI HTML5 Canvas 2D frosted obsidian-glass split-pane AI workspace illustration on #080B12: subtle overhead indigo-emerald ambient glow, floating dark-glass application shell with minimal mac-neutral traffic dots, crisp prompt header bar, structured agent tool-call pills, syntax-colored JetBrains Mono TSX editor with line-number gutter and glowing streaming caret, and a live rendered glassmorphic SaaS preview card featuring a live metric sparkline bar, three Mint Emerald verification checkmarks, and a glowing '420ms live' deploy badge. Zero external screenshots, zero bitmaps, and zero real IDE trademarks.

## Tone
Minimal, obsidian-glass, precision-engineered, serene, and hyper-capable — frosted dark glass panes with crisp syntax lighting, indigo focus rim, and gratifying emerald ship confirmation.

---
— Prompt by VibeFather · https://vibefather.ai/t/ai-code-streaming-agent-demo-motion · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
