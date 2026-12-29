---
name: "Claymorphism 3D Habit Check Card"
rounded: "full"
colors:
  warm_soft_cream: "#FBF6F0"
  porcelain_clay_shell: "#FFFBF6"
  almond_clay_row: "#F7EFE6"
  espresso_cocoa_ink: "#2E241F"
  warm_chestnut_ink: "#756256"
  mint_polymer_clay: "#7ED9A8"
  coral_peach_clay: "#FF9F89"
  sky_periwinkle_clay: "#8EC5FC"
  soft_lavender_clay: "#C4B5FD"
  butter_apricot_clay: "#FCD34D"
typography:
  card_title_3_5_completion_counter_celebratory_badge: { family: "Nunito", weights: [600, 700, 800] }
  habit_row_labels_duration_hints_controls_ui: { family: "Plus Jakarta Sans", weights: [500, 600, 700] }
  completion_percentage_readout_tsx_code_snippet: { family: "JetBrains Mono", weights: [500] }
spacing: "Full-bleed 100dvh centered flexbox studio stage displaying ONE plush 3D clay habit card centered over generous #FBF6F0 soft cream whitespace. Desktop card width clamp(410px, 37vw, 480px) with 28px card padding, 12px vertical gap between the 5 sculpted habit rows, 14px row internal padding, >=54px touch target height per row, and an 84px circular clay completion ring in the header. Mobile 390x844 spans calc(100vw - 24px) with 20px card padding and 0px horizontal overflow. Outer bottom-right corner chrome pins strictly at 16px inset (bottom-4 right-4)."
radius: "32px plush matte outer clay card; 22px sculpted habit toggle tiles; 16px pastel icon cushions; 9999px circular completion meter well, check bubbles, celebratory badge, and bottom-right corner chrome capsule."
---

# Claymorphism 3D Habit Check Card — Design System

## Overview
A Pure Studio Stage standalone UI component for [BRAND] centered on a uniform warm soft cream solid canvas (#FBF6F0) with zero permanent headers, navbars, hero marketing copy, sidebars, or footers. Presents ONE plush matte 3D sculpted clay daily-ritual habit checklist card with 32px rounded corners and authentic layered Claymorphism lighting (soft buoyant outer shadows + crisp top-left inner specular highlight + warm bottom-right inner shade). Contains 5 squishy clay toggle rows ('Morning Walk', 'Deep Sketch', 'Hydrate 2L', 'Read 20 Pages', 'Evening Stretch') opening at 3/5 completed by default, paired with an animated circular clay completion meter in the header that smoothly tracks 3/5 -> 5/5 and triggers a joyful celebratory spring bounce + subtle contained pastel confetti pop at 5/5, tactile pointer press-squish physics, and warm pentatonic marimba Web Audio chimes. Mute toggle, Controls popover (clay card tint, squish bounce physics preset, reset to 3/5), and a copyable shadcn/Tailwind + React TypeScript Code drawer sit neatly inside ONE collapsed bottom-right floating corner capsule carrying data-vf-stage-chrome on its outer fixed wrapper.

- Audience: Consumer product designers, indie app makers, and frontend developers adding joyful tactile 3D Claymorphism cards and habit trackers to modern web and mobile apps.
- Tone: Plush matte 3D polymer clay, warm pastel optimism, tactile spring playfulness, and crisp accessible legibility.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Warm Soft Cream** `#FBF6F0` — Default uniform 100dvh pure solid studio stage canvas
- **Porcelain Clay Shell** `#FFFBF6` — Centered 32px sculpted matte 3D clay card surface and corner chrome capsule
- **Almond Clay Row** `#F7EFE6` — Unchecked sculpted clay habit tile fill and recessed meter ring track
- **Espresso Cocoa Ink** `#2E241F` — Card headline, habit titles, and 3/5 circular progress counter (>12:1 contrast)
- **Warm Chestnut Ink** `#756256` — Habit duration hints, card subtitle, and footer counter (>5.2:1 contrast)
- **Mint Polymer Clay** `#7ED9A8` — Morning Walk active clay badge, progress ring fill, and 5/5 completion glow
- **Coral Peach Clay** `#FF9F89` — Deep Sketch active clay badge and warm confetti accent
- **Sky Periwinkle Clay** `#8EC5FC` — Hydrate 2L active clay badge and soft tactile highlight
- **Soft Lavender Clay** `#C4B5FD` — Read 20 Pages active clay badge and celebratory dot accent
- **Butter Apricot Clay** `#FCD34D` — Evening Stretch active clay badge and cheerful completion star accent

## Typography
- **Card title, 3/5 completion counter & celebratory badge** — Nunito (OFL), weights 600/700/800. Self-host the font files.
- **Habit row labels, duration hints & Controls UI** — Plus Jakarta Sans (OFL), weights 500/600/700. Self-host the font files.
- **Completion percentage readout & TSX code snippet** — JetBrains Mono (OFL), weights 500. Self-host the font files.

## Layout
- Spacing system: Full-bleed 100dvh centered flexbox studio stage displaying ONE plush 3D clay habit card centered over generous #FBF6F0 soft cream whitespace. Desktop card width clamp(410px, 37vw, 480px) with 28px card padding, 12px vertical gap between the 5 sculpted habit rows, 14px row internal padding, >=54px touch target height per row, and an 84px circular clay completion ring in the header. Mobile 390x844 spans calc(100vw - 24px) with 20px card padding and 0px horizontal overflow. Outer bottom-right corner chrome pins strictly at 16px inset (bottom-4 right-4).
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% pure code layered CSS 3D claymorphism shading, rounded SVG completion arc and micro-confetti dots, and Lucide vector icons — zero raster images or external URLs.

## Shapes
- Border radius: 32px plush matte outer clay card; 22px sculpted habit toggle tiles; 16px pastel icon cushions; 9999px circular completion meter well, check bubbles, celebratory badge, and bottom-right corner chrome capsule. (token: `full`)

## Components
- Warm Soft Cream Studio Stage (min-h-[100dvh] w-full bg-[#FBF6F0] flex items-center justify-center p-3 sm:p-8 overflow-x-hidden relative.)
- Card Header & Animated Circular Clay Completion Meter (flex items-center justify-between gap-4 pb-5.)
- Five Squishy 3D Clay Habit Toggle Rows (flex flex-col gap-3.)
- Compact Clay Card Footer Action Strip (mt-5 pt-4 border-t border-[#EFE5DA] flex items-center justify-between gap-3.)
- Corner Stage Chrome Pill, Controls & Copyable TSX Drawer (data-vf-stage-chrome) (Outer wrapper carries data-vf-stage-chrome with fixed bottom-4 right-4 z-30; Controls popover fixed bottom-[64px] right-4 w-[296px] max-w-[calc(100vw-24px)]; Code drawer fixed inset-y-0 right-0 w-full max-w-[540px] z-50.)

## Do's and Don'ts
- Don't: Do NOT omit the exact HTML attribute data-vf-stage-chrome on the outer fixed bottom-right floating corner chrome wrapper (pinned at fixed bottom-4 right-4).
- Don't: Do NOT render any permanent top navbar, marketing hero copy, sidebar, or page footer outside the centered clay habit card.
- Don't: Do NOT paint viewport-wide gradients, floating pastel blobs, or vignette shadows touching the perimeter of the #FBF6F0 warm soft cream stage; keep the outer viewport strictly uniform solid #FBF6F0.
- Don't: Do NOT use harsh dark outlines or glossy glass effects; preserve soft matte 3D sculpted polymer clay lighting (outer soft shadow + top-left inner highlight + bottom-right inner shade).
- Don't: Do NOT render any 'VibeFather' or 'Template by VibeFather' credit text, badge, or link anywhere in the live UI — omit [CREDIT] rendering on this pure-stage standalone component.
- Don't: Do NOT display any calendar years (e.g. 2024, 2025, 2026) or absolute calendar dates anywhere in UI copy.
- Don't: Do NOT use real habit-app brand names, mascot characters, or third-party trademarks.
- Don't: Do NOT load external audio files, CDN fonts, or external network requests; synthesize marimba chimes purely via gesture-gated Web Audio API and bundle fonts locally with Vite base: './' and build.sourcemap: false.
- Don't: Do NOT allow clipped celebratory dots or horizontal overflow at 390x844 mobile or 1440x900 desktop.
- Don't: Do NOT import demo chrome inside ClayHabitCheckCard.tsx or the exported Copy TSX snippet.

## Motion
- Tactile press-squish physics: pointer-down compresses the clay row to scale(0.975, 0.955) in 90ms and rebounds with buoyant spring cubic-bezier(0.34, 1.56, 0.64, 1) over 340ms.
- Circular clay completion meter: 420ms cubic-bezier(0.34, 1.56, 0.64, 1) SVG stroke-dashoffset sweep with animated ratio counter and soft spring pop on every check.
- 5/5 celebratory spring bounce: reaching 5 of 5 triggers a joyful 560ms overshoot scale bounce on the clay ring alongside 8 radial pastel clay dots expanding and fading gracefully inside the card header.
- Reduced-motion compliance: under prefers-reduced-motion: reduce, squish bounce and confetti burst are disabled in favor of crisp instant checked states and clean ring updates.

## Imagery
100% pure code layered CSS 3D claymorphism shading, rounded SVG completion arc and micro-confetti dots, and Lucide vector icons — zero raster images or external URLs.

## Tone
Plush matte 3D polymer clay, warm pastel optimism, tactile spring playfulness, and crisp accessible legibility.

---
— Prompt by VibeFather · https://vibefather.ai/t/claymorphism-3d-habit-check-card · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
