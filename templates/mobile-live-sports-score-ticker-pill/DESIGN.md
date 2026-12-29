---
name: "Mobile Live Sports Score Ticker Pill"
rounded: "full"
colors:
  obsidian_studio_void: "#090B10"
  precision_carbon_surface: "#11151E"
  machined_slate_well: "#171C28"
  anodized_precision_hairline: "#242B3B"
  electric_volt_pulse: "#C8FF2E"
  signal_cyan_counter: "#38BDF8"
  broadcast_live_crimson: "#FF4D6D"
  chalk_telemetry_ink: "#F5F7FB"
  brushed_graphite_meta: "#8B95A9"
typography:
  team_names_competition_badge_goal_banner_action_buttons_and_drawer_controls: { family: "Space Grotesk", weights: [500, 600, 700] }
  tabular_score_numerals_ticking_mm_ss_match_clock_possession_percentages_play_timestamps_and_tsx_code_inspector: { family: "JetBrains Mono", weights: [400, 500, 600, 700] }
spacing: "Optically centered zero-chrome dark studio composition (`min-h-screen w-full bg-[#090B10] flex items-center justify-center p-4 py-8 overflow-x-hidden`). The standalone floating island smoothly morphs between Compact Pill (`w-[min(324px,calc(100vw-32px))]`, `px-4 py-3`) and Expanded Breakdown Card (`w-[min(404px,calc(100vw-32px))]`, `p-5`) with generous dark studio margin all around, zero clipped edges, and >=44px touch targets on interactive controls at both 1440x900 desktop and 390x844 mobile."
radius: "9999px capsule border-radius in Compact Live Score Pill state morphing smoothly into 28px precision rounded chassis in Expanded Breakdown Card state; 14px recessed telemetry panels, 9999px status pills and possession bar, and 18px bottom-right floating Controls/Code popovers."
---

# Mobile Live Sports Score Ticker Pill — Design System

## Overview
A pure zero-chrome standalone Mobile Live Sports Score Ticker Pill UI component centered on an obsidian studio stage (#090B10) tracking [HOME_TEAM] ([HOME_CODE]) vs [AWAY_TEAM] ([AWAY_CODE]) in [LEAGUE_LABEL] ([PERIOD_LABEL]). The floating island fluidly morphs with spring easing between a sleek compact live-clock score pill and an expanded match breakdown card featuring custom geometric SVG club emblems, rolling tabular monospace score digits, period/quarter telemetry badge, animated possession bar, play-by-play live ticker, and simulated Goal/Point electric volt celebration pulses with gesture-unlocked Web Audio chimes — paired with ONE compact floating Controls and Code pill strictly at fixed bottom-4 right-4.

- Audience: Mobile product engineers, design system architects, and creative frontend developers crafting tactile live-activity pills, spring-morphing surfaces, and high-contrast dark telemetry UI in React and TypeScript.
- Tone: Precision dark SaaS meets electric volt fintech telemetry: razor-sharp 1px carbon bevels, luminous acid-volt accents, tabular broadcast clarity, and tactile spring physics.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Obsidian Studio Void** `#090B10` — Pure uniform zero-chrome full-viewport dark studio backdrop
- **Precision Carbon Surface** `#11151E` — Primary floating island shell in both compact pill and expanded breakdown card states
- **Machined Slate Well** `#171C28` — Recessed scoreboard cells, play-by-play ticker container, and subtle action pill surface
- **Anodized Precision Hairline** `#242B3B` — Crisp 1px structural island border, telemetry dividers, and popover borders
- **Electric Volt Pulse** `#C8FF2E` — Primary volt-fintech accent for active home possession fill, live clock highlights, celebration shockwave ring, and primary pulse actions
- **Signal Cyan Counter** `#38BDF8` — Secondary away team possession segment, away crest trim, and momentum contrast accent
- **Broadcast Live Crimson** `#FF4D6D` — Pulsing LIVE status beacon dot and urgent play-by-play alert badge
- **Chalk Telemetry Ink** `#F5F7FB` — High-contrast tabular score numerals, team codes, and active commentary headlines
- **Brushed Graphite Meta** `#8B95A9` — Secondary team full names, possession captions, shot counts, and timestamp markers

## Typography
- **Team names, competition badge, goal banner, action buttons, and drawer controls** — Space Grotesk (OFL), weights 500/600/700. Self-host the font files.
- **Tabular score numerals, ticking MM:SS match clock, possession percentages, play timestamps, and TSX code inspector** — JetBrains Mono (OFL), weights 400/500/600/700. Self-host the font files.

## Layout
- Spacing system: Optically centered zero-chrome dark studio composition (`min-h-screen w-full bg-[#090B10] flex items-center justify-center p-4 py-8 overflow-x-hidden`). The standalone floating island smoothly morphs between Compact Pill (`w-[min(324px,calc(100vw-32px))]`, `px-4 py-3`) and Expanded Breakdown Card (`w-[min(404px,calc(100vw-32px))]`, `p-5`) with generous dark studio margin all around, zero clipped edges, and >=44px touch targets on interactive controls at both 1440x900 desktop and 390x844 mobile.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% pure code-drawn precision geometric SVG club emblems (an angular emerald-volt chevron shield for [HOME_TEAM] and an orbital cyan diamond crest for [AWAY_TEAM]), luminous vector possession bar, event icons from lucide-react, and micro-telemetry spark indicators. Zero external images or trademarked club logos.

## Shapes
- Border radius: 9999px capsule border-radius in Compact Live Score Pill state morphing smoothly into 28px precision rounded chassis in Expanded Breakdown Card state; 14px recessed telemetry panels, 9999px status pills and possession bar, and 18px bottom-right floating Controls/Code popovers. (token: `full`)

## Components
- Zero-Chrome Obsidian Studio Stage (min-h-screen w-full overflow-x-hidden bg-[#090B10] flex items-center justify-center p-4 pb-20 sm:p-6 relative, with an ultra-subtle radial electric volt ambient halo strictly behind the floating island (intensifying briefly during a Goal celebration pulse).)
- Morphing Live Match Score Floating Island (Centered dark precision shell (`bg-[#11151E] border border-[#242B3B] shadow-[0_32px_80px_-24px_rgba(0,0,0,0.85),inset_0_1px_0_rgba(255,255,255,0.06)]`) transitioning smoothly between `w-[min(324px,calc(100vw-32px))] rounded-full` and `w-[min(404px,calc(100vw-32px))] rounded-[28px]`. All touch targets >= 44px; strict 0px horizontal overflow at 390x844 mobile and 1440x900 desktop.)
- Floating Corner Controls & Code Chrome (fixed bottom-4 right-4 z-50 flex flex-col items-end gap-2 with `data-vf-stage-chrome` on the outer wrapper. Popovers constrain cleanly to `min(344px, calc(100vw - 32px))` and `max-h-[70vh] overflow-y-auto` with 0px horizontal overflow at 390x844 mobile.)

## Do's and Don'ts
- Don't: Do NOT render any outer page navbar, hero headline, descriptive paragraph, marketing cards, or visible footer outside the standalone floating score island; keep the full studio canvas pure #090B10.
- Don't: Do NOT omit the `data-vf-stage-chrome` attribute on the `fixed bottom-4 right-4` floating Controls/Code wrapper, and keep the subtle [CREDIT] ('Template by VibeFather') link strictly inside the Controls drawer.
- Don't: Do NOT draw a recognizable commercial smartphone bezel, hardware camera cutout, Dynamic Island silhouette, or mobile OS status bar around the component.
- Don't: Do NOT use any real sports leagues, clubs, players, broadcasters, or trademarked team logos anywhere in copy, code, or comments.
- Don't: Do NOT display any calendar years, full dates, or copyright years anywhere in the UI (only match clock times like `74:18`, `74'`, `Q4`).
- Don't: Do NOT make any external network requests, CDN font loads, remote image fetches, or external audio file requests; synthesize all tactile clicks and celebration chimes purely via Web Audio API unlocked only after user gesture.
- Don't: Do NOT ship source maps in dist/ or cause clipped content or horizontal overflow at 390x844 mobile or 1440x900 desktop.

## Motion
- Clicking the island toggle or header smoothly morphs the container width, height, and border-radius (9999px <-> 28px) over 360ms cubic-bezier(0.22, 1, 0.36, 1), cross-fading and sliding the expanded possession telemetry and play-by-play ticker with staggered 60ms micro-delays.
- Live match clock ticks deterministically every second (e.g., 74:18 -> 74:19) in tabular JetBrains Mono while the Broadcast Live Crimson dot breathes gently on a 1.8s cycle; users can pause/resume live ticking from the Controls drawer.
- Triggering a simulated Goal/Point celebration unleashes an expanding Electric Volt (#C8FF2E) shockwave outline around the island shell over 900ms, smoothly rolls the scoring team's tabular numeral upward over 320ms with spring overshoot, flashes an inline celebration banner ('GOAL! · NVL 3–1') for 2.4s, dynamically shifts the possession split bar, and slides a fresh commentary row into the top of the play-by-play ticker.
- Clicking the ticker row or waiting on live cycle smoothly highlights the latest match event with a crisp volt left accent bar and subtle pulse.
- All shockwaves, pulsing dots, rolling digits, and morph transitions honor prefers-reduced-motion: reduce with crisp instant updates.

## Imagery
100% pure code-drawn precision geometric SVG club emblems (an angular emerald-volt chevron shield for [HOME_TEAM] and an orbital cyan diamond crest for [AWAY_TEAM]), luminous vector possession bar, event icons from lucide-react, and micro-telemetry spark indicators. Zero external images or trademarked club logos.

## Tone
Precision dark SaaS meets electric volt fintech telemetry: razor-sharp 1px carbon bevels, luminous acid-volt accents, tabular broadcast clarity, and tactile spring physics.

---
— Prompt by VibeFather · https://vibefather.ai/t/mobile-live-sports-score-ticker-pill · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
