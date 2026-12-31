---
name: "SQL & ER Schema Visualizer Studio"
rounded: "sm"
colors:
  canvas_obsidian: "#07090F"
  studio_slate: "#0D111A"
  entity_surface: "#121826"
  hairline_border: "#1E293B"
  electric_cobalt: "#38BDF8"
  luminous_emerald: "#34D399"
  signal_amber: "#FBBF24"
  violet_domain: "#A78BFA"
  diagnostic_rose: "#FB7185"
  primary_ink: "#F1F5F9"
  secondary_ink: "#94A3B8"
typography:
  display_studio_headers: { family: "Space Grotesk", weights: [500, 600, 700] }
  ui_body_inspector_controls: { family: "Inter", weights: [400, 500, 600] }
  table_names_sql_types_codegen: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Compact precision engineering density: 52px top command bar, 248px collapsible left explorer rail, 380px right inspector/code pane, 16px canvas snap grid, 12px/16px inner panel rhythm, and >= 44px touch targets on mobile controls."
radius: "Crisp engineered corners: 10px table cards, 8px floating docks and modals, 6px buttons and inputs, 4px inline key/type badges."
---

# SQL & ER Schema Visualizer Studio — Design System

## Overview
Build [BRAND], a high-utility, zero-backend browser SQL and Entity-Relationship (ER) schema visualizer studio for [TARGET_AUDIENCE]. It opens directly into a sleek dark obsidian dot-matrix infinite canvas preloaded with three complete production relational schemas (defaulting to [DEFAULT_WORKSPACE]), featuring draggable table cards, auto-routed crow's-foot foreign-key curves, inline column/index/enum editing, live schema linting, real-time bidirectional PostgreSQL DDL / Drizzle TypeScript / Prisma code generation, SQL DDL import parsing, and offline vector SVG, 2x PNG, and code file export with automatic localStorage persistence.

- Audience: Full-stack developers, database architects, staff engineers, and technical founders designing relational data models prior to writing production migrations.
- Tone: Precision dark developer-tool craftsmanship: crisp, quiet, engineering-first, dense yet uncluttered, zero marketing fluff.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Canvas Obsidian** `#07090F` — Infinite ER diagram stage background with subtle radial depth and precision dot matrix
- **Studio Slate** `#0D111A` — Top command bar, left explorer rail, right inspector/code panel, and modal backdrops
- **Entity Surface** `#121826` — Elevated draggable table cards, inputs, code blocks, and floating canvas docks
- **Hairline Border** `#1E293B` — 1px structural dividers, table card frames, and subtle grid rules
- **Electric Cobalt** `#38BDF8` — Primary interactive accent: selected table ring, active FK lineage curves, primary CTA buttons, and SQL keywords
- **Luminous Emerald** `#34D399` — Secondary strong hero accent: clean lint status, index badges, Drizzle/SQL types, and target connection highlights
- **Signal Amber** `#FBBF24` — Primary key (PK) badges, ledger/audit table domain strips, and medium-severity lint warnings
- **Violet Domain** `#A78BFA` — Identity/Auth table domain strips, unique constraint (UQ) badges, and custom enum type indicators
- **Diagnostic Rose** `#FB7185` — Error-severity lint alerts, destructive delete actions, and CASCADE delete pills
- **Primary Ink** `#F1F5F9` — High-contrast headings, table titles, and primary code tokens (WCAG AAA on dark surfaces)
- **Secondary Ink** `#94A3B8` — Column types, metadata labels, helper copy, and inactive tabs (WCAG AA compliant)

## Typography
- **Display & Studio Headers** — Space Grotesk (OFL), weights 500/600/700. Self-host the font files.
- **UI Body & Inspector Controls** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **Table Names, SQL Types & Codegen** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Compact precision engineering density: 52px top command bar, 248px collapsible left explorer rail, 380px right inspector/code pane, 16px canvas snap grid, 12px/16px inner panel rhythm, and >= 44px touch targets on mobile controls.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% code-drawn visual craft with zero external photos or CDN dependencies: crisp custom inline SVG studio emblem, vector dot-matrix canvas background with subtle dual cobalt/emerald ambient spotlight bloom, precision SVG crow's-foot relational splines with cardinality markers, live scaled SVG minimap, and deterministic vector-to-canvas SVG/PNG export.

## Shapes
- Border radius: Crisp engineered corners: 10px table cards, 8px floating docks and modals, 6px buttons and inputs, 4px inline key/type badges. (token: `sm`)

## Components
- Top Studio Command Bar (Full-width 52px horizontal flex bar with 1px bottom hairline border (#1E293B) and backdrop blur over #0D111A/95. On narrow mobile (< 768px), collapses cleanly to brand emblem + preset dropdown selector + Export button with zero wrapping or overflow.)
- Left Schema Explorer & Lint Rail (Left docked 248px column (full height minus top/bottom bars) with independent vertical scroll and thin dark scrollbar; collapsible via a subtle rail toggle button so engineers can maximize canvas width. On mobile (< 768px), rendered cleanly as the dedicated 'Explorer' view from the bottom navigation bar.)
- Infinite Interactive ER Diagram Canvas (Flexible center stage (flex-1 min-w-0) with overflow-hidden, dark obsidian canvas (#07090F), layered ambient radial cobalt (#38BDF8 at 7% opacity) and emerald (#34D399 at 5% opacity) corner glows, scalable dot-matrix SVG pattern, SVG curve layer behind/synced with HTML table cards, and floating glassmorphic corner docks.)
- Right Bidirectional Inspector & Live Codegen Studio (Right 380px panel with 1px left border (#1E293B), sticky segmented tab header, and clean scrollable body. On desktop users can collapse/expand it; on mobile (< 768px) Inspector and Code are dedicated full-width views switched via the persistent mobile bottom tab bar.)
- SQL DDL Import & Offline Export Modals (Centered dark elevated modal (max-width 640px, 16px mobile margin) over a subtle dimmed obsidian backdrop with Esc-to-close and focus trapping.)
- Compact Studio Status Bar & Mobile Bottom Navigation (Full-width bottom bar pinned to the viewport base so the entire application occupies an exact 100dvh studio shell with zero unwanted page scrollbars and zero horizontal overflow at 1440x900 and 390x844.)

## Do's and Don'ts
- Don't: No backend, no API calls, no database network connections, and no third-party SaaS auth or telemetry.
- Don't: No external CDN scripts, stylesheets, Google Fonts links, or remote image URLs; all fonts, icons, and vector graphics must be bundled locally.
- Don't: No hardcoded calendar years, release dates, or timestamp literals (such as four-digit calendar years or ISO date strings) anywhere in UI copy, sample schemas, SQL comments, default values, or footers; use SQL expressions like now() or generic strings.
- Don't: No real commercial cloud database brand names, diagramming tool trademarks, or competitor names anywhere in the app or code.
- Don't: No overlapping table cards on initial load; compute clean initial coordinates for all 3 presets and automatically fit the active schema smoothly inside the desktop and mobile canvas viewport on mount.
- Don't: No broken or tainted PNG exports; build the SVG exporter cleanly with pure inline vector primitives and render it onto an untainted HTML Canvas at 2x device scale so both SVG and 2x PNG download reliably offline.
- Don't: No source maps in dist/ (set build.sourcemap: false) and always use relative Vite base: './'.
- Don't: No horizontal overflow or cramped desktop panels on 390x844 mobile; switch cleanly to the 4-tab mobile studio layout below 768px.
- Don't: No generic marketing hero section or filler landing page above the workbench; open directly into the live, interactive ER diagram studio on the very first frame.
- Don't: No mention of VibeFather anywhere inside the application except the subtle optional [CREDIT] link.

## Motion
- Hardware-accelerated CSS transform pan/zoom on the infinite canvas with smooth 220ms cubic-bezier(0.22, 1, 0.36, 1) easing when triggering Fit View, Auto Layout, or jump-to-table focus.
- 60fps direct pointer dragging on table cards with immediate live SVG Bezier crow's-foot curve re-routing and subtle elevation shadow lift while dragging.
- Lineage hover spotlight: hovering a table card or FK relation brightens connected curves in Electric Cobalt and Luminous Emerald with an animated subtle dash flow while softening unrelated paths to 22% opacity.
- Crisp 150ms segmented tab indicator transitions and tactile button press scale (0.98) across toolbar and inspector controls, fully respecting prefers-reduced-motion.

## Imagery
100% code-drawn visual craft with zero external photos or CDN dependencies: crisp custom inline SVG studio emblem, vector dot-matrix canvas background with subtle dual cobalt/emerald ambient spotlight bloom, precision SVG crow's-foot relational splines with cardinality markers, live scaled SVG minimap, and deterministic vector-to-canvas SVG/PNG export.

## Tone
Precision dark developer-tool craftsmanship: crisp, quiet, engineering-first, dense yet uncluttered, zero marketing fluff.

---
— Prompt by VibeFather · https://vibefather.ai/t/sql-er-schema-visualizer-studio · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
