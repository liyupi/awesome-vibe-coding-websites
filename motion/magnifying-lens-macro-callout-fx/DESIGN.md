---
name: "Magnifying Lens Macro Callout FX"
rounded: "full"
colors:
  archival_filing_cotton: "#F5F1E8"
  ledger_hairline_rule: "#D5CCBC"
  carbon_ink_primary: "#14171A"
  optical_sapphire_rim: "#0284C7"
  signal_vermilion_accent: "#C2410C"
  anodized_bezel_slate: "#1E242B"
  dark_terminal_ground: "#0A0E16"
  terminal_grid_slate: "#1E293B"
  luminous_cyan_telemetry: "#38BDF8"
typography:
  archival_filing_masthead_section_headers_and_refined_document_titles: { family: "Newsreader", weights: [400, 600, 700] }
  callout_insight_copy_floating_studio_pill_controls_customization_drawer_and_modal_tabs: { family: "Inter", weights: [400, 500, 600] }
  tabular_ledger_figures_magnified_target_metric_vernier_bezel_degrees_timecode_and_code_snippets: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Full-viewport 100vw x 100vh zero-margin optical stage; archival filing page centered with generous editorial desk margin; callout card clears the loupe rim by 64px via an angled elbow leader line; bottom floating chrome dock inset 16px from the bottom edge."
radius: "Pure circular optical loupe geometry (50% radius) with precision 2px chamfered callout badge and 9999px capsule pills + 14px frosted inspector drawer in the floating bottom chrome."
---

# Magnifying Lens Macro Callout FX — Design System

## Overview
A pure-stage 60fps optical magnifying glass zoom and technical callout motion studio for [BRAND]. A circular glass-refraction loupe glides smoothly over a crisp procedural document titled [DOC_TITLE], locks onto [TARGET_FIGURE] with authentic 2x offscreen optical magnification, chromatic rim dispersion, and specular highlights, and extends an animated technical leader line revealing [CALLOUT_TITLE] and [ANNOTATION_COPY] — complete with Archival Paper and Dark Terminal themes, transparent alpha compositing, synthesized Web Audio optical aperture clicks, real 60fps WebM & 2x PNG export, and copyable Web / HyperFrames / Remotion code.

- Audience: Financial video essayists, investigative journalists, tech teardown creators, and motion designers looking for clean macro document callouts locally in the browser.
- Tone: Precision optical instrument craft, quiet editorial minimalism, razor-sharp tabular typography, and authoritative analytical clarity.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Archival Filing Cotton** `#F5F1E8` — Primary warm cotton filing paper ground in Archival Paper theme
- **Ledger Hairline Rule** `#D5CCBC` — Precision horizontal table rules, margin ticks, and document grid borders in Archival Paper theme
- **Carbon Ink Primary** `#14171A` — Crisp serif filing titles, tabular financial figures, reticle marks, and callout headlines
- **Optical Sapphire Rim** `#0284C7` — Anti-reflective lens coating tint, chromatic rim refraction cyan channel, and technical leader line
- **Signal Vermilion Accent** `#C2410C` — Target row lock highlight pill, chromatic warm fringe channel, and focal status indicator
- **Anodized Bezel Slate** `#1E242B` — Milled metallic loupe housing ring and high-contrast editorial callout card surface
- **Dark Terminal Ground** `#0A0E16` — Primary deep slate background in Dark Terminal Specification theme
- **Terminal Grid Slate** `#1E293B` — Technical schematic dividers, coordinate rulers, and subtle ledger rules in Dark Terminal theme
- **Luminous Cyan Telemetry** `#38BDF8` — High-contrast magnified metric highlight, active reticle ticks, and leader vector in Dark Terminal theme

## Typography
- **Archival filing masthead, section headers, and refined document titles** — Newsreader (OFL), weights 400/600/700. Self-host the font files.
- **Callout insight copy, floating studio pill controls, customization drawer, and modal tabs** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **Tabular ledger figures, magnified target metric, vernier bezel degrees, timecode, and code snippets** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Full-viewport 100vw x 100vh zero-margin optical stage; archival filing page centered with generous editorial desk margin; callout card clears the loupe rim by 64px via an angled elbow leader line; bottom floating chrome dock inset 16px from the bottom edge.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% original procedural Canvas 2D document typography and optical glass rendering: 2x high-DPI offscreen ledger/specification sheet with hairline tables, micro bar sparklines, and serial stamps; real circular optical sampling with outer-zone radial barrel magnification rings, subtle RGB chromatic rim dispersion, tinted anti-reflective glass coating, dual curved white specular reflection crescents, precision vernier bezel ticks, and directional drop shadow. Zero external images or scans.

## Shapes
- Border radius: Pure circular optical loupe geometry (50% radius) with precision 2px chamfered callout badge and 9999px capsule pills + 14px frosted inspector drawer in the floating bottom chrome. (token: `full`)

## Components
- Full-Viewport 60fps Optical Loupe Stage (Fixed 100vw x 100vh stage with crisp devicePixelRatio scaling (capped at 2x). Responsive composition adapts smoothly between 1440x900 desktop (leader line and callout card extending neatly to the right of the loupe) and 390x844 mobile (loupe slightly compact and leader line extending cleanly below the loupe inside safe margins with zero clipping or overflow).)
- Floating Bottom Stage Chrome & Transport Pill (Compact floating frosted capsule bar centered or anchored bottom-right with 40px+ accessible touch targets, wrapping cleanly into two neat rows on 390px mobile without horizontal overflow.)
- Collapsible Live Customization Drawer (Compact 340px floating frosted panel positioned directly above the right edge of the bottom dock (full-width bottom sheet on mobile < 640px) with scrollable body so the live optical stage stays unobstructed.)
- Collapsible Web / HyperFrames / Remotion Code Drawer (560px floating dark-code drawer anchored above the bottom dock (responsive sheet on mobile) formatted in JetBrains Mono with tab bar and copy confirmation badge.)

## Do's and Don'ts
- Don't: Do not load external scans, company PDFs, stock photos, CDN fonts, CDN scripts, or external audio files; keep zero runtime network requests.
- Don't: Do not reference real public companies, real regulatory filings, real video platforms, documentary channels, optics brands, or editing software names anywhere in copy, titles, or code.
- Don't: Do not display any calendar dates, fiscal years, timestamps, or copyright years anywhere on the rendered document sheet, callout card, or UI.
- Don't: Do not surround the full-viewport optical stage with permanent sidebars, top marketing navbars, pricing blocks, hero prose, or footers.
- Don't: Do not omit data-vf-stage-chrome='true' on the outer container wrapping all floating controls, transport pills, customization drawer, and code drawer.
- Don't: Do not start Web Audio foley before a user click gesture; keep audio muted by default with a clear toggle.
- Don't: Do not ship source maps or root-relative asset paths; keep Vite base set to './' and build.sourcemap set to false.
- Don't: Do not mock PNG or WebM exports; implement genuine 2x high-DPI Canvas toBlob downloads and real 60fps captureStream MediaRecorder loop exports honoring Solid vs Transparent Alpha mode.

## Motion
- Deterministic 8.0-second seamless loop driven purely by elapsed time t in renderLoupeFrame(t): between t=0.0s and t=1.80s the glass loupe glides smoothly along an S-curve inspection path over the upper rows of [DOC_TITLE], magnifying real underlying ledger lines dynamically.
- Between t=1.80s and t=2.45s the loupe decelerates with crisp spring damping onto [TARGET_FIGURE], smoothly stepping optical magnification from 1.65x to the configured target zoom (default 2.25x) while softly vignetting the surrounding document by 18%.
- Between t=2.45s and t=3.40s precision reticle crosshairs snap around the target line and an animated 45-degree technical elbow leader line draws outward from the bezel rim, unveiling the editorial callout card ([TARGET_FIGURE], [CALLOUT_TITLE], [ANNOTATION_COPY]) with staggered mechanical wipe.
- Between t=3.40s and t=6.80s the locked macro composition holds steady with a subtle drifting specular highlight crescent across the curved glass dome and micro-pulsing target anchor dot.
- Between t=6.80s and t=8.00s the callout badge folds away cleanly, the leader line retracts, and the loupe glides back to its initial scan coordinate for a seamless loop.

## Imagery
100% original procedural Canvas 2D document typography and optical glass rendering: 2x high-DPI offscreen ledger/specification sheet with hairline tables, micro bar sparklines, and serial stamps; real circular optical sampling with outer-zone radial barrel magnification rings, subtle RGB chromatic rim dispersion, tinted anti-reflective glass coating, dual curved white specular reflection crescents, precision vernier bezel ticks, and directional drop shadow. Zero external images or scans.

## Tone
Precision optical instrument craft, quiet editorial minimalism, razor-sharp tabular typography, and authoritative analytical clarity.

---
— Prompt by VibeFather · https://vibefather.ai/t/magnifying-lens-macro-callout-fx · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
