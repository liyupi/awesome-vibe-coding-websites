---
name: "Mobile Haptic Filter Bottom Drawer"
rounded: "full"
colors:
  daylight_studio_canvas: "#F5F6F8"
  frosted_white_sheet: "#FFFFFF"
  muted_pill_well: "#F1F4F8"
  hairline_cloud_border: "#E2E8F0"
  brand_emerald_active: "#10B981"
  deep_emerald_hover: "#059669"
  soft_mint_tint: "#ECFDF5"
  obsidian_slate_ink: "#0F172A"
  cool_slate_secondary: "#64748B"
typography:
  drawer_heading_filter_chips_sort_tabs_primary_cta: { family: "Plus Jakarta Sans Variable", weights: [500, 600, 700] }
  price_range_figures_active_counters_code_viewer: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Viewport fills 100svh on pure #F5F6F8 with centered flex alignment and 12px horizontal safety inset (px-3) so the max-w-[404px] frosted mobile filter drawer fits 390px mobile with 0px overflow. Drawer internal horizontal padding 20px; top drag-handle 40px x 4px; compact 16px vertical spacing between Price Histogram, Category chips, Rating chips, Delivery chips, Sort segmented bar, and sticky 72px thumb-zone action footer."
radius: "Mobile bottom drawer 28px (rounded-[28px]), drag handle 9999px, dual-thumb slider handles 9999px (24px diameter with crisp 3px white ring + shadow), histogram bars 3px top radius, selectable category/rating/delivery chips 9999px, segmented sort track 14px with 10px gliding active pill, primary Show N results button 16px, corner Controls & Code pill 9999px, collapsible drawers 20px."
---

# Mobile Haptic Filter Bottom Drawer — Design System

## Overview
A pure zero-chrome standalone UI component stage presenting the [BRAND] Mobile Haptic Filter Bottom Drawer centered on a soft frosted daylight canvas (#F5F6F8). Inside a crisp neutral frosted-white mobile bottom drawer sit an elastic drag-handle pill, [DRAWER_TITLE] header with active filter count badge, a 24-bar live price distribution histogram paired with a dual-thumb range slider ([CURRENCY_SYMBOL]), selectable category, rating, and delivery chips with vivid brand-emerald (#10B981) active states and group counters, a sliding Sort By segmented control, a Clear All reset action, and a live recalculating 'Show N results' primary CTA backed by a local fictional catalog of [CATALOG_LABEL] items with subtle Web Audio haptic ticks. All scenario presets, accent swatches, audio controls, copyable TSX code, and optional credit live strictly inside a compact bottom-right floating Controls & Code pill tagged with data-vf-stage-chrome.

- Audience: Mobile e-commerce engineers, marketplace product designers, and frontend developers building high-craft multi-facet filter drawers and tactile sliders.
- Tone: Calm daylight precision, tactile neutral surfaces, vivid emerald focus clarity, and effortless thumb-zone ergonomics.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Daylight Studio Canvas** `#F5F6F8` — Pure uniform zero-chrome soft neutral studio backdrop across the full viewport
- **Frosted White Sheet** `#FFFFFF` — Crisp elevated mobile filter bottom drawer body (rgba(255,255,255,0.94) + 20px blur) with soft ambient elevation shadow
- **Muted Pill Well** `#F1F4F8` — Unselected filter chips, segmented sort track, and recessed dual-thumb slider rail
- **Hairline Cloud Border** `#E2E8F0` — Subtle 1px sheet perimeter, inactive histogram bars, chip borders, and divider rules
- **Brand Emerald Active** `#10B981` — Primary vivid accent ([ACCENT_HEX]) for active histogram bars, active slider range bar, selected filter pills, and primary CTA
- **Deep Emerald Hover** `#059669` — Pressed/hover depth state for the Show N results primary CTA and active chip border emphasis
- **Soft Mint Tint** `#ECFDF5` — Subtle translucent emerald wash behind active section count pills and selected chip subtle glow
- **Obsidian Slate Ink** `#0F172A` — High-contrast drawer title, active sort label, tabular min/max price figures, and category text
- **Cool Slate Secondary** `#64748B` — Section eyebrows, inactive sort options, catalog subtitle, and Clear All secondary action

## Typography
- **Drawer Heading, Filter Chips, Sort Tabs & Primary CTA** — Plus Jakarta Sans Variable (OFL), weights 500/600/700. Self-host the font files.
- **Price Range Figures, Active Counters & Code Viewer** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Viewport fills 100svh on pure #F5F6F8 with centered flex alignment and 12px horizontal safety inset (px-3) so the max-w-[404px] frosted mobile filter drawer fits 390px mobile with 0px overflow. Drawer internal horizontal padding 20px; top drag-handle 40px x 4px; compact 16px vertical spacing between Price Histogram, Category chips, Rating chips, Delivery chips, Sort segmented bar, and sticky 72px thumb-zone action footer.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% original code-crafted frosted daylight surfaces, hairline slate borders, dynamic 24-bar SVG/CSS price distribution histogram, precision dual-thumb range track, and crisp Lucide icons. Zero photographs, zero remote assets, zero fake phone frames.

## Shapes
- Border radius: Mobile bottom drawer 28px (rounded-[28px]), drag handle 9999px, dual-thumb slider handles 9999px (24px diameter with crisp 3px white ring + shadow), histogram bars 3px top radius, selectable category/rating/delivery chips 9999px, segmented sort track 14px with 10px gliding active pill, primary Show N results button 16px, corner Controls & Code pill 9999px, collapsible drawers 20px. (token: `full`)

## Components
- Pure Daylight Studio Stage & Multi-Facet Filter Bottom Drawer (Full-viewport min-h-screen w-full bg-[#F5F6F8] flex items-center justify-center px-3 sm:px-6 py-5 overflow-x-hidden. Centered frosted-white sheet w-full max-w-[404px] rounded-[28px] bg-white/95 backdrop-blur-xl border border-slate-200/90 shadow-[0_24px_64px_-16px_rgba(15,23,42,0.12),0_4px_16px_-4px_rgba(15,23,42,0.05)] overflow-hidden select-none. Internal sections use tight, breathable daylight spacing (px-5 pt-3 pb-4) with minimum 36px-44px tactile chip heights and 50px primary CTA, maintaining 0px horizontal overflow across 390x844 mobile and 1440x900 desktop.)
- Corner Controls & Code Pill (data-vf-stage-chrome) (Fixed outer wrapper at fixed bottom-4 right-4 z-50 with exact HTML attribute data-vf-stage-chrome. Compact 40px rounded-full light-frosted pill (bg-white/92 backdrop-blur-xl border border-slate-200/90 text-slate-700 shadow-lg); collapsible drawers anchored at absolute bottom-12 right-0 with widths w-[min(332px,calc(100vw-32px))] (Controls) and w-[min(468px,calc(100vw-32px))] (Code), max-h-[72vh] overflow-y-auto, guaranteeing 0px horizontal overflow on 390px mobile. Outside click or Escape dismisses the active drawer.)

## Do's and Don'ts
- Don't: No outer page headers, hero titles, marketing descriptions, background product grids, permanent sidebars, or visible stage footers outside the compact bottom-right data-vf-stage-chrome pill and its collapsible Controls drawer.
- Don't: Never mention real retail marketplaces, e-commerce platforms, shipping couriers, or commercial hardware/OS brand names anywhere in copy, aria labels, or generated TSX code.
- Don't: Never draw a fake smartphone hardware frame, device bezel, notch, dynamic island, or simulated mobile status bar around the filter bottom drawer.
- Don't: Always pin the floating Controls & Code pill strictly at fixed bottom-4 right-4 with the exact HTML attribute data-vf-stage-chrome on its outer wrapper, keeping both drawers closed by default on load.
- Don't: Place the optional [CREDIT] link strictly inside the bottom of the collapsible Controls drawer (within data-vf-stage-chrome), never directly on the light studio canvas.
- Don't: No calendar dates, years, or dated delivery promises (like 'Arrives Dec 28') anywhere in UI labels or code snippets; use relative durations like 'Express 24h'.
- Don't: No backend, no real search API requests, no CDN scripts or stylesheets, no remote fonts, and no external audio files; compute all filtering deterministically against the local catalog and synthesize haptic ticks locally via the Web Audio API strictly after first user gesture.
- Don't: No competitor names anywhere in copy, code, or metadata.
- Don't: No source maps in production build (build.sourcemap: false) and always use relative asset base path (base: './').
- Don't: Ensure 0px horizontal overflow at both 1440x900 desktop and 390x844 mobile viewports, and ensure the filter drawer renders immediately visible on load without hiding behind IntersectionObserver triggers.
- Don't: Respect prefers-reduced-motion across drag-handle rubber-band spring, histogram transitions, segmented sort gliding, chip press scales, and live count roll animations.

## Motion
- Elastic drag-handle rubber-band: dragging the top handle vertically translates the drawer with damped elastic resistance (clamped +-16px) and springs smoothly back to 0px on release (320ms cubic-bezier(0.34, 1.56, 0.64, 1)).
- Dual-thumb price slider & live histogram: dragging either thumb smoothly moves along the track in $5 magnetic steps, instantaneously transitioning crossed histogram bars between soft neutral (#E2E8F0) and vivid brand emerald (#10B981) with 140ms scaleY micro-emphasis while scaling the active thumb to 1.14x with subtle emerald focus halo.
- Tactile chip selection spring: clicking any category, rating, or delivery chip compresses cleanly on pointerdown (scale 0.95) and springs into vivid emerald active fill with crisp white checkmark entrance (180ms cubic-bezier(0.22, 1, 0.36, 1)).
- Segmented sort indicator glide: switching sort mode slides a crisp elevated white indicator pill smoothly beneath the active option using exact transform translateX transition (240ms cubic-bezier(0.22, 1, 0.36, 1)).
- Live result counter tick & CTA confirmation: whenever filters update, the matching item count inside 'Show N results' smoothly transitions with a crisp 180ms vertical roll tick; clicking the CTA runs a 1.5s tactile emerald checkmark confirmation ('Applied · N matches') with subtle scale bounce before restoring seamlessly.
- Under prefers-reduced-motion: reduce, spring overshoots, elastic handle stretch, and counter roll transitions degrade cleanly to crisp instant state swaps.

## Imagery
100% original code-crafted frosted daylight surfaces, hairline slate borders, dynamic 24-bar SVG/CSS price distribution histogram, precision dual-thumb range track, and crisp Lucide icons. Zero photographs, zero remote assets, zero fake phone frames.

## Tone
Calm daylight precision, tactile neutral surfaces, vivid emerald focus clarity, and effortless thumb-zone ergonomics.

---
— Prompt by VibeFather · https://vibefather.ai/t/mobile-haptic-filter-bottom-drawer · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
