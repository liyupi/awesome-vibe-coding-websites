---
name: "Mobile Live Heart-Rate ECG Card"
rounded: "full"
colors:
  matte_obsidian_canvas: "#090B10"
  telemetry_chassis_charcoal: "#10141D"
  oscilloscope_phosphor_well: "#0B0E15"
  calibrated_reticle_slate: "#1E2636"
  luminous_chalk_ink: "#F4F7FB"
  instrument_steel_muted: "#8894AA"
  electric_volt_phosphor: "#C8FF2E"
  brisk_aerobic_cyan: "#38BDF8"
  peak_threshold_coral: "#FB7185"
typography:
  widget_title_heart_zone_simulator_pills_sparkline_labels_and_controls_code_drawer_headings: { family: "Space Grotesk", weights: [500, 600, 700] }
  52px_animated_tabular_bpm_odometer_hrv_recovery_telemetry_oscilloscope_calibration_tags_relative_6h_ticks_and_tsx_css_code_viewer: { family: "JetBrains Mono", weights: [400, 500, 600, 700] }
spacing: "Optically centered zero-chrome obsidian studio stage (`min-h-[100dvh] w-full flex items-center justify-center p-4 py-8 overflow-x-hidden`) with zero outer navbar, hero headline, or visible footer. Standalone live ECG card measures `w-[min(404px,calc(100vw-32px))]` with 20px internal chassis padding, a prominent `132px`-tall high-DPI Canvas phosphor ECG oscilloscope, 14px rhythm to the 3-column heart-zone simulator bar (`>=46px` tall pills), and a compact `96px`-tall scrubbable 6h recovery sparkline chamber with strict 0px horizontal overflow and zero clipping at 390x844 mobile or 1440x900 desktop."
radius: "28px precision biometric chassis (`rounded-[28px]`), 18px recessed oscilloscope & sparkline chambers (`rounded-[18px]`), 14px heart-zone simulator buttons, full pill (`9999px`) LIVE status badge, HRV/Recovery chips, and bottom-right Controls/Code pill, and 18px upward popovers."
---

# Mobile Live Heart-Rate ECG Card — Design System

## Overview
A pure zero-chrome standalone Mobile Live Wearable ECG & Heart-Rate Monitor Widget for [BRAND] ('[WIDGET_TITLE]', resting baseline [DEFAULT_BPM] BPM, HRV [DEFAULT_HRV], recovery [RECOVERY_SCORE]) centered cleanly on an obsidian studio canvas (#090B10). Features a real-time 60fps HTML5 Canvas phosphor P-QRS-T ECG sweep with glowing persistence cursor, an animated rolling tabular BPM odometer synchronized with a systolic pulsing heart icon, interactive Rest / Brisk / Peak heart-zone simulator pills, and a compact scrubbable 6h recovery sparkline — paired with ONE compact dark-glass Controls & Code pill strictly at fixed bottom-4 right-4 tagged with data-vf-stage-chrome.

- Audience: Design engineers, biometric UI specialists, and frontend developers building real-time Canvas oscilloscope visualizations and dark precision-volt mobile widgets in React and TypeScript.
- Tone: Precision dark SaaS instrumentation infused with electric volt telemetry, crisp medical oscilloscope rigor, high-contrast obsidian depth, and organic cardiac pulse craft.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Matte Obsidian Canvas** `#090B10` — Pure uniform zero-chrome full-viewport dark studio canvas
- **Telemetry Chassis Charcoal** `#10141D` — Standalone machined dark biometric widget card with crisp top specular rim
- **Oscilloscope Phosphor Well** `#0B0E15` — Recessed deep-black ECG canvas viewport and 6h sparkline chamber
- **Calibrated Reticle Slate** `#1E2636` — 1px architectural card borders, minor/major oscilloscope grid lines, and inactive pill outlines
- **Luminous Chalk Ink** `#F4F7FB` — 52px tabular BPM odometer numerals, active zone labels, and primary widget title
- **Instrument Steel Muted** `#8894AA` — Oscilloscope calibration tags ('Lead I · 25 mm/s', '1.0 mV'), relative axis labels ('-6h', 'Now'), and secondary captions
- **Electric Volt Phosphor** `#C8FF2E` — Signature Rest-zone ECG phosphor beam, glowing sweep head, recovery readout, and 6h sparkline curve
- **Brisk Aerobic Cyan** `#38BDF8` — Brisk-zone (118 BPM) ECG phosphor sweep color, HRV metric accent, and interactive sparkline hover marker
- **Peak Threshold Coral** `#FB7185` — Peak-zone (166 BPM) ECG phosphor sweep color and systolic pulsing heart icon highlight

## Typography
- **Widget title, heart-zone simulator pills, sparkline labels, and Controls/Code drawer headings** — Space Grotesk (OFL), weights 500/600/700. Self-host the font files.
- **52px animated tabular BPM odometer, HRV/Recovery telemetry, oscilloscope calibration tags, relative 6h ticks, and TSX/CSS code viewer** — JetBrains Mono (OFL), weights 400/500/600/700. Self-host the font files.

## Layout
- Spacing system: Optically centered zero-chrome obsidian studio stage (`min-h-[100dvh] w-full flex items-center justify-center p-4 py-8 overflow-x-hidden`) with zero outer navbar, hero headline, or visible footer. Standalone live ECG card measures `w-[min(404px,calc(100vw-32px))]` with 20px internal chassis padding, a prominent `132px`-tall high-DPI Canvas phosphor ECG oscilloscope, 14px rhythm to the 3-column heart-zone simulator bar (`>=46px` tall pills), and a compact `96px`-tall scrubbable 6h recovery sparkline chamber with strict 0px horizontal overflow and zero clipping at 390x844 mobile or 1440x900 desktop.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% pure code-drawn biometric oscilloscope visualization with zero external image requests. Combines a real-time high-DPI HTML5 Canvas P-QRS-T phosphor ECG sweep with dual-layer glow composite, calibrated SVG/Canvas reticle grid, custom [BRAND] geometric heartbeat pulse emblem, smooth SVG Bezier 6h recovery area sparkline, and crisp Lucide 1.75px stroke icons.

## Shapes
- Border radius: 28px precision biometric chassis (`rounded-[28px]`), 18px recessed oscilloscope & sparkline chambers (`rounded-[18px]`), 14px heart-zone simulator buttons, full pill (`9999px`) LIVE status badge, HRV/Recovery chips, and bottom-right Controls/Code pill, and 18px upward popovers. (token: `full`)

## Components
- Zero-Chrome Obsidian Studio Stage (min-h-[100dvh] w-full overflow-x-hidden bg-[#090B10] flex items-center justify-center p-4 py-8 relative, with a restrained zone-reactive ambient glow strictly behind the centered ECG card.)
- Standalone Live Wearable ECG & Heart-Rate Card (w-[min(404px,calc(100vw-32px))] rounded-[28px] bg-[#10141D] border border-[#1E2636] shadow-[0_32px_84px_-24px_rgba(0,0,0,0.85),inset_0_1px_0_rgba(255,255,255,0.06)] p-5 flex flex-col gap-4.)
- Floating Corner Controls & Code Chrome (fixed bottom-4 right-4 z-50 flex flex-col items-end gap-2 with data-vf-stage-chrome. Popovers constrain to min(344px, calc(100vw - 32px)) for Controls and min(440px, calc(100vw - 32px)) for Code, max-h-[72dvh] overflow-y-auto, strict 0px horizontal overflow at 390x844 mobile.)

## Do's and Don'ts
- Don't: Do NOT render any outer page navbar, hero heading, explanatory copy, marketing cards, or visible footer outside the standalone ECG card on the #090B10 canvas.
- Don't: Do NOT omit the data-vf-stage-chrome attribute on the fixed bottom-4 right-4 Controls/Code pill wrapper and its open drawers, and keep [CREDIT] ('Template by VibeFather') tucked strictly inside the bottom of the Controls drawer.
- Don't: Do NOT draw a commercial smartwatch, fitness band, or smartphone bezel, notch, Dynamic Island, or OS status bar around the component.
- Don't: Do NOT leave the HTML5 Canvas ECG oscilloscope blank on initial render; pre-populate a full calibrated P-QRS-T phosphor waveform buffer on frame 0 so both instant screenshots and live visitors see a crisp trace immediately.
- Don't: Do NOT use any real wearable, smartwatch, fitness, or medical device brand names (no Apple Watch, WHOOP, Oura, Garmin, Fitbit, Polar, Withings, etc.).
- Don't: Do NOT display any calendar years (e.g. 2024, 2025, 2026, 2027), full calendar dates, or wall-clock dates anywhere in the UI — display only relative labels ('-6h', '-4h', '-2h', 'Now') and biometric telemetry ('64 BPM', '74 ms', '92%', '25 mm/s').
- Don't: Do NOT use test-harness copy (e.g. 'ECG Demo', 'Mock Pulse', 'Test Sensor'); keep every label authentic to a real wearable telemetry monitor.
- Don't: Do NOT make external network requests, CDN font loads, or external image/audio fetches; keep Web Audio R-peak beeps muted until user gesture and do not emit source maps in dist/.

## Motion
- High-DPI HTML5 Canvas sweeps a continuous 60fps medical-style P-QRS-T phosphor trace left-to-right across the oscilloscope well, leaving a crisp glowing cursor head and smooth phosphorescence persistence fade behind a narrow dark erase bar.
- Every cardiac R-peak triggers a sharp 240ms organic double-beat systolic scale pulse (`1.0 -> 1.24 -> 1.04 -> 1.12 -> 1.0`) on the luminous heart emblem and flashes a soft radial aura behind the BPM readout.
- Switching between Rest ([DEFAULT_BPM] BPM), Brisk (118 BPM), and Peak (166 BPM) smoothly interpolates target BPM over ~900ms while individual tabular digits roll vertically inside the BPM odometer and the phosphor beam color crossfades seamlessly.
- Hovering or dragging across the 6-hour SVG recovery sparkline tracks a glowing vertical hairline and focus dot smoothly along the curve, updating the live relative inspection pill (e.g. `-2h · 61 BPM`).
- All continuous Canvas sweeps, heart pulses, and odometer rolls respect `prefers-reduced-motion: reduce` by rendering a crisp static calibrated phosphor strip and immediate value updates.

## Imagery
100% pure code-drawn biometric oscilloscope visualization with zero external image requests. Combines a real-time high-DPI HTML5 Canvas P-QRS-T phosphor ECG sweep with dual-layer glow composite, calibrated SVG/Canvas reticle grid, custom [BRAND] geometric heartbeat pulse emblem, smooth SVG Bezier 6h recovery area sparkline, and crisp Lucide 1.75px stroke icons.

## Tone
Precision dark SaaS instrumentation infused with electric volt telemetry, crisp medical oscilloscope rigor, high-contrast obsidian depth, and organic cardiac pulse craft.

---
— Prompt by VibeFather · https://vibefather.ai/t/mobile-live-heart-rate-ecg-card · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
