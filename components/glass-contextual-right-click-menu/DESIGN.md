---
name: "Glass Contextual Right-Click Menu"
rounded: "full"
colors:
  midnight_obsidian_stage: "#090B10"
  smoked_refractive_glass: "#131722"
  frosted_hover_lift: "#1E2536"
  specular_fresnel_rim: "#D8E4FF"
  glass_hairline_rule: "#273046"
  pure_frost_ink: "#F4F7FF"
  slate_mist_ink: "#8D99B5"
  prism_sky_accent: "#60A5FA"
  spectral_violet_dot: "#A78BFA"
  crimson_destructive_ink: "#F43F5E"
typography:
  menu_action_labels_target_header_submenu_titles_drawer_headings: { family: "Plus Jakarta Sans", weights: [500, 600, 700] }
  submenu_format_subtitles_action_feedback_controls_ui: { family: "Inter", weights: [400, 500, 600] }
  keyboard_shortcuts_c_d_e_coordinates_tsx_code: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Full-bleed 100dvh centered studio stage placing ONE ultra-crisp refractive glass context menu dead-center on load over generous #090B10 midnight obsidian margin. Desktop main menu width 280px (padding 6px, action rows 36px-38px height, 6px horizontal radius pills), nested glass submenu 212px wide with 8px gap and forgiving hover bridge. Mobile 390x844 spans min(312px, calc(100vw - 24px)) with inline expandable submenu and 0px horizontal overflow. Outer bottom-right corner chrome pins strictly at 16px inset (bottom-4 right-4)."
radius: "16px refractive glass outer menu & nested submenu shells with hairline 1px Fresnel specular rim; 10px hovered action row highlight pills; 6px monospace shortcut caps; 9999px full circular jewel color tag dots, feedback badges, and bottom-right corner chrome pill."
---

# Glass Contextual Right-Click Menu — Design System

## Overview
A Pure Studio Stage standalone UI component for [BRAND] centered on a uniform deep midnight obsidian solid canvas (#090B10) with zero permanent headers, navbars, hero marketing copy, sidebars, or footers. Presents ONE ultra-crisp translucent refractive glass contextual menu ALREADY open and showcased gracefully dead-center on initial load, and smoothly re-spawning with spring physics wherever you right-click anywhere on the canvas (clamped cleanly within viewport bounds). Features hairline 1px Fresnel specular glass rims, grouped actions with monospace keyboard shortcuts (⌘C, ⌘D, ⇧⌘E, ⌘L, ⌫), an interactive hoverable and clickable nested glass submenu ('[SUBMENU_LABEL] →' offering PNG, SVG, and JSON export options), a 6-dot jewel-toned color tag selector row, a crimson-highlighted destructive action row, and crisp gesture-gated Web Audio hover and click feedback. Mute toggle, Controls popover, and copyable shadcn/Tailwind React TypeScript Code drawer sit neatly inside ONE collapsed bottom-right floating corner capsule carrying data-vf-stage-chrome on its outer fixed wrapper.

- Audience: Design engineers, creative tool builders, and frontend teams crafting refined dark refractive glass context menus and nested flyout interactions in React and Tailwind CSS.
- Tone: Ultra-crisp nocturnal glass, luminous specular minimalism, desktop-instrument precision, and effortless kinetic spring craft.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Midnight Obsidian Stage** `#090B10` — Default uniform 100dvh pure solid studio backdrop
- **Smoked Refractive Glass** `#131722` — Translucent glass menu & nested submenu core fill (layered with 84% alpha and backdrop blur)
- **Frosted Hover Lift** `#1E2536` — Hovered and keyboard-focused menu row pill fill with subtle inner highlight
- **Specular Fresnel Rim** `#D8E4FF` — Hairline 1px top-left glass specular edge reflection and active focus sheen
- **Glass Hairline Rule** `#273046` — Delicate 1px horizontal action-group dividers and shortcut keycap outlines
- **Pure Frost Ink** `#F4F7FF` — Primary menu item labels, target header text, and active icons (>15:1 contrast)
- **Slate Mist Ink** `#8D99B5` — Monospace shortcut glyphs (⌘C, ⌘D, ⇧⌘E), format hints, and tag label (>6.1:1 contrast)
- **Prism Sky Accent** `#60A5FA` — Default selected color tag dot, active checkmark, and submenu focus accent
- **Spectral Violet Dot** `#A78BFA` — Secondary jewel color tag dot and subtle top-edge refraction highlight
- **Crimson Destructive Ink** `#F43F5E` — Destructive action hover text, icon highlight, and translucent rose hover wash

## Typography
- **Menu action labels, target header, submenu titles & drawer headings** — Plus Jakarta Sans (OFL), weights 500/600/700. Self-host the font files.
- **Submenu format subtitles, action feedback & Controls UI** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **Keyboard shortcuts (⌘C, ⌘D, ⇧⌘E), coordinates & TSX code** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Full-bleed 100dvh centered studio stage placing ONE ultra-crisp refractive glass context menu dead-center on load over generous #090B10 midnight obsidian margin. Desktop main menu width 280px (padding 6px, action rows 36px-38px height, 6px horizontal radius pills), nested glass submenu 212px wide with 8px gap and forgiving hover bridge. Mobile 390x844 spans min(312px, calc(100vw - 24px)) with inline expandable submenu and 0px horizontal overflow. Outer bottom-right corner chrome pins strictly at 16px inset (bottom-4 right-4).
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% pure code translucent refractive glass surfaces, hairline specular Fresnel rims, jewel color tag dots, monospace shortcut caps, and Lucide vector icons — zero raster images, external fonts, or remote URLs.

## Shapes
- Border radius: 16px refractive glass outer menu & nested submenu shells with hairline 1px Fresnel specular rim; 10px hovered action row highlight pills; 6px monospace shortcut caps; 9999px full circular jewel color tag dots, feedback badges, and bottom-right corner chrome pill. (token: `full`)

## Components
- Deep Midnight Obsidian Studio Stage (min-h-[100dvh] w-full bg-[#090B10] flex items-center justify-center p-4 sm:p-8 overflow-x-hidden relative select-none.)
- Refractive Glass Context Menu & Grouped Shortcut Actions (w-[280px] max-w-[calc(100vw-24px)] rounded-[16px] p-1.5 border border-[#D8E4FF]/15 bg-[#131722]/88 backdrop-blur-2xl shadow-[0_24px_64px_rgba(0,0,0,0.65)]; action rows h-9 px-2.5 flex items-center justify-between rounded-[10px].)
- Interactive Hoverable Nested Glass Submenu (Export As →) (Desktop: absolute left-[calc(100%+8px)] top-0 w-[216px] rounded-[16px] p-1.5 with invisible 10px hover bridge; Mobile: smooth inline sub-list nested cleanly below '[SUBMENU_LABEL]'.)
- Color Tag Dot Selector Row & Crimson Destructive Action (Color tag row px-2.5 py-2 flex items-center justify-between gap-2; 6 circular dot buttons size-5 with active ring offset; destructive button h-9 px-2.5 rounded-[10px] hover:bg-[#F43F5E]/15 hover:text-[#FB7185].)
- Corner Stage Chrome Pill, Controls & Copyable TSX Drawer (data-vf-stage-chrome) (Outer wrapper carries data-vf-stage-chrome with fixed bottom-4 right-4 z-30; Controls popover fixed bottom-[62px] right-4 w-[292px] max-w-[calc(100vw-24px)]; Code drawer fixed inset-y-0 right-0 w-full max-w-[540px] z-50.)

## Do's and Don'ts
- Don't: Do NOT omit the exact HTML attribute data-vf-stage-chrome on the outer fixed bottom-right floating corner chrome wrapper (pinned at fixed bottom-4 right-4).
- Don't: Do NOT hide the glass context menu on initial page load; it MUST open ALREADY visible and showcased gracefully dead-center on the #090B10 stage while also re-spawning wherever the user right-clicks.
- Don't: Do NOT render any permanent top navbar, page heading, marketing copy, full canvas editor workspace, sidebar, or page footer outside the floating glass context menu.
- Don't: Do NOT paint viewport-wide radial gradients, large aurora blobs, or edge vignettes touching the outer edges of the #090B10 midnight obsidian stage; keep the outer viewport perimeter strictly uniform solid #090B10.
- Don't: Do NOT render any 'VibeFather' or 'Template by VibeFather' credit text, badge, or link anywhere in the live UI — omit [CREDIT] rendering on this pure-stage standalone component.
- Don't: Do NOT display any calendar years or absolute calendar dates anywhere in UI copy or export feedback.
- Don't: Do NOT use real operating system or commercial design-tool brand names.
- Don't: Do NOT load external audio files, CDN fonts, or external network requests; synthesize hover and click tones purely via gesture-gated Web Audio API and bundle fonts locally with Vite base: './' and build.sourcemap: false.
- Don't: Do NOT allow horizontal overflow on 390x844 mobile or 1440x900 desktop when the menu spawns or the nested Export As submenu expands.
- Don't: Do NOT import demo chrome inside GlassContextMenu.tsx or the exported Copy TSX snippet.

## Motion
- Spring right-click spawn: 210ms cubic-bezier(0.22, 1.28, 0.36, 1) scale-in (0.93 -> 1.0) and opacity bloom originating from the click corner.
- Hover & focus highlight glide: 120ms crisp glass pill highlight transition with subtle icon micro-nudge and optical Web Audio tick.
- Nested Export As submenu flyout: 170ms cubic-bezier(0.22, 1, 0.36, 1) horizontal slide + scale reveal with automatic left/right viewport flip.
- Color tag dot spring ring: 180ms elastic ring scale around the active jewel dot and subtle header dot morph.
- Reduced-motion compliance: under prefers-reduced-motion: reduce, spawn and submenu reveals switch to instant clean opacity fades without spring overshoot.

## Imagery
100% pure code translucent refractive glass surfaces, hairline specular Fresnel rims, jewel color tag dots, monospace shortcut caps, and Lucide vector icons — zero raster images, external fonts, or remote URLs.

## Tone
Ultra-crisp nocturnal glass, luminous specular minimalism, desktop-instrument precision, and effortless kinetic spring craft.

---
— Prompt by VibeFather · https://vibefather.ai/t/glass-contextual-right-click-menu · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
