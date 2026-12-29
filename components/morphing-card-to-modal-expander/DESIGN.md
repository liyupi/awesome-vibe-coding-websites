---
name: "Morphing Card to Modal Expander"
rounded: "full"
colors:
  frosted_daylight_canvas: "#F6F7F9"
  crisp_paper_card_surface: "#FFFFFF"
  hairline_graphite_border: "#E3E6EC"
  primary_charcoal_ink: "#111827"
  muted_slate_ink: "#5B6474"
  daylight_cobalt_accent: "#2563EB"
  warm_amber_lumina: "#D97706"
  calm_sage_emerald: "#059669"
typography:
  card_modal_titles: { family: "Plus Jakarta Sans", weights: [500, 600, 700] }
  body_copy_tabs_controls: { family: "Inter", weights: [400, 500, 600] }
  module_ids_metrics_tsx_code: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "Full-viewport zero-chrome flex centering (min-h-screen w-full bg-[#F6F7F9] overflow-x-hidden flex items-center justify-center p-4 sm:p-8). The 3-card showcase strip spans max-w-[920px] w-full in a balanced 3-column grid (grid-cols-1 md:grid-cols-3 gap-5) with 16px inner card padding around a crisp 16:10 artwork header. Expanded detail modal centers at max-w-[640px] w-full with max-h-[86vh] internal scrolling and clean 24px content rhythm; at 390x844 mobile, cards stack vertically cleanly with zero horizontal overflow and the modal fills calc(100vw - 24px)."
radius: "20px card corner radius morphing smoothly into 24px modal radius, 12px inner artwork frame and spec tiles, 9999px full pill on category badges, segmented tab highlight, and bottom-right Controls/Code floating bar, and 16px on the Controls popover and Code drawer."
---

# Morphing Card to Modal Expander — Design System

## Overview
A museum-grade, zero-chrome standalone shared-element Morphing Card-to-Modal Expander UI component for [BRAND] ([COLLECTION_LABEL]), centered on a bright frosted-daylight studio stage (#F6F7F9) with spring-driven FLIP bounding-box morphing, interactive modal tabs, live checklist state, and a compact bottom-right floating Controls & Code pill.

- Audience: Design engineers, product teams, and frontend developers implementing spatial shared-element card expansions inside calm SaaS workspaces, catalog grids, or interactive portfolios.
- Tone: Calm daylight precision — airy, architectural, tactile, and effortlessly legible.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Frosted Daylight Canvas** `#F6F7F9` — Pure uniform bright studio stage background
- **Crisp Paper Card Surface** `#FFFFFF` — Showcase cards, expanded detail modal, and floating studio pills
- **Hairline Graphite Border** `#E3E6EC` — Razor-thin 1px borders framing cards, segmented controls, and spec dividers
- **Primary Charcoal Ink** `#111827` — Card titles, modal headings, and primary specification values
- **Muted Slate Ink** `#5B6474` — Card summaries, eyebrows, tab labels, and technical captions
- **Daylight Cobalt Accent** `#2563EB` — Default [ACCENT_COLOR] and Card 1 (Vesper Acoustic Baffle) architectural motif
- **Warm Amber Lumina** `#D97706` — Card 2 (Solis Task Lamp) optical radial artwork and badge tint
- **Calm Sage Emerald** `#059669` — Card 3 (Kora Desk Mat) contour vector artwork and completion indicator

## Typography
- **Card & Modal Titles** — Plus Jakarta Sans (OFL), weights 500/600/700. Self-host the font files.
- **Body Copy, Tabs & Controls** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **Module IDs, Metrics & TSX Code** — JetBrains Mono (OFL), weights 400/500. Self-host the font files.

## Layout
- Spacing system: Full-viewport zero-chrome flex centering (min-h-screen w-full bg-[#F6F7F9] overflow-x-hidden flex items-center justify-center p-4 sm:p-8). The 3-card showcase strip spans max-w-[920px] w-full in a balanced 3-column grid (grid-cols-1 md:grid-cols-3 gap-5) with 16px inner card padding around a crisp 16:10 artwork header. Expanded detail modal centers at max-w-[640px] w-full with max-h-[86vh] internal scrolling and clean 24px content rhythm; at 390x844 mobile, cards stack vertically cleanly with zero horizontal overflow and the modal fills calc(100vw - 24px).
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: Zero external photos or remote assets. Render 3 crisp, daylight architectural inline SVG illustrations in src/components/ModuleArtwork.tsx — soft pastel technical blueprint backgrounds (#EEF3FD cobalt mist, #FDF6E9 warm parchment, #ECF8F3 mineral sage) layered with clean geometric hardware diagrams, measurement hairlines, and translucent glass planes that scale cleanly from 16:10 card banner to wide modal header.

## Shapes
- Border radius: 20px card corner radius morphing smoothly into 24px modal radius, 12px inner artwork frame and spec tiles, 9999px full pill on category badges, segmented tab highlight, and bottom-right Controls/Code floating bar, and 16px on the Controls popover and Code drawer. (token: `full`)

## Components
- Zero-Chrome Daylight Studio & 3-Card Morphing Showcase Strip (Full-viewport flex centering container (min-h-screen w-full bg-[#F6F7F9] overflow-x-hidden flex items-center justify-center px-4 py-8 sm:px-8). Grid container uses max-w-[920px] w-full grid grid-cols-1 md:grid-cols-3 gap-5. When a card is expanded into the modal, its grid slot maintains stable placeholder footprint so neighboring cards never reflow or jump.)
- Shared-Element Expanded Frosted-Daylight Detail Modal (Fixed full-viewport centered modal layer (fixed inset-0 z-40 flex items-center justify-center p-3 sm:p-6) containing the clickable frosted backdrop scrim and the morphing modal card (max-w-[640px] w-full max-h-[86vh] overflow-y-auto bg-white rounded-[24px] border border-[#DCE1E9] shadow-[0_28px_72px_-16px_rgba(15,23,42,0.18)]). Keyboard Escape key, Close button, or clicking outside the modal collapses back seamlessly and restores focus to the originating card.)
- Corner Floating Controls & Code Pill (Stage Chrome) (Wrapper uses fixed bottom-4 right-4 z-50 flex flex-col items-end gap-2 with data-vf-stage-chrome attribute. On 390px mobile viewports, the Controls popover constrains width to calc(100vw - 32px) max-w-[300px] and the Code sheet scrolls smoothly within max-h-[75vh] with Escape and backdrop dismissal.)

## Do's and Don'ts
- Don't: Do NOT add outer page headers, top navbars, marketing headlines, explanatory paragraphs, sidebars, or page footers — present ONLY the standalone 3-card Morphing Card-to-Modal Expander centered on the pure #F6F7F9 studio canvas.
- Don't: Do NOT display any dates, years, release dates, or timestamps anywhere on the cards, specifications, checklists, or modal.
- Don't: Do NOT use real brand names, real SaaS product names, commercial icons, or third-party photography anywhere in copy, titles, or code.
- Don't: Do NOT load external images, remote scripts, Google Fonts CDN links, or external audio files; all artwork is inline SVG and optional UI sound is synthesized locally with Web Audio API.
- Don't: Do NOT omit the data-vf-stage-chrome attribute on the fixed bottom-4 right-4 Controls/Code/Credit wrapper; keep all stage chrome strictly inside that wrapper.
- Don't: Do NOT cause grid reflow or layout jump when a card expands into the modal, and do NOT emit source maps (build.sourcemap = false) or horizontal overflow at 390x844 mobile or 1440x900 desktop.
- Don't: Do NOT mention VibeFather anywhere in the component UI except the tiny optional [CREDIT] link tucked inside the bottom-right data-vf-stage-chrome pill.

## Motion
- Shared-element spring transition (default Snappy preset: stiffness 340, damping 30, mass 0.9) interpolating card shell, artwork header, eyebrow pill, and title directly from clicked card coordinates to centered modal and back.
- Tactile hover elevation (-3px translateY and crisp border tint shift) and press scale detent (0.985) on each showcase card.
- Frosted daylight backdrop blur overlay fading smoothly over 220ms with configurable blur intensity (default 12px).
- Spring-sliding active tab pill (layoutId='modal-active-tab') inside the expanded modal with 160ms directional content crossfade.
- Optional 0.4x slow-motion toggle in the Controls popover so users can inspect the shared-element spring geometry interpolation frame by frame; prefers-reduced-motion switches all transitions to crisp instant/fade updates.

## Imagery
Zero external photos or remote assets. Render 3 crisp, daylight architectural inline SVG illustrations in src/components/ModuleArtwork.tsx — soft pastel technical blueprint backgrounds (#EEF3FD cobalt mist, #FDF6E9 warm parchment, #ECF8F3 mineral sage) layered with clean geometric hardware diagrams, measurement hairlines, and translucent glass planes that scale cleanly from 16:10 card banner to wide modal header.

## Tone
Calm daylight precision — airy, architectural, tactile, and effortlessly legible.

---
— Prompt by VibeFather · https://vibefather.ai/t/morphing-card-to-modal-expander · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
