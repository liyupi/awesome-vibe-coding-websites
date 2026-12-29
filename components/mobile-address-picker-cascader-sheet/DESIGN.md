---
name: "Mobile Address Picker Cascader Sheet"
rounded: "full"
colors:
  cool_daylight_stage: "#F5F7FA"
  porcelain_sheet: "#FFFFFF"
  frost_well: "#F1F5F9"
  mist_hairline: "#E2E8F0"
  deep_slate_ink: "#0F172A"
  cool_slate: "#64748B"
  workspace_cobalt: "#2563EB"
  ice_cobalt_tint: "#EFF6FF"
  precision_teal: "#0D9488"
  mint_confirmation_wash: "#F0FDFA"
typography:
  sheet_heading_confirmed_address: { family: "Plus Jakarta Sans", weights: [600, 700] }
  tabs_search_chips_list_rows: { family: "Inter", weights: [400, 500, 600] }
  postal_codes_zone_tags_code_drawer: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "Centered studio stage with 16px mobile / 24px desktop padding; standalone sheet max-width 408px (full width up to 408px with 0px overflow on 390px viewports), internal horizontal padding 20px, list row height 46px (>= 44px touch target), and fixed 256px scrollable column viewport so the entire sheet stays balanced and crisp above the fold."
radius: "28px bottom-sheet card corners, 14px search input and list row highlights, 9999px recent location chips and animated confirmation pill, 16px primary confirm button."
---

# Mobile Address Picker Cascader Sheet — Design System

## Overview
Build a standalone, zero-chrome Mobile 3-Level Region/City/District Cascading Address Picker Sheet UI component centered on a calm frosted-daylight studio backdrop (#F5F7FA). The component features smooth horizontal sliding column tabs (Region -> City -> District) with a spring-animated active underline, instant full-path fuzzy search with substring highlighting, quick recent-location shortcut chips, postal/delivery zone metadata, an animated check confirmation pill state, synthesized Web Audio tactile ticks, and a compact floating Controls/Code pill at fixed bottom-4 right-4 marked with data-vf-stage-chrome.

- Audience: Mobile web developers, checkout engineers, and design-system architects building fast hierarchical location pickers in React.
- Tone: Calm, structured, precise, and effortlessly scannable—prioritizing clarity, spatial orientation, and single-thumb speed.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Cool Daylight Stage** `#F5F7FA` — Uniform studio backdrop surrounding the standalone cascader sheet.
- **Porcelain Sheet** `#FFFFFF` — Primary bottom-sheet card background and sticky confirmation footer.
- **Frost Well** `#F1F5F9` — Recessed search input surface, unselected quick-pick chips, and subtle row hover state.
- **Mist Hairline** `#E2E8F0` — 1px outer card border, tab rail separator, and subtle divider hairlines.
- **Deep Slate Ink** `#0F172A` — Primary sheet heading, list item names, and high-contrast selected labels.
- **Cool Slate** `#64748B` — Alphabetical group headers, unselected breadcrumb tabs, and muted postal hints.
- **Workspace Cobalt** `#2563EB` — Sliding active tab underline, active selection checkmarks, search highlight, and primary CTA button.
- **Ice Cobalt Tint** `#EFF6FF` — Selected row fill, active quick-chip surface, and highlighted search match background.
- **Precision Teal** `#0D9488` — Animated confirmation pill check badge and express zone indicator dot.
- **Mint Confirmation Wash** `#F0FDFA` — Confirmed address pill fill and subtle success callout surface.

## Typography
- **Sheet Heading & Confirmed Address** — Plus Jakarta Sans (OFL), weights 600/700. Self-host the font files.
- **Tabs, Search, Chips & List Rows** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **Postal Codes, Zone Tags & Code Drawer** — JetBrains Mono (OFL), weights 400/500. Self-host the font files.

## Layout
- Spacing system: Centered studio stage with 16px mobile / 24px desktop padding; standalone sheet max-width 408px (full width up to 408px with 0px overflow on 390px viewports), internal horizontal padding 20px, list row height 46px (>= 44px touch target), and fixed 256px scrollable column viewport so the entire sheet stays balanced and crisp above the fold.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% crisp geometric UI craft—inline SVG animated checkmarks, subtle pinpoint map glyph, Lucide navigation icons, and clean frosted tonal elevation. Zero external map tiles, raster images, or external requests.

## Shapes
- Border radius: 28px bottom-sheet card corners, 14px search input and list row highlights, 9999px recent location chips and animated confirmation pill, 16px primary confirm button. (token: `full`)

## Components
- Pure Calm Workspace Studio Stage (min-h-screen w-full flex items-center justify-center p-4 sm:p-6 bg-[#F5F7FA] overflow-x-hidden.)
- Sheet Grab Handle, Header & Instant Fuzzy Search (Vertical header stack with 12px spacing inside 20px horizontal sheet padding.)
- Quick Recent & Saved Location Chips Strip (Horizontal scrollable flex row (scrollbar hidden, 8px chip gap, 32px pill height) with subtle active Ice Cobalt tint (#EFF6FF) when matching the current selection.)
- 3-Level Cascading Breadcrumb Tabs & Sliding Column Viewport (Bordered tab strip (border-b border-[#E2E8F0]) with sliding 2px Workspace Cobalt bottom bar above an overflow-hidden directional animated list container.)
- Animated Check Confirmation Pill & Sticky Action Bar (Border-t border-[#E2E8F0] px-5 py-4 bg-white; confirmed state centers cleanly inside the same 408px card footprint without jarring layout jumps.)
- Corner Studio Chrome Pill & Drawers (data-vf-stage-chrome) (fixed bottom-4 right-4 z-40 flex items-center gap-1.5; popovers stay strictly within 390px viewport bounds.)

## Do's and Don'ts
- Don't: Do not add any top page header, navbar, hero headline, marketing blurb, sidebar, or canvas footer outside the standalone address picker sheet.
- Don't: Do not draw a fake smartphone hardware bezel, notch, carrier/battery status bar, or commercial device silhouette around the component.
- Don't: Do not omit data-vf-stage-chrome on the fixed bottom-4 right-4 Controls/Code pill container or its popover/modal overlays.
- Don't: Do not place the VibeFather [CREDIT] link on the open canvas; keep it strictly inside the collapsible Controls drawer.
- Don't: Do not use any real commerce, courier, ride-hailing, super-app, or mobile operating-system brand names or trademarks anywhere in UI copy or code.
- Don't: Do not display calendar dates, delivery timestamps, or years anywhere in the frontend UI.
- Don't: Do not call any external geocoding API, map tile server, CDN font, or remote audio file; keep all location fixtures and Web Audio synthesis 100% local.
- Don't: Do not introduce horizontal overflow on 390px viewports or include source maps in dist/.
- Don't: Do not hide initial content behind scroll triggers or opacity-0 reveal gates; open directly in the signature active cascading state.

## Motion
- Advancing from Region -> City -> District slides the incoming list smoothly from right to left (x: 32 -> 0, opacity 0 -> 1, spring stiffness 420, damping 34), while stepping back to a parent tab reverses direction (x: -32 -> 0).
- Breadcrumb tab strip animates a shared-layout Cobalt underline indicator smoothly underneath whichever level tab is active.
- Selecting a district animates an SVG checkmark path draw and updates the bottom confirmation pill with a gentle scale spring.
- Confirming transitions smoothly into an animated Mint & Teal Confirmed Address Pill state with pulsing subtle check ring and instant 'Edit Location' spring return.
- All horizontal slides and springs degrade gracefully to instant crisp transitions under prefers-reduced-motion.

## Imagery
100% crisp geometric UI craft—inline SVG animated checkmarks, subtle pinpoint map glyph, Lucide navigation icons, and clean frosted tonal elevation. Zero external map tiles, raster images, or external requests.

## Tone
Calm, structured, precise, and effortlessly scannable—prioritizing clarity, spatial orientation, and single-thumb speed.

---
— Prompt by VibeFather · https://vibefather.ai/t/mobile-address-picker-cascader-sheet · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
