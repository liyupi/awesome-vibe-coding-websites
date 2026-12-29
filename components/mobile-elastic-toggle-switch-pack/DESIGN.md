---
name: "Mobile Elastic Toggle Switch Pack"
rounded: "full"
colors:
  studio_daylight_canvas: "#F5F7FA"
  frosted_porcelain_card: "#FFFFFF"
  glass_hairline_border: "#E2E8F0"
  recessed_switch_well: "#E9EEF5"
  obsidian_slate_ink: "#0F172A"
  muted_slate_copy: "#64748B"
  liquid_optical_cobalt: "#2563EB"
  sunlit_amber_gold: "#F59E0B"
  twilight_indigo: "#312E81"
  verified_sync_emerald: "#10B981"
typography:
  card_heading_preference_row_titles_and_drawer_headers: { family: "Plus Jakarta Sans Variable", weights: [500, 600, 700] }
  preference_subtitles_async_state_helper_copy_and_stage_controls: { family: "Inter Variable", weights: [400, 500, 600] }
  active_state_counters_latency_readouts_and_tsx_css_code_snippets: { family: "JetBrains Mono Variable", weights: [400, 500, 600] }
spacing: "Full-viewport centered zero-chrome bright studio stage (min-h-[100dvh] w-full flex items-center justify-center px-4 py-6 on 390px mobile, p-8 on 1440px desktop) with strict 0px horizontal overflow. Standalone frosted settings card constrained to w-full max-w-[396px] with 20px outer padding, 4 balanced preference rows each at >=64px height separated by 1px hairline dividers, and >=44px accessible interactive hit areas on every switch and header audio button."
radius: "Settings card 28px (rounded-[28px]), liquid-glass and async switch tracks full pill (9999px), mechanical detent rail 12px machined capsule (rounded-[12px]) with 9px thumb bevel, sun/moon pill full pill (9999px), audio pill full pill (9999px), and bottom-right Controls/Code pill full pill (9999px)."
---

# Mobile Elastic Toggle Switch Pack — Design System

## Overview
A standalone, zero-chrome Mobile Elastic Toggle Switch Pack UI component for [BRAND] presenting [CARD_TITLE] ([DEVICE_LABEL]) inside one crisp frosted-glass mobile settings card centered on a bright studio canvas (#F5F7FA). Showcases four distinct tactile spring switches with authentic preference copy—refractive liquid-glass pill, mechanical detent rail, sun/moon SVG icon morph, and async loading spinner commit toggle—with subtle Web Audio click synthesis and ONE compact floating Controls & Code pill strictly at fixed bottom-4 right-4 tagged with data-vf-stage-chrome.

- Audience: Mobile product designers, frontend interaction engineers, and design-system builders crafting tactile frosted-glass toggles and micro-interactions.
- Tone: Refractive frosted glass, sunlit architectural minimalism, precision mechanical tactility, playful elastic spring physics, and whisper-quiet audio craft.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Studio Daylight Canvas** `#F5F7FA` — Pure bright zero-chrome studio canvas letting the frosted glass settings card breathe cleanly
- **Frosted Porcelain Card** `#FFFFFF` — Translucent elevated settings card surface (rgba(255,255,255,0.84) with backdrop-blur-xl) and inner specular top bevel
- **Glass Hairline Border** `#E2E8F0` — Crisp 1px frosted card perimeter, hairline row dividers, and recessed mechanical track trim
- **Recessed Switch Well** `#E9EEF5` — Inactive switch track fill, machined detent slot recess, and subtle audio chip surface
- **Obsidian Slate Ink** `#0F172A` — Primary preference labels, card heading, active mechanical thumb core, and WCAG AAA text
- **Muted Slate Copy** `#64748B` — Secondary row subtitles, device zone caption, async status readout, and inactive labels
- **Liquid Optical Cobalt** `#2563EB` — Active refractive liquid-glass pill illumination, luminous specular gradient, and primary focus ring
- **Sunlit Amber Gold** `#F59E0B` — Active daylight Sun state track glow and radiating sun-core icon fill on the celestial morph toggle
- **Twilight Indigo** `#312E81` — Moon state night-sky track backdrop on the Sun/Moon icon morph switch with crisp starlight dots
- **Verified Sync Emerald** `#10B981` — Confirmed active state for the Async Loading Spinner toggle and active mechanical relay status LED

## Typography
- **Card heading, preference row titles, and drawer headers** — Plus Jakarta Sans Variable (OFL), weights 500/600/700. Self-host the font files.
- **Preference subtitles, async state helper copy, and stage controls** — Inter Variable (OFL), weights 400/500/600. Self-host the font files.
- **Active state counters, latency readouts, and TSX/CSS code snippets** — JetBrains Mono Variable (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Full-viewport centered zero-chrome bright studio stage (min-h-[100dvh] w-full flex items-center justify-center px-4 py-6 on 390px mobile, p-8 on 1440px desktop) with strict 0px horizontal overflow. Standalone frosted settings card constrained to w-full max-w-[396px] with 20px outer padding, 4 balanced preference rows each at >=64px height separated by 1px hairline dividers, and >=44px accessible interactive hit areas on every switch and header audio button.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% pure code-drawn frosted-glass vector UI: custom geometric [BRAND] emblem SVG, layered CSS refractive specular bevels and optical inner rims, custom SVG machined detent tick rail, custom animated Sun/Moon celestial SVG with twinkling stars, custom dual-arc async SVG spinner, and Lucide React iconography. Zero raster images, zero external audio files, and zero external URLs.

## Shapes
- Border radius: Settings card 28px (rounded-[28px]), liquid-glass and async switch tracks full pill (9999px), mechanical detent rail 12px machined capsule (rounded-[12px]) with 9px thumb bevel, sun/moon pill full pill (9999px), audio pill full pill (9999px), and bottom-right Controls/Code pill full pill (9999px). (token: `full`)

## Components
- Zero-Chrome Bright Studio Stage (Full-viewport centered flex stage (min-h-[100dvh] w-full flex items-center justify-center overflow-x-hidden px-4 py-6 sm:p-8) framing ONLY the standalone frosted mobile settings card (w-full max-w-[396px], strict 0px horizontal overflow at 390x844 and 1440x900).)
- Frosted Settings Card Header & Audio Toggle (Balanced flex header with 16px bottom padding and 1px frosted hairline rule (#E2E8F0) separating it cleanly from the four preference rows.)
- Row 1 — Refractive Liquid-Glass Pill Switch (Horizontal preference row (min-h-[68px], flex items-center justify-between gap-4) with clean left icon chip, two-line text stack, and right-aligned accessible role='switch' button (>=44px hit target).)
- Row 2 — Tactile Mechanical Detent Rail Switch (Horizontal preference row (min-h-[68px]) separated by a 1px hairline border; machined 64x32px rounded-[12px] recessed track with recessed inner shadow and crisp grip thumb.)
- Row 3 — Celestial Sun / Moon Icon Morph Switch (Horizontal preference row (min-h-[68px]) separated by a 1px hairline border; high-contrast animated SVG sun/moon thumb centered inside a full-pill track.)
- Row 4 — Async Loading Spinner Commit Switch (Horizontal preference row (min-h-[68px]) as the clean bottom row of the card with a 62x34px pill switch and embedded status dot beside the subtitle.)

## Do's and Don'ts
- Don't: Do NOT add any outer page header, hero heading, navbar, marketing copy, description paragraph, or page footer outside the centered standalone settings card on the #F5F7FA canvas.
- Don't: Do NOT omit the data-vf-stage-chrome attribute on the fixed bottom-4 right-4 Controls/Code pill wrapper and its open drawers.
- Don't: Do NOT place 'Template by VibeFather' or any VibeFather credit directly on the #F5F7FA studio canvas; tuck the optional [CREDIT] link strictly inside the bottom footer of the Controls drawer.
- Don't: Do NOT draw a fake commercial smartphone bezel, notch, Dynamic Island, or mobile OS status bar around the component.
- Don't: Do NOT use test-harness or showcase wording inside the card itself (such as 'Switch Variant 1', 'Demo Toggle', or 'Test Haptic'); keep all row labels authentic mobile product preferences.
- Don't: Do NOT use any real hardware, OS, audio, or smart-home brand names anywhere in copy, code, or comments.
- Don't: Do NOT display any calendar years, calendar dates, or wall-clock calendar timestamps anywhere on the frontend UI.
- Don't: Do NOT load external .mp3/.wav audio files, external CDN fonts, or emit source maps in dist/; synthesize all tactile clicks purely via Web Audio API after user interaction and ensure strict 0px horizontal overflow at 390x844 mobile and 1440x900 desktop.

## Motion
- Pressing and holding any switch elastically stretches the thumb width by +5px in the travel direction before releasing into a physical Motion spring overshoot (default Crisp: stiffness 520, damping 30, mass 0.85; Bouncy: stiffness 420, damping 19; Weighted: stiffness 320, damping 34)
- Liquid-Glass pill crossfades an inner optical highlight sheen and translucent refractive ring shadow around the floating glass thumb as it glides across the track
- Mechanical Detent Rail thumb snaps crisply across three engraved recessed center micro-ticks with a tight 140ms tactile bounce and ignites a recessed 5px indicator LED
- Sun/Moon Icon Morph rotates and morphs the SVG glyph 180deg between a radiating 8-ray sun and a sculpted crescent moon while twinkling miniature star dots fade in over the Twilight Indigo track
- Async Loading Spinner toggle locks pointer input for the configured commit delay (default 780ms), shrinks the inner thumb badge into a smooth 360deg rotating dual-arc SVG loader, then pops into its confirmed state with a crisp checkmark micro-flash
- All spring overshoots, sun-ray rotations, star twinkles, and spinner loops honor prefers-reduced-motion: reduce with clean instant state transitions

## Imagery
100% pure code-drawn frosted-glass vector UI: custom geometric [BRAND] emblem SVG, layered CSS refractive specular bevels and optical inner rims, custom SVG machined detent tick rail, custom animated Sun/Moon celestial SVG with twinkling stars, custom dual-arc async SVG spinner, and Lucide React iconography. Zero raster images, zero external audio files, and zero external URLs.

## Tone
Refractive frosted glass, sunlit architectural minimalism, precision mechanical tactility, playful elastic spring physics, and whisper-quiet audio craft.

---
— Prompt by VibeFather · https://vibefather.ai/t/mobile-elastic-toggle-switch-pack · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
