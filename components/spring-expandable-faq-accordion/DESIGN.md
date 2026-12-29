---
name: "Spring Expandable FAQ Accordion"
rounded: "full"
colors:
  warm_archival_paper: "#F6F3EC"
  matte_ivory_folio: "#FCFBF8"
  soft_linen_wash: "#F7F3EA"
  warm_limestone_rule: "#E4DDD0"
  espresso_editorial_ink: "#1E1B18"
  muted_umber_ink: "#5E574E"
  burnt_sienna_accent: "#B84A27"
  terracotta_blush_tint: "#F3E4DC"
  archival_stone_index: "#8B8276"
  botanical_sage_confirm: "#2E6F56"
typography:
  card_title_expressive_editorial_numerals: { family: "Fraunces", weights: [400, 500, 600] }
  faq_questions_answer_prose_filter_input_controls_ui: { family: "Inter", weights: [400, 500, 600] }
  01_05_row_indices_open_count_telemetry_category_badges_tsx_code: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "Full-bleed 100dvh centered flexbox studio stage displaying ONE editorial FAQ card centered over abundant #F6F3EC warm paper whitespace. Desktop card width clamp(540px, 46vw, 660px) with 28px header padding, 20px horizontal / 18px vertical row padding, 12px inline filter-to-toggle toolbar gap, and >=44px touch targets on every accordion trigger, filter clear button, and bulk toggle. Mobile 390x844 spans calc(100vw - 24px) with 18px card padding, stacked filter + Expand All toolbar if needed, and 0px horizontal overflow. Outer bottom-right corner chrome pins strictly at 16px inset (bottom-4 right-4)."
radius: "20px matte ivory outer card shell with 1px warm limestone hairline and gentle warm ambient elevation shadow; 12px inline filter input and Expand All button; 6px category tags; 9999px active left accent bar caps, open-count pill, and bottom-right corner chrome capsule."
---

# Spring Expandable FAQ Accordion — Design System

## Overview
A Pure Studio Stage standalone UI component for [BRAND] centered on a uniform warm archival paper solid canvas (#F6F3EC) with zero permanent headers, navbars, hero marketing copy, sidebars, or footers. Presents ONE refined editorial SaaS FAQ accordion card containing 5 thoughtful, concrete product questions (with item 01 expanded on initial load), silky spring height interpolation (measured physics-driven or smooth spring-eased height expansion without content jump), crisp rotating geometric plus/minus hairline indicators, an animated terracotta active left accent rule on expanded rows, a compact inline keyword filter input with clear button, and a synchronized 'Expand All / Collapse All' toggle inside the card header, paired with subtle gesture-gated Web Audio paper-click feedback. Mute toggle, Controls popover (single vs multi expand mode, spring feel preset, reset), and copyable shadcn/Tailwind + React TypeScript Code drawer sit neatly inside ONE collapsed bottom-right floating corner capsule carrying data-vf-stage-chrome on its outer fixed wrapper.

- Audience: Product designers, SaaS founders, and frontend engineers adding a calm, high-conversion editorial FAQ accordion with tactile spring physics to pricing and landing pages.
- Tone: Warm archival paper, quiet Swiss-editorial typography, restrained literary craft, and tactile spring clarity.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Warm Archival Paper** `#F6F3EC` — Default uniform 100dvh pure solid studio stage canvas
- **Matte Ivory Folio** `#FCFBF8` — Centered editorial FAQ accordion card surface and corner chrome capsule
- **Soft Linen Wash** `#F7F3EA` — Subtle expanded row background tint, inline filter well, and toggle hover fill
- **Warm Limestone Rule** `#E4DDD0` — 1px outer card border, internal row hairlines, and filter input border
- **Espresso Editorial Ink** `#1E1B18` — Fraunces card heading, accordion question titles, and active controls (>14:1 contrast)
- **Muted Umber Ink** `#5E574E` — Expanded answer body prose, card subtitle, and secondary metadata (>6.2:1 contrast)
- **Burnt Sienna Accent** `#B84A27` — Active left accent rule, open plus/minus geometric indicator, focus ring, and matched query highlight
- **Terracotta Blush Tint** `#F3E4DC` — Soft highlight badge fill for category tags on expanded rows and matched term accents
- **Archival Stone Index** `#8B8276` — Monospace 01-05 row numbers, inactive glyph strokes, and search icon
- **Botanical Sage Confirm** `#2E6F56` — Copied TSX confirmation state and live audio-active indicator dot

## Typography
- **Card title & expressive editorial numerals** — Fraunces (OFL), weights 400/500/600. Self-host the font files.
- **FAQ questions, answer prose, filter input & Controls UI** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **01-05 row indices, open-count telemetry, category badges & TSX code** — JetBrains Mono (OFL), weights 400/500. Self-host the font files.

## Layout
- Spacing system: Full-bleed 100dvh centered flexbox studio stage displaying ONE editorial FAQ card centered over abundant #F6F3EC warm paper whitespace. Desktop card width clamp(540px, 46vw, 660px) with 28px header padding, 20px horizontal / 18px vertical row padding, 12px inline filter-to-toggle toolbar gap, and >=44px touch targets on every accordion trigger, filter clear button, and bulk toggle. Mobile 390x844 spans calc(100vw - 24px) with 18px card padding, stacked filter + Expand All toolbar if needed, and 0px horizontal overflow. Outer bottom-right corner chrome pins strictly at 16px inset (bottom-4 right-4).
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% pure code editorial typography, crisp geometric SVG plus/minus hairline glyph, warm archival CSS depth, and Lucide vector icons — zero raster images, external fonts, or remote network URLs.

## Shapes
- Border radius: 20px matte ivory outer card shell with 1px warm limestone hairline and gentle warm ambient elevation shadow; 12px inline filter input and Expand All button; 6px category tags; 9999px active left accent bar caps, open-count pill, and bottom-right corner chrome capsule. (token: `full`)

## Components
- Warm Archival Paper Studio Stage (min-h-[100dvh] w-full bg-[#F6F3EC] flex items-center justify-center p-3 sm:p-8 overflow-x-hidden relative.)
- Editorial Card Header, Inline Filter & Bulk Toggle (px-5 pt-6 pb-4 sm:px-7 sm:pt-7 sm:pb-5 border-b border-[#E4DDD0]; toolbar mt-4 flex flex-col sm:flex-row items-stretch sm:items-center gap-2.5.)
- 5-Item Spring Accordion List with Active Left Accent Rule (divide-y divide-[#E4DDD0]; each row relative pl-5 pr-5 sm:pl-7 sm:pr-7 transition-colors with left 3px vertical accent bar inset-y-3 left-0 rounded-r-full.)
- Corner Stage Chrome Pill, Controls & Copyable TSX Drawer (data-vf-stage-chrome) (Outer wrapper carries data-vf-stage-chrome with fixed bottom-4 right-4 z-30; Controls popover fixed bottom-[62px] right-4 w-[296px] max-w-[calc(100vw-24px)]; Code drawer fixed inset-y-0 right-0 w-full max-w-[540px] z-50.)

## Do's and Don'ts
- Don't: Do NOT omit the exact HTML attribute data-vf-stage-chrome on the outer fixed bottom-right floating corner chrome wrapper (pinned at fixed bottom-4 right-4).
- Don't: Do NOT render any permanent top navbar, marketing hero copy, sidebar, or page footer outside the centered FAQ accordion card.
- Don't: Do NOT paint viewport-wide radial gradients, textured noise edges, or dark vignettes touching the perimeter of the #F6F3EC warm archival paper stage; keep the outer viewport strictly uniform solid #F6F3EC.
- Don't: Do NOT render any 'VibeFather' or 'Template by VibeFather' credit text, badge, or link anywhere in the live UI — omit [CREDIT] rendering on this pure-stage standalone component.
- Don't: Do NOT display any calendar years (e.g. 2024, 2025, 2026) or absolute calendar dates anywhere in UI copy or FAQ answers.
- Don't: Do NOT use real SaaS brand names, third-party trademarks, or copied FAQ wording.
- Don't: Do NOT load external audio files, CDN fonts, or external network requests; synthesize paper-click micro-sounds purely via gesture-gated Web Audio API and bundle fonts locally with Vite base: './' and build.sourcemap: false.
- Don't: Do NOT allow clipped expanded prose, jerky height jumps, or horizontal overflow at 390x844 mobile or 1440x900 desktop.
- Don't: Do NOT import demo chrome inside SpringFaqAccordion.tsx or the exported Copy TSX snippet.

## Motion
- Spring height interpolation: requestAnimationFrame damped harmonic spring (default Silk k=240, d=26) smoothly expanding and collapsing each answer panel with synchronized opacity/translateY settle (8px to 0px) and zero clipped descendants.
- Rotating geometric plus/minus glyph: 260ms cubic-bezier(0.22, 1, 0.36, 1) 90deg vertical-bar rotation and scale contraction into a crisp minus stroke, tinting smoothly from #8B8276 to #B84A27.
- Active left accent rule: 240ms cubic-bezier(0.22, 1, 0.36, 1) scaleY(0 -> 1) reveal anchored at the row center alongside a 200ms soft linen row wash transition.
- Bulk Expand All / Collapse All cascade: staggered 35ms per-row spring cascade so all 5 rows unfold like archival pages rather than snapping mechanically.
- Reduced-motion compliance: under prefers-reduced-motion: reduce, spring height, accent rule, and plus/minus indicator switch immediately with clean opacity updates.

## Imagery
100% pure code editorial typography, crisp geometric SVG plus/minus hairline glyph, warm archival CSS depth, and Lucide vector icons — zero raster images, external fonts, or remote network URLs.

## Tone
Warm archival paper, quiet Swiss-editorial typography, restrained literary craft, and tactile spring clarity.

---
— Prompt by VibeFather · https://vibefather.ai/t/spring-expandable-faq-accordion · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
