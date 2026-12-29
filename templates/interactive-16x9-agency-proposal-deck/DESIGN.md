---
name: "Interactive 16x9 Agency Proposal Deck"
rounded: "none"
colors:
  gallery_paper: "#F7F6F2"
  architectural_plaster: "#ECE9E1"
  runway_noir: "#0C0D0F"
  obsidian_surface: "#16181D"
  stark_hairline_light: "#D2CEC4"
  stark_hairline_dark: "#282B33"
  international_vermilion: "#E53B24"
  klein_cobalt: "#1B4DFF"
  jet_ink: "#0E0F12"
  muted_graphite: "#555861"
typography:
  editorial_display_serif_pull_quotes: { family: "Cormorant Garamond", weights: [500, 600, 700] }
  swiss_grid_body_ui_controls: { family: "Instrument Sans", weights: [400, 500, 600, 700] }
  slide_folios_week_codes_financials: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Centered 16:9 presentation viewport on desktop (max-width 1344px inside 1440x900 viewport with subtle dark letterbox border and docked 48px bottom HUD control bar); razor-sharp 1px Swiss structural grid dividers inside every slide with generous 40px–56px outer slide margins on desktop; adapts cleanly on mobile (390x844) to a scrollable editorial slide card layout with zero horizontal overflow."
radius: "Pure architectural sharpness: 0px–2px crisp editorial corners across slides, grid cells, buttons, and scope cards; circular indicators used solely for minimal folio index dots and timeline nodes."
---

# Interactive 16x9 Agency Proposal Deck — Design System

## Overview
A 12-slide 16:9 interactive high-ticket design and engineering studio client proposal deck for [BRAND] pitched to [CLIENT_NAME]. Combines stark Swiss editorial grid discipline and runway lookbook visual drama (alternating crisp gallery paper and deep noir slides with International Vermilion and Klein Cobalt focal plates) with full presentation controls (keyboard, swipe, G overview grid, N speaker notes + live timer, F fullscreen, clean 1-slide-per-page @media print PDF export), a live interactive Scope & Retainer Tier Configurator slide that dynamically recalculates deliverables and total investment, an interactive aesthetic direction switcher, a clickable 12-week sprint timeline, a scenario ROI payback model, and a one-click proposal sign-off drawer.

- Audience: Founder-led design agencies, digital product studios, brand directors, and technical consultancies presenting six-figure digital transformation proposals to executive stakeholders.
- Tone: Editorial, assured, architectural, restrained; reads like a curated design monograph combined with an executive commercial brief.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Gallery Paper** `#F7F6F2` — Primary light editorial slide background
- **Architectural Plaster** `#ECE9E1` — Secondary tinted grid cells, recessed metric panels, and print cards
- **Runway Noir** `#0C0D0F` — Full-bleed dark lookbook contrast slides (Slides 03, 07, 12) and deck letterbox surround
- **Obsidian Surface** `#16181D` — Elevated panel surface on dark runway slides and speaker notes drawer
- **Stark Hairline Light** `#D2CEC4` — 1px Swiss structural grid lines on light slides
- **Stark Hairline Dark** `#282B33` — 1px Swiss structural grid lines on dark noir slides
- **International Vermilion** `#E53B24` — Primary editorial signature accent on cover plate, key metric indices, and active controls
- **Klein Cobalt** `#1B4DFF` — Secondary bold editorial accent on Slide 01 geometric plate, ROI projection lines, and active scope indicators
- **Jet Ink** `#0E0F12` — Primary editorial serif and body ink on light slides
- **Muted Graphite** `#555861` — Supporting captions and secondary metadata (WCAG AA on Gallery Paper)

## Typography
- **Editorial Display Serif & Pull Quotes** — Cormorant Garamond (OFL), weights 500/600/700. Self-host the font files.
- **Swiss Grid Body & UI Controls** — Instrument Sans (OFL), weights 400/500/600/700. Self-host the font files.
- **Slide Folios, Week Codes & Financials** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Centered 16:9 presentation viewport on desktop (max-width 1344px inside 1440x900 viewport with subtle dark letterbox border and docked 48px bottom HUD control bar); razor-sharp 1px Swiss structural grid dividers inside every slide with generous 40px–56px outer slide margins on desktop; adapts cleanly on mobile (390x844) to a scrollable editorial slide card layout with zero horizontal overflow.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% original code-drawn editorial graphics: kinetic Bauhaus architectural SVG/Canvas cover monograph plate, interactive brand-maturity radar SVG, live visual direction specimen plates, interactive 12-week Gantt timeline SVG, clean geometric editorial portrait emblems for the 4-person studio pod, sparkline performance graphs, and SVG ROI payback curves. Zero external image requests or stock photography.

## Shapes
- Border radius: Pure architectural sharpness: 0px–2px crisp editorial corners across slides, grid cells, buttons, and scope cards; circular indicators used solely for minimal folio index dots and timeline nodes. (token: `none`)

## Components
- Presentation Shell, Keyboard Engine & Print-to-PDF Chrome (Full-viewport dark matte surround (#0C0D0F) centering the crisp 16:9 aspect-ratio presentation stage at 1440x900 desktop so the entire slide and bottom 48px HUD fit comfortably without vertical clipping; on mobile (< 768px), adapts to a comfortable full-width editorial card stage above a compact sticky bottom navigation bar with >= 44px touch targets and zero horizontal overflow.)
- Slide 01 — Cover Monograph & Kinetic Architectural Plate (12-column stark hairline split spanning the full 16:9 slide frame with 1px #D2CEC4 interior rules and zero clutter.)
- Slide 02 — Executive Brief & Interactive Gap Diagnosis (12-column editorial spread (6 cols numbered findings divided by 1px hairlines, 6 cols interactive SVG radar diagram + clickable metric axis chips).)
- Slide 03 — Strategic Thesis & Three Runway Pillars (Full-bleed dark editorial spread: upper title rail above a 3-column 1px #282B33 bordered grid.)
- Slide 04 — Interactive Visual Direction Lookbook Switcher (12-column split (5 cols direction switcher + art-direction rationale, 7 cols live morphing visual lookbook specimen canvas).)
- Slide 05 — Clickable Four-Domain Deliverable Blueprint (12-column hairline split (5 cols selectable domain index rows, 7 cols structured deliverable specification sheet + SVG architecture schematic).)

## Do's and Don'ts
- Don't: Never mention real design agencies, real client corporations, or trademarked commercial design tool names anywhere in copy, slides, or code; strictly use fictional [BRAND], [CLIENT_NAME], and fictional case clients.
- Don't: Never display calendar dates, years, copyright years, or dated contract expirations anywhere in the UI; express all schedules strictly in relative sprint weeks (Week 01–Week 12) and phases (Phase I–Phase IV).
- Don't: Never pack slides with dense walls of prose; keep every slide scannable, editorial, and comfortably proportioned inside a 16:9 presentation viewport.
- Don't: Never make external network requests: no Google Fonts, no external CDN scripts, no stock photo URLs, and no backend API submissions.
- Don't: Never mention VibeFather (except optional [CREDIT]) or any third-party template marketplace or competitor anywhere in copy, comments, or metadata.
- Don't: Never generate source maps (build.sourcemap: false) or ship files outside dist/.
- Don't: Never omit the @media print 1-slide-per-page landscape stylesheet or keyboard shortcuts (Left/Right/Space/Home/End/G/N/F), and never allow horizontal scroll overflow on 1440x900 desktop or 390x844 mobile.

## Motion
- Crisp 260ms horizontal editorial wipe and crossfade transition between slides with subtle vertical typography settle; honors prefers-reduced-motion with instant crisp swaps.
- Slide 01 hosts a restrained kinetic HTML5 Canvas / SVG Bauhaus architectural plate where fine Vermilion (#E53B24) and Klein Cobalt (#1B4DFF) geometric meridian lines drift smoothly.
- Slide 08 Scope Configurator animates tabular total investment, payment milestone bars, and active deliverable badges instantaneously on tier or add-on toggle.
- Keyboard navigation (ArrowLeft, ArrowRight, Space, Home, End), touch swipe, G thumbnail grid overlay, N speaker notes drawer with live timer, and F fullscreen respond with zero lag.

## Imagery
100% original code-drawn editorial graphics: kinetic Bauhaus architectural SVG/Canvas cover monograph plate, interactive brand-maturity radar SVG, live visual direction specimen plates, interactive 12-week Gantt timeline SVG, clean geometric editorial portrait emblems for the 4-person studio pod, sparkline performance graphs, and SVG ROI payback curves. Zero external image requests or stock photography.

## Tone
Editorial, assured, architectural, restrained; reads like a curated design monograph combined with an executive commercial brief.

---
— Prompt by VibeFather · https://vibefather.ai/t/interactive-16x9-agency-proposal-deck · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
