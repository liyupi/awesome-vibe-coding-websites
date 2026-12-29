---
name: "Mobile Dual Photo Before/After Card"
rounded: "full"
colors:
  studio_porcelain: "#F5F7FA"
  gallery_white_surface: "#FFFFFF"
  daylight_stone_mist: "#F1F4F8"
  architectural_hairline: "#E2E8F0"
  sunset_ochre_amber: "#D97706"
  terracotta_bloom: "#EA580C"
  coastal_dusk_indigo: "#312E81"
  flat_log_slate: "#94A3B8"
  editorial_charcoal_ink: "#111827"
  graphite_caption: "#64748B"
typography:
  editorial_scene_title_card_header_refinement: { family: "Instrument Serif", weights: [400] }
  brand_micro_header_corner_pills_snap_buttons_controls_ui: { family: "Inter Variable", weights: [400, 500, 600] }
  live_split_percentage_ev_warmth_contrast_deltas_code_snippets: { family: "JetBrains Mono Variable", weights: [400, 500, 600] }
spacing: "Full-viewport centered zero-chrome studio stage (min-h-[100dvh] w-full flex items-center justify-center px-3.5 py-5 sm:p-8) with strict 0px horizontal overflow at 390x844 mobile and 1440x900 desktop. The centered mobile card container is w-full max-w-[396px] with 18px outer padding, a spacious 4:3 rounded-[20px] interactive visual canvas (approx 360px × 270px on desktop, fluid width on 390px mobile), and a clean 14px rhythm to the bottom orientation/snap dock and grading readout strip."
radius: "Outer mobile comparator card 26px (rounded-[26px]), interactive dual-layer scene frame 18px (rounded-[18px]), floating frosted-glass drag puck full circle (44px × 44px, rounded-full), Before/After corner badges full pill (9999px), axis toggle and 0/50/100 quick-snap pills full pill (9999px), floating bottom-right Controls/Code pill full pill (9999px)."
---

# Mobile Dual Photo Before/After Card — Design System

## Overview
A standalone, zero-chrome Mobile Touch Before/After Visual Grading Comparator card for [BRAND] centered on a bright frosted-daylight studio canvas (#F5F7FA). Inside a crisp editorial white mobile card with zero fake phone bezel and zero outer page chrome, it presents a high-craft, pixel-aligned layered SVG architectural pavilion sunset scene comparing a flat RAW ungraded profile against a luminous editorial cinema color grade, controlled via a buttery pointer-capture frosted-glass drag handle, Horizontal/Vertical split-axis toggle, and spring-interpolated 0% / 50% / 100% quick-snap pills.

- Audience: Mobile product designers, creative-tool engineers, architectural studios, and frontend developers building touch-first image comparators and color-grading previews.
- Tone: Editorial gallery daylight, architectural serenity, warm sunset craft, crisp minimal precision.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Studio Porcelain** `#F5F7FA` — Pure bright zero-chrome studio stage canvas framing the centered editorial comparator card
- **Gallery White Surface** `#FFFFFF` — Crisp floating mobile card container surface and active pill elevation
- **Daylight Stone Mist** `#F1F4F8` — Recessed orientation toggle rail, quick-snap pill dock, and grading delta footer surface
- **Architectural Hairline** `#E2E8F0` — Precision 1px border framing the outer card, inner viewport bezel, and control pill strips
- **Sunset Ochre Amber** `#D97706` — Default [ACCENT_HEX] active quick-snap indicator, editorial sunset sky glow, and focus ring
- **Terracotta Bloom** `#EA580C` — Warm sun-drenched limestone highlight and golden horizon gradient core inside the graded SVG scene
- **Coastal Dusk Indigo** `#312E81` — Rich deep cinema shadow contrast inside architectural arches and graded upper sky falloff
- **Flat Log Slate** `#94A3B8` — Authentic muted ungraded RAW architectural concrete and sky tones in the Before layer
- **Editorial Charcoal Ink** `#111827` — High-contrast scene heading, active percentage readout, and primary button text
- **Graphite Caption** `#64748B` — Secondary studio label, inactive snap pill copy, and grading metadata captions

## Typography
- **Editorial scene title & card header refinement** — Instrument Serif (OFL), weights 400. Self-host the font files.
- **Brand micro-header, corner pills, snap buttons & controls UI** — Inter Variable (OFL), weights 400/500/600. Self-host the font files.
- **Live split percentage, EV/Warmth/Contrast deltas & code snippets** — JetBrains Mono Variable (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Full-viewport centered zero-chrome studio stage (min-h-[100dvh] w-full flex items-center justify-center px-3.5 py-5 sm:p-8) with strict 0px horizontal overflow at 390x844 mobile and 1440x900 desktop. The centered mobile card container is w-full max-w-[396px] with 18px outer padding, a spacious 4:3 rounded-[20px] interactive visual canvas (approx 360px × 270px on desktop, fluid width on 390px mobile), and a clean 14px rhythm to the bottom orientation/snap dock and grading readout strip.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% pure code-drawn high-craft layered SVG architectural sunset grading scene inside src/components/ArchitecturalSceneSvg.tsx (modernist hillside pavilion with cantilevered roof, travertine arched colonnade, foreground terrace railing, tall cypress trees, shimmering coastal lap pool with water ripple highlights, distant layered ocean horizon ridges, sun disc, and delicate film-grain pattern overlay). Both Before (RAW Log) and After (Graded) render identical SVG paths with distinct color-graded stops so the wipe reveals razor-sharp optical transformation with zero raster files or external URLs.

## Shapes
- Border radius: Outer mobile comparator card 26px (rounded-[26px]), interactive dual-layer scene frame 18px (rounded-[18px]), floating frosted-glass drag puck full circle (44px × 44px, rounded-full), Before/After corner badges full pill (9999px), axis toggle and 0/50/100 quick-snap pills full pill (9999px), floating bottom-right Controls/Code pill full pill (9999px). (token: `full`)

## Components
- Zero-Chrome Frosted Daylight Studio Stage (Full-viewport centered flex canvas (min-h-[100dvh] w-full bg-[#F5F7FA] flex items-center justify-center overflow-x-hidden px-3.5 py-5 sm:p-8) framing ONLY the standalone editorial before/after comparator card (w-full max-w-[396px]).)
- Editorial Card Micro-Header & Live Split Readout (Compact flex header row (`flex items-end justify-between gap-3 mb-3.5`) with tabular-nums percentage pill (`font-mono text-xs px-2.5 py-1 rounded-full bg-[#F1F4F8]`).)
- Dual-Layer Architectural Sunset Grading Viewport & Glass Drag Handle (Relative 4:3 container (`aspect-[4/3] w-full rounded-[18px] border border-black/[0.06] cursor-ew-resize` or `cursor-ns-resize`) with generous >= 44px hit target around the divider.)
- Split Axis Switcher, 0/50/100 Quick Snap Pills & Grading Telemetry (Single horizontal control row (`mt-3.5 flex items-center justify-between gap-2`) with >= 38px tap height pills, above a slim recessed metadata strip (`mt-3 rounded-xl bg-[#F1F4F8] px-3 py-2 flex items-center justify-between text-[11px] font-mono text-[#64748B]`).)
- Floating Corner Controls & Code Chrome (Outer wrapper strictly `fixed bottom-4 right-4 z-50` with `data-vf-stage-chrome`; upward-opening frosted white glass popovers (`w-[324px]` Controls, `w-[460px]` Code, `max-w-[calc(100vw-32px)]`) with Escape key and outside-click dismissal.)

## Do's and Don'ts
- Don't: Do NOT add any outer page title, navbar, hero headline, marketing description, or page footer outside the centered standalone editorial before/after comparator card.
- Don't: Do NOT omit the data-vf-stage-chrome attribute on the fixed bottom-4 right-4 Controls/Code pill wrapper and its open drawers.
- Don't: Do NOT place any VibeFather branding or credit on the #F5F7FA studio canvas; tuck the optional [CREDIT] link strictly inside the Controls drawer footer.
- Don't: Do NOT draw a fake smartphone hardware bezel, notch, dynamic island, or mobile OS status bar around the component card.
- Don't: Do NOT mention any real camera, film, software, or smartphone brand names (such as Leica, Kodak, Fujifilm, Adobe, Lightroom, VSCO, Apple, or iPhone) or competitor names anywhere in copy, code, or comments.
- Don't: Do NOT display any calendar years, dates, or wall-clock timestamps anywhere on the frontend UI.
- Don't: Do NOT shift geometry or aspect ratio between the Before and After SVG layers — both layers must remain pixel-locked so dragging the divider reveals pure color/lighting transformation.
- Don't: Do NOT autoplay Web Audio before an explicit user gesture; keep sound muted by default until toggled on.
- Don't: Do NOT load external fonts, CDN scripts, remote images, or backend APIs; set base: './' and build.sourcemap: false, and enforce strict 0px horizontal overflow at 390x844 mobile and 1440x900 desktop.

## Motion
- Direct pointer-drag scrubbing tracks pointer movement 1:1 with zero lag during active dragging via requestAnimationFrame-smooth Motion spring/value updates (touch-action: none + setPointerCapture for silky mobile finger scrubbing)
- Tapping 0%, 50%, or 100% quick-snap pills smoothly animates the split position via spring interpolation (stiffness 340, damping 32) instead of snapping abruptly
- Switching between Horizontal and Vertical split modes smoothly rotates the frosted glass handle double-chevron indicator 90 degrees (240ms cubic-bezier(0.22, 1, 0.36, 1)) and smoothly transitions the clip-path axis
- Frosted corner Before/After pills gently fade out opacity (to 0.15) whenever the divider glides within 16% of their edge so labels never collide with the glass handle
- All spring animations and handle hover elevations strictly honor prefers-reduced-motion by settling instantaneously without bounce

## Imagery
100% pure code-drawn high-craft layered SVG architectural sunset grading scene inside src/components/ArchitecturalSceneSvg.tsx (modernist hillside pavilion with cantilevered roof, travertine arched colonnade, foreground terrace railing, tall cypress trees, shimmering coastal lap pool with water ripple highlights, distant layered ocean horizon ridges, sun disc, and delicate film-grain pattern overlay). Both Before (RAW Log) and After (Graded) render identical SVG paths with distinct color-graded stops so the wipe reveals razor-sharp optical transformation with zero raster files or external URLs.

## Tone
Editorial gallery daylight, architectural serenity, warm sunset craft, crisp minimal precision.

---
— Prompt by VibeFather · https://vibefather.ai/t/mobile-dual-photo-before-after-card · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
