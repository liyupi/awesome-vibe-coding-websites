---
name: "Interactive Step Timeline Card"
rounded: "full"
colors:
  warm_archival_paper: "#F6F3EC"
  cotton_ledger_ivory: "#FCFBF7"
  pressed_vellum_tray: "#F2EDE3"
  archival_hairline: "#DFD7C8"
  carbon_letterpress_ink: "#1F1B18"
  warm_umber_secondary: "#685D53"
  terracotta_kiln_accent: "#B8533A"
  terracotta_blush_well: "#FBF0EC"
  archival_sage_verified: "#356854"
  warm_stone_muted: "#9C9184"
typography:
  dossier_heading_completion_seal_title: { family: "Cormorant Garamond", weights: [500, 600, 700] }
  milestone_stage_names_workshop_notes_buttons_controls_ui: { family: "Inter", weights: [400, 500, 600] }
  order_code_progress_fraction_3_5_batch_telemetry_chips_tsx_code: { family: "IBM Plex Mono", weights: [400, 500, 600] }
spacing: "Full-bleed 100dvh centered flexbox studio stage presenting ONE finely ruled editorial step timeline card over generous #F6F3EC warm archival paper whitespace. Desktop card width clamp(460px, 42vw, 556px) with 26px archival padding, crisp top dossier header with progress fraction badge (`3 / 5`), vertical 5-stage spine with generous 14px row rhythm and smooth expandable detail drawer, and crisp footer action bar (`Advance Stage` button + compact Reset control). Mobile 390x844 spans calc(100vw - 24px) with comfortable >=44px clickable stage rows, clean wrapping telemetry chips, and 0px horizontal overflow. Outer bottom-right corner chrome pins strictly at 16px inset (bottom-4 right-4)."
radius: "20px archival ledger card with 1px `#DFD7C8` deckle hairline and subtle warm gallery shadow; 12px expanded workshop telemetry tray and Advance Stage primary button; 9999px circular stage check medallions, inspector telemetry pills, progress fraction badge, and bottom-right corner chrome capsule."
---

# Interactive Step Timeline Card — Design System

## Overview
A Pure Studio Stage standalone UI component for [BRAND] centered on a uniform pure warm archival paper solid canvas (#F6F3EC) with zero permanent headers, navbars, hero marketing copy, sidebars, or footers. Presents ONE heirloom editorial craft-order milestone tracker card titled '[DOSSIER_TITLE]' ('[BRAND] · [ORDER_CODE]') resting on archival cotton ivory (`#FCFBF7`) with 5 interactive vertical stages ('Specification', 'Material Cut', 'Kiln Firing', 'Quality Check', 'Dispatched') joined by a continuously animated vertical ink progress spine (`#1F1B18` & warm terracotta `#B8533A`). Opens by default at Stage 3 ('Kiln Firing' active and expanded; Stages 1–2 stamped completed; Stages 4–5 queued) so every visual state is immediately recognizable. Clicking any milestone smoothly expands/collapses its archival craft notes and monospace inspector telemetry chips (zero calendar years — use relative durations, batch numbers, and kiln temperatures!). Includes an interactive '[ADVANCE_LABEL]' primary demo button at the bottom of the card that animates the ink spine downward, stamps a tactile spring-animated check seal onto the newly completed node, expands the next stage, and plays a crisp gesture-gated Web Audio mechanical detent tick (transforming into a 'Replay Cycle' control once all 5 stages are dispatched). Mute toggle, Controls popover (Jump to Stage 1–5, Expand All Notes toggle, Reset to Stage 3), and copyable shadcn/Tailwind + React TypeScript Code drawer sit neatly inside ONE collapsed bottom-right floating corner capsule carrying data-vf-stage-chrome on its outer fixed wrapper.

- Audience: Bespoke e-commerce studios, design-forward SaaS teams, luxury order-tracking experiences, and frontend engineers building editorial interactive timelines in React and Tailwind CSS.
- Tone: Warm archival paper editorialism, precise letterpress hairline typography, terracotta wax-ink accents, and crisp mechanical restraint.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Warm Archival Paper** `#F6F3EC` — Default uniform 100dvh pure solid studio stage canvas
- **Cotton Ledger Ivory** `#FCFBF7` — Centered editorial step timeline card and corner chrome capsule
- **Pressed Vellum Tray** `#F2EDE3` — Expanded milestone detail notes tray and monospace telemetry chip fill
- **Archival Hairline** `#DFD7C8` — 1px ledger card border, horizontal dividers, and inactive vertical spine track
- **Carbon Letterpress Ink** `#1F1B18` — Editorial serif heading, completed check medallions, animated progress spine, and primary copy (>15:1 contrast)
- **Warm Umber Secondary** `#685D53` — Expanded workshop notes, upcoming stage labels, and elapsed telemetry (>5.6:1 contrast)
- **Terracotta Kiln Accent** `#B8533A` — Active stage pulsing ink ring, active stage badge, and primary Advance Stage hover highlight
- **Terracotta Blush Well** `#FBF0EC` — Soft highlight tint behind the currently active milestone badge
- **Archival Sage Verified** `#356854` — Final all-stages-dispatched verification badge and QC pass indicator
- **Warm Stone Muted** `#9C9184` — Upcoming queued stage step numbers and secondary divider glyphs

## Typography
- **Dossier heading & completion seal title** — Cormorant Garamond (OFL), weights 500/600/700. Self-host the font files.
- **Milestone stage names, workshop notes, buttons & Controls UI** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **Order code, progress fraction (3 / 5), batch telemetry chips & TSX code** — IBM Plex Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Full-bleed 100dvh centered flexbox studio stage presenting ONE finely ruled editorial step timeline card over generous #F6F3EC warm archival paper whitespace. Desktop card width clamp(460px, 42vw, 556px) with 26px archival padding, crisp top dossier header with progress fraction badge (`3 / 5`), vertical 5-stage spine with generous 14px row rhythm and smooth expandable detail drawer, and crisp footer action bar (`Advance Stage` button + compact Reset control). Mobile 390x844 spans calc(100vw - 24px) with comfortable >=44px clickable stage rows, clean wrapping telemetry chips, and 0px horizontal overflow. Outer bottom-right corner chrome pins strictly at 16px inset (bottom-4 right-4).
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% pure code archival editorial rules, animated ink progress connectors, stamped check SVG medallions, and Lucide vector icons — zero external images, audio files, or CDN links.

## Shapes
- Border radius: 20px archival ledger card with 1px `#DFD7C8` deckle hairline and subtle warm gallery shadow; 12px expanded workshop telemetry tray and Advance Stage primary button; 9999px circular stage check medallions, inspector telemetry pills, progress fraction badge, and bottom-right corner chrome capsule. (token: `full`)

## Components
- Warm Archival Paper Pure Studio Stage (min-h-[100dvh] w-full bg-[#F6F3EC] flex items-center justify-center p-3 sm:p-8 overflow-x-hidden relative.)
- Editorial Dossier Header & Progress Fraction (flex items-start justify-between gap-4 pb-4 border-b border-[#DFD7C8].)
- Five-Stage Animated Ink Vertical Timeline (my-5 flex flex-col.)
- Advance Stage Action & Replay Footer (pt-4 border-t border-[#DFD7C8] flex flex-wrap items-center justify-between gap-3.)
- Corner Stage Chrome Pill, Controls & Copyable TSX Drawer (data-vf-stage-chrome) (Outer wrapper carries data-vf-stage-chrome with fixed bottom-4 right-4 z-30; Controls popover fixed bottom-[62px] right-4 w-[296px] max-w-[calc(100vw-24px)]; Code drawer fixed inset-y-0 right-0 w-full max-w-[540px] z-50.)

## Do's and Don'ts
- Don't: Do NOT omit the exact HTML attribute data-vf-stage-chrome on the outer fixed bottom-right floating corner chrome wrapper (pinned at fixed bottom-4 right-4).
- Don't: Do NOT render any permanent top navbar, store header, marketing hero copy, sidebar, or page footer outside the centered Interactive Step Timeline Card.
- Don't: Do NOT paint viewport-wide paper grain frames or dark vignettes touching the perimeter of the #F6F3EC canvas; keep the outer 100dvh canvas strictly uniform solid #F6F3EC.
- Don't: Do NOT render any 'VibeFather' or 'Template by VibeFather' credit text, badge, or link anywhere in the live UI — omit [CREDIT] rendering on this pure-stage standalone component.
- Don't: Do NOT display any calendar years (e.g. 2024, 2025, 2026) or absolute dates anywhere on the timeline card — use relative durations, temperatures, and batch numbers only.
- Don't: Do NOT use real courier, shipping, or luxury brand names (no FedEx, UPS, DHL, Hermes, Apple).
- Don't: Do NOT load external audio files, images, CDN fonts, or external network requests; synthesize subtle mechanical detent ticks strictly via gesture-gated Web Audio API with Vite base: './' and build.sourcemap: false.
- Don't: Do NOT let the vertical ink progress spine detach or misalign from circular stage centers when any stage accordion expands or collapses.
- Don't: Do NOT allow horizontal overflow at 390x844 mobile or 1440x900 desktop, and do NOT import demo chrome inside StepTimelineCard.tsx or the exported Copy TSX snippet.

## Motion
- Animated ink progress line: each vertical segment smoothly fills downward in carbon ink (`#1F1B18`) over 380ms cubic-bezier(0.22, 1, 0.36, 1) as stages advance, staying perfectly anchored even when detail trays expand.
- Check-stamp completion bounce: newly completed stage medallions play a gratifying 360ms spring stamp (`scale 1.3 -> 0.94 -> 1.0`) paired with a crisp Web Audio ink-stamp + brass tick.
- Accordion detail expansion: clicking any milestone smoothly animates `grid-template-rows` (`0fr` -> `1fr` over 240ms) revealing notes and telemetry pills with a subtle mechanical tick.
- Reduced-motion compliance: under prefers-reduced-motion: reduce, accordion reveals and stage advances update cleanly without spring bounce or active pulsing halos.

## Imagery
100% pure code archival editorial rules, animated ink progress connectors, stamped check SVG medallions, and Lucide vector icons — zero external images, audio files, or CDN links.

## Tone
Warm archival paper editorialism, precise letterpress hairline typography, terracotta wax-ink accents, and crisp mechanical restraint.

---
— Prompt by VibeFather · https://vibefather.ai/t/interactive-step-timeline-card · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
