---
name: "Mobile Wheel Alarm Time Picker"
rounded: "full"
colors:
  matte_obsidian_canvas: "#090B10"
  anodized_chassis_slate: "#121620"
  recessed_drum_chamber: "#0D1017"
  selection_lens_surface: "#1A202E"
  machined_steel_hairline: "#273042"
  luminous_chalk_ink: "#F4F7FB"
  brushed_titanium_muted: "#8893A7"
  signal_amber_accent: "#FF7A1A"
  instrument_cyan_telemetry: "#38BDF8"
typography:
  alarm_title_weekday_repeat_chips_tone_controls_save_cta_and_drawer_labels: { family: "Space Grotesk", weights: [500, 600, 700] }
  3d_cylindrical_hour_minute_am_pm_tabular_numerals_live_rings_in_xh_ym_countdown_and_tsx_css_code_viewer: { family: "JetBrains Mono", weights: [400, 500, 600, 700] }
spacing: "Optically centered pure zero-chrome obsidian studio stage (`min-h-[100dvh] w-full flex items-center justify-center p-4 py-8 overflow-x-hidden`) with zero outer navbar, hero text, or visible footer. Standalone alarm picker card measures `w-[min(396px,calc(100vw-32px))]` with 20px internal chassis padding, a 224px-tall recessed 3D cylindrical drum bay (`44px` discrete slot height showing 5 perspective rows cleanly), 16px rhythm to the 7-day repeat chip bar, and >=42px touch targets on all weekday chips, tone triggers, and primary Save button."
radius: "28px machined chassis card (`rounded-[28px]`), 20px recessed cylindrical drum chamber (`rounded-[20px]`), 12px centered selection lens band, full pill (`9999px`) weekday repeat chips, arming switch, tone badge, and bottom-right Controls/Code pill, and 18px floating popovers."
---

# Mobile Wheel Alarm Time Picker — Design System

## Overview
A pure zero-chrome standalone Mobile 3D Cylindrical Alarm Time Picker UI component for [BRAND] ('[ALARM_LABEL]', defaulting to [DEFAULT_TIME], tone '[DEFAULT_CHIME]', snooze [SNOOZE_INTERVAL]) centered cleanly on a matte obsidian studio canvas (#090B10). Features three 3D perspective cylindrical scroll drums (Hour, Minute, AM/PM) with smooth pointer drag inertia, wheel scrolling, magnetic snap detent ticks with synthesized Web Audio rotary clicks, interactive weekday repeat chips, and a live relative 'Rings in Xh Ym' readout — paired with ONE compact floating Controls & Code pill strictly at fixed bottom-4 right-4 tagged with data-vf-stage-chrome.

- Audience: Design engineers, mobile UI specialists, and frontend developers building tactile 3D scroll pickers and Web Audio detent micro-interactions in React and TypeScript.
- Tone: Machined anodized obsidian, precision dark SaaS telemetry, subtle amber hairline luminescence, and crisp mechanical rotary detents.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Matte Obsidian Canvas** `#090B10` — Pure uniform zero-chrome full-viewport dark studio backdrop
- **Anodized Chassis Slate** `#121620` — Standalone machined alarm card housing with subtle specular top edge
- **Recessed Drum Chamber** `#0D1017` — Deep cylindrical well housing the three 3D perspective time wheels
- **Selection Lens Surface** `#1A202E` — Centered horizontal highlight band framing the locked Hour, Minute, and AM/PM digits
- **Machined Steel Hairline** `#273042` — 1px precision bevel borders, drum column dividers, and inactive chip outlines
- **Luminous Chalk Ink** `#F4F7FB` — Active center-slot 32px tabular drum numerals, alarm title, and active chip labels
- **Brushed Titanium Muted** `#8893A7` — Receding perspective drum digits, secondary telemetry labels, and inactive weekday buttons
- **Signal Amber Accent** `#FF7A1A` — Central drum reticle notches, active weekday chip highlights, armed switch, and primary Save Alarm button
- **Instrument Cyan Telemetry** `#38BDF8` — Live 'Rings in Xh Ym' indicator dot, subtle audio pulse badge, and alternate Controls theme

## Typography
- **Alarm title, weekday repeat chips, tone controls, Save CTA, and drawer labels** — Space Grotesk (OFL), weights 500/600/700. Self-host the font files.
- **3D cylindrical Hour/Minute/AM-PM tabular numerals, live 'Rings in Xh Ym' countdown, and TSX/CSS code viewer** — JetBrains Mono (OFL), weights 400/500/600/700. Self-host the font files.

## Layout
- Spacing system: Optically centered pure zero-chrome obsidian studio stage (`min-h-[100dvh] w-full flex items-center justify-center p-4 py-8 overflow-x-hidden`) with zero outer navbar, hero text, or visible footer. Standalone alarm picker card measures `w-[min(396px,calc(100vw-32px))]` with 20px internal chassis padding, a 224px-tall recessed 3D cylindrical drum bay (`44px` discrete slot height showing 5 perspective rows cleanly), 16px rhythm to the 7-day repeat chip bar, and >=42px touch targets on all weekday chips, tone triggers, and primary Save button.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% pure code-drawn dark industrial precision instrumentation with zero external image requests. Includes machined hairline knurling accents on the drum housing flanks, luminous SVG center-lens indicator triangles, recessed gradient curvature shading across the drum cylinder, a crisp custom [BRAND] geometric dial emblem, and Lucide 1.75px stroke icons.

## Shapes
- Border radius: 28px machined chassis card (`rounded-[28px]`), 20px recessed cylindrical drum chamber (`rounded-[20px]`), 12px centered selection lens band, full pill (`9999px`) weekday repeat chips, arming switch, tone badge, and bottom-right Controls/Code pill, and 18px floating popovers. (token: `full`)

## Components
- Zero-Chrome Matte Obsidian Studio Stage (min-h-[100dvh] w-full overflow-x-hidden bg-[#090B10] flex items-center justify-center p-4 py-8 relative, with an ultra-subtle radial obsidian-amber studio sheen confined directly behind the centered alarm chassis.)
- Standalone 3D Cylindrical Alarm Time Picker Card (w-[min(396px,calc(100vw-32px))] rounded-[28px] bg-[#121620] border border-[#273042] shadow-[0_32px_84px_-24px_rgba(0,0,0,0.82),inset_0_1px_0_rgba(255,255,255,0.06)] p-5 flex flex-col gap-4. Each drum column uses touch-none select-none cursor-ns-resize focus-visible:ring-1 focus-visible:ring-[#FF7A1A].)
- Floating Corner Controls & Code Chrome (fixed bottom-4 right-4 z-50 flex flex-col items-end gap-2 with data-vf-stage-chrome. Popovers constrain to min(344px, calc(100vw - 32px)) for Controls and min(440px, calc(100vw - 32px)) for Code, max-h-[72dvh] overflow-y-auto, strict 0px horizontal overflow at 390x844 mobile.)

## Do's and Don'ts
- Don't: Do NOT render any outer page navbar, hero heading, explanatory description, marketing cards, or visible footer outside the standalone alarm picker card on the #090B10 canvas.
- Don't: Do NOT omit the data-vf-stage-chrome attribute on the fixed bottom-4 right-4 Controls/Code pill wrapper and its open drawers, and keep [CREDIT] ('Template by VibeFather') tucked strictly inside the bottom of the Controls drawer.
- Don't: Do NOT draw a commercial smartphone bezel, notch, Dynamic Island, or mobile OS status bar around the component.
- Don't: Do NOT use test-harness copy or dummy labels (e.g. 'Wheel Demo', 'Drum 1', 'Test Picker'); keep every label authentic to a real mobile alarm instrument.
- Don't: Do NOT use any real watch, smartphone, OS, or consumer electronics brand names anywhere in copy, code, or comments.
- Don't: Do NOT display any calendar years (e.g. 2024, 2025, 2026, 2027), full calendar dates, or month/day strings anywhere in the UI — display only alarm time ('06:45 AM'), weekday letters ('M T W T F S S'), and relative duration ('Rings in 7h 15m').
- Don't: Do NOT make external network requests, external audio downloads, CDN font loads, or remote image fetches; synthesize all rotary detent ticks and chimes purely via Web Audio API after user gesture.
- Don't: Do NOT emit source maps in dist/ or cause horizontal page overflow or vertical card clipping at 390x844 mobile or 1440x900 desktop.

## Motion
- Dragging any cylindrical drum column tracks pointer velocity at 60fps (`touch-action: none`) with authentic exponential deceleration and magnetic spring-damped snap alignment onto the nearest discrete 44px slot, firing a crisp synthesized Web Audio rotary click each time an integer index crosses the center lens.
- Every visible drum slot updates its 3D cylindrical transform continuously based on signed slot offset (`rotateX(offset * -24deg)`, radial depth scale from `1.0` at center down to `0.82` at ±2 slots, and opacity falloff from `1.0` to `0.22`) beneath smooth top/bottom recessed housing shadow vignettes.
- Switching 12-Hour to 24-Hour mode smoothly collapses or reveals the AM/PM drum over 220ms cubic-bezier(0.22, 1, 0.36, 1) while preserving the equivalent hour value cleanly.
- Tapping weekday repeat chips (`M T W T F S S`) or the top-right tactile alarm arming switch gives crisp 150ms scale compression (`active:scale-95`) and luminous accent ring illumination while recalculating the 'Rings in Xh Ym' badge instantaneously.
- All inertial wheel animations, subtle LED pulses, and toast transitions honor `prefers-reduced-motion: reduce` by stepping cleanly without excess motion.

## Imagery
100% pure code-drawn dark industrial precision instrumentation with zero external image requests. Includes machined hairline knurling accents on the drum housing flanks, luminous SVG center-lens indicator triangles, recessed gradient curvature shading across the drum cylinder, a crisp custom [BRAND] geometric dial emblem, and Lucide 1.75px stroke icons.

## Tone
Machined anodized obsidian, precision dark SaaS telemetry, subtle amber hairline luminescence, and crisp mechanical rotary detents.

---
— Prompt by VibeFather · https://vibefather.ai/t/mobile-wheel-alarm-time-picker · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
