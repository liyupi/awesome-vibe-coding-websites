---
name: "Mobile Context Long-Press Peek Menu"
rounded: "full"
colors:
  obsidian_studio_canvas: "#090B10"
  precision_card_charcoal: "#10131B"
  smoked_glass_sheet: "#171C28"
  specular_rim_hairline: "#273044"
  luminous_snow_text: "#F8FAFC"
  slate_steel_muted: "#94A3B8"
  precision_cyan_accent: "#38BDF8"
  indigo_prism_glow: "#818CF8"
  verified_emerald: "#34D399"
  destructive_rose: "#FB7185"
typography:
  library_heading_lifted_media_title_and_context_sheet_action_labels: { family: "Plus Jakarta Sans Variable", weights: [500, 600, 700] }
  collection_subtitles_toast_feedback_copy_and_stage_drawer_controls: { family: "Inter Variable", weights: [400, 500, 600] }
  media_format_specs_durations_file_sizes_hold_ms_counters_and_tsx_css_code_snippets: { family: "JetBrains Mono Variable", weights: [400, 500, 600] }
spacing: "Full-viewport centered zero-chrome obsidian studio stage (min-h-[100dvh] w-full flex items-center justify-center px-4 py-6 on 390px mobile, p-8 on 1440px desktop) with strict 0px horizontal overflow. Centered dark precision workspace card constrained to w-full max-w-[392px] h-[640px] max-h-[82dvh] relative overflow-hidden with 20px outer padding, 12px 2x2 media tile grid gap, lifted preview tile centered cleanly above a 256px-wide translucent grouped action sheet with >=44px tall action rows."
radius: "Workspace container 28px (rounded-[28px]), media tiles 18px (rounded-[18px]), lifted peek preview tile 22px (rounded-[22px]), translucent action sheet groups 18px (rounded-[18px]), floating toast pill full pill (9999px), and corner Controls/Code pill full pill (9999px)."
---

# Mobile Context Long-Press Peek Menu — Design System

## Overview
A standalone, zero-chrome Mobile Long-Press / Tap-to-Peek Context Menu UI component for [BRAND] inside '[LIBRARY_TITLE]' (spotlighting '[FEATURED_ASSET]' · [ASSET_SPEC]) centered cleanly on a sleek obsidian studio canvas (#090B10). Opens directly in its signature active Peek state lifting the focused media tile with spring elevation, blurred frosted backdrop, subtle haptic ripple + Web Audio micro-thump, and a translucent smoked-glass grouped action sheet (Pin / Share / Duplicate / Archive / Delete), paired with ONE compact dark-glass Controls & Code pill strictly at fixed bottom-4 right-4 tagged with data-vf-stage-chrome.

- Audience: Mobile interaction designers, dark-mode frontend engineers, and design-system teams building native-feeling long-press peek overlays and translucent grouped context menus.
- Tone: Sleek obsidian glass, precision dark SaaS craft, crisp specular rim lighting, tactile spring elevation, and restrained haptic feedback.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Obsidian Studio Canvas** `#090B10` — Pure deep zero-chrome dark studio canvas framing the mobile media workspace cleanly
- **Precision Card Charcoal** `#10131B` — Elevated dark-mode mobile workspace container backdrop with crisp subtle 1px glass perimeter
- **Smoked Glass Sheet** `#171C28` — Translucent grouped context action sheet surface (rgba(23,28,40,0.82) with backdrop-blur-2xl) and specular inner top highlight
- **Specular Rim Hairline** `#273044` — 1px precision borders around media tiles, grouped menu dividers, and elevated focus rings
- **Luminous Snow Text** `#F8FAFC` — Primary media filenames, context menu action labels, and high-contrast WCAG AAA headlines
- **Slate Steel Muted** `#94A3B8` — Monospace technical specs, file durations, inactive action icons, and subtle press hints
- **Precision Cyan Accent** `#38BDF8` — Lifted tile haptic ripple pulse, Pin active badge, long-press hold progress arc, and primary focus highlights
- **Indigo Prism Glow** `#818CF8` — Secondary luminous refraction tint across dark studio SVG media tiles and active hover gleams
- **Verified Emerald** `#34D399` — Share copied / Duplicated / Restored confirmation toast dot and archived badge indicator
- **Destructive Rose** `#FB7185` — Separated Delete action label, crimson icon tint, and subtle destructive hover wash inside the grouped sheet

## Typography
- **Library heading, lifted media title, and context sheet action labels** — Plus Jakarta Sans Variable (OFL), weights 500/600/700. Self-host the font files.
- **Collection subtitles, toast feedback copy, and stage drawer controls** — Inter Variable (OFL), weights 400/500/600. Self-host the font files.
- **Media format specs, durations, file sizes, hold ms counters, and TSX/CSS code snippets** — JetBrains Mono Variable (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Full-viewport centered zero-chrome obsidian studio stage (min-h-[100dvh] w-full flex items-center justify-center px-4 py-6 on 390px mobile, p-8 on 1440px desktop) with strict 0px horizontal overflow. Centered dark precision workspace card constrained to w-full max-w-[392px] h-[640px] max-h-[82dvh] relative overflow-hidden with 20px outer padding, 12px 2x2 media tile grid gap, lifted preview tile centered cleanly above a 256px-wide translucent grouped action sheet with >=44px tall action rows.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% pure code-drawn luminous dark-studio procedural SVG media tile art across all 4 library items (1: Nocturne Horizon — deep twilight cyan/indigo light-wave cinema frame; 2: Prism Caustics — iridescent glass refraction arcs on obsidian; 3: Monolith Pulse — architectural slate beam geometry with subtle amber horizon slit; 4: Velvet Synth — harmonic oscilloscope glow curves in indigo & emerald), with crisp subtle play/waveform micro-badges and zero external raster photos or URLs.

## Shapes
- Border radius: Workspace container 28px (rounded-[28px]), media tiles 18px (rounded-[18px]), lifted peek preview tile 22px (rounded-[22px]), translucent action sheet groups 18px (rounded-[18px]), floating toast pill full pill (9999px), and corner Controls/Code pill full pill (9999px). (token: `full`)

## Components
- Zero-Chrome Obsidian Studio Stage (Full-viewport centered flex stage (min-h-[100dvh] w-full flex items-center justify-center overflow-x-hidden px-4 py-6 sm:p-8) framing ONLY the standalone dark mobile media workspace card (w-full max-w-[392px] h-[640px] max-h-[82dvh], strict 0px horizontal overflow at 390x844 and 1440x900).)
- Precision Dark 2x2 Media Library Grid (20px padded interior workspace with a compact 52px header and 2-column responsive tile grid (`grid-cols-2 gap-3`), each tile displaying a 4:3 procedural SVG preview above its filename and monospace spec.)
- Lifted Peek Preview Tile & Haptic Pulse Ring (Centered elevated spotlight stack inside the workspace overlay (`w-[268px] rounded-[22px] overflow-hidden shadow-[0_28px_70px_rgba(0,0,0,0.68)]`) positioned cleanly above the grouped action sheet with zero overlap or clipping.)
- Translucent Smoked-Glass Grouped Action Sheet (Centered 268px-wide two-group translucent stack directly below the lifted tile; every action row is a full-width >=44px button (`px-4 h-[44px] flex items-center justify-between`) with crisp left label and right-aligned 17px Lucide icon.)
- Floating Corner Controls & Code Chrome (Outer wrapper strictly `fixed bottom-4 right-4 z-50` with `data-vf-stage-chrome`; upward-opening obsidian frosted glass drawers (`w-[324px]` for Controls, `w-[460px]` for Code, `max-w-[calc(100vw-32px)]`) with Escape and outside-click dismiss.)

## Do's and Don'ts
- Don't: Do NOT add any outer page header, hero title, navbar, marketing copy, description paragraph, or page footer outside the centered standalone dark workspace card on the #090B10 canvas.
- Don't: Do NOT omit the data-vf-stage-chrome attribute on the fixed bottom-4 right-4 Controls/Code pill wrapper and its open drawers.
- Don't: Do NOT place 'Template by VibeFather' or any VibeFather credit directly on the #090B10 obsidian studio canvas; tuck the optional [CREDIT] link strictly inside the bottom footer of the Controls drawer.
- Don't: Do NOT draw a fake commercial smartphone bezel, notch, Dynamic Island, or mobile OS status bar around the component.
- Don't: Do NOT use test-harness labels or placeholder filenames (e.g., 'Sample Tile 1', 'Peek Demo'); keep all media library copy sleek and studio-authentic.
- Don't: Do NOT use any real mobile OS, cloud drive, photo app, or creative suite brand names anywhere in copy, code, or comments.
- Don't: Do NOT display any calendar years, calendar dates, or wall-clock calendar timestamps anywhere on the frontend UI — display only technical specs and media durations such as '4K RAW · 01:42 · 186 MB'.
- Don't: Do NOT load external raster photos, audio files, or CDN fonts, or emit source maps in dist/; synthesize optional haptic pulse audio purely via Web Audio API after user interaction and ensure strict 0px horizontal overflow at 390x844 mobile and 1440x900 desktop.

## Motion
- Pressing and holding any media tile gently compresses it (`scale: 0.96`) while sweeping a sleek 2px Precision Cyan radial hold ring around its corner dot; upon crossing the hold threshold (default 350ms) or single Tap-to-Peek, the tile springs smoothly upward (`scale: 1.045`, stiffness 460, damping 32) as a concentric optical haptic pulse ring expands and fades outward over 420ms
- Opening the Peek Menu simultaneously fades in the dark frosted backdrop scrim (`backdrop-blur-md bg-[#090B10]/70`) and recesses the underlying 2x2 media grid (`scale: 0.965`) over 220ms
- The grouped translucent smoked-glass action sheet springs out from directly beneath the lifted tile (`origin-top`, initial `scale: 0.92, y: -10, opacity: 0` -> `scale: 1, y: 0, opacity: 1`, stiffness 520, damping 34) with crisp 24ms staggered row reveal
- Triggering Pin, Share, Duplicate, Archive, or Delete gives a subtle 140ms tactile row flash, smoothly dismisses the Peek overlay back to the grid, updates the live grid state (showing a crisp Cyan Pin badge, duplicated tile entry, archived dimmer, or smooth removal), and raises a compact dark-glass Undo/confirmation toast inside the workspace
- All spring lifts, haptic ripple rings, and backdrop blurs strictly respect prefers-reduced-motion: reduce with clean instant transitions

## Imagery
100% pure code-drawn luminous dark-studio procedural SVG media tile art across all 4 library items (1: Nocturne Horizon — deep twilight cyan/indigo light-wave cinema frame; 2: Prism Caustics — iridescent glass refraction arcs on obsidian; 3: Monolith Pulse — architectural slate beam geometry with subtle amber horizon slit; 4: Velvet Synth — harmonic oscilloscope glow curves in indigo & emerald), with crisp subtle play/waveform micro-badges and zero external raster photos or URLs.

## Tone
Sleek obsidian glass, precision dark SaaS craft, crisp specular rim lighting, tactile spring elevation, and restrained haptic feedback.

---
— Prompt by VibeFather · https://vibefather.ai/t/mobile-context-long-press-peek-menu · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
