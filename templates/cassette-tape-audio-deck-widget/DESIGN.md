---
name: "Cassette Tape Audio Deck Widget"
rounded: "full"
colors:
  matte_anodized_slate: "#15181C"
  brushed_hardware_chassis: "#21262D"
  smoked_glass_well: "#0D1014"
  crt_phosphor_cavity: "#0C0A06"
  amber_crt_phosphor: "#FFB000"
  safety_vermilion_peak: "#EA580C"
  anodized_olive_accent: "#5C6B50"
  cassette_cream_label: "#E9E3D3"
  bevel_chassis_silkscreen: "#E5E7EB"
  steel_hardware_muted: "#8B949E"
typography:
  hardware_brand_stamp_cassette_label_title_transport_key_legends: { family: "Space Grotesk", weights: [500, 600, 700] }
  controls_popover_tape_program_labels_code_drawer_headings: { family: "IBM Plex Sans", weights: [400, 500, 600] }
  amber_crt_tape_counter_01_24_04_00_db_vu_markings_model_specs_tsx_code: { family: "JetBrains Mono", weights: [400, 500, 600, 700] }
spacing: "Full-bleed 100dvh centered flexbox studio stage presenting ONE sculpted late-70s magnetic cassette tape transport player over generous #15181C matte anodized slate breathing room. Desktop deck width clamp(540px, 48vw, 640px) with 22px chamfered faceplate margin, top anodized spec bar, crisp 2-column upper telemetry deck (or full-width smoked-glass cassette window directly paired with glowing amber CRT counter + dual-channel L/R VU visor), and 5 equal-width beveled physical transport keys along the recessed bottom rail. Mobile 390x844 scales smoothly to calc(100vw - 24px) with crisp proportional cassette window, legible amber VU meters, >=44px tall tactile transport keys, and 0px horizontal overflow. Bottom-right corner chrome pins strictly at 16px inset (bottom-4 right-4)."
radius: "14px chamfered industrial anodized aluminum deck housing with machined corner hex-screws; 8px recessed smoked-glass tape window and CRT visor; 5px beveled mechanical transport keys; 9999px bottom-right corner chrome capsule."
---

# Cassette Tape Audio Deck Widget — Design System

## Overview
A Pure Studio Stage standalone UI component for [BRAND] centered on a uniform pure matte anodized slate solid canvas (#15181C) with zero permanent headers, navbars, hero marketing copy, sidebars, or footers. Presents ONE tactile late-70s cassette-futurism magnetic cassette tape transport player widget featuring a brushed dark anodized aluminum chassis, a recessed transparent smoked-glass tape window showing an original cassette shell with smooth 60fps spinning spoked reels whose visible magnetic tape pack diameters transfer proportionally with playback position, a glowing amber CRT phosphor telemetry visor with live tabular tape-length progress counter (poised on initial load at '01:24 / 04:00' with visible glowing amber CRT dual-channel L/R VU level meters), and five beveled physical mechanical transport buttons ('PLAY', 'PAUSE', 'REW', 'FF', 'EJECT'). Clicking PLAY triggers real Web Audio warm analog polyphonic synth chord progressions (with gentle analog lowpass saturation, mute toggle included) driving live AnalyserNode VU meters, plus crisp synthesized mechanical solenoid relay clacks on every transport press, high-speed spool whirr on REW/FF, and an animated tilted smoked-glass tape-door unlatch on EJECT. Mute toggle, Controls popover (Tape Program switcher with 3 warm synth progressions, Tape Warmth/Flutter toggle, Reset Counter to 01:24), and copyable shadcn/Tailwind + React TypeScript Code drawer sit neatly inside ONE collapsed bottom-right floating corner capsule carrying data-vf-stage-chrome on its outer fixed wrapper.

- Audience: Creative developers, audio designers, retro-futurist UI enthusiasts, and design engineers building tactile hardware-inspired players and Web Audio instruments in React and Tailwind CSS.
- Tone: Late-70s aerospace industrial craft, matte anodized slate precision, glowing amber CRT phosphor warmth, and chunky mechanical solenoid tactility.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Matte Anodized Slate** `#15181C` — Uniform 100dvh pure solid cassette-futurism studio stage canvas
- **Brushed Hardware Chassis** `#21262D` — Machined anodized aluminum deck enclosure faceplate surface
- **Smoked Glass Well** `#0D1014` — Recessed cassette tape window interior and beveled key trough
- **CRT Phosphor Cavity** `#0C0A06` — Sunken dark amber CRT display and dual VU meter bezel background
- **Amber CRT Phosphor** `#FFB000` — Primary glowing time counter ('01:24 / 04:00'), VU meter segments, and PLAY LED (>9.8:1 contrast on CRT)
- **Safety Vermilion Peak** `#EA580C` — VU meter +3dB overload peak segments, cassette stripe accent, and EJECT marker
- **Anodized Olive Accent** `#5C6B50` — Late-70s aerospace industrial cassette shell stripe and chassis trim
- **Cassette Cream Label** `#E9E3D3` — Warm archival paper label mounted on the magnetic cassette shell
- **Bevel Chassis Silkscreen** `#E5E7EB` — Crisp faceplate model markings, transport key legends, and active status text (>11:1 contrast)
- **Steel Hardware Muted** `#8B949E` — Secondary chassis ticks, dB meter scale legends, and inactive indicator labels (>5.4:1 contrast)

## Typography
- **Hardware brand stamp, cassette label title & transport key legends** — Space Grotesk (OFL), weights 500/600/700. Self-host the font files.
- **Controls popover, tape program labels & code drawer headings** — IBM Plex Sans (OFL), weights 400/500/600. Self-host the font files.
- **Amber CRT tape counter ('01:24 / 04:00'), dB VU markings, model specs & TSX code** — JetBrains Mono (OFL), weights 400/500/600/700. Self-host the font files.

## Layout
- Spacing system: Full-bleed 100dvh centered flexbox studio stage presenting ONE sculpted late-70s magnetic cassette tape transport player over generous #15181C matte anodized slate breathing room. Desktop deck width clamp(540px, 48vw, 640px) with 22px chamfered faceplate margin, top anodized spec bar, crisp 2-column upper telemetry deck (or full-width smoked-glass cassette window directly paired with glowing amber CRT counter + dual-channel L/R VU visor), and 5 equal-width beveled physical transport keys along the recessed bottom rail. Mobile 390x844 scales smoothly to calc(100vw - 24px) with crisp proportional cassette window, legible amber VU meters, >=44px tall tactile transport keys, and 0px horizontal overflow. Bottom-right corner chrome pins strictly at 16px inset (bottom-4 right-4).
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% pure CSS/SVG brushed anodized hardware bezel, transparent smoked-glass cassette bay with spoked SVG reels and dynamic tape pack rings, amber CRT dual-channel VU visor, corner machined screw vectors, and Lucide vector icons — zero external images, audio samples, or CDN links.

## Shapes
- Border radius: 14px chamfered industrial anodized aluminum deck housing with machined corner hex-screws; 8px recessed smoked-glass tape window and CRT visor; 5px beveled mechanical transport keys; 9999px bottom-right corner chrome capsule. (token: `full`)

## Components
- Matte Anodized Slate Studio Stage (min-h-[100dvh] w-full bg-[#15181C] flex items-center justify-center p-3 sm:p-8 overflow-x-hidden relative.)
- Anodized Faceplate Header & Power Telemetry Bar (flex items-center justify-between gap-3 pb-3.5 border-b border-white/10.)
- Smoked-Glass Magnetic Cassette Window & Spoked Reels (relative my-4 rounded-[10px] border border-white/12 bg-[#0D1014] p-3.5 sm:p-4 shadow-[inset_0_4px_16px_rgba(0,0,0,0.75)] overflow-hidden.)
- Glowing Amber CRT Counter & Dual-Channel VU Meter Visor (rounded-[8px] border border-[#FFB000]/22 bg-[#0C0A06] px-4 py-3.5 shadow-[inset_0_2px_12px_rgba(0,0,0,0.85)] grid grid-cols-1 sm:grid-cols-[auto_1fr] gap-4 items-center.)
- Beveled Mechanical Transport Key Bank (mt-4 grid grid-cols-5 gap-2 rounded-[8px] bg-[#0F1216] p-2 border border-white/8 shadow-[inset_0_3px_10px_rgba(0,0,0,0.7)].)
- Corner Stage Chrome Pill, Controls & Copyable TSX Drawer (data-vf-stage-chrome) (Outer wrapper carries data-vf-stage-chrome with fixed bottom-4 right-4 z-30; Controls popover fixed bottom-[62px] right-4 w-[296px] max-w-[calc(100vw-24px)]; Code drawer fixed inset-y-0 right-0 w-full max-w-[540px] z-50.)

## Do's and Don'ts
- Don't: Do NOT omit the exact HTML attribute data-vf-stage-chrome on the outer fixed bottom-right floating corner chrome wrapper (pinned at fixed bottom-4 right-4).
- Don't: Do NOT render any permanent top navbar, studio page shell, marketing hero copy, sidebar, or page footer outside the centered Cassette Tape Audio Deck Widget.
- Don't: Do NOT bleed amber CRT glow or radial gradients to the outer viewport edges; keep the outer 100dvh canvas strictly uniform solid #15181C.
- Don't: Do NOT render any 'VibeFather' or 'Template by VibeFather' credit text, badge, or link anywhere in the live UI — omit [CREDIT] rendering on this pure-stage standalone component.
- Don't: Do NOT display any calendar years (e.g. 2024, 2025, 2026) or dates anywhere on the cassette shell or anodized faceplate.
- Don't: Do NOT use real audio hardware trademarks or patented iconic silhouettes (no Sony Walkman, Nakamichi, Braun, Teenage Engineering, TDK, Maxell, Technics).
- Don't: Do NOT load external audio samples, images, textures, or CDN fonts; synthesize all warm analog synth chords and mechanical solenoid relay clacks strictly via gesture-gated Web Audio API with Vite base: './' and build.sourcemap: false.
- Don't: Do NOT allow overlapping labels, clipped transport keys, or horizontal overflow at 390x844 mobile or 1440x900 desktop.
- Don't: Do NOT import demo chrome inside CassetteTapeDeck.tsx or the exported Copy TSX snippet.

## Motion
- Spoked cassette reels: smooth 60fps continuous rotation proportional to playback speed (1x forward on PLAY, 6.5x rapid shuttle on FF/REW, smooth inertia coast-down on PAUSE) with real-time tape-pack diameter transfer.
- Amber CRT dual VU meters: 60fps AnalyserNode-driven segmented phosphor bar response with smooth peak-hold gravity decay during PLAY and gentle analog standby pulse at rest.
- Mechanical transport latch: crisp 90ms physical key depression detent with amber/vermilion LED illumination and synchronized solenoid relay clack audio.
- Cassette eject door: 360ms cubic-bezier(0.22, 1, 0.36, 1) perspective unlatch tilt lifting the smoked-glass bay cover cleanly.
- Reduced-motion compliance: under prefers-reduced-motion: reduce, reels step cleanly without continuous spin blur and VU meters update cleanly at gentle cadence.

## Imagery
100% pure CSS/SVG brushed anodized hardware bezel, transparent smoked-glass cassette bay with spoked SVG reels and dynamic tape pack rings, amber CRT dual-channel VU visor, corner machined screw vectors, and Lucide vector icons — zero external images, audio samples, or CDN links.

## Tone
Late-70s aerospace industrial craft, matte anodized slate precision, glowing amber CRT phosphor warmth, and chunky mechanical solenoid tactility.

---
— Prompt by VibeFather · https://vibefather.ai/t/cassette-tape-audio-deck-widget · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
