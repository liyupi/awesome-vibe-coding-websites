---
name: "Warm Paper Newsletter Card"
rounded: "full"
colors:
  warm_linen_parchment: "#F5F1E8"
  cotton_rag_ivory: "#FCFBF7"
  pressed_flax_well: "#F1ECE1"
  deckle_hairline: "#DFD7C8"
  espresso_letterpress_ink: "#211B17"
  warm_umber_secondary: "#6B5F54"
  terracotta_wax_seal: "#C2593F"
  kiln_seal_shadow: "#9B3F28"
  terracotta_blush_tint: "#FAF0EC"
  botanical_sage_valid: "#3F6A52"
typography:
  newsletter_editorial_headline_sealed_confirmation_title: { family: "Cormorant Garamond", weights: [500, 600, 700] }
  topic_chips_email_input_subscribe_cta_controls_ui: { family: "Inter", weights: [400, 500, 600] }
  letter_number_tag_reader_count_cadence_sample_address_tsx_code: { family: "IBM Plex Mono", weights: [400, 500] }
spacing: "Full-bleed 100dvh centered flexbox studio stage presenting ONE heirloom warm paper newsletter card over generous #F5F1E8 linen parchment whitespace. Desktop card width clamp(440px, 40vw, 520px) with 28px stationery padding, subtle inner letterpress border frame, balanced top header paired with the 44px terracotta wax seal, 3 tactile topic chips with 8px gap, crisp inline email + Subscribe form row (>=46px touch height), and quiet cadence footer. Mobile 390x844 spans calc(100vw - 24px) with stacked full-width Subscribe button, wrapping chips, and 0px horizontal overflow. Outer bottom-right corner chrome pins strictly at 16px inset (bottom-4 right-4)."
radius: "18px warm stationery card shell with 1px deckle hairline and whisper-soft warm gallery elevation shadow; 10px email input field and Subscribe CTA; 9999px selectable topic chips and bottom-right corner chrome capsule."
---

# Warm Paper Newsletter Card — Design System

## Overview
A Pure Studio Stage standalone UI component for [BRAND] centered on a uniform pure warm linen parchment solid canvas (#F5F1E8) with zero permanent headers, navbars, hero marketing copy, sidebars, or footers. Presents ONE high-conversion editorial newsletter subscription card resting on tactile ivory cotton stationery (#FCFBF7) with a handcrafted terracotta wax-seal SVG accent (#C2593F), refined serif heading '[NEWSLETTER_TITLE]', 3 selectable frequency/topic chips ('Weekly Essay', 'Design Tokens', 'Case Notes' — 2 selected by default so the state reads rich immediately), a smooth interactive email input with real-time format validation feedback (plus a subtle clickable sample-email helper pill so visitors can test in one click), and a gratifying stamped-envelope wax-seal confirmation animation upon submit displaying the embossed terracotta seal, subscribed email, active topics, and a clean 'Reset' button to replay — paired with soft gesture-gated Web Audio paper-stamp acoustics. Mute toggle, Controls popover (Wax Seal Motif style, Instant Sample Fill, Reset Card), and copyable shadcn/Tailwind + React TypeScript Code drawer sit neatly inside ONE collapsed bottom-right floating corner capsule carrying data-vf-stage-chrome on its outer fixed wrapper.

- Audience: Independent writers, design studios, editorial publications, and SaaS marketers seeking a high-conversion warm paper newsletter signup card in React and Tailwind CSS.
- Tone: Warm linen stationery craft, refined editorial minimalism, terracotta wax-seal warmth, and tactile print restraint.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Warm Linen Parchment** `#F5F1E8` — Default uniform 100dvh pure solid studio stage canvas
- **Cotton Rag Ivory** `#FCFBF7` — Centered editorial stationery newsletter card and corner chrome capsule
- **Pressed Flax Well** `#F1ECE1` — Email input field fill, inactive topic chips, and envelope inner lining
- **Deckle Hairline** `#DFD7C8` — 1px stationery card border, editorial rule dividers, and input borders
- **Espresso Letterpress Ink** `#211B17` — Editorial serif heading, input text, and active chip copy (>14:1 contrast)
- **Warm Umber Secondary** `#6B5F54` — Subhead copy, reader cadence note, placeholders, and helper captions (>5.5:1 contrast)
- **Terracotta Wax Seal** `#C2593F` — Signature wax-seal SVG emblem, primary Subscribe CTA, active chip borders, and focus accent
- **Kiln Seal Shadow** `#9B3F28` — Wax-seal debossed rim depth and primary CTA hover shade
- **Terracotta Blush Tint** `#FAF0EC` — Soft warm fill inside selected frequency/topic chips
- **Botanical Sage Valid** `#3F6A52` — Real-time valid email indicator dot and quiet verified status cue

## Typography
- **Newsletter editorial headline & sealed confirmation title** — Cormorant Garamond (OFL), weights 500/600/700. Self-host the font files.
- **Topic chips, email input, Subscribe CTA & Controls UI** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **Letter number tag, reader count cadence, sample address & TSX code** — IBM Plex Mono (OFL), weights 400/500. Self-host the font files.

## Layout
- Spacing system: Full-bleed 100dvh centered flexbox studio stage presenting ONE heirloom warm paper newsletter card over generous #F5F1E8 linen parchment whitespace. Desktop card width clamp(440px, 40vw, 520px) with 28px stationery padding, subtle inner letterpress border frame, balanced top header paired with the 44px terracotta wax seal, 3 tactile topic chips with 8px gap, crisp inline email + Subscribe form row (>=46px touch height), and quiet cadence footer. Mobile 390x844 spans calc(100vw - 24px) with stacked full-width Subscribe button, wrapping chips, and 0px horizontal overflow. Outer bottom-right corner chrome pins strictly at 16px inset (bottom-4 right-4).
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% pure code custom terracotta wax-seal SVG medallion, geometric SVG envelope flap illustration, letterpress rules, and Lucide vector icons — zero external images or CDN requests.

## Shapes
- Border radius: 18px warm stationery card shell with 1px deckle hairline and whisper-soft warm gallery elevation shadow; 10px email input field and Subscribe CTA; 9999px selectable topic chips and bottom-right corner chrome capsule. (token: `full`)

## Components
- Warm Linen Parchment Studio Stage (min-h-[100dvh] w-full bg-[#F5F1E8] flex items-center justify-center p-3 sm:p-8 overflow-x-hidden relative.)
- Editorial Stationery Header & Terracotta Wax Seal (flex items-start justify-between gap-4 pb-5 border-b border-[#DFD7C8].)
- Selectable Frequency & Topic Chips (my-5 flex flex-col gap-2.5; chips flex flex-wrap gap-2.)
- Live-Validated Email Field & Stamped-Envelope Confirmation State (flex flex-col gap-2.5; input+CTA flex flex-col sm:flex-row gap-2.5.)
- Corner Stage Chrome Pill, Controls & Copyable TSX Drawer (data-vf-stage-chrome) (Outer wrapper carries data-vf-stage-chrome with fixed bottom-4 right-4 z-30; Controls popover fixed bottom-[62px] right-4 w-[296px] max-w-[calc(100vw-24px)]; Code drawer fixed inset-y-0 right-0 w-full max-w-[540px] z-50.)

## Do's and Don'ts
- Don't: Do NOT omit the exact HTML attribute data-vf-stage-chrome on the outer fixed bottom-right floating corner chrome wrapper (pinned at fixed bottom-4 right-4).
- Don't: Do NOT render any permanent top navbar, publication masthead, marketing hero copy, sidebar, or page footer outside the centered Warm Paper Newsletter Card.
- Don't: Do NOT paint viewport-wide paper grain borders, coffee stains, or dark vignettes touching the perimeter of the #F5F1E8 warm linen canvas; keep the outer viewport strictly uniform solid #F5F1E8.
- Don't: Do NOT render any 'VibeFather' or 'Template by VibeFather' credit text, badge, or link anywhere in the live UI — omit [CREDIT] rendering on this pure-stage standalone component.
- Don't: Do NOT display any calendar years (e.g. 2024, 2025, 2026) or absolute dates anywhere on the stationery card.
- Don't: Do NOT submit forms to any external backend or third-party newsletter endpoint; handle subscription state 100% locally in React.
- Don't: Do NOT load external audio files, images, CDN fonts, or external network requests; synthesize soft paper-stamp acoustics strictly via gesture-gated Web Audio API and bundle fonts locally with Vite base: './' and build.sourcemap: false.
- Don't: Do NOT allow horizontal overflow or clipped buttons at 390x844 mobile or 1440x900 desktop.
- Don't: Do NOT import demo chrome inside WarmPaperNewsletterCard.tsx or the exported Copy TSX snippet.

## Motion
- Topic chip toggle: 180ms smooth terracotta tint & hairline transition paired with subtle crisp stationery audio tick.
- Real-time email validation: calm 160ms sage-green check badge reveal as soon as email format validates.
- Stamped-envelope wax-seal confirmation: upon submit, the SVG stationery flap folds smoothly over 280ms while the terracotta wax seal stamps onto the center with a 380ms physical spring overshoot (scale 1.32 -> 0.96 -> 1.0) and soft Web Audio paper-stamp thump.
- Reduced-motion compliance: under prefers-reduced-motion: reduce, form-to-confirmed swap renders cleanly without seal bounce or flap rotation.

## Imagery
100% pure code custom terracotta wax-seal SVG medallion, geometric SVG envelope flap illustration, letterpress rules, and Lucide vector icons — zero external images or CDN requests.

## Tone
Warm linen stationery craft, refined editorial minimalism, terracotta wax-seal warmth, and tactile print restraint.

---
— Prompt by VibeFather · https://vibefather.ai/t/warm-paper-newsletter-card · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
