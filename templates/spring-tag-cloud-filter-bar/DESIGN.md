---
name: "Spring Tag Cloud Filter Bar"
rounded: "full"
colors:
  pure_crisp_white: "#FFFFFF"
  soft_bento_well: "#F8FAFC"
  cloud_chip_idle: "#F3F4F6"
  crisp_hairline: "#E5E7EB"
  carbon_ink_primary: "#0F172A"
  slate_secondary: "#64748B"
  spring_indigo_accent: "#4F46E5"
  prism_sky_accent: "#0284C7"
  coral_pop_accent: "#E11D48"
  fresh_emerald_dot: "#059669"
typography:
  filter_card_title_chip_labels: { family: "Plus Jakarta Sans", weights: [500, 600, 700] }
  result_chips_match_any_all_toggle_controls_ui: { family: "Inter", weights: [400, 500, 600] }
  tabular_item_count_badges_collection_tag_tsx_code: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Full-bleed 100dvh centered flexbox studio stage presenting ONE crisp bento multi-select filter card over generous #FFFFFF white gallery space. Desktop card width clamp(540px, 48vw, 660px) with 24px outer padding, balanced top bar (heading + Match Any/All segmented pill + Reset button), generous 10-chip spring tag cloud (8px gap, 36px chip height), and compact lower live filtered result-chips well (16px padding, smooth wrap). Mobile 390x844 spans calc(100vw - 24px) with cleanly wrapping chips, stacked header toggle, >=40px tap targets, and 0px horizontal overflow. Outer bottom-right corner chrome pins strictly at 16px inset (bottom-4 right-4)."
radius: "24px outer bento filter card with 1px crisp `#E5E7EB` hairline and whisper-soft ambient gallery shadow (`0 16px 40px -16px rgba(15,23,42,0.08)`); 16px recessed lower result-chips well; 9999px pill category chips, count badges, Match Any/All segmented switch, Reset pill, compact result chips, and corner chrome capsule."
---

# Spring Tag Cloud Filter Bar — Design System

## Overview
A Pure Studio Stage standalone UI component for [BRAND] centered on a uniform pure crisp white solid canvas (#FFFFFF) with zero permanent headers, navbars, hero marketing copy, sidebars, or footers. Presents ONE playful, ultra-crisp multi-select facet & tag filter card titled '[FILTER_TITLE]' ('[BRAND] · [CATALOG_TAG]') featuring the 10 tactile category chips ('All', 'Design Systems', '3D Shaders', '60fps Motion', 'Typography', 'Audio', 'CLI Tools', 'Glass', 'Bento', 'Tokens') with live tabular item-count badges, silky physical spring selection bounce (`cubic-bezier(0.34, 1.56, 0.64, 1)`), a sliding Match Mode segmented toggle ('Match Any' / 'Match All'), a live filtered compact result-chips preview tray underneath displaying matched fictional catalog items with category color dots, a tactile '[RESET_LABEL]' pill button, and subtle gesture-gated Web Audio pop clicks on every chip click and toggle. Pre-select '60fps Motion' and 'Glass' under 'Match Any' on load so the initial state showcases vibrant active chips, live count badges, active Reset pill, and 6 vivid filtered result chips immediately! Mute toggle, Controls popover (Density toggle, Preset Selections, Clear All), and copyable shadcn/Tailwind + React TypeScript Code drawer sit neatly inside ONE collapsed bottom-right floating corner capsule carrying data-vf-stage-chrome on its outer fixed wrapper.

- Audience: Frontend developers, design-system maintainers, indie makers, and SaaS teams building playful multi-select facet filter bars and tag clouds in React and Tailwind CSS.
- Tone: Crisp white bento clarity, playful tactile spring physics, bright balanced category accents, and quiet software craft.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Pure Crisp White** `#FFFFFF` — Default uniform 100dvh pure solid studio stage canvas and elevated card face
- **Soft Bento Well** `#F8FAFC` — Lower live filtered result-chips tray and segmented Match Any/All track
- **Cloud Chip Idle** `#F3F4F6` — Unselected category chip background and subtle count pill well
- **Crisp Hairline** `#E5E7EB` — 1px bento card border, divider hairline, and unselected chip outline
- **Carbon Ink Primary** `#0F172A` — Card title, active 'All' chip fill, active Match mode text, and primary copy (>16:1 contrast)
- **Slate Secondary** `#64748B` — Item counter caption, inactive Match mode label, and idle count numbers (>4.7:1 contrast)
- **Spring Indigo Accent** `#4F46E5` — Signature active fill for Motion, Design Systems, and Tokens chips (white text >7:1 contrast)
- **Prism Sky Accent** `#0284C7` — Signature active fill for Glass, 3D Shaders, and CLI Tools chips
- **Coral Pop Accent** `#E11D48` — Signature active fill for Audio, Typography, and Bento chips
- **Fresh Emerald Dot** `#059669` — Live match counter pulse dot and verified active state accent

## Typography
- **Filter card title & chip labels** — Plus Jakarta Sans (OFL), weights 500/600/700. Self-host the font files.
- **Result chips, Match Any/All toggle & Controls UI** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **Tabular item count badges, collection tag & TSX code** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Full-bleed 100dvh centered flexbox studio stage presenting ONE crisp bento multi-select filter card over generous #FFFFFF white gallery space. Desktop card width clamp(540px, 48vw, 660px) with 24px outer padding, balanced top bar (heading + Match Any/All segmented pill + Reset button), generous 10-chip spring tag cloud (8px gap, 36px chip height), and compact lower live filtered result-chips well (16px padding, smooth wrap). Mobile 390x844 spans calc(100vw - 24px) with cleanly wrapping chips, stacked header toggle, >=40px tap targets, and 0px horizontal overflow. Outer bottom-right corner chrome pins strictly at 16px inset (bottom-4 right-4).
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% pure code tactile CSS chips, live tabular count badges, semantic facet color dots, and Lucide vector icons — zero external images, audio files, or CDN links.

## Shapes
- Border radius: 24px outer bento filter card with 1px crisp `#E5E7EB` hairline and whisper-soft ambient gallery shadow (`0 16px 40px -16px rgba(15,23,42,0.08)`); 16px recessed lower result-chips well; 9999px pill category chips, count badges, Match Any/All segmented switch, Reset pill, compact result chips, and corner chrome capsule. (token: `full`)

## Components
- Pure Crisp White Studio Stage (min-h-[100dvh] w-full bg-[#FFFFFF] flex items-center justify-center p-3 sm:p-8 overflow-x-hidden relative.)
- Bento Header, Match Mode Switch & Reset Pill (flex flex-wrap items-center justify-between gap-3 pb-4 border-b border-[#F1F5F9].)
- Ten-Chip Interactive Spring Tag Cloud (my-5 flex flex-wrap gap-2.)
- Live Filtered Compact Result Chips Preview (rounded-[16px] bg-[#F8FAFC] border border-[#E5E7EB]/80 p-4 flex flex-col gap-3.)
- Corner Stage Chrome Pill, Controls & Copyable TSX Drawer (data-vf-stage-chrome) (Outer wrapper carries data-vf-stage-chrome with fixed bottom-4 right-4 z-30; Controls popover fixed bottom-[62px] right-4 w-[296px] max-w-[calc(100vw-24px)]; Code drawer fixed inset-y-0 right-0 w-full max-w-[540px] z-50.)

## Do's and Don'ts
- Don't: Do NOT omit the exact HTML attribute data-vf-stage-chrome on the outer fixed bottom-right floating corner chrome wrapper (pinned at fixed bottom-4 right-4).
- Don't: Do NOT render any permanent top navbar, directory search header, marketing hero copy, sidebar, or page footer outside the centered Spring Tag Cloud Filter Bar.
- Don't: Do NOT add background dot grids, subtle textures, or outer shadows reaching the viewport edges; keep the outer 100dvh studio canvas strictly uniform solid #FFFFFF.
- Don't: Do NOT render any 'VibeFather' or 'Template by VibeFather' credit text, badge, or link anywhere in the live UI — omit [CREDIT] rendering on this pure-stage standalone component.
- Don't: Do NOT display any calendar years (e.g. 2024, 2025, 2026) or dates anywhere on the card or sample items.
- Don't: Do NOT mention real design libraries or commercial tools (no Figma, Framer, Linear, Stripe, Vercel, Radix, Shadcn trademark in sample kit names).
- Don't: Do NOT load external audio files, images, CDN fonts, or external network requests; synthesize pop clicks strictly via gesture-gated Web Audio API with Vite base: './' and build.sourcemap: false.
- Don't: Do NOT allow horizontal overflow or clipped chips at 390x844 mobile or 1440x900 desktop.
- Don't: Do NOT import demo chrome inside SpringTagCloudFilterBar.tsx or the exported Copy TSX snippet.

## Motion
- Spring chip selection bounce: clicking any of the 10 category chips plays a snappy 320ms spring overshoot (`scale 0.92 -> 1.06 -> 1.0` with `cubic-bezier(0.34, 1.56, 0.64, 1)`) paired with a gentle upward or downward Web Audio bubble pop.
- Sliding Match Any / Match All pill: 240ms spring-eased horizontal thumb glide inside the segmented control track.
- Live filtered result chips stagger: matched compact result chips scale and fade gently (`180ms ease-out`) when filters update, keeping card height calm and composed.
- Reduced-motion compliance: under prefers-reduced-motion: reduce, chip bounce and pill glides snap cleanly to their target states with zero bounce overshoot.

## Imagery
100% pure code tactile CSS chips, live tabular count badges, semantic facet color dots, and Lucide vector icons — zero external images, audio files, or CDN links.

## Tone
Crisp white bento clarity, playful tactile spring physics, bright balanced category accents, and quiet software craft.

---
— Prompt by VibeFather · https://vibefather.ai/t/spring-tag-cloud-filter-bar · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
