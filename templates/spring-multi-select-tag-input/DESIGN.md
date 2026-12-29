---
name: "Spring Multi-Select Tag Input"
rounded: "full"
colors:
  pure_pitch_obsidian: "#040507"
  combobox_glass_chassis: "#0C0F16"
  recessed_surface_hover: "#151A25"
  optical_specular_white: "#F8FAFC"
  platinum_secondary_ink: "#8B95A7"
  cyan_tag_accent: "#38BDF8"
  violet_tag_accent: "#A78BFA"
  amber_tag_accent: "#FBBF24"
  emerald_tag_accent: "#34D399"
  coral_armed_delete_ring: "#FB7185"
  carbon_slate_finish: "#0E1117"
  midnight_indigo_finish: "#070918"
  studio_alabaster_finish: "#F5F7FA"
typography:
  tag_chip_labels_drawer_headings: { family: "Space Grotesk", weights: [500, 600, 700] }
  search_input_suggestion_rows: { family: "Inter", weights: [400, 500, 600] }
  counters_keycaps_tsx_code: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "Full-bleed 100dvh centered flexbox gallery stage positioning one sculptural multi-select combobox assembly at ~58% viewport width on 1440×900 desktop (width clamp(620px, 58vw, 840px); tag input well min-height 68px with 12px 16px internal padding and 10px chip gap; floating suggestion popover anchored 10px directly below at matching full width with 4 crisp 48px rows so the entire open assembly sits optically balanced with generous pitch-obsidian breathing room above and below). On 390×844 mobile, the assembly fits cleanly inside width calc(100vw - 24px) with wrapping tag chips (min-height 36px, generous tap targets) and compact 44px suggestion rows maintaining strictly 0px horizontal overflow; 20px inset corner clearance for the bottom-right floating pill."
radius: "22px continuous outer radius for the sculptural combobox glass chassis and floating suggestion popover; full pill (9999px) for every tactile color-coded tag chip, selected-count badge, and bottom-right floating corner pill; 12px for active suggestion row highlights; 22px for the floating Controls popover; 16px left radius for the slide-over Code drawer."
---

# Spring Multi-Select Tag Input — Design System

## Overview
A pure-stage minimalist atomic UI component studio showcasing one generously scaled (~58% desktop viewport width) sculptural interactive multi-select tag combobox for [BRAND] dead-center on a pure deep pitch obsidian (#040507) 100dvh canvas: pre-populated with 3 tactile color-coded workspace tags ([TAG_ONE], [TAG_TWO], [TAG_THREE]), a live inline fuzzy search input with a crisp floating suggestion popover showing 4 matching tags right on initial paint, Hooke's-law spring enter/exit physics on add and remove, double-backspace highlight-to-delete arming, custom tag creation on Enter, gesture-gated Web Audio tactile click acoustics, and ONE sleek collapsed bottom-right floating pill (Controls | Code, <= 40px tall) opening a unified 4-finish switcher, live spring physics sliders, SFX toggle, and 1-click Copy TSX drawer.

- Audience: [AUDIENCE] building tactile keyboard-first tag inputs, workspace filter comboboxes, and precision dark/light UI kits in React 19 and Tailwind CSS 4.
- Tone: Machined, nocturnal, optical-glass crisp, and physically damped — like precision dark-anodized studio hardware floating in silent black air.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Pure Pitch Obsidian** `#040507` — Default full-bleed 100dvh pitch-black studio canvas with abundant uninterrupted gallery whitespace
- **Combobox Glass Chassis** `#0C0F16` — Elevated dark obsidian frosted-glass well of the multi-select tag input and floating suggestion popover
- **Recessed Surface Hover** `#151A25` — Active keyboard/hover row highlight inside the suggestion popover and subtle recessed control wells
- **Optical Specular White** `#F8FAFC` — Primary input text, active suggestion labels, specular top rim peak, and drawer titles (>18:1 contrast on #040507)
- **Platinum Secondary Ink** `#8B95A7` — Input placeholder, suggestion category metadata, and tabular tag counters (>5.8:1 WCAG AA contrast)
- **Cyan Tag Accent** `#38BDF8` — Status dot, hairline chip border tint, and luminous match glow for [TAG_ONE] and Systems tags
- **Violet Tag Accent** `#A78BFA` — Status dot, hairline chip border tint, and focus rim tint for [TAG_TWO] and Runtime tags
- **Amber Tag Accent** `#FBBF24` — Status dot and warm optical chip border tint for [TAG_THREE] and Motion tags
- **Emerald Tag Accent** `#34D399` — Status dot and chip tint for Infrastructure, Sync, and newly created custom tags
- **Coral Armed Delete Ring** `#FB7185` — High-visibility double-backspace armed warning outline and subtle pulse tint on the final tag before deletion
- **Carbon Slate Finish** `#0E1117` — Alternate brushed dark graphite studio canvas paired with #171C26 well and cool silver specular rim
- **Midnight Indigo Finish** `#070918` — Alternate deep twilight studio canvas paired with #111630 glass chassis and #818CF8 cobalt-violet optical rim
- **Studio Alabaster Finish** `#F5F7FA` — Alternate daylight studio canvas paired with #FFFFFF porcelain glass chassis, #0F172A deep ink, and rich high-contrast tag pills

## Typography
- **Tag Chip Labels & Drawer Headings** — Space Grotesk (OFL), weights 500/600/700. Self-host the font files.
- **Search Input & Suggestion Rows** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **Counters, Keycaps & TSX Code** — JetBrains Mono (OFL), weights 400/500. Self-host the font files.

## Layout
- Spacing system: Full-bleed 100dvh centered flexbox gallery stage positioning one sculptural multi-select combobox assembly at ~58% viewport width on 1440×900 desktop (width clamp(620px, 58vw, 840px); tag input well min-height 68px with 12px 16px internal padding and 10px chip gap; floating suggestion popover anchored 10px directly below at matching full width with 4 crisp 48px rows so the entire open assembly sits optically balanced with generous pitch-obsidian breathing room above and below). On 390×844 mobile, the assembly fits cleanly inside width calc(100vw - 24px) with wrapping tag chips (min-height 36px, generous tap targets) and compact 44px suggestion rows maintaining strictly 0px horizontal overflow; 20px inset corner clearance for the bottom-right floating pill.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% code-crafted dark optical-glass geometry, layered specular bezel gradients, color-coded translucent chip surfaces, and crisp Lucide vector glyphs — zero photographs, zero raster bitmaps, and zero external URLs.

## Shapes
- Border radius: 22px continuous outer radius for the sculptural combobox glass chassis and floating suggestion popover; full pill (9999px) for every tactile color-coded tag chip, selected-count badge, and bottom-right floating corner pill; 12px for active suggestion row highlights; 22px for the floating Controls popover; 16px left radius for the slide-over Code drawer. (token: `full`)

## Components
- Pure Pitch Obsidian Stage & Sculptural Multi-Select Tag Combobox (Full-bleed 100dvh flexbox stage centering the combobox wrapper (width clamp(620px, 58vw, 840px) on desktop >=768px; width calc(100vw - 24px) on 390×844 mobile with 0px horizontal overflow). The combobox input well uses flex-wrap items-center gap-2.5 px-4 py-3 min-h-[68px] rounded-[22px] border border-white/12 bg-[#0C0F16]/90 backdrop-blur-2xl shadow-[0_24px_70px_rgba(0,0,0,0.65)] with a 1px pointer-tracked optical top specular rim.)
- Floating Live Autocomplete Suggestion Popover (Positioned cleanly 10px below the combobox well at matching full width (rounded-[22px] p-2 border border-white/10 bg-[#0C0F16]/95 backdrop-blur-2xl shadow-[0_28px_80px_rgba(0,0,0,0.75)]). Renders up to 4 spacious interactive option rows (min-h-[46px] px-3.5 rounded-[12px]) with WAI-ARIA listbox/option semantics, color dot, title with matched-substring spans, right-aligned category tag, and touch-hidden .kbd-hint '↵' badge on the keyboard-active row, plus a hairline 34px micro-footer showing '↑↓ navigate · ↵ add or create · ⌫×2 remove' (hidden on touch via .kbd-hint).)
- Bottom-Right Collapsed Floating Pill (Fixed bottom-5 right-5 z-30 inline-flex h-[38px] items-center rounded-full border border-white/12 bg-[#0C0F16]/80 backdrop-blur-xl shadow-[0_10px_32px_rgba(0,0,0,0.55)] adapting smoothly across all four studio finishes.)
- Floating Controls Glass Popover (Fixed bottom-[68px] right-5 z-40 w-[312px] max-w-[calc(100vw-24px)] rounded-[22px] p-4 border backdrop-blur-2xl shadow-[0_24px_64px_rgba(0,0,0,0.65)]. Dismisses cleanly on Escape or clicking outside.)
- Copy TSX Slide-Over Code Drawer (Fixed right-0 top-0 bottom-0 z-50 w-full max-w-[540px] flex flex-col border-l backdrop-blur-2xl over a subtle translucent scrim; header displays 'SpringMultiSelectTagInput.tsx', 1-click Copy TSX button, and Close button above a cleanly scrollable monospace code viewport.)

## Do's and Don'ts
- Don't: Do NOT render any full-width top navbar, studio header, permanent open multi-row control or preset deck, permanent open code bar, or footer anywhere on the live stage.
- Don't: Do NOT render any 'VibeFather' or 'Template by VibeFather' credit text, badge, or link anywhere in the live UI — omit [CREDIT] rendering on this pure-stage atomic component.
- Don't: Do NOT add duplicate dark/light or theme toggles — keep ONLY the single unified 4-finish switcher inside the collapsed Controls popover.
- Don't: Do NOT use real brand names, trademarks, proprietary app icons, commercial hardware silhouettes, or any calendar dates or copyright years anywhere in the UI, tags, or sample data.
- Don't: Do NOT load any external CDN stylesheets, scripts, analytics, audio files, or remote fonts; self-host every font via Fontsource and bundle locally with Vite base: './' and build.sourcemap: false.
- Don't: Do NOT use real external URLs on interactive elements; use native button/input elements for combobox controls, and href='#' only if an anchor element is ever needed.
- Don't: Do NOT initialize or trigger Web Audio before the first user pointer or keyboard gesture, and never ship external .mp3 or .wav audio files.
- Don't: Do NOT show keyboard shortcut badges on touch devices — hide all .kbd-hint badges under @media (hover: none), (pointer: coarse).
- Don't: Do NOT allow any horizontal overflow at 390×844 mobile or 1440×900 desktop, and never gate initial combobox or popover visibility behind scroll or IntersectionObserver opacity-0 animations.
- Don't: Do NOT import demo chrome (FloatingCornerPill, ControlsPopover, CodeDrawer) inside the standalone SpringMultiSelectTagInput component or exported Copy TSX module.
- Don't: Do NOT include any backend code, API calls, source maps, or restricted third-party UI kit code.

## Motion
- Hooke's-law spring tag enter/exit: inserting a tag via click or Enter launches a real-time JS spring animation (default stiffness 340, damping 24, bounce scale 1.0x) scaling the chip cleanly from 0.78 to 1.0 with slight elastic overshoot; removing a chip springs its scale and width smoothly down to 0 over 170ms before unmounting so sibling tags glide effortlessly into place.
- Double-backspace arm-to-delete feedback: pressing Backspace while the text input is empty arms the rightmost tag chip with a crisp #FB7185 coral halo and a subtle 220ms damped horizontal micro-shake; pressing Backspace again removes the chip immediately, while typing or blurring disarms cleanly.
- Optical specular top rim tracking: a 1px luminous hairline along the upper bezel of the combobox chassis dynamically follows pointer X coordinates (--rim-x) at 60fps and softly blooms with a cyan-violet focus aura while typing.
- Floating autocomplete popover spring glide: opening or toggling the suggestion tray animates translateY (-8px -> 0px), scale (0.985 -> 1.0), and opacity smoothly via spring interpolation, with instant highlight transitions as ArrowUp/ArrowDown moves across rows.
- Gesture-gated Web Audio tactile SFX: Web Audio API synthesizes subtle micro-mechanical sounds strictly after first user gesture — a crisp upward dual-tone pop on tag add, a soft muted click when arming backspace, a gentle downward release on tag remove, and a warm harmonic two-note chime on custom tag creation — with instant mute toggle in Controls.
- Reduced-motion discipline: under prefers-reduced-motion: reduce, spring overshoot, chip pop-bounce, and armed-backspace shake collapse gracefully into crisp 110ms direct opacity and border transitions.

## Imagery
100% code-crafted dark optical-glass geometry, layered specular bezel gradients, color-coded translucent chip surfaces, and crisp Lucide vector glyphs — zero photographs, zero raster bitmaps, and zero external URLs.

## Tone
Machined, nocturnal, optical-glass crisp, and physically damped — like precision dark-anodized studio hardware floating in silent black air.

---
— Prompt by VibeFather · https://vibefather.ai/t/spring-multi-select-tag-input · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
