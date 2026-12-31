---
name: "Browser Open Graph Card Batch Studio"
rounded: "full"
colors:
  obsidian_stage: "#07090F"
  smoked_glass_panel: "#101522"
  elevated_slate: "#192136"
  editorial_ivory: "#F4F1EA"
  cool_slate_ink: "#9AA6BD"
  luminous_amber: "#F5A524"
  electric_cobalt: "#4C8BFF"
  signal_emerald: "#22C58B"
  editorial_coral: "#F96B5B"
typography:
  editorial_serif_display_for_luxury_blog_ticket_card_headlines_and_studio_wordmark_accents: { family: "Instrument Serif", weights: [400] }
  primary_geometric_sans_for_studio_interface_controls_and_bold_technical_card_headlines: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700, 800] }
  monospace_for_pixel_readouts_terminal_glow_cards_csv_batch_input_and_syntax_highlighted_meta_tags: { family: "JetBrains Mono", weights: [400, 500, 600, 700] }
spacing: "Compact, density-balanced creative tool grid: 56px top frosted header bar, 344px left scrollable inspector rail on desktop (>= 1024px) separated by crisp 1px rgba(255,255,255,0.08) hairlines, generous 24px–32px matte padding around the multi-aspect Canvas stage, 12px–16px internal card control gaps, and a slim 36px bottom telemetry status bar. On mobile (< 1024px), stack the live primary 1200x630 canvas immediately at the top above a clean tabbed inspector panel with >= 44px touch targets and zero horizontal scroll."
radius: "Precision architectural radii: 14px for glass workspace panels and canvas viewport frames, 10px for layout preset tiles and buttons, 8px for text inputs and segmented tabs, and 999px pills for format dimension badges and metric chips."
---

# Browser Open Graph Card Batch Studio — Design System

## Overview
A zero-backend, client-side Open Graph and multi-platform social cover card batch studio ([BRAND]) featuring 8 deterministic Canvas 2D editorial and technical layout engines, simultaneous 1200x630 / 1600x900 / 1080x1080 live preview, CSV/list batch contact-sheet rendering with 2x retina PNG and local ZIP export, plus live HTML metadata snippet generation and link unfurl simulation.

- Audience: Developers, SaaS launch teams, technical writers, newsletter editors, podcast producers, and indie creators shipping blog posts, changelogs, and release announcements.
- Tone: Precision dark editorial glass studio: crisp Swiss typographic hierarchy, tactile hardware-like studio controls, luminous warm amber and electric cobalt highlights, zero marketing fluff.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Obsidian Stage** `#07090F` — Primary full-viewport studio canvas background with subtle drafting dot matrix
- **Smoked Glass Panel** `#101522` — Translucent frosted inspector sidebar, header bar, and modal drawer surfaces (rgba(16,21,34,0.78) with backdrop blur)
- **Elevated Slate** `#192136` — Active layout tiles, code preview wells, hover detents, and segmented control tracks
- **Editorial Ivory** `#F4F1EA` — Primary studio headings, card headline ink, and high-contrast foreground text
- **Cool Slate Ink** `#9AA6BD` — Secondary inspector labels, pixel dimensions, coordinate guides, and subtle metadata
- **Luminous Amber** `#F5A524` — Primary creative accent for active preset highlights, export 2x PNG CTA, and warm editorial glow inside hero cards
- **Electric Cobalt** `#4C8BFF` — Secondary technical accent for safe-zone crop guides, terminal card aura, active mode pills, and focus rings
- **Signal Emerald** `#22C58B` — Batch-ready status indicator, copy confirmation feedback, and positive telemetry metric pills
- **Editorial Coral** `#F96B5B` — Bleed margin alerts, crimson studio preset highlight, and podcast waveform peak accent

## Typography
- **Editorial serif display for luxury/blog/ticket card headlines and studio wordmark accents** — Instrument Serif (OFL), weights 400. Self-host the font files.
- **Primary geometric sans for studio interface, controls, and bold technical card headlines** — Plus Jakarta Sans (OFL), weights 400/500/600/700/800. Self-host the font files.
- **Monospace for pixel readouts, Terminal Glow cards, CSV batch input, and syntax-highlighted meta tags** — JetBrains Mono (OFL), weights 400/500/600/700. Self-host the font files.

## Layout
- Spacing system: Compact, density-balanced creative tool grid: 56px top frosted header bar, 344px left scrollable inspector rail on desktop (>= 1024px) separated by crisp 1px rgba(255,255,255,0.08) hairlines, generous 24px–32px matte padding around the multi-aspect Canvas stage, 12px–16px internal card control gaps, and a slim 36px bottom telemetry status bar. On mobile (< 1024px), stack the live primary 1200x630 canvas immediately at the top above a clean tabbed inspector panel with >= 44px touch targets and zero horizontal scroll.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% deterministic code-drawn HTML5 Canvas 2D art and crisp inline SVG geometry. Zero external stock photos, zero hotlinked URLs, and zero canvas-tainting assets. Every one of the 8 card layouts draws bespoke procedural visual motifs directly onto the 2x Canvas — glowing radial light fields, crisp Swiss architectural hairlines, miniature code-editor / dashboard UI mockups with live sparkline curves, 48-bar acoustic equalizer waveforms, notched perforated pass edges with deterministic vector barcodes, and delicate procedural film-grain noise overlays.

## Shapes
- Border radius: Precision architectural radii: 14px for glass workspace panels and canvas viewport frames, 10px for layout preset tiles and buttons, 8px for text inputs and segmented tabs, and 999px pills for format dimension badges and metric chips. (token: `full`)

## Components
- Top Studio Glass Bar (Sticky 56px high full-width top bar over smoked glass (#101522 at 82% opacity, backdrop-filter blur 18px) with 1px bottom hairline border rgba(255,255,255,0.08). On narrow mobile screens (< 768px), collapses mode pills into a scrollable second compact row while keeping brand logo and primary Export 2x PNG button always visible on row one.)
- Left Inspector Workbench (Fixed 344px left column on desktop (calc(100vh - 92px) independent vertical scroll with thin dark scrollbar) and clean glass border-right. On tablet/mobile (< 1024px), renders cleanly below the live canvas stage with compact horizontal pill tabs ('Layouts', 'Content', 'Style') so users can tweak and immediately glance up at the live card.)
- Multi-Format Live Canvas Stage (Hero View) (Main right fluid canvas stage over deep Obsidian (#07090F) drafting dot-grid matte. Primary 1200x630 canvas centered with max-width ~760px and crisp 1200/630 aspect ratio; companion 2-column grid underneath displaying 1600x900 (aspect 16/9) and 1080x1080 (aspect 1/1) aligned neatly within the viewport height without awkward clipping. On mobile 390x844, displays the crisp 1200x630 canvas at full width with a clean format switcher pill bar ('1200×630 OG', '1600×900 Wide', '1080×1080 Square') to inspect all three ratios effortlessly.)
- Eight Deterministic Canvas 2D Card Layout Engines (All 8 renderers share unified text-wrapping, auto-shrink overflow protection, safe-zone coordinate helpers, and deterministic procedural noise grain overlay so every export at 2400x1260, 3200x1800, or 2160x2160 looks razor-sharp like a bespoke art-directed graphic.)
- CSV Batch Deck & Contact Sheet Workspace (Clean split or stacked workspace inside the main stage: collapsible 240px high monospace CSV editor panel on top (with column legend pills: eyebrow, title, author, badge1, badge2, preset) and a 2-column or 3-column responsive contact-sheet gallery underneath with crisp 16px gaps and zero layout overflow.)
- Live HTML Meta Tag & Unfurl Simulator View (Balanced 2-column desktop layout (52% syntax-highlighted snippet workbench on left, 48% stacked unfurl simulator cards on right); stacks cleanly into a single column on mobile.)

## Do's and Don'ts
- Don't: No backend, no API endpoints, no external OG rendering services, no analytics, and no remote CDN links for fonts, icons, or scripts.
- Don't: Zero hardcoded calendar years, publication dates, or timestamps (never include 2024, 2025, 2026, 2027, or month/day strings) anywhere in default cards, CSV sample rows, meta snippets, or UI chrome.
- Don't: Zero real social network trademarks, company logos, third-party SaaS brand names, or competitor product names in UI labels, defaults, or copy (use generic labels like 'Wide Social Card', 'Social Stream Preview', and 'Chat Unfurl').
- Don't: Never produce a marketing landing page wall of prose above the studio; the interactive multi-format Open Graph workbench and live rendered canvases MUST appear immediately above the fold at 1440x900.
- Don't: Never use html2canvas or external DOM-to-image libraries that fail on web fonts or distort proportions; draw all 8 presets cleanly with deterministic HTML5 Canvas 2D after awaiting document.fonts.ready so 2x PNG downloads are razor-sharp and 100% reliable offline.
- Don't: Never allow text truncation bugs or overlapping headlines on any of the 3 aspect ratios (1200x630, 1600x900, 1080x1080); implement robust word-wrapping and auto-fit line scaling in the Canvas renderer.
- Don't: No source maps in production build (sourcemap: false), keep vite base: './', keep dist/ well under 20 MB, ensure zero console errors at 1440x900 and 390x844, and respect prefers-reduced-motion.
- Don't: Do not mention VibeFather anywhere inside the app UI or defaults except the single subtle [CREDIT] link in the bottom status footer.

## Motion
- Preset & palette transitions: immediate Canvas 2D redraw with a crisp 180ms cubic-bezier(0.22, 1, 0.36, 1) luminous border highlight and active indicator glide.
- Format promotion interaction: clicking the 1600x900 Wide Card or 1080x1080 Square Card smoothly promotes it into the primary hero viewport slot (220ms transition) while swapping the displaced card into the simultaneous lower comparison strip.
- Safe-zone guide overlay: 160ms opacity fade revealing crisp dashed Electric Cobalt crop lines, corner pixel crosshairs, and center alignment ticks over the live canvas.
- Batch export progress: smooth animated progress bar showing exact card index (e.g. 'Rendering 4 / 6 @ 2x PNG') with emerald completion flash.
- Tactile micro-detents: subtle 1px vertical press feedback (active:translate-y-px) on primary action pills and preset tiles; all transitions respect prefers-reduced-motion: reduce.

## Imagery
100% deterministic code-drawn HTML5 Canvas 2D art and crisp inline SVG geometry. Zero external stock photos, zero hotlinked URLs, and zero canvas-tainting assets. Every one of the 8 card layouts draws bespoke procedural visual motifs directly onto the 2x Canvas — glowing radial light fields, crisp Swiss architectural hairlines, miniature code-editor / dashboard UI mockups with live sparkline curves, 48-bar acoustic equalizer waveforms, notched perforated pass edges with deterministic vector barcodes, and delicate procedural film-grain noise overlays.

## Tone
Precision dark editorial glass studio: crisp Swiss typographic hierarchy, tactile hardware-like studio controls, luminous warm amber and electric cobalt highlights, zero marketing fluff.

---
— Prompt by VibeFather · https://vibefather.ai/t/browser-open-graph-card-batch-studio · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
