---
name: "Package Manager CLI Install Tabs"
rounded: "full"
colors:
  gallery_studio_canvas: "#FAFAFA"
  pure_architectural_card: "#FFFFFF"
  obsidian_grid_ink: "#09090B"
  architectural_rule: "#D4D4D8"
  electric_cobalt_token: "#1D4ED8"
  emerald_signal_flag: "#059669"
  warm_amber_scope: "#B45309"
  steel_muted_label: "#52525B"
typography:
  card_header_active_labels: { family: "Space Grotesk", weights: [500, 600, 700] }
  flag_chips_controls: { family: "Inter", weights: [400, 500, 600] }
  cli_command_line_tsx_drawer: { family: "IBM Plex Mono", weights: [400, 500, 600] }
spacing: "Centered studio stage (min-h-screen flex items-center justify-center p-4 sm:p-8). Standalone component constrained to max-w-[600px] w-full with crisp 1px horizontal section seams and balanced 16px–20px horizontal padding."
radius: "14px crisp outer card corners with 1px architectural border (#18181B/15) and subtle 4px offset structural shadow; 8px active sliding tab pill and copy button; 6px flag chips; 9999px bottom-right corner chrome pill."
---

# Package Manager CLI Install Tabs — Design System

## Overview
Build a museum-grade standalone UI component for [BRAND]: an ultra-crisp stark-grid developer CLI install bar with a spring-sliding active tab indicator across pnpm, npm, yarn, bun, and curl, syntax-highlighted package tokens and interactive flag chips, and a tactile copy-to-clipboard checkmark morph with subtle synthesized Web Audio click feedback. Present ONLY this single centered component on a pure uniform gallery-white studio backdrop (#FAFAFA) with zero headers, sidebars, marketing paragraphs, or footers, and fold optional controls plus a copyable React/Tailwind TSX code drawer into a minimal bottom-right floating corner pill tagged with data-vf-stage-chrome.

- Audience: Open-source maintainers, developer-tool founders, and frontend engineers adding a refined copy-paste install widget to documentation or product pages.
- Tone: Swiss-grid technical precision, crisp, zero-fluff, tactile hardware detent.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Gallery Studio Canvas** `#FAFAFA` — Flat uniform full-viewport studio backdrop behind the centered stark-grid component
- **Pure Architectural Card** `#FFFFFF` — Primary component shell and inactive chip surfaces
- **Obsidian Grid Ink** `#09090B` — Primary borders, active sliding tab fill, and high-contrast command copy
- **Architectural Rule** `#D4D4D8` — Crisp 1px structural dividers separating header rail, command well, and flag bar
- **Electric Cobalt Token** `#1D4ED8` — Syntax color for package runner binary and active flag outlines
- **Emerald Signal Flag** `#059669` — Syntax color for CLI flags (--save-dev, --yes), copied checkmark, and active state dot
- **Warm Amber Scope** `#B45309` — Syntax color for scoped package identifier (@kestrel-kit/core) and curl URL
- **Steel Muted Label** `#52525B` — Inactive tab labels, prompt glyph, and utility descriptors (WCAG AA compliant)

## Typography
- **Card Header & Active Labels** — Space Grotesk (OFL), weights 500/600/700. Self-host the font files.
- **Flag Chips & Controls** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **CLI Command Line & TSX Drawer** — IBM Plex Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Centered studio stage (min-h-screen flex items-center justify-center p-4 sm:p-8). Standalone component constrained to max-w-[600px] w-full with crisp 1px horizontal section seams and balanced 16px–20px horizontal padding.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% crisp geometric typography, custom minimal inline-SVG checkmark/terminal glyphs, and Lucide icons. Zero bitmap images or trademarked third-party package-manager logos.

## Shapes
- Border radius: 14px crisp outer card corners with 1px architectural border (#18181B/15) and subtle 4px offset structural shadow; 8px active sliding tab pill and copy button; 6px flag chips; 9999px bottom-right corner chrome pill. (token: `full`)

## Components
- Pure Studio Stage Canvas (Full viewport flex container (min-h-screen w-full flex items-center justify-center bg-[#FAFAFA] p-4 sm:p-8 overflow-x-hidden) centering the widget container marked data-vf-component-root (max-w-[600px] w-full).)
- Spring-Sliding Package Manager Tab Rail (Single-row header bar with px-3.5 py-2.5 border-b border-[#E4E4E7] bg-[#F4F4F5]/70 flex items-center justify-between gap-2. Inner tablist uses relative positioning with a measured spring-sliding dark indicator pill (#09090B) behind the active tab.)
- Syntax-Highlighted Command Well & Tactile Copy Action (Spacious horizontal command well (px-4 sm:px-5 py-5 bg-[#FFFFFF]) pairing a scrollable-if-needed single-line or clean-wrapping monospace command container (text-[13.5px] sm:text-[14.5px] font-mono leading-relaxed) with a fixed-width shrink-0 Copy button so layout never jumps on state swap.)
- Interactive CLI Flag Toggle & Metadata Strip (Compact utility bar (px-4 sm:px-5 py-3 bg-[#FAFAFA] border-t border-[#E4E4E7] flex flex-wrap items-center justify-between gap-2). Each flag chip has crisp 1px border, active emerald dot indicator, and >=30px hit height.)
- Corner Stage Chrome & TSX Code Drawer (Outer wrapper fixed bottom-4 right-4 z-50 with data-vf-stage-chrome. Compact pill stays out of the component's footprint; Code drawer opens cleanly above the pill (max-w-[520px] w-[calc(100vw-32px)] max-h-[70vh]).)

## Do's and Don'ts
- Don't: Do NOT render any documentation sidebar, header navbar, hero title block, feature grid, or page footer outside the centered CLI install component.
- Don't: Do NOT omit data-vf-stage-chrome on the outer wrapper of the bottom-right floating chrome pill and TSX code drawer.
- Don't: Do NOT draw trademarked third-party package manager logos or reference any real SaaS, cloud, or framework brand names anywhere in copy or code.
- Don't: Do NOT display any calendar years or release dates anywhere in the widget.
- Don't: Do NOT stretch the component past realistic reusable UI proportions (keep max-w-[600px]).
- Don't: Do NOT make external network requests, load CDN fonts/scripts, or emit source maps in dist/.

## Motion
- Spring-sliding active tab indicator translating smoothly along X with width morphing (280ms cubic-bezier(0.22, 1.18, 0.36, 1)) across pnpm, npm, yarn, bun, and curl
- Subtle directional token fade-slide (160ms ease-out) whenever command tokens update on tab switch or flag toggle
- Tactile copy button press detent (scale 0.96) morphing clipboard icon into a stroke-animated SVG checkmark (stroke-dashoffset draw over 240ms) with emerald 'Copied' pill feedback for 1.8s
- Instant surface polarity swap (Light Stark Grid ↔ Obsidian Stark Grid) controlled from the bottom-right corner chrome pill
- Full prefers-reduced-motion compliance replacing spring travel and icon morphs with crisp instant state transitions

## Imagery
100% crisp geometric typography, custom minimal inline-SVG checkmark/terminal glyphs, and Lucide icons. Zero bitmap images or trademarked third-party package-manager logos.

## Tone
Swiss-grid technical precision, crisp, zero-fluff, tactile hardware detent.

---
— Prompt by VibeFather · https://vibefather.ai/t/package-manager-cli-install-tabs · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
