---
name: "Navigation Bars & Command Kit"
rounded: "lg"
colors:
  canvas_light: "#F8FAFC"
  obsidian_shell: "#0A0E17"
  ink_primary: "#0F172A"
  indigo_focus: "#4F46E5"
  emerald_live: "#10B981"
typography:
  display: { family: "Inter", weights: [600, 700] }
  body: { family: "Inter", weights: [400, 500] }
  mono: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "24px gap between preview stages, 20px chrome frame padding."
radius: "16px browser stage cards, 10px pills and dropdown menus."
---

# Navigation Bars & Command Kit — Design System

## Overview
Build an interactive **10-Component Web Navigation & Command Chrome Studio** for '[APP_NAME]' (primary action button '[NAV_CTA]', command search hint '[CMD_HINT]'). Top gallery bar provides Light/Dark theme switch, Width simulator (`Desktop 100% / Tablet 768px / Mobile 390px`), and category filter (`All 10 / Top Bars / Command & Search / Sidebars & Mobile`). Each component lives inside a crisp mini browser-chrome preview stage with LIVE interaction: (1) **Magnetic Sliding-Pill Top Nav** (hover/click indicator smoothly tracks active link with spring physics); (2) **Multi-Column Product Mega-Menu** (smooth height-morphing dropdown panel with icon links & featured card); (3) **Keyboard-First ⌘K Command Palette** (real fuzzy filter, arrow-key navigation, recent history, nested sub-actions); (4) **Collapsible Workspace Sidebar Rail** (smooth expand/collapse with tooltip labels and workspace dropdown); (5) **Interactive Breadcrumb & Path Switcher** (dropdown sibling switcher at each segment); (6) **Floating Glass Mobile Bottom Tab Bar** (spring indicator + badge pulse); (7) **Contextual Multi-Select Floating Action Bar** (checkbox demo triggering bottom batch-action bar); (8) **Dual-Row SaaS Sub-Nav Tabs** (underline slide with live view preview); (9) **Docs Scroll-Spy TOC Rail** (interactive active-heading tracker); (10) **Minimal Editorial Split Header** (clean brand center + drawer menu). Each stage offers `Copy TSX` and `Copy AI Prompt`.

- Audience: Frontend engineers and product designers crafting crisp application chrome and marketing headers.
- Tone: Surgical developer-tool polish: crisp 1px borders, effortless keyboard navigation, smooth spring geometry.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Canvas Light** `#F8FAFC` — Light stage backdrop
- **Obsidian Shell** `#0A0E17` — Dark stage backdrop
- **Ink Primary** `#0F172A` — Primary navigation text and active states
- **Indigo Focus** `#4F46E5` — Active focus rings, badges, and command highlight
- **Emerald Live** `#10B981` — Status dots and confirmation highlights

## Typography
- **Display** — Inter (OFL), weights 600/700. Self-host the font files.
- **Body** — Inter (OFL), weights 400/500. Self-host the font files.
- **Mono** — JetBrains Mono (OFL), weights 400/500. Self-host the font files.

## Layout
- Spacing system: 24px gap between preview stages, 20px chrome frame padding.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: Pure crisp SVG icons, clean monochrome chrome frames, and subtle keycap indicators.

## Shapes
- Border radius: 16px browser stage cards, 10px pills and dropdown menus. (token: `lg`)

## Components
- Navigation Studio Toolbar (Sticky studio top bar)
- 10 Resizable Interactive Navigation Stages (Responsive 2-column & full-width showcase grid)
- TSX & AI Prompt Drawer (Slide-over drawer)

## Do's and Don'ts
- Don't: Never include external CDN links (no unpkg, jsdelivr, cdnjs, or Google Fonts URLs) even inside display-only code snippets.
- Don't: Never use real company, OS, or commercial hardware brand names or calendar years.
- Don't: Never emit <a href='./'> or broken relative routes; keep every interactive state self-contained.
- Don't: No broken links inside preview nav bars — clicking any preview link updates an inline route indicator inside that preview stage.

## Motion
- Spring sliding highlight pill tracking pointer hover and active tab
- Smooth 200ms fade-scale reveal on mega-menus and ⌘K dialog

## Imagery
Pure crisp SVG icons, clean monochrome chrome frames, and subtle keycap indicators.

## Tone
Surgical developer-tool polish: crisp 1px borders, effortless keyboard navigation, smooth spring geometry.

---
— Prompt by VibeFather · https://vibefather.ai/t/navigation-bars-command-kit · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
