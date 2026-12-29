---
name: "New Year Career Pivot Bento Portfolio"
rounded: "full"
colors:
  porcelain_daylight_canvas: "#F1F5FA"
  frosted_glass_tile: "#FFFFFF"
  obsidian_ink: "#0B1324"
  glacier_cobalt: "#1D4ED8"
  new_year_vermilion: "#E5482B"
  beacon_emerald: "#059669"
  warm_paper_linen: "#F6F1E7"
  obsidian_glass_canvas: "#070B14"
typography:
  editorial_display_serif: { family: "Fraunces", weights: [500, 600, 700] }
  frosted_ui_body_sans: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  telemetry_radar_mono: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Centered architectural container max-w-[1280px] with 20px-28px desktop outer padding, 16px mobile gutter, crisp 16px Bento grid gap on desktop (12px on 390px mobile), and generous 24px-28px internal tile padding so every tile breathes without crowding."
radius: "Sculptural nested concentric radii: 28px outer Bento tile radius, 18px inner preview frame and portrait radius, 12px input and nested chip radius, and 9999px pill controls for skin switchers and availability badges."
---

# New Year Career Pivot Bento Portfolio — Design System

## Overview
A sculptural New Year career-pivot personal brand Bento portfolio and dual-mode printable resume flagship for [BRAND] ([CURRENT_ROLE], [CITY_TIMEZONE]). Set by default in a luminous Porcelain Daylight frosted-glass aesthetic with Glacier Cobalt and New Year Vermilion accents, the page opens above the fold into an asymmetric 12-column Bento grid featuring an editorial portrait identity tile with the manifesto '[PIVOT_HEADLINE]', a live Q1 availability status beacon with clickable engagement slots, an interactive 6-axis SVG skill-radar comparing baseline versus pivot capabilities, career impact KPI tiles with SVG sparklines, four filterable signature work cards with custom interactive SVG UI previews and a slide-over case-study drawer, an expandable evergreen career arc across fictional companies (Helios AI, Veloce Cloud, Northbridge FinTech, Lumen Grid), peer endorsements, a 3-skin live theme switcher (Porcelain Daylight / Warm Paper / Obsidian Glass), a localStorage-backed Q1 consultation booking drawer, and a crisp ATS-ready @media print resume sheet—all driven from one single src/content.ts file.

- Audience: Hiring VPs, founding teams, design and engineering directors, executive recruiters, and advisory clients evaluating a senior product architect making a deliberate New Year career pivot.
- Tone: Architectural, luminous, self-assured, concise, and deeply crafted—like a bespoke industrial design monograph rendered in frosted glass.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Porcelain Daylight Canvas** `#F1F5FA` — Default Porcelain Daylight background canvas layered with subtle radial sky-cobalt and warm dawn ambient light fields.
- **Frosted Glass Tile** `#FFFFFF` — Translucent glass tile surface (rendered at 78% opacity with 18px backdrop blur and crisp 1px specular rim) across the 12-column Bento grid.
- **Obsidian Ink** `#0B1324` — Primary editorial display headline and high-contrast body text color on light skins (exceeds WCAG AAA).
- **Glacier Cobalt** `#1D4ED8` — Primary signature accent used across the hero pivot highlight, interactive SVG radar polygon fill/stroke, primary CTA, and active filter pills.
- **New Year Vermilion** `#E5482B` — Secondary celebratory stamp accent used for the New Year Edition seal, skill-delta growth badges, and signature work callout accents.
- **Beacon Emerald** `#059669` — Live Q1 availability status beacon pulse, positive outcome metrics, and confirmed slot indicators.
- **Warm Paper Linen** `#F6F1E7` — Canvas surface for the Warm Paper skin paired with archival cotton cards (#FFFDF8), deep walnut ink (#1E1915), and cinnabar terracotta (#C84B31).
- **Obsidian Glass Canvas** `#070B14` — Canvas surface for the Obsidian Glass skin paired with smoked glass tiles (#11192A at 74% opacity), alabaster text (#F4F7FB), electric sky (#38BDF8), and coral spark (#FB7185).

## Typography
- **Editorial Display Serif** — Fraunces (OFL), weights 500/600/700. Self-host the font files.
- **Frosted UI & Body Sans** — Plus Jakarta Sans (OFL), weights 400/500/600/700. Self-host the font files.
- **Telemetry & Radar Mono** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Centered architectural container max-w-[1280px] with 20px-28px desktop outer padding, 16px mobile gutter, crisp 16px Bento grid gap on desktop (12px on 390px mobile), and generous 24px-28px internal tile padding so every tile breathes without crowding.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: One cohesive sunlit studio editorial portrait of the fictional persona (public/images/portrait-alex.webp, downloaded locally from VibeFather assets) anchors the hero identity Bento tile. All four signature work previews, the interactive 6-axis skill radar, career telemetry sparklines, and geometric personal monogram are precision-crafted inline SVGs and interactive UI components that adapt dynamically to all three theme skins.

## Shapes
- Border radius: Sculptural nested concentric radii: 28px outer Bento tile radius, 18px inner preview frame and portrait radius, 12px input and nested chip radius, and 9999px pill controls for skin switchers and availability badges. (token: `full`)

## Components
- Sticky Frosted Glass Command Bar (Sticky top-3 z-40 floating frosted-glass capsule bar (max-w-[1280px] mx-auto, backdrop-blur-xl, 1px hairline border, subtle glass shadow). On 390px mobile, collapses nav anchor links gracefully while keeping Brand, compact 3-dot Skin Switcher, Print icon button, and Book CTA cleanly within one row with zero horizontal overflow.)
- Above-the-Fold Sculptural Bento Hero Grid (CSS Grid grid-cols-1 lg:grid-cols-12 gap-4 on desktop with explicit bento spans (7+5 top geometry transitioning seamlessly with zero awkward voids) and clean single-column stacked card flow on 390px mobile.)
- Signature Works Interactive Bento Showcase (12-column asymmetric Bento grid (lg:col-span-7 / lg:col-span-5 alternating rows) when viewing All Works, collapsing neatly into balanced 2-column grid when filtered, and single-column stack on 390px mobile. Each preview stage maintains clean 16:9 or 4:3 aspect proportions with zero clipping.)
- Career Pivot Arc, Endorsements & Single-File Swap Row (lg:col-span-8 + lg:col-span-4 Bento pair with matching vertical rhythm and crisp 1px glass dividers.)
- Slide-Over Case Study Preview Drawer & Q1 Consultation Booking Drawer (Fixed right-aligned 560px frosted-glass drawer on desktop (full-width bottom sheet max-h-[92vh] on 390px mobile) with independent internal scroll and sticky drawer header.)
- Dual-Mode ATS Resume Sheet & Footer (Screen footer uses compact flex-wrap alignment with 1px hairline top border. In @media print, all .no-print UI is display:none and the resume sheet prints at 100% width with 14mm margins, pure black ink (#111111) on crisp white paper (#FFFFFF), clean horizontal rules, and zero orphaned headings.)

## Do's and Don'ts
- Don't: Never write any hardcoded calendar year or specific calendar date anywhere in UI copy, work history, radar labels, resume print sheet, or code comments (no 2024, 2025, 2026, 2027, 2028, Jan 1, Dec 31); strictly use evergreen labels such as 'New Year Edition', 'Q1 Availability', 'Current Chapter', and tenure durations ('3.5 yrs').
- Don't: Never mention or display real commercial tech brands, logos, or trademarks (no Apple, Google, Meta, Stripe, Linear, Notion, Figma, Vercel, GitHub, LinkedIn, or X); use only the fictional organizations specified in src/content.ts.
- Don't: Never build a backend, API route, external form submission endpoint, analytics beacon, or external CDN link; keep every asset, font, and script bundled locally inside dist/ with Vite base: './' and sourcemap: false.
- Don't: Never hide visible sections behind opacity: 0 or clip-path reveal traps waiting for IntersectionObserver; every Bento tile and chart must render immediately visible on first paint and respect prefers-reduced-motion.
- Don't: Never leave dead placeholder buttons, empty states, or horizontal scrollbars at 1440x900 desktop or 390x844 mobile; every skin button, skill-radar node, work filter, case-study preview tab, booking slot, copy-email trigger, and print sheet action must genuinely function.
- Don't: Never mention VibeFather inside the portfolio copy or default variables except the optional [CREDIT] footer link.

## Motion
- All content renders visible immediately on load (opacity: 1, no hidden clip-path masks); subtle 220ms spring hover lift (-2px translateY) and specular top-border luminosity shift on interactive Bento tiles.
- Smooth 280ms CSS transition across custom properties when switching between Porcelain Daylight, Warm Paper, and Obsidian Glass skins.
- Fluid 360ms cubic-bezier(0.22, 1, 0.36, 1) polygon interpolation on the 6-axis SVG skill-radar chart when toggling between Compare Pivot Delta, Pivot Focus, and Core Foundation modes, plus reactive vertex highlight rings on hover/focus.
- Gentle 2.4s radial pulse ring around the Beacon Emerald Q1 availability dot (halted cleanly under prefers-reduced-motion).
- Slide-over case-study preview drawer and Q1 consultation booking drawer enter in 260ms with backdrop blur fade and Esc/backdrop dismissal.

## Imagery
One cohesive sunlit studio editorial portrait of the fictional persona (public/images/portrait-alex.webp, downloaded locally from VibeFather assets) anchors the hero identity Bento tile. All four signature work previews, the interactive 6-axis skill radar, career telemetry sparklines, and geometric personal monogram are precision-crafted inline SVGs and interactive UI components that adapt dynamically to all three theme skins.

## Tone
Architectural, luminous, self-assured, concise, and deeply crafted—like a bespoke industrial design monograph rendered in frosted glass.

---
— Prompt by VibeFather · https://vibefather.ai/t/new-year-career-pivot-bento-portfolio · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
