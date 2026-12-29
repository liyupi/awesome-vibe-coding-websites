---
name: "Mobile Rating Review Bottom Sheet"
rounded: "full"
colors:
  warm_ivory_stage: "#F6F3EC"
  porcelain_sheet: "#FFFFFF"
  linen_hairline: "#E6DFD3"
  espresso_ink: "#1D1A16"
  warm_stone: "#6B6257"
  burnt_terracotta: "#D95D39"
  sunburst_amber: "#F59E0B"
  blush_apricot_tint: "#FFF2EB"
  crimson_recovery: "#DC2626"
  botanical_sage: "#2F855A"
typography:
  display_sheet_heading: { family: "Plus Jakarta Sans", weights: [600, 700] }
  body_chips_controls: { family: "DM Sans", weights: [400, 500, 600] }
  order_reference_code_snippet: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "Centered studio stage with 16px mobile / 24px desktop outer padding; bottom-sheet card max-width 404px (full width up to 404px on mobile with 0px overflow), internal padding 24px horizontal and 14px top / 24px bottom, 18px vertical rhythm between visual zones, and >= 44px minimum touch targets on every rating button and CTA."
radius: "28px bottom-sheet card corners, 9999px pills for contextual tags and corner chrome controls, 16px rounded textarea and primary CTA button, 20px rounded rating track container."
---

# Mobile Rating Review Bottom Sheet — Design System

## Overview
Build a standalone, zero-chrome Mobile Rating Review Bottom Sheet UI component centered on a warm ivory studio canvas (#F6F3EC). The component features a spring-animated morphing SVG face across 5 rating tiers with pointer-scrub and tap support, contextual multi-select feedback chips that change per rating tier, an optional note input with live character counter, an animated confetti thank-you state, synthesized Web Audio tactile feedback, and a compact floating Controls/Code corner pill marked with data-vf-stage-chrome.

- Audience: Mobile web engineers, product designers, and indie builders adding high-craft post-order or post-session feedback drawers to React apps.
- Tone: Warm, humanist, tactile, and unhurried—inviting quick feedback without corporate survey friction.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Warm Ivory Stage** `#F6F3EC` — Uniform full-viewport studio backdrop behind the standalone sheet.
- **Porcelain Sheet** `#FFFFFF` — Primary bottom-sheet card surface with subtle warm border.
- **Linen Hairline** `#E6DFD3` — 1px hairline borders, drag handle track, and unselected chip outlines.
- **Espresso Ink** `#1D1A16` — Primary headings, selected numerals, and high-contrast icons.
- **Warm Stone** `#6B6257` — Secondary labels, helper copy, and inactive slot text.
- **Burnt Terracotta** `#D95D39` — Primary submit CTA button, active focus rings, and selected compliment chip accent.
- **Sunburst Amber** `#F59E0B` — Hero morphing face highlight, active stars, and celebratory glow on high ratings.
- **Blush Apricot Tint** `#FFF2EB` — Selected feedback chip background fill and soft mood halo.
- **Crimson Recovery** `#DC2626` — Low-rating expression accent (tiers 1-2) for clear emotional shift.
- **Botanical Sage** `#2F855A` — Thank-you checkmark badge and verified confirmation tint.

## Typography
- **Display & Sheet Heading** — Plus Jakarta Sans (OFL), weights 600/700. Self-host the font files.
- **Body, Chips & Controls** — DM Sans (OFL), weights 400/500/600. Self-host the font files.
- **Order Reference & Code Snippet** — JetBrains Mono (OFL), weights 400/500. Self-host the font files.

## Layout
- Spacing system: Centered studio stage with 16px mobile / 24px desktop outer padding; bottom-sheet card max-width 404px (full width up to 404px on mobile with 0px overflow), internal padding 24px horizontal and 14px top / 24px bottom, 18px vertical rhythm between visual zones, and >= 44px minimum touch targets on every rating button and CTA.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% pure vector SVG and HTML5 Canvas craft—custom geometric morphing expression face, warm radial glow rings, crisp Lucide icons, and multi-shape confetti particles. Zero raster photos, zero stock imagery, and zero external requests.

## Shapes
- Border radius: 28px bottom-sheet card corners, 9999px pills for contextual tags and corner chrome controls, 16px rounded textarea and primary CTA button, 20px rounded rating track container. (token: `full`)

## Components
- Pure Zero-Chrome Studio Stage (min-h-screen w-full flex items-center justify-center p-4 sm:p-6 bg-[#F6F3EC] overflow-x-hidden.)
- Sheet Handle, Context Header & Morphing Expression Face (Vertical centered stack inside the 404px porcelain card (#FFFFFF, 1px solid #E6DFD3, 28px radius, soft layered warm shadow).)
- Interactive 5-Point Scrubbable Rating Track (5-column flex/grid rail with 6px gaps, active pill highlight sliding behind the chosen slot, and numeric score pill ('5 / 5').)
- Contextual Multi-Select Feedback Chips & Optional Note (Wrapped flex chip cloud (8px gap, 36px+ chip height) above a compact 2-row rounded-2xl textarea and 50px full-width primary CTA button.)
- Confetti Thank-You Confirmation State (Centered vertical stack matching the sheet card width, with an absolute pointer-events-none HTML5 Canvas overlay firing warm terracotta, amber, sage, and cream geometric confetti particles across the top half.)
- Corner Studio Chrome Pill & Drawers (data-vf-stage-chrome) (fixed bottom-4 right-4 z-40 flex items-center gap-1.5; popovers open cleanly above the pill and stay within viewport bounds on 390px mobile.)

## Do's and Don'ts
- Don't: Do not add any top page header, navbar, hero headline, descriptive paragraph, sidebar, or canvas footer outside the standalone bottom sheet component.
- Don't: Do not draw a fake smartphone bezel, status bar, notch, or commercial hardware silhouette around the sheet.
- Don't: Do not omit data-vf-stage-chrome on the fixed bottom-4 right-4 Controls/Code pill container and its open popover/modal overlays.
- Don't: Do not place the VibeFather [CREDIT] link on the open studio canvas; keep it exclusively inside the collapsible Controls drawer.
- Don't: Do not use any real brand names (such as Uber, DoorDash, Apple, iOS, WeChat, Alipay, or Airbnb) anywhere in UI copy, presets, or code snippets.
- Don't: Do not display any calendar dates, timestamps, or years anywhere in the frontend UI.
- Don't: Do not make external network requests, load CDN fonts/scripts, or fetch external audio files; synthesize all tactile sounds locally with the Web Audio API.
- Don't: Do not create horizontal overflow on 390px mobile viewports or leave source maps in dist/.
- Don't: Do not use clip-path or opacity-0 scroll triggers that hide the sheet on initial load; the component must render immediately visible in its active state.

## Motion
- Hero SVG face interpolates eyebrow tilt, eye aperture, cheek blush opacity, and mouth cubic Bezier control points using spring physics (stiffness 340, damping 24) across ratings 1 through 5.
- Five rating buttons support both tap selection and continuous horizontal pointer scrubbing with spring scale detents (scale 1.12 active, 0.94 press) and floating active indicator pill.
- Contextual tag chip grid cross-fades and cascades subtly (25ms stagger) when moving between low (1-2), mid (3), and high (4-5) rating tiers, with instant state fallback under prefers-reduced-motion.
- Vertical drag handle on the sheet supports elastic downward pull with spring snap-back or dismissal into a centered 'Open Rating Sheet' recovery pill.
- Submitting launches an inline HTML5 Canvas confetti burst clipped gracefully over the upper sheet while smoothly transitioning into the thank-you confirmation card.

## Imagery
100% pure vector SVG and HTML5 Canvas craft—custom geometric morphing expression face, warm radial glow rings, crisp Lucide icons, and multi-shape confetti particles. Zero raster photos, zero stock imagery, and zero external requests.

## Tone
Warm, humanist, tactile, and unhurried—inviting quick feedback without corporate survey friction.

---
— Prompt by VibeFather · https://vibefather.ai/t/mobile-rating-review-bottom-sheet · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
