---
name: "Spring Command Palette Dialog"
rounded: "full"
colors:
  carbon_obsidian: "#0B0E14"
  elevated_slate_chassis: "#131720"
  cobalt_signal: "#2563EB"
  sky_phosphor: "#60A5FA"
  teal_confirm: "#10B981"
  amber_drill_badge: "#F59E0B"
  porcelain_stone: "#F4F6FA"
  hairline_border_slate: "#262E3F"
  cloud_ink: "#F1F5F9"
  muted_telemetry_slate: "#94A3B8"
typography:
  studio_header_brand_dialog_headings_empty_state_titles: { family: "Plus Jakarta Sans", weights: [500, 600, 700] }
  search_input_command_row_labels_descriptions_controls: { family: "Inter", weights: [400, 500, 600] }
  shortcut_keycap_chips_breadcrumb_counts_relative_timestamps_tsx_code_viewer: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Viewport-centered atomic studio composition: min-h-dvh flex column with a compact 56px top bar, spacious centered dialog stage (px-3 sm:px-6, py-4 sm:py-8) hosting a max-w-[640px] w-full open palette dialog, and a tight max-w-[640px] w-full control dock anchored cleanly beneath so both the live palette and Copy TSX remain easily accessible at 1440x900 desktop and 390x844 mobile."
radius: "Command palette outer dialog 20px (rounded-2xl), gliding active highlight row 12px (rounded-xl), breadcrumb & filter chips 9999px full pills, shortcut keycaps 6px (rounded-md), control dock 16px, slide-up code drawer top corners 24px."
---

# Spring Command Palette Dialog — Design System

## Overview
A museum-grade standalone atomic UI component studio for [BRAND] spotlighting one generously scaled, centered Spring Command Palette Dialog that renders OPEN and immediately interactive on first paint. Features real-time fuzzy search with highlighted matched characters, a shared-layout spring gliding active highlight row, nested drill-down sub-pages (Themes, Shortcuts, Recent) with animated breadcrumbs and Escape/Backspace step-back, touch-aware keyboard shortcut chips, gesture-gated Web Audio navigation ticks, a single unified Obsidian/Porcelain/Glass backdrop theme switcher, live spring/density studio controls, and a slide-up copyable shadcn-compatible React TSX drawer.

- Audience: Frontend engineers, design engineers, and developer-tools teams crafting keyboard-first command launchers and high-craft interactive dialogs in React.
- Tone: Precision Swiss instrument craft: calm, crisp, velvety studio depth, responsive tactile spring physics, zero visual clutter.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Carbon Obsidian** `#0B0E14` — Default Obsidian Studio calm matte canvas background
- **Elevated Slate Chassis** `#131720` — Command palette dialog container surface in Obsidian mode with crisp 1px top hairline
- **Cobalt Signal** `#2563EB` — Primary accent ([ACCENT_HEX]) for active row left accent rail, fuzzy character match highlight, and primary Copy TSX action
- **Sky Phosphor** `#60A5FA` — High-contrast dark-mode fuzzy match text tint and soft ambient studio vignette glow
- **Teal Confirm** `#10B981` — Executed command toast indicator, active theme checkmark, and audio-enabled LED dot
- **Amber Drill Badge** `#F59E0B` — Sub-page navigation chevrons, Recent activity accent dot, and active shortcut test pulse
- **Porcelain Stone** `#F4F6FA` — Porcelain Daylight studio backdrop paired with pure #FFFFFF palette surface and #0F172A graphite ink
- **Hairline Border Slate** `#262E3F` — Crisp 1px structural borders, search input divider, and subtle keycap outlines on dark surfaces
- **Cloud Ink** `#F1F5F9` — Primary WCAG AA high-contrast command labels on dark and glass surfaces
- **Muted Telemetry Slate** `#94A3B8` — Command descriptions, group headers, result counts, and quiet studio labels

## Typography
- **Studio header brand, dialog headings & empty state titles** — Plus Jakarta Sans (OFL), weights 500/600/700. Self-host the font files.
- **Search input, command row labels, descriptions & controls** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **Shortcut keycap chips, breadcrumb counts, relative timestamps & TSX code viewer** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Viewport-centered atomic studio composition: min-h-dvh flex column with a compact 56px top bar, spacious centered dialog stage (px-3 sm:px-6, py-4 sm:py-8) hosting a max-w-[640px] w-full open palette dialog, and a tight max-w-[640px] w-full control dock anchored cleanly beneath so both the live palette and Copy TSX remain easily accessible at 1440x900 desktop and 390x844 mobile.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% code-drawn vector and CSS optical surfaces: geometric [BRAND] prism-command inline SVG mark, crisp Lucide icons, velvety low-contrast radial studio depth (strictly zero hard-edged gradient ribbons or stripes), subtle 24px micro-dot studio field, and custom pure-TS syntax-highlighted code drawer. Zero external images or stock bitmaps.

## Shapes
- Border radius: Command palette outer dialog 20px (rounded-2xl), gliding active highlight row 12px (rounded-xl), breadcrumb & filter chips 9999px full pills, shortcut keycaps 6px (rounded-md), control dock 16px, slide-up code drawer top corners 24px. (token: `full`)

## Components
- Minimal Studio Header Bar (Sticky/top h-14 max-w-[1040px] w-full mx-auto px-3 sm:px-6 flex items-center justify-between gap-2 with subtle hairline bottom rule. On 390px mobile, uses compact pill labels so Brand + Theme Switcher + Sound + Copy TSX sit cleanly with zero horizontal overflow.)
- Calm Studio Canvas & Open Spring Command Palette Dialog (Flex-1 centered stage container keeping the full open Command Palette Dialog visually dominant and immediately usable above the fold at 1440x900 desktop and fitting cleanly within 390x844 mobile with >= 44px touch-friendly command rows and zero horizontal scroll.)
- Compact Physics & Demo Control Dock (Centered rounded-2xl surface matching the active studio theme with crisp 1px border. Desktop renders neatly in a compact two-row or balanced flex strip; 390px mobile stacks cleanly into touch-friendly >= 44px pill groups with zero horizontal overflow.)
- Slide-Up Copyable shadcn TSX Drawer (Fixed bottom overlay sheet with soft translucent scrim, sticky tab & copy header, and self-contained horizontal scroll inside the JetBrains Mono `<pre>` viewer; closes via Escape, scrim tap, or close button.)

## Do's and Don'ts
- Don't: NEVER render the Command Palette closed on initial load; the centered Cmd+K dialog MUST be OPEN and immediately interactive on first paint.
- Don't: NEVER create hard-edged gradient ribbons, neon diagonal stripes, or busy animated mesh bands in the studio backdrop; keep all three backdrops (Obsidian, Porcelain, Glass) calm, velvety, and refined.
- Don't: NEVER render duplicate theme or backdrop switchers across the header and control dock; keep ONE unified 3-way backdrop switcher in the header that stays 1:1 synced with the palette's nested Themes sub-page.
- Don't: NEVER show desktop keyboard shortcut keycap chips or keyboard legends on touch/coarse-pointer devices; hide them cleanly with both Tailwind hidden sm:inline-flex and @media (hover: none), (pointer: coarse).
- Don't: NEVER display 'VibeFather' or 'Template by VibeFather' anywhere in the demo UI, header, command rows, action toasts, copyable TSX snippets, or footer.
- Don't: NEVER include any external CDN URLs (cdn.jsdelivr.net, unpkg.com, cdnjs.cloudflare.com, esm.sh, fonts.googleapis.com, fonts.gstatic.com) anywhere in index.html, TypeScript, CSS, comments, or copyable TSX snippet strings.
- Don't: NEVER use href='./' or bare directory links; use semantic <button type='button'> elements or href='#' with event.preventDefault().
- Don't: NEVER use real productivity launcher, issue tracker, OS spotlight, or code editor brand names, commercial OS traffic-light window dots, or calendar dates/years (use relative labels like '2m ago' only).
- Don't: NEVER autoplay Web Audio on load or load external audio files; synthesize optional mechanical ticks and chimes strictly via Web Audio API after an explicit user click, with a clear top-bar mute/unmute toggle.
- Don't: NEVER emit production source maps (build.sourcemap: false), never hide content with clip-path + IntersectionObserver, and ensure zero console errors and zero horizontal overflow at both 1440x900 desktop and 390x844 mobile.

## Motion
- Dialog open/close uses calibrated spring scale and opacity physics (initial open immediately on first paint; Cmd+K or Esc toggles smoothly between scale 0.96 / y 8px and settled scale 1).
- Shared-layout gliding active highlight row (layoutId="palette-active-row") with a 2px Cobalt Signal left rail tracks ArrowUp, ArrowDown, Home, End, and pointer hover smoothly under selectable spring profiles: Snappy (stiffness 520, damping 36), Elastic (360, 22), and Silky (260, 28).
- Nested sub-page drill-down (Root -> Themes / Shortcuts / Recent) animates list content with a subtle directional horizontal slide (x: +16px -> 0 on push, -16px -> 0 on pop) while an animated breadcrumb pill springs into the search bar.
- Selecting an executable command plays a crisp 140ms row confirmation flash, triggers an optional subtle Web Audio chime, and slides a refined execution toast cleanly above the dock.
- Optional Web Audio API engine synthesizes ultra-soft mechanical ticks on arrow movement, a muted double-click on sub-page push/pop, and a gentle harmonic chime on action run — initialized strictly on first user gesture with an explicit mute/unmute toggle in the top bar.
- Full prefers-reduced-motion compliance replaces slide and spring travel with crisp instant highlights and opacity transitions.

## Imagery
100% code-drawn vector and CSS optical surfaces: geometric [BRAND] prism-command inline SVG mark, crisp Lucide icons, velvety low-contrast radial studio depth (strictly zero hard-edged gradient ribbons or stripes), subtle 24px micro-dot studio field, and custom pure-TS syntax-highlighted code drawer. Zero external images or stock bitmaps.

## Tone
Precision Swiss instrument craft: calm, crisp, velvety studio depth, responsive tactile spring physics, zero visual clutter.

---
— Prompt by VibeFather · https://vibefather.ai/t/spring-command-palette-dialog · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
