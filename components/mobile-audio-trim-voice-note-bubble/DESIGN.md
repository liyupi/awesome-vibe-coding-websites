---
name: "Mobile Audio Trim Voice Note Bubble"
rounded: "full"
colors:
  studio_porcelain: "#F5F7FA"
  frosted_bubble_glass: "#FFFFFF"
  calm_mist_well: "#EEF2F7"
  glass_hairline_border: "#E2E8F0"
  daylight_cobalt: "#2563EB"
  calm_emerald: "#059669"
  soft_iris: "#6366F1"
  unplayed_waveform_mist: "#CBD5E1"
  workspace_carbon_ink: "#0F172A"
  calm_graphite_meta: "#64748B"
typography:
  speaker_name_note_caption_drawer_headings: { family: "Plus Jakarta Sans Variable", weights: [500, 600, 700] }
  channel_subtitle_transcript_copy_toggle_pills_controls_ui: { family: "Inter Variable", weights: [400, 500, 600] }
  elapsed_total_duration_timer_scrub_tooltip_trim_range_speed_badge_code_snippets: { family: "JetBrains Mono Variable", weights: [400, 500, 600] }
spacing: "Full-viewport centered zero-chrome frosted daylight stage (min-h-[100dvh] w-full flex items-center justify-center px-3.5 py-5 sm:p-8) with strict 0px horizontal overflow at 390x844 mobile and 1440x900 desktop. The centered voice-note bubble card is w-full max-w-[396px] with balanced 18px–20px outer padding, a spacious 56px tall 44-bar waveform rail flanked by a 46px circular Play/Pause button and 44px-wide speed pill, clean 12px–14px vertical stack rhythm, and comfortable >= 40px touch controls."
radius: "Outer frosted voice-note bubble 28px (rounded-[28px]) with subtle chat-tail corner nuance (rounded-bl-[10px]), Play/Pause button full circle (9999px), waveform bar stems full pill (9999px), speed cycle pill / Trim pill / Audio mute pill full pill (9999px), inner transcript peek box 16px (rounded-2xl), floating bottom-right Controls/Code pill full pill (9999px)."
---

# Mobile Audio Trim Voice Note Bubble — Design System

## Overview
A standalone, zero-chrome Mobile Chat Voice-Note Waveform Player & Audio Trim Bubble component for [BRAND] centered on a bright frosted-daylight studio canvas (#F5F7FA). Inside a crisp translucent glass chat bubble with zero fake phone bezel and zero outer page chrome, it features interactive click-and-drag 44-bar waveform scrubbing, optional draggable In/Out clip trim handles, a morphing spring Play/Pause button, a 1x / 1.5x / 2x playback speed cycle pill, a gesture-unlocked Web Audio gentle voice-cadence tone preview modulated by bar amplitude, a synchronized phrase transcript peek, and a live elapsed/total duration timer.

- Audience: Mobile product designers, messaging and workspace frontend engineers, and design-system architects crafting tactile voice-note players, waveform scrubbers, and audio trim bubbles.
- Tone: Frosted daylight glass, calm workspace clarity, tactile audio instrument precision, quiet and inviting.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Studio Porcelain** `#F5F7FA` — Pure bright zero-chrome studio stage canvas framing the centered frosted voice-note bubble
- **Frosted Bubble Glass** `#FFFFFF` — Translucent bright frosted-daylight glass card surface with crisp specular border
- **Calm Mist Well** `#EEF2F7` — Recessed waveform track capsule, inactive speed/trim pills, and transcript peek card
- **Glass Hairline Border** `#E2E8F0` — 1px architectural border framing the voice-note bubble, trim pill, and floating chrome
- **Daylight Cobalt** `#2563EB` — Default [ACCENT_HEX] Play/Pause orb fill, illuminated played waveform bars, and active trim brackets
- **Calm Emerald** `#059669` — Optional calm workspace accent swatch and live audio-synthesis ready indicator dot
- **Soft Iris** `#6366F1` — Optional glass accent swatch and subtle radial daylight studio ambient glow
- **Unplayed Waveform Mist** `#CBD5E1` — Unplayed waveform bar stems providing clean figure-ground contrast against played bars
- **Workspace Carbon Ink** `#0F172A` — High-contrast speaker name, live elapsed duration timer, speed value, and highlighted spoken caption
- **Calm Graphite Meta** `#64748B` — Channel subtitle, total duration denominator, dimmed unspoken caption words, and trimmed-out bar state

## Typography
- **Speaker name, note caption & drawer headings** — Plus Jakarta Sans Variable (OFL), weights 500/600/700. Self-host the font files.
- **Channel subtitle, transcript copy, toggle pills & controls UI** — Inter Variable (OFL), weights 400/500/600. Self-host the font files.
- **Elapsed/total duration timer, scrub tooltip, trim range, speed badge & code snippets** — JetBrains Mono Variable (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Full-viewport centered zero-chrome frosted daylight stage (min-h-[100dvh] w-full flex items-center justify-center px-3.5 py-5 sm:p-8) with strict 0px horizontal overflow at 390x844 mobile and 1440x900 desktop. The centered voice-note bubble card is w-full max-w-[396px] with balanced 18px–20px outer padding, a spacious 56px tall 44-bar waveform rail flanked by a 46px circular Play/Pause button and 44px-wide speed pill, clean 12px–14px vertical stack rhythm, and comfortable >= 40px touch controls.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% pure code-drawn frosted-daylight glass UI featuring a sculpted 44-bar interactive speech-cadence waveform scrubber, draggable trim brackets, minimalist geometric SVG sender monogram emblem, and Lucide React icons. Zero raster images, zero external audio files or URLs.

## Shapes
- Border radius: Outer frosted voice-note bubble 28px (rounded-[28px]) with subtle chat-tail corner nuance (rounded-bl-[10px]), Play/Pause button full circle (9999px), waveform bar stems full pill (9999px), speed cycle pill / Trim pill / Audio mute pill full pill (9999px), inner transcript peek box 16px (rounded-2xl), floating bottom-right Controls/Code pill full pill (9999px). (token: `full`)

## Components
- Zero-Chrome Frosted Daylight Studio Stage (Full-viewport centered flex stage (min-h-[100dvh] w-full bg-[#F5F7FA] flex items-center justify-center overflow-x-hidden px-3.5 py-5 sm:p-8) framing ONLY the standalone frosted glass voice-note bubble card (w-full max-w-[396px]).)
- Sender Identity Micro-Header & Inline Trim Toggle (Compact header row (`flex items-center justify-between gap-2.5`) above a clean 13px caption line.)
- Morphing Play/Pause, 44-Bar Scrubbing Waveform & Audio Trim Rails (Horizontal flex player strip (`flex items-center gap-2.5`) with touch-friendly 46px Play button, flexible 44-bar waveform container (`h-12 flex-1 relative touch-none select-none`), and fixed-width 46px monospace speed pill (`tabular-nums`).)
- Live Elapsed Duration Timer, Tone Preview Toggle & Synced Transcript Peek (Compact flex status strip (`mt-3 flex items-center justify-between gap-2 text-xs`) above a soft rounded-2xl transcript peek well (`mt-2.5 bg-[#F8FAFC] border border-[#E2E8F0]/80 px-3.5 py-2.5 text-[13px] leading-relaxed`).)
- Floating Corner Controls & Code Chrome (Outer wrapper strictly `fixed bottom-4 right-4 z-50` with `data-vf-stage-chrome`; upward-opening frosted white glass popovers (`w-[324px]` Controls, `w-[460px]` Code, `max-w-[calc(100vw-32px)]`) with Escape key and outside-click dismissal.)

## Do's and Don'ts
- Don't: Do NOT add any outer page title, navbar, hero headline, marketing description, or page footer outside the centered standalone frosted-daylight voice-note bubble.
- Don't: Do NOT omit the data-vf-stage-chrome attribute on the fixed bottom-4 right-4 Controls/Code pill wrapper and its open drawers.
- Don't: Do NOT place any VibeFather branding or credit on the #F5F7FA studio canvas; tuck the optional [CREDIT] link strictly inside the Controls drawer footer.
- Don't: Do NOT draw a fake smartphone hardware bezel, notch, dynamic island, or mobile OS status bar around the component bubble.
- Don't: Do NOT display any calendar years, dates, or wall-clock chat timestamps (e.g., '3:15 PM', 'Today', 'Yesterday') — display ONLY audio track elapsed/total duration timers (e.g., '0:14 / 0:38').
- Don't: Do NOT mention any real messaging or audio app brand names (such as WhatsApp, Telegram, Slack, iMessage, Discord, Signal, or Loom) or competitor names anywhere in copy, code, or comments.
- Don't: Do NOT autoplay Web Audio on page load — synthesize voice-cadence tones strictly after an explicit user gesture (clicking Play or scrubbing) and always provide an immediate mute toggle.
- Don't: Do NOT load external fonts, CDN scripts, remote images, external MP3/WAV audio files, or backend APIs; set base: './' and build.sourcemap: false, and enforce strict 0px horizontal overflow at 390x844 mobile and 1440x900 desktop.

## Motion
- Play/Pause circular button morphs smoothly via Motion AnimatePresence spring (scale 0.72 -> 1.0, rotate -18deg -> 0deg, stiffness 520, damping 28) with tactile 0.93 whileTap compression and a soft concentric breathing halo pulse while actively playing
- Waveform bars respond 1:1 to pointer-capture click/drag scrubbing with zero lag; the bar directly under the live playhead or pointer subtly elevates in height/scale while a floating monospace scrub tooltip tracks the active timestamp smoothly
- Playback speed pill cycles 1x -> 1.5x -> 2x -> 1x with crisp vertical digit pop transition (AnimatePresence slide-fade, 160ms) and immediate tempo adjustment on both timer progression and Web Audio synthesis cadence
- Trim Mode glides frosted In and Out bracket handles into place over the waveform via spring reveal (stiffness 420, damping 32), dimming exterior bars smoothly to 0.28 opacity as handles drag
- Synchronized transcript drawer expands smoothly with height/opacity animation and smoothly transitions active spoken phrase opacity/weight as playback crosses segment cues; all motion respects prefers-reduced-motion cleanly

## Imagery
100% pure code-drawn frosted-daylight glass UI featuring a sculpted 44-bar interactive speech-cadence waveform scrubber, draggable trim brackets, minimalist geometric SVG sender monogram emblem, and Lucide React icons. Zero raster images, zero external audio files or URLs.

## Tone
Frosted daylight glass, calm workspace clarity, tactile audio instrument precision, quiet and inviting.

---
— Prompt by VibeFather · https://vibefather.ai/t/mobile-audio-trim-voice-note-bubble · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
