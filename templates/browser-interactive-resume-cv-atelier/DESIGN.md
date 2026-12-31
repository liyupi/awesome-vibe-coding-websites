---
name: "Swiss Editorial Resume Atelier"
rounded: "full"
colors:
  warm_archival_paper: "#F3EFE6"
  drafting_table_mat: "#E5DDD0"
  gallery_sheet_white: "#FFFFFF"
  elevated_card_ivory: "#FAF7F1"
  letterpress_ink: "#181614"
  graphite_muted: "#59524A"
  hairline_warm_stone: "#D4CBB9"
  swiss_vermilion: "#C83E2B"
  archival_cobalt: "#1F4B99"
  botanical_emerald: "#1D6B4B"
  ochre_warning: "#B4650E"
typography:
  studio_ui_swiss_grid_template: { family: "Inter", weights: [400, 500, 600, 700] }
  warm_editorial_executive_display_headings: { family: "Fraunces", weights: [500, 600, 700] }
  executive_serif_body_text: { family: "Newsreader", weights: [400, 500, 600] }
  modern_tech_display_headings: { family: "Space Grotesk", weights: [500, 600, 700] }
  ats_telemetry_sheet_dimensions_and_modern_tech_tags: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "Tight, disciplined 4px editorial grid: 56px sticky top command bar, 468px scrollable left workbench on 1440px desktop (with 16px internal gutters and 12px card padding), fluid right paper drafting stage with 32px stage padding and realistic millimeter-proportioned A4 (794x1123px) and US Letter (816x1056px) sheet containers."
radius: "Crisp editorial geometry: 2px on paper sheets and Swiss badges, 6px on buttons and inputs, 10px on editor accordion panels, 999px on ATS status pills and keyword chips."
---

# Swiss Editorial Resume Atelier — Design System

## Overview
[BRAND] is a zero-backend, browser-native Swiss-editorial resume authoring studio, live ATS readability coach, and pixel-accurate PDF print workbench. Opening directly into a tactile warm-paper split-screen workspace pre-populated with a polished profile for [CANDIDATE_NAME] ([CANDIDATE_ROLE], [CANDIDATE_CITY]), users edit structured content, drag-reorder resume sections, switch live among four distinct museum-grade typography templates (Swiss Grid, Modern Tech, Warm Editorial, Executive Serif), audit ATS keyword coverage and action-verb strength against an editable target role brief, toggle A4 versus US Letter sheets with overflow detection, back up or restore JSON files, and print razor-sharp PDFs via a clean zero-chrome print stylesheet.

- Audience: Product designers, software engineers, researchers, executives, and career-focused professionals who want museum-grade typographic resumes that still parse cleanly through automated hiring screeners, with full local privacy.
- Tone: Editorial, calm, disciplined, tactile, and craft-focused—combining Swiss International Typographic clarity with archival warm-paper warmth and zero marketing fluff.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Warm Archival Paper** `#F3EFE6` — Primary editor panel and top studio bar surface
- **Drafting Table Mat** `#E5DDD0` — Right preview stage backdrop framing the white paper sheet with a subtle 24px architectural dot-grid
- **Gallery Sheet White** `#FFFFFF` — Live resume paper canvas and clean print output surface
- **Elevated Card Ivory** `#FAF7F1` — Editor accordion cards, input fields, and ATS score modules
- **Letterpress Ink** `#181614` — Primary headings, active typography, and high-contrast body text
- **Graphite Muted** `#59524A` — Secondary labels, tenure metadata, helper copy, and subtle UI icons
- **Hairline Warm Stone** `#D4CBB9` — 1px editorial borders, Swiss grid dividers, and input outlines
- **Swiss Vermilion** `#C83E2B` — Signature editorial accent ([PRIMARY_ACCENT]): Print/Save PDF CTA, active template frame, and Swiss Grid rules
- **Archival Cobalt** `#1F4B99` — Second strong hero accent: live ATS score telemetry pill, radial gauge arc, interactive selection highlight, and Modern Tech accent
- **Botanical Emerald** `#1D6B4B` — Matched ATS keyword chips, strong-verb checkmarks, and optimal 1-page fit status
- **Ochre Warning** `#B4650E` — Weak-verb callout badges, missing keyword chips, and page-overflow indicator

## Typography
- **Studio UI & Swiss Grid template** — Inter (OFL), weights 400/500/600/700. Self-host the font files.
- **Warm Editorial & Executive display headings** — Fraunces (OFL), weights 500/600/700. Self-host the font files.
- **Executive Serif body text** — Newsreader (OFL), weights 400/500/600. Self-host the font files.
- **Modern Tech display headings** — Space Grotesk (OFL), weights 500/600/700. Self-host the font files.
- **ATS telemetry, sheet dimensions, and Modern Tech tags** — JetBrains Mono (OFL), weights 400/500. Self-host the font files.

## Layout
- Spacing system: Tight, disciplined 4px editorial grid: 56px sticky top command bar, 468px scrollable left workbench on 1440px desktop (with 16px internal gutters and 12px card padding), fluid right paper drafting stage with 32px stage padding and realistic millimeter-proportioned A4 (794x1123px) and US Letter (816x1056px) sheet containers.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: Pure typographic and architectural craft—no photographs or external image files. Visual richness comes from the live museum-grade paper sheet itself, four crisp architectural SVG template wireframes inside the layout gallery, a bespoke SVG radial ATS telemetry ring, subtle warm-paper drafting mat dot-grid with ultra-fine SVG noise grain, crisp Lucide line icons, and an optional geometric Swiss monogram square on the resume masthead.

## Shapes
- Border radius: Crisp editorial geometry: 2px on paper sheets and Swiss badges, 6px on buttons and inputs, 10px on editor accordion panels, 999px on ATS status pills and keyword chips. (token: `full`)

## Components
- Top Studio Command Bar (Fixed 56px tall full-width bar anchored to top on #F3EFE6 Warm Archival Paper with 1px bottom border in #D4CBB9. On desktop (1440px) all three clusters sit on a single balanced horizontal row without wrapping; on mobile (390px) the brand mark, compact ATS score pill, and 'PDF' button stay visible in the top bar while template switcher and JSON import/export tuck neatly inside the Design tab and top overflow menu.)
- Left Editor & ATS Coach Workbench (On desktop (>= 1024px), occupies a crisp 468px left pane with independent vertical scrolling, separated from the paper stage by a 1px #D4CBB9 vertical hairline divider. On tablet/mobile (< 1024px), toggles seamlessly between 'Editor' and 'Live Paper' views via a sticky bottom segmented switcher bar (>= 44px touch targets) with zero horizontal overflow.)
- Right Live Paper Stage & Four Museum-Grade Templates (Fluid right viewport pane (calc(100% - 468px) on 1440px desktop) centered horizontally with smooth scaling so the entire top-to-bottom A4 or US Letter paper sheet is immediately readable and well-framed at 1440x900 without awkward clipping. At 390x844 mobile inside the Preview tab, the paper sheet scales cleanly via CSS transform/zoom to fit 358px width with legible crisp typography and pinch-friendly zoom presets.)
- Pre-Loaded Fictional Sample Profiles & Zero-Date Data Model (All sample content, personas, job brief, weak-verb dictionary, and impact-verb suggestions live strictly inside src/content.ts; the UI renders all data reactively from React state synced to localStorage.)
- Clean Zero-Chrome Print-to-PDF Output & Studio Footer Strip (Left-panel bottom hairline strip (40px height, muted #59524A text) plus comprehensive @media print CSS rules in src/index.css matching the dynamically chosen A4 or US Letter @page size.)

## Do's and Don'ts
- Don't: No backend, API calls, login screens, cloud-sync popups, or external network requests of any kind—every feature runs 100% client-side with localStorage persistence and browser JSON/print export.
- Don't: ZERO hardcoded calendar years or calendar dates anywhere in the UI, sample resumes, education entries, certifications, placeholder inputs, or footer (never write 2020–2029, 2025, 2026, 2027, month names like Jan/Feb, or YYYY-MM-DD dates; always use timeless tenure/duration spans such as 'Current · 3 yrs 4 mos' and distinction labels).
- Don't: NEVER include real resume builder, HR tech, recruiting, or tech/employer brand names or logos anywhere in UI copy, sample personas, or code.
- Don't: Never load Google Fonts, CDN scripts, or external stock photos—bundle all @fontsource/* fonts and lucide-react icons locally.
- Don't: Never produce source maps in production build (build.sourcemap: false) and always configure Vite with base: './' so relative assets work under any hosted subpath.
- Don't: Never show an empty landing page or marketing hero above the studio—open immediately into the pre-populated, richly formatted interactive split-screen resume workbench on first paint.
- Don't: Never leave dead or decorative-only buttons: section drag-and-drop AND up/down buttons, template switching, accent swatches, paper A4/Letter toggle, ATS keyword click-to-add, weak-verb 1-click rewrites, JSON export/import, persona switching, reset, and Print/Save PDF must all genuinely work.
- Don't: Never use clip-path or opacity:0 intersection locks that hide content at load; all visible UI and paper content must render immediately and cleanly at both 1440x900 desktop and 390x844 mobile with zero horizontal overflow and zero console errors.
- Don't: Respect prefers-reduced-motion across all CSS and SVG transitions.
- Don't: Never mention VibeFather inside the site copy except the optional [CREDIT] footer attribution.

## Motion
- 180ms cubic-bezier(0.2, 0.8, 0.2, 1) tactile detent on template swatch switches, paper-size morph, and section drag reordering
- Smooth SVG stroke-dashoffset arc interpolation (320ms ease-out) on the live ATS radial gauge whenever a bullet is edited or a weak verb is swapped
- Subtle 1px cobalt focus pulse ring around the corresponding paper section for 900ms when clicked from the editor or vice versa
- All transitions degrade cleanly to instant crisp states under prefers-reduced-motion: reduce

## Imagery
Pure typographic and architectural craft—no photographs or external image files. Visual richness comes from the live museum-grade paper sheet itself, four crisp architectural SVG template wireframes inside the layout gallery, a bespoke SVG radial ATS telemetry ring, subtle warm-paper drafting mat dot-grid with ultra-fine SVG noise grain, crisp Lucide line icons, and an optional geometric Swiss monogram square on the resume masthead.

## Tone
Editorial, calm, disciplined, tactile, and craft-focused—combining Swiss International Typographic clarity with archival warm-paper warmth and zero marketing fluff.

---
— Prompt by VibeFather · https://vibefather.ai/t/swiss-editorial-resume-atelier · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
