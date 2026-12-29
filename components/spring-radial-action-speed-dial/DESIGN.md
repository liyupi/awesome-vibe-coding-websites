---
name: "Spring Radial Action Speed Dial"
rounded: "full"
colors:
  deep_obsidian_stage: "#070910"
  frosted_nebula_glass: "#121827"
  glass_specular_edge: "#2A354D"
  luminous_sky_trigger: "#38BDF8"
  indigo_prism_glow: "#818CF8"
  violet_vector_accent: "#A78BFA"
  warm_amber_type: "#FBBF24"
  coral_shader_rose: "#FB7185"
  mint_audio_emerald: "#34D399"
  crisp_glass_ink: "#F8FAFC"
  orbital_slate_muted: "#94A3B8"
typography:
  floating_action_badge_tool_title_radial_micro_captions: { family: "Space Grotesk", weights: [500, 600, 700] }
  action_descriptions_controls_popover_ui_chrome: { family: "Inter", weights: [400, 500, 600] }
  keyboard_shortcut_badges_f_v_t_s_a_e_exported_tsx_code: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Full-bleed 100dvh centered flexbox studio stage displaying ONE compact vertical radial assembly (floating action label pill + 380px×380px concentric radial speed dial constellation, total footprint ~400px wide × 440px tall) centered over generous #070910 obsidian whitespace. Central luminous '+' orb measures 68px diameter; 6 glass petals measure 58px diameter orbiting at 128px desktop radius (104px radius on 390x844 mobile with 50px petals and 0px horizontal overflow). Outer bottom-right corner chrome pins strictly at 16px inset (bottom-4 right-4)."
radius: "9999px pure circular geometry for the central luminous '+' trigger orb, all 6 frosted-glass radial tool buttons, concentric orbital guide ring, floating action label badge, and bottom-right corner chrome capsule; 16px Controls popover panel."
---

# Spring Radial Action Speed Dial — Design System

## Overview
A Pure Studio Stage standalone UI component for [BRAND] centered on a uniform deep obsidian solid canvas (#070910) with zero permanent headers, navbars, marketing hero copy, sidebars, or footers. Presents ONE floating circular luminous '+' action speed dial ALREADY bloomed open gracefully on initial load (and toggleable open/closed with real spring snap physics!), revealing 6 radially arranged translucent glass tool buttons ('Frame', 'Vector', 'Type', 'Shader', 'Audio', 'Export') along a crisp concentric orbital guide ring, pointer-hover elastic focus scaling, a floating glass action label badge with shortcut chip, and soft gesture-gated harmonic bloom Web Audio. Audio mute, Controls popover (Spring Snappiness preset, Orbit Radius toggle, Toggle Open/Closed), and a copyable shadcn/Tailwind + React TypeScript Code drawer sit neatly inside ONE collapsed bottom-right floating corner capsule carrying data-vf-stage-chrome on its outer fixed wrapper.

- Audience: Design engineers, creative tool builders, and product teams crafting expressive spatial menus and floating quick-action speed dials in React and Tailwind CSS.
- Tone: Playful luminous glass precision, responsive spring physics, sleek spatial minimalism, and tactile audio polish.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Deep Obsidian Stage** `#070910` — Uniform 100dvh pure solid studio canvas
- **Frosted Nebula Glass** `#121827` — Translucent glass petal buttons, floating action label badge, and corner chrome capsule
- **Glass Specular Edge** `#2A354D` — Crisp 1px translucent glass rims and concentric orbital ring hairlines
- **Luminous Sky Trigger** `#38BDF8` — Central '+' trigger orb aura, Frame tool accent, and primary orbital arc highlight
- **Indigo Prism Glow** `#818CF8` — Central trigger gradient pair and luminous orbital ring depth
- **Violet Vector Accent** `#A78BFA` — Vector petal highlight and directional glow
- **Warm Amber Type** `#FBBF24` — Type petal accent and focus shimmer
- **Coral Shader Rose** `#FB7185` — Shader petal accent and active halo
- **Mint Audio Emerald** `#34D399` — Audio petal accent and active status dot
- **Crisp Glass Ink** `#F8FAFC` — Tool labels, center '+' glyph, and floating badge headline (>15:1 contrast)
- **Orbital Slate Muted** `#94A3B8` — Action hint copy, degree ring ticks, and shortcut keycap text (>6.1:1 contrast)

## Typography
- **Floating action badge tool title & radial micro-captions** — Space Grotesk (OFL), weights 500/600/700. Self-host the font files.
- **Action descriptions, Controls popover & UI chrome** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **Keyboard shortcut badges (F/V/T/S/A/E) & exported TSX code** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Full-bleed 100dvh centered flexbox studio stage displaying ONE compact vertical radial assembly (floating action label pill + 380px×380px concentric radial speed dial constellation, total footprint ~400px wide × 440px tall) centered over generous #070910 obsidian whitespace. Central luminous '+' orb measures 68px diameter; 6 glass petals measure 58px diameter orbiting at 128px desktop radius (104px radius on 390x844 mobile with 50px petals and 0px horizontal overflow). Outer bottom-right corner chrome pins strictly at 16px inset (bottom-4 right-4).
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% pure code frosted-glass CSS optics, precision inline SVG concentric orbital ring and directional sector arc, and Lucide vector icons — zero external images or CDN assets.

## Shapes
- Border radius: 9999px pure circular geometry for the central luminous '+' trigger orb, all 6 frosted-glass radial tool buttons, concentric orbital guide ring, floating action label badge, and bottom-right corner chrome capsule; 16px Controls popover panel. (token: `full`)

## Components
- Deep Obsidian Pure Studio Stage (min-h-[100dvh] w-full bg-[#070910] flex items-center justify-center p-4 sm:p-8 overflow-x-hidden relative.)
- Floating Glass Action Label Badge (mb-5 inline-flex items-center gap-2.5 px-4 py-2 rounded-full bg-[#121827]/90 border border-white/12 backdrop-blur-xl shadow-lg min-h-[40px].)
- Bloomed 6-Petal Spring Radial Wheel & Luminous Center Orb (relative w-[300px] h-[300px] sm:w-[360px] sm:h-[360px] flex items-center justify-center select-none.)
- Corner Stage Chrome Pill, Controls & Copyable TSX Drawer (data-vf-stage-chrome) (Outer wrapper carries data-vf-stage-chrome with fixed bottom-4 right-4 z-30; Controls popover fixed bottom-[62px] right-4 w-[296px] max-w-[calc(100vw-24px)]; Code drawer fixed inset-y-0 right-0 w-full max-w-[540px] z-50.)

## Do's and Don'ts
- Don't: Do NOT omit the exact HTML attribute data-vf-stage-chrome on the outer fixed bottom-right floating corner chrome wrapper (pinned at fixed bottom-4 right-4).
- Don't: Do NOT open collapsed on initial load — the 6 radial tool petals (Frame, Vector, Type, Shader, Audio, Export) MUST be gracefully bloomed open by default while remaining smoothly toggleable via the center orb.
- Don't: Do NOT render any permanent top navbar, creative-app toolbar, marketing hero copy, sidebar, or page footer outside the centered radial speed dial.
- Don't: Do NOT paint viewport-wide radial gradients, background grids, or ambient glows reaching the perimeter of the #070910 deep obsidian canvas; keep outer edges strictly uniform solid #070910.
- Don't: Do NOT render any 'VibeFather' or 'Template by VibeFather' credit text, badge, or link anywhere in the live UI — omit [CREDIT] rendering on this pure-stage standalone component.
- Don't: Do NOT display any calendar years (e.g. 2024, 2025, 2026) or absolute calendar dates anywhere in the UI.
- Don't: Do NOT make external network requests, load CDN fonts, or import external audio files; synthesize harmonic bloom chimes via gesture-gated Web Audio API and bundle fonts locally with Vite base: './' and build.sourcemap: false.
- Don't: Do NOT allow clipped petals or horizontal overflow at 390x844 mobile or 1440x900 desktop.
- Don't: Do NOT import demo chrome inside RadialSpeedDial.tsx or the exported Copy TSX snippet.

## Motion
- Spring radial bloom & snap collapse: 420ms elastic spring curve cubic-bezier(0.34, 1.56, 0.64, 1) with 30ms clockwise per-petal stagger expanding petals smoothly from hub to orbital ring, paired with 320ms center '+' to '×' rotation.
- Pointer-hover elastic focus scaling: 220ms spring expansion scaling the hovered petal to 1.18x and shifting it +8px radially outward while non-hovered petals gently yield to 0.95x.
- Orbital arc & floating badge morph: 240ms smooth SVG sector arc rotation tracking the focused petal and crisp 180ms badge content crossfade.
- Harmonic bloom Web Audio: gesture-gated pentatonic glass bloom on open, soft muted swell on collapse, pitched hover chimes, and crystalline click confirm.
- Reduced-motion compliance: under prefers-reduced-motion: reduce, spring overshoot eases smoothly to crisp opacity/position states without bounce.

## Imagery
100% pure code frosted-glass CSS optics, precision inline SVG concentric orbital ring and directional sector arc, and Lucide vector icons — zero external images or CDN assets.

## Tone
Playful luminous glass precision, responsive spring physics, sleek spatial minimalism, and tactile audio polish.

---
— Prompt by VibeFather · https://vibefather.ai/t/spring-radial-action-speed-dial · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
