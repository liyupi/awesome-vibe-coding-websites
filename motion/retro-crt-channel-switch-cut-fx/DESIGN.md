---
name: "Retro CRT Channel Switch Cut FX"
rounded: "full"
colors:
  studio_obsidian: "#07080A"
  machined_graphite_bezel: "#14161A"
  tube_deep_charcoal: "#0D1014"
  phosphor_osd_emerald: "#39FF88"
  tube_signal_white: "#F1F5F2"
  chromatic_cyan_fringe: "#38E8FF"
  chromatic_crimson_fringe: "#FF3B5C"
  industrial_hairline_steel: "#2A2F38"
  muted_tungsten_gray: "#8E97A4"
typography:
  primary_kinetic_broadcast_headline: { family: "Space Grotesk", weights: [600, 700] }
  floating_pill_controls_studio_drawer_ui: { family: "Inter", weights: [400, 500, 600] }
  green_crt_osd_ch_03_signal_telemetry_timecode_code_export: { family: "JetBrains Mono", weights: [400, 500, 700] }
spacing: "Full-viewport 100vw x 100dvh locked zero-scroll dark studio stage. The framed curved CRT canvas occupies 85%+ of the viewport cleanly across 16:9 (default), 1:1, and 9:16 ratios with balanced industrial margin. On 390x844 mobile and 9:16 portrait mode, the CRT tube bezel, top-right green OSD 'CH 03', centered kinetic [HEADLINE], and lower telemetry bar scale proportionally with generous safe insets so nothing clips or collides with the bottom floating control pill."
radius: "22px curved CRT inner glass tube mask with subtle barrel edge shading, 14px dark industrial chassis outer border, 9999px floating corner control pill, 18px collapsible Studio drawer."
---

# Retro CRT Channel Switch Cut FX — Design System

## Overview
A pure studio-stage 60fps deterministic (`renderAt(t)`) analog CRT television channel-switch static burst, phosphor horizontal beam collapse, and glowing green OSD (`[CHANNEL_LABEL]`, default `CH 03`) title cut transition studio for [BRAND]. Real procedural CRT scanlines, curved glass tube vignette, RGB phosphor chromatic shift, white-noise burst Web Audio foley, and an instant snap-back reveal into customizable broadcast typography (`[HEADLINE]`) are already richly composed by t = 0.4s–0.9s, paired with an interactive Cut Now trigger, editable controls, 60fps WebM & 2x PNG local export, Web / HyperFrames / Remotion code tabs, and crisp 1440px desktop & 390px mobile layout.

- Audience: Motion designers, title-sequence creators, indie filmmakers, broadcast graphics artists, and creative engineers producing authentic analog CRT channel-switch cuts and retro television overlays.
- Tone: Dark industrial broadcast hardware precision, crisp monochrome tube contrast, electric emerald phosphor OSD clarity, tactile analog signal energy, and restrained studio minimalism.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Studio Obsidian** `#07080A` — Outer pure dark studio stage backdrop framing the industrial CRT monitor
- **Machined Graphite Bezel** `#14161A` — Subtle recessed industrial CRT housing bezel, inner glass rim, and collapsible Studio drawer surface
- **Tube Deep Charcoal** `#0D1014` — Unlit cathode-ray phosphor glass substrate beneath scanlines and glowing broadcast graphics
- **Phosphor OSD Emerald** `#39FF88` — Signature authentic glowing green CRT on-screen display ('CH 03', signal lock indicator, active telemetry)
- **Tube Signal White** `#F1F5F2` — High-contrast primary broadcast headline, crisp monochrome SMPTE-style registration marks, and beam collapse core
- **Chromatic Cyan Fringe** `#38E8FF` — Leading-edge RGB phosphor convergence split channel during channel-switch snap-back
- **Chromatic Crimson Fringe** `#FF3B5C` — Trailing-edge RGB phosphor convergence split channel and subtle REC/TUNE dot accent
- **Industrial Hairline Steel** `#2A2F38` — 1px chamfered hardware rules, floating pill borders, and Studio drawer dividers
- **Muted Tungsten Gray** `#8E97A4` — Secondary studio control labels, timecode numerals, and subtle broadcast metadata

## Typography
- **Primary Kinetic Broadcast Headline** — Space Grotesk (OFL), weights 600/700. Self-host the font files.
- **Floating Pill Controls & Studio Drawer UI** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **Green CRT OSD 'CH 03', Signal Telemetry, Timecode & Code Export** — JetBrains Mono (OFL), weights 400/500/700. Self-host the font files.

## Layout
- Spacing system: Full-viewport 100vw x 100dvh locked zero-scroll dark studio stage. The framed curved CRT canvas occupies 85%+ of the viewport cleanly across 16:9 (default), 1:1, and 9:16 ratios with balanced industrial margin. On 390x844 mobile and 9:16 portrait mode, the CRT tube bezel, top-right green OSD 'CH 03', centered kinetic [HEADLINE], and lower telemetry bar scale proportionally with generous safe insets so nothing clips or collides with the bottom floating control pill.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% procedural high-DPI HTML5 Canvas 2D broadcast hardware graphics: chamfered dark graphite CRT frame with subtle power LED and curved glass barrel vignette, procedural horizontal phosphor scanlines and RGB aperture-grille subpixel sheen, deterministic monochrome static noise tiles, horizontal sync tear ribbons, high-voltage beam collapse glow, vector calibration crosshairs, live deterministic oscilloscope waveform, and glowing green phosphor OSD text — zero external images, zero external fonts, and zero video files.

## Shapes
- Border radius: 22px curved CRT inner glass tube mask with subtle barrel edge shading, 14px dark industrial chassis outer border, 9999px floating corner control pill, 18px collapsible Studio drawer. (token: `full`)

## Components
- Full-Viewport Retro CRT Broadcast Stage (Fixed full-viewport centered stage (`h-[100dvh] w-screen overflow-hidden flex items-center justify-center p-3 sm:p-6 bg-[#07080A]`). Responsive canvas smoothly supports 16:9 (default), 1:1, and 9:16; on 390x844 mobile the CRT frame, top-right OSD `CH 03`, kinetic headline, and lower telemetry bar scale cleanly with zero horizontal overflow or collision with the corner pill.)
- Corner Floating Control Pill & Collapsible Studio Drawer (Pinned `fixed bottom-4 right-4 z-30` on desktop and `fixed bottom-3 right-3 left-3 sm:left-auto z-30` on 390x844 mobile with industrial dark-graphite backdrop blur, 1px `#2A2F38` border, and zero horizontal overflow.)

## Do's and Don'ts
- Don't: Do not include any backend, external API calls, CDN fonts, CDN scripts, or external image/audio/video files.
- Don't: Do not mention, imitate, or display any real television manufacturers, trademarked CRT brand names, broadcast networks, or commercial video editor brands anywhere in copy, code, or comments.
- Don't: Do not leave t = 0.4s–0.9s blank, collapsed to black, or buried in pure unreadable static snow; ensure the curved CRT frame, glowing green OSD 'CH 03', kinetic broadcast headline, and dynamic scanline glow are already richly composed by t = 0.4s–0.9s (initial live playback starts at t = 0.54s).
- Don't: Do not display any calendar dates, years (including vintage years like 1984/1992 or recent years like 2024–2027), or dated timestamps anywhere on the CRT OSD or Studio UI.
- Don't: Do not use non-deterministic Math.random() inside renderAt(t); drive all static snow grain, scanline jitter, tear slices, and oscilloscope samples deterministically from t so scrubbing and WebM export are 100% frame-reproducible.
- Don't: Do not surround the studio stage with permanent navbars, sidebars, marketing copy sections, or page footers.
- Don't: Do not omit the `data-vf-stage-chrome` attribute on the bottom-right floating pill wrapper and expanded Studio drawer.
- Don't: Do not place the VibeFather credit directly on the open CRT canvas stage; place [CREDIT] strictly inside the expanded Studio drawer footer.
- Don't: Do not ship source maps (`build.sourcemap: false`) or break relative paths (`base: './'`).
- Don't: Do not allow horizontal overflow, clipped OSD/headlines, or overlapping drawers on 390x844 mobile or 1440x900 desktop.
- Don't: Do not auto-play Web Audio static bursts before a user gesture; start muted by default with an obvious mute/unmute toggle in the floating pill.

## Motion
- Deterministic 60fps renderAt(t) 7.2-second seamless loop. CRITICAL INITIAL CAPTURE & PLAYBACK OFFSET: Live playback starts immediately at t = 0.54s so from initial page paint and across the entire t = 0.4s–0.9s window, the curved industrial CRT frame, glowing green OSD '[CHANNEL_LABEL]' ('CH 03'), dynamic raster scanlines, RGB chromatic convergence shimmer, live signal waveform, and bold monochrome '[HEADLINE]' ('NIGHT SHIFT') are ALREADY richly composed and unmistakably visible — NEVER blank, NEVER collapsed to a black screen, and NEVER obscured by opaque static snow. When prefers-reduced-motion is active, hold cleanly at t = 0.85s showing the crisp lit CRT frame, green OSD 'CH 03', scanlines, and glowing headline.
- Outgoing Signal Hold (0.00s to 0.22s): Outgoing Channel A ([SCENE_A_LABEL] 'CH 02 · STANDBY') displays crisp monochrome broadcast geometry and subtle scanline drift just before channel switching.
- Phosphor Horizontal Collapse & Analog Static Cut (0.22s to 0.38s): High-voltage CRT deflection snaps vertically into a blazing 3px horizontal phosphor beam flash across center (0.22s–0.29s), immediately bursting into high-energy deterministic analog white-noise snow and horizontal sync tear bars (0.29s–0.38s) with zero duration lingering into t >= 0.40s.
- Chromatic Snap-Back Lock-In (0.38s to 0.95s): Vertical deflection snaps cleanly open to full curved-tube height by 0.42s, revealing the glowing emerald OSD '[CHANNEL_LABEL]' ('CH 03' + 'VHF-HI · STEREO') in the upper right and locking in the kinetic '[HEADLINE]' ('NIGHT SHIFT') and '[SUBLINE]' with sweeping RGB cyan/crimson chromatic fringe separation that settles smoothly into razor focus alongside dynamic horizontal sync shimmer, glowing scanlines, and an active monochrome waveform bar.
- Prime Broadcast Hold & Living Analog Tube (0.95s to 5.10s): Full composed Channel 03 title frame holds with tactile broadcast authenticity — fine procedural scanlines, slow translucent 60Hz rolling hum bar drifting smoothly top-to-bottom, subtle glass curved specular highlight, live deterministic audio/signal oscilloscope strip in the lower-left, and occasional micro horizontal jitter pulses.
- Mid-Loop Channel Cut & Seamless Reset (5.10s to 7.20s): A punchy secondary analog static tear & phosphor beam collapse transition (5.45s–5.78s) cuts cleanly back through static snow to outgoing Channel A (6.00s–7.20s) so viewers watching a short loop experience the iconic CRT beam collapse + white-noise burst + chromatic snap-back smoothly every cycle.

## Imagery
100% procedural high-DPI HTML5 Canvas 2D broadcast hardware graphics: chamfered dark graphite CRT frame with subtle power LED and curved glass barrel vignette, procedural horizontal phosphor scanlines and RGB aperture-grille subpixel sheen, deterministic monochrome static noise tiles, horizontal sync tear ribbons, high-voltage beam collapse glow, vector calibration crosshairs, live deterministic oscilloscope waveform, and glowing green phosphor OSD text — zero external images, zero external fonts, and zero video files.

## Tone
Dark industrial broadcast hardware precision, crisp monochrome tube contrast, electric emerald phosphor OSD clarity, tactile analog signal energy, and restrained studio minimalism.

---
— Prompt by VibeFather · https://vibefather.ai/t/retro-crt-channel-switch-cut-fx · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
