---
name: "Mobile Voice Chat Input Waveform Bar"
rounded: "full"
colors:
  studio_daylight: "#F6F7F9"
  frosted_porcelain: "#FFFFFF"
  hairline_frost: "#E4E8EF"
  graphite_slate: "#0F172A"
  slate_muted: "#64748B"
  acoustic_emerald: "#10B981"
  deep_forest: "#059669"
  emerald_tint: "#ECFDF5"
  cancel_coral: "#F43F5E"
typography:
  attachment_tile_labels_sender_chips_modal_titles: { family: "Plus Jakarta Sans", weights: [500, 600, 700] }
  chat_bubbles_composer_input_controls_popover: { family: "Inter", weights: [400, 500, 600] }
  live_elapsed_timer_playback_durations_speed_chips_tsx_code: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "Full-viewport centered light studio stage (min-h-screen w-full bg-[#F6F7F9] flex flex-col items-center justify-center px-4 py-8 overflow-x-hidden) with ZERO outer page headers, navbars, or footers. Centered standalone messaging cluster spans w-full max-w-[440px] (358px wide on 390px mobile with 0px horizontal overflow), pairing a compact vertical stack of up to 3 preview bubbles (gap 10px) directly above the 56px–60px morphing voice composer capsule and collapsible 116px attachment tray."
radius: "Morphing composer capsule 9999px (full pill), expanding attachment tray 22px, attachment tile buttons 16px, message and voice bubbles 20px (with tailored 6px corner tail), live waveform bars 9999px, bottom-right Controls & Code pills 9999px, Code modal 18px."
---

# Mobile Voice Chat Input Waveform Bar — Design System

## Overview
Build a standalone, zero-chrome Mobile Voice Chat Input Waveform Bar UI component for [BRAND] centered on a clean pure solid light studio canvas (#F6F7F9). Pairs a compact playable voice-message preview stack above a smoothly morphing mobile messaging composer capsule for [RECIPIENT_NAME] that transitions seamlessly between text input (with an expanding '+' 4-tile frosted attachment tray: Photo, Location, File, Poll) and live voice-recording mode featuring 60fps oscillating emerald waveform bars, live monospace elapsed timer, pointer-tracked slide-left-to-cancel vivid coral trash lock, slide-up hands-free lock, and playable scrubbable voice-note bubbles. Includes a compact floating Controls & Code pill strictly at fixed bottom-4 right-4 tagged with data-vf-stage-chrome.

- Audience: Frontend developers, mobile web product teams, and interaction designers looking for a tactile drop-in messaging input bar with live voice waveform recording, attachment tray morphing, and interactive audio bubble playback.
- Tone: Frosted daylight craft — clean porcelain surfaces, crisp emerald acoustic energy, high-contrast graphite slate, and butter-smooth capsule morphs.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Studio Daylight** `#F6F7F9` — Pure solid full-viewport zero-chrome light studio canvas backdrop
- **Frosted Porcelain** `#FFFFFF` — Morphing input capsule, attachment tray, and incoming message bubble surface
- **Hairline Frost** `#E4E8EF` — Crisp 1px capsule borders, attachment tile rings, and subtle dividers
- **Graphite Slate** `#0F172A` — Primary text, monospace recording timers, and high-contrast interactive states
- **Slate Muted** `#64748B` — Placeholders, slide-to-cancel whisper prompt, and inactive waveform ticks
- **Acoustic Emerald** `#10B981` — Hold-to-talk mic trigger, active waveform bars, and voice playback progress
- **Deep Forest** `#059669` — Playable voice bubble play button, send confirm accent, and emerald hover depth
- **Emerald Tint** `#ECFDF5` — Recorded voice message bubble surface and active live-recording glow
- **Cancel Coral** `#F43F5E` — Live recording indicator pulse dot and slide-left-to-cancel trash lock accent

## Typography
- **Attachment tile labels, sender chips & modal titles** — Plus Jakarta Sans (OFL), weights 500/600/700. Self-host the font files.
- **Chat bubbles, composer input & controls popover** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **Live elapsed timer, playback durations, speed chips & TSX code** — JetBrains Mono (OFL), weights 400/500. Self-host the font files.

## Layout
- Spacing system: Full-viewport centered light studio stage (min-h-screen w-full bg-[#F6F7F9] flex flex-col items-center justify-center px-4 py-8 overflow-x-hidden) with ZERO outer page headers, navbars, or footers. Centered standalone messaging cluster spans w-full max-w-[440px] (358px wide on 390px mobile with 0px horizontal overflow), pairing a compact vertical stack of up to 3 preview bubbles (gap 10px) directly above the 56px–60px morphing voice composer capsule and collapsible 116px attachment tray.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% code-drawn frosted surfaces, dynamic SVG/CSS acoustic waveform bars, geometric monogram avatars, and Lucide vector icons—zero external images, audio files, or CDN requests.

## Shapes
- Border radius: Morphing composer capsule 9999px (full pill), expanding attachment tray 22px, attachment tile buttons 16px, message and voice bubbles 20px (with tailored 6px corner tail), live waveform bars 9999px, bottom-right Controls & Code pills 9999px, Code modal 18px. (token: `full`)

## Components
- Zero-Chrome Frosted Daylight Studio Stage (Full-viewport centered flex column (min-h-screen w-full bg-[#F6F7F9] flex flex-col items-center justify-center px-4 py-8 overflow-x-hidden) fitting cleanly at 1440x900 desktop and 390x844 mobile with 0px horizontal overflow.)
- Playable Voice Message & Attachment Preview Stack (Compact flex-col gap-2.5 stack constrained inside w-full max-w-[440px] so bubbles wrap cleanly and fit within 358px on 390px mobile.)
- Morphing Voice Waveform & Attachment Composer Bar (Centered relative w-full max-w-[440px] container with carefully budgeted flex spacing and min-w-0 truncation so live recording bars, timer, trash lock, and send triggers never overflow on 390px mobile.)
- Floating Bottom-Right Controls & Code Pill (Fixed bottom-4 right-4 z-50 flex items-center gap-2 wrapper tagged with data-vf-stage-chrome; popover and modal stay cleanly inside 390px mobile viewport bounds.)

## Do's and Don'ts
- Don't: Do NOT render any outer page header, hero title, subtitle paragraph, navigation bar, sidebar, or visible page footer outside the standalone voice composer cluster—keep the #F6F7F9 studio canvas 100% zero-chrome.
- Don't: Do NOT forget the exact attribute data-vf-stage-chrome on the fixed bottom-4 right-4 Controls & Code pill wrapper, and keep the optional [CREDIT] link inside the Controls popover rather than floating directly on the stage.
- Don't: Do NOT draw fake phone hardware bezels, top notches, battery icons, virtual keyboards, or mobile OS frames around the composer.
- Don't: Do NOT mention real messaging platforms, chat applications, or mobile operating system brand names anywhere in copy, labels, or code comments.
- Don't: Do NOT call navigator.mediaDevices.getUserMedia automatically on load or trigger microphone permission dialogs—drive the live waveform smoothly via a deterministic procedural acoustic envelope and Web Audio API synthesis.
- Don't: Do NOT display any calendar dates, month/day labels, or years anywhere in the UI—use only audio durations like 0:14 and relative tags like 1m or Just now.
- Don't: Do NOT allow horizontal overflow on 390x844 mobile viewports in Live Recording, Text Composer, or Attachment Tray modes; keep waveform bar count and pill padding safely inside 358px.
- Don't: Do NOT load external CDN fonts, images, or audio files; bundle fonts via Fontsource, synthesize subtle feedback tones via Web Audio API, set base: './' and sourcemap: false in vite.config.ts, and list dependencies in ASSETS.md.

## Motion
- 60fps requestAnimationFrame procedural acoustic envelope animates 24 oscillating emerald waveform bars inside the active recording capsule while ticking a crisp tabular-nums elapsed timer.
- Capsule morph transition smoothly cross-morphs between Text Composer, Expanding '+' Attachment Tray (plus icon rotates 45deg with spring ease; 4 attachment tiles stagger in over 40ms intervals), and Active Voice Recording mode.
- Hold-to-talk pointer gesture on the emerald Mic button tracks horizontal left drag toward the coral Trash cancel lock (crossing -84px snaps the trash target to 1.15x coral fill with a Web Audio tick and cancels cleanly on release) and upward drag (-44px) toward the floating hands-free Lock pill.
- Recorded voice bubbles feature 28 scrubbable waveform bars that illuminate progressively in deep emerald during playback with clickable jump-to-position and tactile 1x / 1.5x / 2x speed pill toggle.
- All spring morphs and waveform pulses respect prefers-reduced-motion cleanly.

## Imagery
100% code-drawn frosted surfaces, dynamic SVG/CSS acoustic waveform bars, geometric monogram avatars, and Lucide vector icons—zero external images, audio files, or CDN requests.

## Tone
Frosted daylight craft — clean porcelain surfaces, crisp emerald acoustic energy, high-contrast graphite slate, and butter-smooth capsule morphs.

---
— Prompt by VibeFather · https://vibefather.ai/t/mobile-voice-chat-input-waveform-bar · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
