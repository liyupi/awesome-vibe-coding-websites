---
name: "Infinite Canvas Team Whiteboard SaaS"
rounded: "full"
colors:
  warm_stone_paper: "#F7F7F5"
  pure_surface_white: "#FFFFFF"
  soft_fog_panel: "#EEEEEA"
  deep_slate_ink: "#161A20"
  granite_muted: "#535C68"
  architectural_rule: "#DCE0E5"
  workspace_cobalt: "#2563EB"
  collaboration_tangerine: "#E85D22"
  botanical_emerald: "#15803D"
typography:
  architectural_display_headings: { family: "Plus Jakarta Sans", weights: [500, 600, 700, 800] }
  clean_workspace_ui_and_body: { family: "Inter", weights: [400, 500, 600] }
  zoom_readouts_coordinates_and_shortcuts: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "Max container width 1260px with 16px–20px mobile padding and 32px desktop padding; compact 48px hero intro leading immediately into the 540px-tall interactive whiteboard viewport so the live board sits firmly above the fold on 1440x900; 88px vertical rhythm between subsequent bands."
radius: "16px interactive whiteboard frame and capability cards, 12px floating toolbar pills and sticky notes, 8px buttons and template previews, 9999px status chips and avatar presence pills."
---

# Infinite Canvas Team Whiteboard SaaS — Design System

## Overview
A flagship calm-workspace SaaS website for [BRAND], a collaborative infinite canvas whiteboard platform featuring a genuinely interactive hero whiteboard (pan, zoom, draggable sticky notes, live SVG bezier connectors, simulated teammate cursors, and localStorage persistence), loadable workshop template gallery, and transparent team seat pricing.

- Audience: Product managers, software architects, design leads, and remote engineering teams who run workshops, roadmaps, and system diagrams together.
- Tone: Calm, structured, spacious, tactile architectural clarity — uncluttered modular utility that respects focus.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Warm Stone Paper** `#F7F7F5` — Primary page background creating a serene studio canvas atmosphere
- **Pure Surface White** `#FFFFFF` — Whiteboard frame, floating toolbars, gallery cards, and pricing panels
- **Soft Fog Panel** `#EEEEEA` — Secondary banded surfaces, shortcut keycaps, and segmented controls
- **Deep Slate Ink** `#161A20` — Primary headings, node labels, and crisp high-contrast body text
- **Granite Muted** `#535C68` — Supporting copy, metadata captions, and inactive toolbar icons
- **Architectural Rule** `#DCE0E5` — 1px hairline borders, dot-grid markers, and section dividers
- **Workspace Cobalt** `#2563EB` — Primary hero accent: selection bounding boxes, active connector arrows, active tool pill, and primary CTAs
- **Collaboration Tangerine** `#E85D22` — Secondary hero accent: live multiplayer teammate cursor, active dot-voting badges, and focus highlights
- **Botanical Emerald** `#15803D` — Third cursor presence tag, sync status pulse, and annual savings badge

## Typography
- **Architectural display headings** — Plus Jakarta Sans (OFL), weights 500/600/700/800. Self-host the font files.
- **Clean workspace UI and body** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **Zoom readouts, coordinates, and shortcuts** — JetBrains Mono (OFL), weights 400/500. Self-host the font files.

## Layout
- Spacing system: Max container width 1260px with 16px–20px mobile padding and 32px desktop padding; compact 48px hero intro leading immediately into the 540px-tall interactive whiteboard viewport so the live board sits firmly above the fold on 1440x900; 88px vertical rhythm between subsequent bands.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% pure code UI & vector craft: interactive dot-grid whiteboard with styled sticky notes, dynamic SVG bezier connector arrows with directional arrowheads, animated vector multiplayer cursors, and six distinct miniature SVG architectural/workflow schematic thumbnails in the template gallery — zero external image URLs.

## Shapes
- Border radius: 16px interactive whiteboard frame and capability cards, 12px floating toolbar pills and sticky notes, 8px buttons and template previews, 9999px status chips and avatar presence pills. (token: `full`)

## Components
- Calm Top Navigation Bar (Sticky 68px header, bg #F7F7F5/92 backdrop-blur, 1px border-b #DCE0E5, max-w-[1260px] flex row.)
- Hero Header & Live Embedded Infinite Canvas (Centered hero copy max-w-3xl followed immediately by full-width max-w-[1260px] interactive canvas container; mobile 390px adapts toolbar cleanly into a single tidy wrap row with zero horizontal overflow.)
- Loadable Workshop Template Gallery (3-column responsive grid (1 col mobile, 2 cols md, 3 cols lg) with 20px gap inside max-w-[1260px].)
- Calm Multiplayer Capabilities Bento (2x2 modular grid on md+/lg+ (1 col stack on 390px mobile), equal visual balance, #FFFFFF cards on #EEEEEA subtle band.)
- Workflow Ecosystem & Keyboard Ergonomics (12-column split (7/5 on lg+, stacked on mobile), py-20.)
- Transparent Team Pricing Matrix (Centered controls above a 3-column pricing grid (1 col mobile, 3 cols lg+) with clear tabular JetBrains Mono numbers.)

## Do's and Don'ts
- Don't: Do NOT render a static image or non-interactive fake screenshot for the whiteboard — the hero canvas must genuinely pan, zoom, add notes, drag notes, edit text, connect bezier arrows, and animate toggleable teammate cursors.
- Don't: Zero external image URLs, stock photography, CDN fonts, analytics, or backend network requests.
- Don't: Never mention any real whiteboard, design-tool, or productivity SaaS brand names, nor any competitor names.
- Don't: Never include calendar years or specific dates anywhere in copy, board titles, or footers.
- Don't: Never use bare directory href='./' links; every link must be a valid #section anchor or ./index.html.
- Don't: Never hide page sections behind opacity: 0 or clip-path: inset(0 0 100% 0) scroll triggers; render all content visibly by default.
- Don't: Build static output in dist/ with base: './' and sourcemap: false; ensure zero horizontal overflow and zero console errors at 1440x900 and 390x844.

## Motion
- 60fps pointer-driven sticky note dragging with subtle elevation shadow lift (translateY -2px, crisp cobalt selection ring) and real-time cubic-bezier SVG connector recalculation.
- Simulated multiplayer teammate cursors glide smoothly along curved waypoint loops using CSS/requestAnimationFrame easing (paused automatically when prefers-reduced-motion is active or toggled off).
- Tactile 140ms spring detent on floating toolbar buttons, swatch pickers, and dot-vote counters.
- All content visible by default with zero hidden scroll-reveal traps.

## Imagery
100% pure code UI & vector craft: interactive dot-grid whiteboard with styled sticky notes, dynamic SVG bezier connector arrows with directional arrowheads, animated vector multiplayer cursors, and six distinct miniature SVG architectural/workflow schematic thumbnails in the template gallery — zero external image URLs.

## Tone
Calm, structured, spacious, tactile architectural clarity — uncluttered modular utility that respects focus.

---
— Prompt by VibeFather · https://vibefather.ai/t/infinite-canvas-team-whiteboard-saas · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
