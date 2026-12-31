---
name: "Podcast Split Guest Waveform Reel FX"
rounded: "full"
colors:
  broadcast_obsidian_stage: "#080A10"
  acoustic_booth_slate: "#111520"
  tactical_hairline_border: "#232B3E"
  host_signal_amber: "#F59E0B"
  guest_pulse_cyan: "#22D3EE"
  on_air_coral_beacon: "#FB7185"
  broadcast_chalk_white: "#F8FAFC"
  telemetry_silver: "#94A3B8"
  editorial_midnight_slate: "#151B28"
typography:
  kinetic_highlighted_captions_speaker_names_show_header: { family: "Space Grotesk Variable", weights: [600, 700] }
  speaker_roles_control_labels_studio_drawer_inputs: { family: "Inter Variable", weights: [400, 500, 600] }
  channel_telemetry_ch_01_ch_02_db_meters_timecode_code_export: { family: "JetBrains Mono Variable", weights: [500, 600] }
spacing: "Full-viewport locked zero-scroll studio canvas (`h-[100dvh] w-screen overflow-hidden flex items-center justify-center p-3 pb-20 sm:p-6`). The broadcast reel frame scales proportionally to fit inside the available safe stage area (`max-width` and `max-height` leaving >= 72px clearance above the bottom-right control pill) in both 16:9 widescreen (side-by-side dual cards with 20px center gutter + lower kinetic caption dock) and 9:16 vertical reel (stacked upper/lower dual cards + centered waveform bridge + bottom kinetic caption dock). Strict 0px horizontal overflow and zero cropped badges or overlapping pills at both 1440x900 desktop and 390x844 mobile."
radius: "18px outer studio reel frame, 14px split speaker booth cards with tactical chamfered corner accents, 8px kinetic active-word highlight pill, 9999px bottom-right dark frosted control pill, 16px upward Studio popover drawer."
---

# Podcast Split Guest Waveform Reel FX — Design System

## Overview
A pure studio-stage 60fps deterministic dual-speaker podcast clip video studio for [BRAND] featuring host [HOST_NAME] ('[HOST_QUOTE]') and guest [GUEST_NAME] ('[GUEST_QUOTE]') with primary accent [ACCENT_HEX], exposing renderAt(ctx, width, height, tSeconds, config) and window.__VF_RENDER_AT__(t). Both split host & guest cards are clearly visible, crisp, and luminous from t=0.4s with alternating active-speaker glowing borders, synchronized 28-band dual frequency waveforms with peak-hold bars, and kinetic word-highlighted editorial captions. Includes 16:9 / 9:16 switcher, Obsidian Dark / Transparent Alpha / Editorial Slate backdrop toggle, editable show/speaker names and quotes, watermark-free 60fps WebM & 2x PNG local export, and Web / HyperFrames / Remotion code tabs inside a single bottom-right data-vf-stage-chrome pill.

- Audience: Podcast producers, tech interview hosts, video editors, and indie creators turning two-person conversations into polished horizontal and vertical social clips.
- Tone: Tactical broadcast editorial: obsidian studio acoustic depth, sharp tactical corner reticles, warm amber and cool cyan channel separation, and crisp kinetic magazine caption typography.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Broadcast Obsidian Stage** `#080A10` — Default deep studio canvas backdrop maximizing luminous speaker border and waveform contrast
- **Acoustic Booth Slate** `#111520` — Elevated surface fill for split host/guest broadcast cards and dark frosted Studio pill
- **Tactical Hairline Border** `#232B3E` — Crisp 1px structural divider, inactive speaker card frame, and subtle corner registration ticks
- **Host Signal Amber** `#F59E0B` — Default [ACCENT_HEX] powering Channel 01 luminous active border, 28-band waveform bars, and word highlight pill
- **Guest Pulse Cyan** `#22D3EE` — Secondary channel luminous active border, Channel 02 frequency spectrum, and guest caption highlight pill
- **On-Air Coral Beacon** `#FB7185` — Tactile studio recording dot and high-peak VU limiter ticks on the broadcast header strip
- **Broadcast Chalk White** `#F8FAFC` — High-contrast speaker names, kinetic editorial caption typography, and crisp control icons
- **Telemetry Silver** `#94A3B8` — Channel codes (CH 01 / CH 02), dB level readout, inactive caption words, and Studio drawer labels
- **Editorial Midnight Slate** `#151B28` — Optional rich editorial slate stage backdrop preset alongside Obsidian Dark and Transparent Alpha

## Typography
- **Kinetic Highlighted Captions, Speaker Names & Show Header** — Space Grotesk Variable (OFL), weights 600/700. Self-host the font files.
- **Speaker Roles, Control Labels & Studio Drawer Inputs** — Inter Variable (OFL), weights 400/500/600. Self-host the font files.
- **Channel Telemetry (CH 01 / CH 02), dB Meters, Timecode & Code Export** — JetBrains Mono Variable (OFL), weights 500/600. Self-host the font files.

## Layout
- Spacing system: Full-viewport locked zero-scroll studio canvas (`h-[100dvh] w-screen overflow-hidden flex items-center justify-center p-3 pb-20 sm:p-6`). The broadcast reel frame scales proportionally to fit inside the available safe stage area (`max-width` and `max-height` leaving >= 72px clearance above the bottom-right control pill) in both 16:9 widescreen (side-by-side dual cards with 20px center gutter + lower kinetic caption dock) and 9:16 vertical reel (stacked upper/lower dual cards + centered waveform bridge + bottom kinetic caption dock). Strict 0px horizontal overflow and zero cropped badges or overlapping pills at both 1440x900 desktop and 390x844 mobile.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% procedural high-DPI HTML5 Canvas 2D broadcast motion graphics: dual acoustic studio booth cards with micro-dot sound-panel texture, backlit ambient halo glow, clean editorial geometric speaker bust illustrations with broadcast headphones and boom condenser mics, tactical corner crosshair ticks, dual 28-band audio frequency spectrum bars with peak-hold indicators, and kinetic word-highlighted caption strip. Zero external images.

## Shapes
- Border radius: 18px outer studio reel frame, 14px split speaker booth cards with tactical chamfered corner accents, 8px kinetic active-word highlight pill, 9999px bottom-right dark frosted control pill, 16px upward Studio popover drawer. (token: `full`)

## Components
- Full-Viewport Dual-Speaker Podcast Reel Canvas Stage (Fixed full-viewport centered stage (`h-[100dvh] w-screen overflow-hidden flex items-center justify-center p-3 pb-20 sm:p-6`). Responsive canvas container preserves exact 16:9 or 9:16 aspect ratio within safe stage bounds with strict 0px horizontal overflow and >= 72px clearance above the bottom-right control pill on both 1440x900 desktop and 390x844 mobile.)
- Corner Floating Control Pill & Collapsible Studio Drawer (Pinned `fixed bottom-4 right-4 z-30` on desktop and `fixed bottom-3 right-3 left-3 sm:left-auto z-30` on 390x844 mobile with crisp 1px slate border, compact non-wrapping controls, and zero overlap with the canvas stage.)

## Do's and Don'ts
- Don't: Do NOT render a blank, black, or half-faded-in frame at t = 0.0s-0.85s or across the loop seam; both split host & guest cards, active luminous border, waveforms, and kinetic caption must be crisp, luminous, and immediately legible from t = 0.4s onward.
- Don't: Do NOT draw lazy plain-circle-with-two-initials avatars; craft genuine editorial geometric studio speaker illustrations with headphones, boom mic silhouettes, and backlit studio halos in Canvas 2D.
- Don't: Do NOT omit `window.__VF_RENDER_AT__(t)` or `renderAt(ctx, width, height, tSeconds, config)`, and never call non-deterministic `Math.random()` inside `renderAt(t)`.
- Don't: Do NOT rely on WebGL contexts that can fail or drop alpha transparency in headless Chromium; render purely on high-DPI HTML5 Canvas 2D.
- Don't: Do NOT add permanent sidebars, top navbars, marketing copy blocks, or visible page footers outside the full-viewport motion stage.
- Don't: Do NOT omit the `data-vf-stage-chrome` attribute on the bottom-right control pill wrapper and its collapsible Studio drawer, and keep `[CREDIT]` ('Template by VibeFather') strictly inside the Studio drawer footer.
- Don't: Do NOT display any calendar years (no 2024/2025/2026/2027), recording dates, or copyright years anywhere on the reel or controls; use ordinal episode tags like `EP. 42`.
- Don't: Do NOT mention any real podcast networks, platforms, audio brands, or competitor names anywhere in copy, code, or comments.
- Don't: Do NOT autoplay Web Audio before a user gesture; default to muted with a clear mute/unmute toggle.
- Don't: Do NOT emit source maps (`build.sourcemap: false`), break relative paths (`base: './'`), make external network requests, or allow cropped badges, clipped captions, or overlapping pills on 1440x900 desktop or 390x844 mobile.

## Motion
- Deterministic 60fps renderAt(ctx, width, height, tSeconds, config) seamless 8.0-second dual-speaker dialogue loop mirrored on window.__VF_RENDER_AT__(t). Live page opens immediately at t = 0.50s so both split host/guest booth cards, glowing active Host border, vibrant frequency waveforms, and mid-phrase highlighted caption are crisp, luminous, centered, and legible from the first rendered frame (zero blank intro, zero black loop seam). When prefers-reduced-motion is active, hold statically at t = 0.50s.
- Alternating active-speaker luminous border handover: Channel 01 (Host) holds active spotlight across t = 0.0s..3.85s with crisp multi-layer amber outer glow, 2px luminous rim, and a travelling specular light comet tracing the card perimeter; between t = 3.85s..4.20s a smooth cubic crossfade hands illumination seamlessly to Channel 02 (Guest) in vibrant cyan across t = 4.20s..7.70s before smoothly crossfading back into Channel 01 across t = 7.70s..8.0s so t = 8.0s matches t = 0.0s seamlessly.
- Synchronized dual 28-band frequency waveforms: each speaker card houses a dedicated stereo-mirrored bar spectrum with floating peak-hold ticks driven by deterministic harmonic waves locked to active speaker speech syllables (high energy dynamic response on active channel; calm low-level acoustic noise floor on listening channel) plus live dB telemetry readout.
- Kinetic word-by-word highlighted editorial captions: pre-wrapped balanced multi-line typography anchored in the caption dock (zero vertical reflow jumps) with an interpolated glowing highlight pill gliding smoothly across the currently spoken word (`scale(1.04)` subtle pop and high-contrast ink) and crisp speaker tag swap on handover.

## Imagery
100% procedural high-DPI HTML5 Canvas 2D broadcast motion graphics: dual acoustic studio booth cards with micro-dot sound-panel texture, backlit ambient halo glow, clean editorial geometric speaker bust illustrations with broadcast headphones and boom condenser mics, tactical corner crosshair ticks, dual 28-band audio frequency spectrum bars with peak-hold indicators, and kinetic word-highlighted caption strip. Zero external images.

## Tone
Tactical broadcast editorial: obsidian studio acoustic depth, sharp tactical corner reticles, warm amber and cool cyan channel separation, and crisp kinetic magazine caption typography.

---
— Prompt by VibeFather · https://vibefather.ai/t/podcast-split-guest-waveform-reel-fx · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
