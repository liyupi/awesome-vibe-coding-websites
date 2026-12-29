---
name: "Luxury World Horology Clock Dial"
rounded: "full"
colors:
  deep_obsidian_bronze: "#0A0908"
  guilloche_espresso_slate: "#13110F"
  smoked_bronze_well: "#1C1814"
  champagne_gold_bright: "#F3DCA6"
  brushed_champagne_gold: "#D4AF6A"
  antique_bronze_shadow: "#7D5E29"
  moonlit_indigo_horizon: "#172033"
  ivory_lume_cream: "#F7F2E7"
  warm_taupe_muted: "#9C9080"
  horizon_silver_mist: "#CBD5E1"
typography:
  dial_atelier_inscription_active_city_title_controls_headings: { family: "Cormorant Garamond", weights: [500, 600, 700] }
  world_city_pills_day_night_badges_stage_chrome_labels: { family: "Inter", weights: [400, 500, 600] }
  tabular_hh_mm_ss_digital_readout_utc_offset_24h_numerals_tsx_code: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Full-viewport 100dvh centered flexbox studio stage positioning ONE cohesive luxury horology complication assembly dead-center on uniform #0A0908 with generous deep obsidian-bronze gallery breathing room on all four sides. At 1440x900 desktop, the centered assembly stays strictly within realistic sculptural widget dimensions: a 388px circular watch case (388x388px SVG with generous fine-crafted bezel and clickable city ring), a 20px vertical gap to a single compact 6-city chamfered selector row (width ~460px), and a 12px gap to a sleek recessed tabular digital readout pill (width ~410px, height 54px) — total resting widget footprint ~460px wide x 520px tall so the entire piece sits effortlessly inside 900px height with zero clipping and clean smart-camera framing. At 390x844 mobile, the watch scales crisply to min(336px, calc(100vw - 32px)) and the 6 city pills wrap cleanly into a balanced 3x2 grid with strictly 0px horizontal overflow. Outer bottom-right corner chrome pins strictly at 16px inset (bottom-4 right-4)."
radius: "9999px circular watch bezel case, digital readout pill, active city chips, and corner stage chrome capsule, 16px Controls popover, 14px left radius on Code drawer."
---

# Luxury World Horology Clock Dial — Design System

## Overview
A Pure Studio Stage standalone UI component for [BRAND] centered on a uniform deep obsidian-bronze solid canvas (#0A0908) with zero permanent headers, navbars, marketing copy, sidebars, or footers. Presents a museum-grade Swiss GMT world-timer watch complication widget featuring: (1) a precision layered SVG timepiece case with a brushed champagne-gold fluted bezel (#D4AF6A / #F3DCA6 / #8C6A2E), stepped rehaut chapter ring, radial guilloche obsidian dial (#12100E), subtle [BRAND] and [CALIBER_LABEL] dial inscriptions, applied champagne-gold faceted baton markers with warm lume inlays, and a [POWER_RESERVE] micro-arc indicator (strictly NO calendar date window or year); (2) a smooth 60fps requestAnimationFrame mechanical sweeping second hand with needle counterweight, paired with brushed dauphine hour and minute hands that smoothly spring-interpolate when switching timezones; (3) an interactive 24-city rotating world ring featuring all 24 global reference cities around the outer chapter band with 6 prominently interactive highlighted hubs (Zurich, Tokyo, New York, London, Singapore, Sydney) clickable both directly on the watch bezel ring and via compact chamfered obsidian-gold selector pills underneath; (4) an inner rotating 24-hour astronomical day/night horizon disc split into sunlit champagne-gold (#D4AF6A / #2C2314) and moonlit midnight-indigo (#141926 / #94A3B8) hemispheres that rotates accurately with the selected timezone; (5) a recessed tabular-nums digital readout pill beneath the watch displaying active city, UTC offset, live HH:MM:SS time, and DAY/NIGHT phase pill; and (6) optional subtle gesture-gated Web Audio mechanical escapement tick and bezel click synthesis, with Sound Mute, Controls popover, and a copyable shadcn/Tailwind React TypeScript Code drawer folded inside a bottom-right corner pill tagged with data-vf-stage-chrome.

- Audience: Design engineers, luxury digital studios, executive dashboard builders, and creative frontend developers seeking a tactile, horology-grade interactive world-time component.
- Tone: Quiet haute-horlogerie precision — brushed champagne gold, deep obsidian bronze, velvety mechanical physics, and refined serif-meets-tabular restraint.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Deep Obsidian Bronze** `#0A0908` — Full-bleed 100dvh uniform pure solid studio backdrop canvas with zero gradients or grid patterns
- **Guilloche Espresso Slate** `#13110F` — Primary watch dial face, recessed readout pill well, and city selector surface
- **Smoked Bronze Well** `#1C1814` — Stepped outer chapter ring bed, active city pill highlight, and corner chrome surface
- **Champagne Gold Bright** `#F3DCA6` — Fluted bezel specular ridges, faceted dauphine hand highlight, and active 12 o'clock triangle
- **Brushed Champagne Gold** `#D4AF6A` — Primary fluted bezel body, sweeping second hand, applied baton markers, and sunlit daytime arc
- **Antique Bronze Shadow** `#7D5E29` — Fluted bezel recessed troughs, subtle metallic rim bevels, and muted hairline rules
- **Moonlit Indigo Horizon** `#172033` — 24-hour night hemisphere arc background contrasting cleanly against sunlit champagne gold
- **Ivory Lume Cream** `#F7F2E7` — High-contrast digital HH:MM:SS readout, active city typography, and baton luminous inlays
- **Warm Taupe Muted** `#9C9080` — Non-selected world city lettering, UTC offset captions, and secondary control labels
- **Horizon Silver Mist** `#CBD5E1` — Crescent moon icon and night-arc 24-hour numeral accents

## Typography
- **Dial atelier inscription, active city title & Controls headings** — Cormorant Garamond (OFL), weights 500/600/700. Self-host the font files.
- **World city pills, day/night badges & stage chrome labels** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **Tabular HH:MM:SS digital readout, UTC offset, 24H numerals & TSX code** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Full-viewport 100dvh centered flexbox studio stage positioning ONE cohesive luxury horology complication assembly dead-center on uniform #0A0908 with generous deep obsidian-bronze gallery breathing room on all four sides. At 1440x900 desktop, the centered assembly stays strictly within realistic sculptural widget dimensions: a 388px circular watch case (388x388px SVG with generous fine-crafted bezel and clickable city ring), a 20px vertical gap to a single compact 6-city chamfered selector row (width ~460px), and a 12px gap to a sleek recessed tabular digital readout pill (width ~410px, height 54px) — total resting widget footprint ~460px wide x 520px tall so the entire piece sits effortlessly inside 900px height with zero clipping and clean smart-camera framing. At 390x844 mobile, the watch scales crisply to min(336px, calc(100vw - 32px)) and the 6 city pills wrap cleanly into a balanced 3x2 grid with strictly 0px horizontal overflow. Outer bottom-right corner chrome pins strictly at 16px inset (bottom-4 right-4).
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% precision procedural SVG haute-horlogerie case, 72-facet brushed champagne-gold fluted bezel, radial guilloche dial texture, astronomical sun/moon day-night horizon disc, faceted dauphine hands, and Lucide vector icons for chrome controls (zero photographs, zero external network assets).

## Shapes
- Border radius: 9999px circular watch bezel case, digital readout pill, active city chips, and corner stage chrome capsule, 16px Controls popover, 14px left radius on Code drawer. (token: `full`)

## Components
- Pure Obsidian-Bronze Studio Stage (min-h-[100dvh] w-full bg-[#0A0908] flex items-center justify-center p-4 sm:p-8 overflow-x-hidden relative.)
- Champagne-Gold Fluted Bezel & 24-City GMT Dial (Centered relative w-[336px] h-[336px] sm:w-[388px] sm:h-[388px] rounded-full shadow-[0_32px_70px_-18px_rgba(0,0,0,0.92),0_0_0_1px_rgba(212,175,106,0.22)].)
- Interactive World City Selector & Tabular Readout Pill (Flex column items-center gap-3.5 mt-5 w-full max-w-[468px]; city selector uses grid-cols-3 sm:flex sm:flex-wrap sm:justify-center gap-1.5; digital readout pill uses inline-flex items-center justify-between gap-4 rounded-full border border-[#2D251A] bg-[#13110F] px-5 py-2.5.)
- Corner Stage Chrome Pill (data-vf-stage-chrome) (Outer wrapper carries data-vf-stage-chrome and pins fixed bottom-4 right-4 z-30.)
- Floating Controls Popover & Copyable TSX Code Drawer (Controls popover: fixed bottom-[64px] right-4 z-40 w-[300px] max-w-[calc(100vw-24px)] rounded-[16px] border border-[#2D251A] bg-[#13110F] p-4 shadow-[0_24px_60px_-14px_rgba(0,0,0,0.88)]. Code drawer: fixed right-0 top-0 bottom-0 z-50 w-full max-w-[560px] flex flex-col border-l border-[#2D251A] bg-[#0B0A09] text-[#F7F2E7]; both close on Escape or outside click.)

## Do's and Don'ts
- Don't: Do NOT omit the exact HTML attribute data-vf-stage-chrome on the outer fixed bottom-right floating corner chrome wrapper (pinned at 16px inset via bottom-4 right-4).
- Don't: Do NOT render any permanent top navbar, page heading, marketing paragraph, sidebar, open toolbar, or page footer anywhere on the studio stage.
- Don't: Do NOT add background gradients, spotlights, grid patterns, or ambient radial glows across the default #0A0908 deep obsidian-bronze studio canvas; keep the outer studio backdrop strictly uniform pure solid #0A0908.
- Don't: Do NOT render any 'VibeFather' or 'Template by VibeFather' credit text, badge, or link anywhere in the live UI — omit [CREDIT] rendering on this pure-stage standalone component.
- Don't: Do NOT display any calendar dates, day-of-month date windows, or calendar years anywhere on the watch dial, digital readout pill, or exported code comments.
- Don't: Do NOT reference real luxury watchmaker trademarks, logos, coronets, or patented case shapes anywhere in the dial, UI, or code.
- Don't: Do NOT include external CDN URLs, Google Fonts links, third-party script URLs, or external audio files anywhere in HTML, CSS, JS, or inside the Code drawer's exported TSX string.
- Don't: Do NOT initialize or play Web Audio escapement ticks before the first direct user pointer or keyboard gesture.
- Don't: Do NOT allow horizontal overflow at 390x844 mobile or 1440x900 desktop, and never gate initial visibility behind scroll or IntersectionObserver opacity-0.

## Motion
- Smooth 60fps mechanical second hand sweep: continuous requestAnimationFrame angular rotation (or subtle 8Hz high-beat micro-pulse in Controls) gliding effortlessly across the obsidian guilloche dial.
- Spring-damped timezone complication shift: clicking any city on the 24-city ring or pill bar smoothly rotates the world city ring to 12 o'clock, sweeps the dauphine hour hand, and turns the 24-hour day/night horizon disc over ~520ms critically damped spring motion.
- Tactile bezel & city pill detents: 150ms chamfered gold rim highlight and crisp 0.98 press scale on interactive city markers and selector chips.
- Digital readout tabular transition: crisp zero-jitter tabular-nums seconds increment paired with smooth solar DAY/NIGHT badge crossfade.
- Gesture-gated Web Audio horology synthesis: delicate crown detent click on city switch and optional whisper-soft Swiss escapement tick loop honoring mute toggle and prefers-reduced-motion.

## Imagery
100% precision procedural SVG haute-horlogerie case, 72-facet brushed champagne-gold fluted bezel, radial guilloche dial texture, astronomical sun/moon day-night horizon disc, faceted dauphine hands, and Lucide vector icons for chrome controls (zero photographs, zero external network assets).

## Tone
Quiet haute-horlogerie precision — brushed champagne gold, deep obsidian bronze, velvety mechanical physics, and refined serif-meets-tabular restraint.

---
— Prompt by VibeFather · https://vibefather.ai/t/luxury-world-horology-clock-dial · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
