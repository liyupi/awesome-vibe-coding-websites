---
name: "Wabi-Sabi Tea Steep Timer Card"
rounded: "full"
colors:
  unbleached_washi_paper: "#F3EFE6"
  warm_stoneware_glaze: "#FAF7F0"
  raw_clay_well: "#EFE9DC"
  kiln_ash_hairline: "#DDD5C7"
  kiln_charcoal_ink: "#23201D"
  weathered_stone_ink: "#6B645A"
  kyoto_moss_green: "#5C6B57"
  moss_mist_tint: "#E8ECE5"
  fired_clay_terracotta: "#9A5B3E"
  dry_reed_accent: "#B4A894"
typography:
  card_heading_serene_countdown_numerals_leaf_tasting_notes: { family: "Cormorant Garamond", weights: [400, 500, 600] }
  leaf_preset_labels_play_pause_buttons_controls_ui: { family: "DM Sans", weights: [400, 500, 600] }
  water_temperatures_steep_durations_infusion_steps_tsx_code: { family: "IBM Plex Mono", weights: [400, 500] }
spacing: "Full-bleed 100dvh centered flexbox studio stage displaying ONE serene stoneware tea timer card over generous #F3EFE6 unbleached washi negative space. Desktop card width clamp(420px, 38vw, 490px) with 28px card padding, 4-column compact leaf preset selector, centered 224px hand-brushed SVG progress ring with generous breathing margin (24px vertical), 3-step infusion bar, and calm bottom action row with >=44px touch targets. Mobile 390x844 spans calc(100vw - 24px) with 20px card padding and 0px horizontal overflow. Outer bottom-right corner chrome pins strictly at 16px inset (bottom-4 right-4)."
radius: "24px organic stoneware card shell with delicate 1px kiln-ash hairline and whisper-soft warm elevation shadow; 14px recessed leaf preset tray and infusion bar; 10px preset buttons; 9999px Play/Pause ceramic pill and bottom-right corner chrome capsule."
---

# Wabi-Sabi Tea Steep Timer Card — Design System

## Overview
A Pure Studio Stage standalone UI component for [BRAND] centered on a uniform unbleached washi paper solid canvas (#F3EFE6) with zero permanent headers, navbars, hero marketing copy, sidebars, or footers. Presents ONE tranquil ceramic & ink-wash gongfu tea steep timer widget rendered on warm stoneware (#FAF7F0) with delicate kiln-clay hairlines (#DDD5C7), 4 selectable leaf presets ('Sencha 75°C', 'Gyokuro 60°C', 'Oolong 92°C', 'Hojicha 95°C'), an interactive Infusion stepper ('1st' / '2nd' / '3rd' steep automatically recalibrating steep seconds per leaf), a poetic hand-brushed circular SVG progress ring in kiln charcoal (#23201D) and moss green (#5C6B57) with a subtle kiln-terracotta seal badge, calm Play/Pause and Reset controls, and a gentle gesture-gated Web Audio ceramic singing-bowl bell chime upon steep completion. Mute toggle, Controls popover (Timer Pace 1x Real-Time vs 5x Studio Preview, Temperature °C/°F, Ring Ink Tone, Reset), and a copyable shadcn/Tailwind + React TypeScript Code drawer sit neatly inside ONE collapsed bottom-right floating corner capsule carrying data-vf-stage-chrome on its outer fixed wrapper.

- Audience: Designers, indie makers, and mindful consumer app teams seeking an authentic Wabi-Sabi organic timer widget with brushed SVG craft and calming synthesized acoustics.
- Tone: Wabi-Sabi organic imperfection, serene Japanese ma negative space, unbleached handmade paper warmth, and unhurried ceramic craft.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Unbleached Washi Paper** `#F3EFE6` — Default uniform 100dvh pure solid studio stage canvas
- **Warm Stoneware Glaze** `#FAF7F0` — Centered ceramic tea timer card body and corner chrome capsule
- **Raw Clay Well** `#EFE9DC` — Leaf preset bar recess, inactive infusion pills, and soft hover washes
- **Kiln Ash Hairline** `#DDD5C7` — 1px organic card border, subtle dividers, and inactive brushed ring track
- **Kiln Charcoal Ink** `#23201D` — Primary Cormorant Garamond countdown, card title, outer ink-wash stroke, and primary Play button (>14:1 contrast)
- **Weathered Stone Ink** `#6B645A` — Leaf aroma captions, vessel ratio, and inactive preset labels (>5.6:1 contrast)
- **Kyoto Moss Green** `#5C6B57` — Primary hand-brushed circular SVG progress ring wash, active leaf preset indicator, and serene running pulse
- **Moss Mist Tint** `#E8ECE5` — Soft botanical highlight behind active leaf preset and running status pill
- **Fired Clay Terracotta** `#9A5B3E` — Miniature infusion hanko seal badge (1ST/2ND/3RD) and completion glow accent
- **Dry Reed Accent** `#B4A894` — Subtle circular compass tick marks and secondary icon strokes

## Typography
- **Card heading, serene countdown numerals & leaf tasting notes** — Cormorant Garamond (OFL), weights 400/500/600. Self-host the font files.
- **Leaf preset labels, Play/Pause buttons & Controls UI** — DM Sans (OFL), weights 400/500/600. Self-host the font files.
- **Water temperatures, steep durations, infusion steps & TSX code** — IBM Plex Mono (OFL), weights 400/500. Self-host the font files.

## Layout
- Spacing system: Full-bleed 100dvh centered flexbox studio stage displaying ONE serene stoneware tea timer card over generous #F3EFE6 unbleached washi negative space. Desktop card width clamp(420px, 38vw, 490px) with 28px card padding, 4-column compact leaf preset selector, centered 224px hand-brushed SVG progress ring with generous breathing margin (24px vertical), 3-step infusion bar, and calm bottom action row with >=44px touch targets. Mobile 390x844 spans calc(100vw - 24px) with 20px card padding and 0px horizontal overflow. Outer bottom-right corner chrome pins strictly at 16px inset (bottom-4 right-4).
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% pure code hand-brushed calligraphic SVG progress ring with localized organic ink filter, miniature clay seal glyph, and Lucide vector icons — zero raster images or external URLs.

## Shapes
- Border radius: 24px organic stoneware card shell with delicate 1px kiln-ash hairline and whisper-soft warm elevation shadow; 14px recessed leaf preset tray and infusion bar; 10px preset buttons; 9999px Play/Pause ceramic pill and bottom-right corner chrome capsule. (token: `full`)

## Components
- Unbleached Washi Paper Studio Stage (min-h-[100dvh] w-full bg-[#F3EFE6] flex items-center justify-center p-3 sm:p-8 overflow-x-hidden relative.)
- Ceramic Header & Four Leaf Presets (pb-4 border-b border-[#E7E0D3]; leaf selector mt-4 grid grid-cols-4 gap-1.5 p-1 bg-[#EFE9DC] rounded-[14px].)
- Poetic Hand-Brushed Circular SVG Progress Ring (my-6 flex flex-col items-center justify-center gap-3.)
- Infusion Stepper & Calm Steep Controls (flex flex-col gap-3.5 pt-4 border-t border-[#E7E0D3].)
- Corner Stage Chrome Pill, Controls & Copyable TSX Drawer (data-vf-stage-chrome) (Outer wrapper carries data-vf-stage-chrome with fixed bottom-4 right-4 z-30; Controls popover fixed bottom-[62px] right-4 w-[296px] max-w-[calc(100vw-24px)]; Code drawer fixed inset-y-0 right-0 w-full max-w-[540px] z-50.)

## Do's and Don'ts
- Don't: Do NOT omit the exact HTML attribute data-vf-stage-chrome on the outer fixed bottom-right floating corner chrome wrapper (pinned at fixed bottom-4 right-4).
- Don't: Do NOT render any permanent top navbar, marketing hero copy, sidebar, or page footer outside the centered stoneware tea timer card.
- Don't: Do NOT paint viewport-wide paper grain borders, ink splatters, or dark vignettes touching the perimeter of the #F3EFE6 unbleached washi stage; keep the outer viewport strictly uniform solid #F3EFE6.
- Don't: Do NOT render any 'VibeFather' or 'Template by VibeFather' credit text, badge, or link anywhere in the live UI — omit [CREDIT] rendering on this pure-stage standalone component.
- Don't: Do NOT display any calendar years (e.g. 2024, 2025, 2026) or absolute calendar dates anywhere in UI copy.
- Don't: Do NOT use real tea house trademarks, commercial teaware names, or copied meditation copy.
- Don't: Do NOT load external audio files, CDN fonts, or external network requests; synthesize ceramic bowl bells purely via gesture-gated Web Audio API and bundle fonts locally with Vite base: './' and build.sourcemap: false.
- Don't: Do NOT allow clipped SVG filter edges or horizontal overflow at 390x844 mobile or 1440x900 desktop.
- Don't: Do NOT import demo chrome inside WabiSabiTeaTimerCard.tsx or the exported Copy TSX snippet.

## Motion
- Hand-brushed SVG progress ring: smooth continuous stroke-dashoffset unwinding synced to elapsed steep time with subtle organic ink-wash edge displacement.
- Leaf preset & infusion transitions: unhurried 260ms cubic-bezier(0.22, 1, 0.36, 1) stoneware pill glide and serene opacity cross-fade on tasting notes and duration.
- Steep completion breath: upon reaching 00:00, a tranquil 1.4s moss-green ceramic ripple expands gently once from the ring perimeter paired with the Web Audio singing-bowl bell.
- Reduced-motion compliance: under prefers-reduced-motion: reduce, ripple animations are disabled and ring progress updates cleanly on each second tick.

## Imagery
100% pure code hand-brushed calligraphic SVG progress ring with localized organic ink filter, miniature clay seal glyph, and Lucide vector icons — zero raster images or external URLs.

## Tone
Wabi-Sabi organic imperfection, serene Japanese ma negative space, unbleached handmade paper warmth, and unhurried ceramic craft.

---
— Prompt by VibeFather · https://vibefather.ai/t/wabi-sabi-tea-steep-timer-card · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
