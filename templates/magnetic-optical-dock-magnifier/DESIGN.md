---
name: "Magnetic Optical Dock Magnifier"
rounded: "full"
colors:
  crisp_studio_porcelain: "#F6F8FB"
  obsidian_dark_stage: "#0B0E14"
  optical_frost_dock: "#FFFFFF"
  optical_rim_hairline: "#DCE3EE"
  ink_slate_primary: "#0F172A"
  cool_mist_secondary: "#64748B"
  aurora_indigo_core: "#4F46E5"
  prism_violet_bloom: "#8B5CF6"
  spectral_cyan_glint: "#06B6D4"
  acoustic_rose_coral: "#F43F5E"
typography:
  floating_glass_tooltip_titles_controls_popover_headings: { family: "Plus Jakarta Sans", weights: [500, 600, 700] }
  tooltip_status_tags_chrome_labels_control_options: { family: "Inter", weights: [400, 500, 600] }
  physics_parameter_values_scale_sigma_tsx_code_drawer: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Full-viewport 100dvh centered flexbox studio stage positioning ONE translucent optical-glass floating dock dead-center on uniform #F6F8FB with generous porcelain gallery whitespace all around. At 1440x900 desktop, the resting floating dock spans a realistic reusable UI footprint of ~548px width and 80px height (14px horizontal padding, 10px vertical padding, 52px square squircle icons with 10px horizontal gap, a 1px vertical optical divider before Vault & Command, and 6px lower track reserved for active indicator dots), expanding smoothly upward and outward during Gaussian hover while leaving generous clearance for the floating glass tooltip above. At 390x844 mobile, the dock adapts gracefully into a compact 4x2 translucent optical-glass tray (max-w-[calc(100vw-24px)], 12px padding, >=52px touch targets, 0px horizontal overflow) with click spring bounce and floating status tooltip. Outer bottom-right corner chrome pins strictly at 16px inset (bottom-4 right-4)."
radius: "24px optical-glass floating dock capsule, 14px bespoke squircle studio icon tiles, 9999px frosted glass floating tooltip pills and active status dots, 9999px bottom-right corner chrome pill, 16px Controls popover, 14px left radius on Code drawer."
---

# Magnetic Optical Dock Magnifier — Design System

## Overview
A Pure Studio Stage standalone UI component for [BRAND] centered on a uniform pure crisp porcelain solid canvas (#F6F8FB) with zero permanent headers, navbars, wallpaper photos, fake OS menu bars, marketing paragraphs, sidebars, or footers. Features a centered translucent optical-glass floating dock housing 8 bespoke 100% original multi-layered SVG vector studio icons ([APP_ONE], [APP_TWO], [APP_THREE], [APP_FOUR], Synth, Metrics, Vault, and Command — strictly zero third-party brand marks or trademarked app icons), with three pre-activated on load (Canvas, Shader, Console) displaying subtle glowing active dots beneath them. Sweeping the pointer across the dock drives continuous 60fps Gaussian proximity magnification (up to [MAX_SCALE]x) + vertical lift + elastic neighbor spacing, glides a frosted optical-glass tooltip pill cleanly above the hovered icon, and clicking any item plays a lively spring launch bounce that toggles its active status dot with crisp user-gesture Web Audio tactile clicks. A minimal bottom-right floating pill tagged with data-vf-stage-chrome holds a Light/Dark stage switcher (#F6F8FB porcelain vs #0B0E14 obsidian), Mute toggle, Controls popover, and copyable shadcn/Tailwind React TypeScript Code drawer.

- Audience: Design engineers, frontend developers, and creative technologists building refined spatial docks, floating toolbars, and studio web workspaces.
- Tone: Luminous optical glass precision — crisp, airy, tactile, and subtly iridescent without visual clutter.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Crisp Studio Porcelain** `#F6F8FB` — Default full-bleed 100dvh uniform solid light studio canvas with zero background gradients or patterns
- **Obsidian Dark Stage** `#0B0E14` — Optional dark mode studio canvas toggled cleanly via the theme switch inside data-vf-stage-chrome
- **Optical Frost Dock** `#FFFFFF` — Translucent frosted optical-glass floating dock body (rendered at ~76% opacity with backdrop-blur-2xl and crisp specular inner bevel)
- **Optical Rim Hairline** `#DCE3EE` — Subtle refractive outer dock border, vertical divider between creative and utility icons, and light chrome hairline
- **Ink Slate Primary** `#0F172A` — High-contrast floating glass tooltip text, dark dock surfaces, and primary controls labels
- **Cool Mist Secondary** `#64748B` — Muted secondary labels, control captions, and inactive chrome triggers
- **Aurora Indigo Core** `#4F46E5` — Canvas icon primary gradient anchor, active status dot glow, and focus-visible optical ring
- **Prism Violet Bloom** `#8B5CF6` — Shader icon iridescent prism accent and subtle dock specular edge shimmer
- **Spectral Cyan Glint** `#06B6D4` — Aurora highlight glint on Canvas, Shader, and Metrics studio vector icons
- **Acoustic Rose Coral** `#F43F5E` — Synth icon warm acoustic gradient accent and tactile energetic highlight

## Typography
- **Floating glass tooltip titles & Controls popover headings** — Plus Jakarta Sans (OFL), weights 500/600/700. Self-host the font files.
- **Tooltip status tags, chrome labels & control options** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **Physics parameter values (scale/sigma) & TSX code drawer** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Full-viewport 100dvh centered flexbox studio stage positioning ONE translucent optical-glass floating dock dead-center on uniform #F6F8FB with generous porcelain gallery whitespace all around. At 1440x900 desktop, the resting floating dock spans a realistic reusable UI footprint of ~548px width and 80px height (14px horizontal padding, 10px vertical padding, 52px square squircle icons with 10px horizontal gap, a 1px vertical optical divider before Vault & Command, and 6px lower track reserved for active indicator dots), expanding smoothly upward and outward during Gaussian hover while leaving generous clearance for the floating glass tooltip above. At 390x844 mobile, the dock adapts gracefully into a compact 4x2 translucent optical-glass tray (max-w-[calc(100vw-24px)], 12px padding, >=52px touch targets, 0px horizontal overflow) with click spring bounce and floating status tooltip. Outer bottom-right corner chrome pins strictly at 16px inset (bottom-4 right-4).
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 8 completely original multi-layered inline SVG studio app icons in src/components/DockIcons.tsx (Canvas, Shader, Console, Notes, Synth, Metrics, Vault, Command) crafted with layered aurora gradients, crisp vector geometry, and optical glass bevels, plus Lucide chrome icons (zero third-party brand marks, zero photographs, zero external network assets).

## Shapes
- Border radius: 24px optical-glass floating dock capsule, 14px bespoke squircle studio icon tiles, 9999px frosted glass floating tooltip pills and active status dots, 9999px bottom-right corner chrome pill, 16px Controls popover, 14px left radius on Code drawer. (token: `full`)

## Components
- Pure Porcelain Studio Stage (min-h-[100dvh] w-full bg-[#F6F8FB] flex items-center justify-center p-4 sm:p-8 overflow-x-hidden relative transition-colors duration-240.)
- Translucent Optical-Glass Floating Dock (Desktop: relative inline-flex items-end gap-2.5 rounded-[24px] border border-white/90 bg-white/76 px-3.5 pt-3 pb-3.5 backdrop-blur-2xl shadow-[0_20px_50px_-14px_rgba(15,23,42,0.12),0_4px_12px_rgba(15,23,42,0.05),inset_0_1px_0_rgba(255,255,255,0.95)] ring-1 ring-[#0F172A]/[0.06] overflow-visible. Mobile (<640px): grid grid-cols-4 gap-3 rounded-[24px] p-3.5 max-w-[calc(100vw-24px)].)
- Floating Optical-Glass Tooltip Pill (Absolute bottom-[calc(100%+14px)] left-1/2 -translate-x-1/2 pointer-events-none z-30 whitespace-nowrap rounded-full border border-white/85 bg-white/88 px-3 py-1 text-[12px] font-medium text-[#0F172A] backdrop-blur-xl shadow-[0_8px_24px_-6px_rgba(15,23,42,0.14)] ring-1 ring-[#0F172A]/[0.06] (inverting harmoniously to dark frosted obsidian glass when Dark stage is active).)
- Corner Stage Chrome Pill (data-vf-stage-chrome) (Outer wrapper carries data-vf-stage-chrome and pins fixed bottom-4 right-4 z-30.)
- Floating Controls Popover & Copyable TSX Code Drawer (Controls popover: fixed bottom-[64px] right-4 z-40 w-[296px] max-w-[calc(100vw-24px)] rounded-[16px] border border-[#DCE3EE] bg-white/95 backdrop-blur-xl p-4 shadow-[0_22px_54px_-14px_rgba(15,23,42,0.16)] (adapts to dark obsidian surface in dark mode). Code drawer: fixed right-0 top-0 bottom-0 z-50 w-full max-w-[540px] flex flex-col border-l border-[#1E293B] bg-[#0B0F17] text-[#F8FAFC]; both close on Escape or outside click.)

## Do's and Don'ts
- Don't: Do NOT omit the exact HTML attribute data-vf-stage-chrome on the outer fixed bottom-right floating corner chrome wrapper (pinned at 16px inset via bottom-4 right-4).
- Don't: Do NOT draw or imitate any Apple, macOS, Finder, Safari, Chrome, VS Code, Figma, Slack, Notion, or GitHub trademarks, logos, or recognizable commercial app icons — all 8 studio icons must be 100% original geometric vector artwork.
- Don't: Do NOT render any permanent top navbar, fake OS menu bar, desktop wallpaper photo, hero title, marketing paragraph, sidebar, or page footer anywhere on the studio stage.
- Don't: Do NOT add background gradients, wallpaper clouds, or patterned grids across the default #F6F8FB porcelain studio canvas; keep the outer studio canvas strictly uniform pure solid #F6F8FB (or uniform solid #0B0E14 in Dark stage mode).
- Don't: Do NOT render any 'VibeFather' or 'Template by VibeFather' credit text, badge, or link anywhere in the live UI — omit [CREDIT] rendering on this pure-stage standalone component.
- Don't: Do NOT clip magnified icons, launch spring bounces, or floating optical-glass tooltips with overflow-hidden on the dock container.
- Don't: Do NOT display any calendar years or dates anywhere in visible UI copy.
- Don't: Do NOT include external CDN URLs, Google Fonts links, third-party script URLs, or external audio files anywhere in HTML, CSS, JS, or inside the Code drawer's exported TSX string.
- Don't: Do NOT initialize or play Web Audio before the first direct user pointer click or keyboard gesture.
- Don't: Do NOT allow horizontal overflow at 390x844 mobile or 1440x900 desktop, and never gate initial visibility behind scroll or IntersectionObserver opacity-0.

## Motion
- Continuous 60fps Gaussian proximity magnification: sweeping the pointer across the desktop dock smoothly magnifies hovered and neighboring tiles up to 1.52x, lifts icons vertically up to -15px, and dynamically expands tile spacing so adjacent icons glide apart organically without overlapping.
- Frosted optical-glass tooltip glide: hovering or keyboard-focusing any icon reveals a translucent glass pill directly above its apex with crisp 150ms spring opacity and vertical settle.
- Elastic click launch bounce & active dot toggle: clicking any studio icon launches a two-beat damped spring hop (0 -> -16px -> 0 -> -6px -> 0) and smoothly springs its glowing 4.5px active status dot in or out beneath the tile.
- Prismatic optical rim highlight: hovering an icon subtly shifts an ultra-refined specular light reflection across its upper glass bevel and beneath the dock's frosted edge.
- Dark/Light studio stage transition: toggling the theme icon inside data-vf-stage-chrome crossfades the uniform studio canvas smoothly over 240ms between Crisp Porcelain (#F6F8FB) and Deep Obsidian (#0B0E14), updating dock glass opacity, shadows, and tooltip contrast harmoniously.
- User-gesture Web Audio optical ticks: crisp crystalline click on icon toggle and subtle pitch-graded magnetic proximity ticks after the first gesture, honoring mute and prefers-reduced-motion.

## Imagery
8 completely original multi-layered inline SVG studio app icons in src/components/DockIcons.tsx (Canvas, Shader, Console, Notes, Synth, Metrics, Vault, Command) crafted with layered aurora gradients, crisp vector geometry, and optical glass bevels, plus Lucide chrome icons (zero third-party brand marks, zero photographs, zero external network assets).

## Tone
Luminous optical glass precision — crisp, airy, tactile, and subtly iridescent without visual clutter.

---
— Prompt by VibeFather · https://vibefather.ai/t/magnetic-optical-dock-magnifier · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
