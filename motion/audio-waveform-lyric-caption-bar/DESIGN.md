---
name: "Audio Waveform Lyric Caption Bar"
rounded: "full"
colors:
  midnight_studio_abyss: "#080A12"
  aurora_glass_chamber: "#101524"
  equalizer_rail_well: "#1A2236"
  electric_emerald: "#10B981"
  neon_aurora_cyan: "#22D3EE"
  playful_electric_violet: "#8B5CF6"
  spoken_core_white: "#F8FAFC"
  past_word_silver: "#CBD5E1"
  upcoming_word_mist: "#64748B"
typography:
  bold_kinetic_word_by_word_captions: { family: "Plus Jakarta Sans", weights: [500, 600, 700, 800] }
  script_preset_switcher_chips_speaker_credit: { family: "Space Grotesk", weights: [600, 700] }
  live_timecode_frequency_readout_code_drawer: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Full-bleed 100vw x 100dvh deep midnight (#080A12) stage with zero page scroll and zero permanent headers/sidebars/footers. On 1440x900 desktop, a generous glowing frosted audio-caption deck sits dead-center occupying ~84% width x ~68% height: subtle top micro-bar ([BRAND] + [SHOW_BADGE] + live word progress), luminous 48-bar symmetrical equalizer band spanning ~86% card width across the upper half, large expressive auto-wrapped kinetic caption lines (~44px–50px Plus Jakarta Sans 800) with glowing spring underline across the lower center, and a crisp speaker + progress waveform strip below; on 9:16 and 390x844 mobile portrait, the 48-bar symmetrical spectrum adapts cleanly across the full inner card width with tall punchy bars above crisp 24px–28px wrapped captions and >= 72px bottom clearance above the compact floating capsule. Single collapsed bottom-right floating capsule sits 16px inset from viewport edges (<= 40px tall)."
radius: "28px playful optical corners on the floating midnight caption chamber (20px on mobile); 999px full capsule on all 48 rounded equalizer bars, the active word glowing halo pill, the gliding spring underline, the script preset badges, and the bottom-right floating capsule; 16px on the Controls/Export popover; 10px on palette swatches, inputs, and code tabs."
---

# Audio Waveform Lyric Caption Bar — Design System

## Overview
A pure-stage, zero-chrome full-bleed deep midnight (#080A12) 60fps deterministic podcast and short-form video audio-caption motion block for fictional creator brand [BRAND] ('Tonalis'). At t = 0.00s, the complete focal audio-caption composition is ALREADY vivid, energetic, and sharply balanced—displaying a floating subtle aurora capsule framing a luminous 48-bar symmetrical harmonic equalizer spectrum pulsing brightly in Electric Emerald (#10B981) and Neon Cyan (#22D3EE) right above bold Plus Jakarta Sans kinetic captions ([SCRIPT_TEXT]) where the currently spoken word scales dynamically with an electric emerald-cyan glow and a smooth glowing spring underline beneath it, anchored by a crisp micro-pill ([SHOW_BADGE] · [SPEAKER_NAME]). Across a seamless 8.0-second deterministic loop exposed via window.__vfSeek(t), the word-by-word highlight glides musically through every word of the active script preset ('Product Launch', 'Podcast Clip', 'Creator Hook') in tight harmonic sync with the 48-bar symmetrical spectrum before cycling effortlessly back to t = 0.00s. On initial load, only the live 60fps audio waveform caption stage occupying >= 82% focal dominance and ONE collapsed bottom-right floating capsule (<= 40px tall, carrying data-vf-stage-chrome) appear; Controls/Export popover and slide-over React/Motion, GSAP, and Plain HTML Code drawer open strictly on demand.

- Audience: Podcast producers, short-form video creators, indie founders, and social media editors adding expressive kinetic audio-waveform captions to videos and transparent Alpha overlays.
- Tone: Kinetic creator studio vibrancy, playful elastic rhythm, and luminous midnight-aurora clarity — electric emerald and cyan harmonic waves paired with crisp oversized spoken-word typography.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Midnight Studio Abyss** `#080A12` — Full-bleed 100dvh studio canvas backdrop beneath the glowing audio-caption deck
- **Aurora Glass Chamber** `#101524` — Translucent rounded caption card chamber housing the 48-bar equalizer and lyric stage
- **Equalizer Rail Well** `#1A2236` — Subtle recessed waveform rail track, inactive caption progress track, and crisp 1px borders
- **Electric Emerald** `#10B981` — Center-spectrum equalizer peak bars, active spoken word gradient start, and glowing spring underline
- **Neon Aurora Cyan** `#22D3EE` — Outer harmonic equalizer bars, active word highlight gradient end, and soft glow bloom
- **Playful Electric Violet** `#8B5CF6` — Ambient aurora cloud ribbon behind the spectrum and subtle equalizer edge harmony
- **Spoken Core White** `#F8FAFC` — High-luminance active spoken word highlight face, studio badge text, and crisp playhead dot
- **Past Word Silver** `#CBD5E1` — Already-spoken words remaining brightly readable after the highlight sweeps past
- **Upcoming Word Mist** `#64748B` — Upcoming words queued cleanly with clear legibility awaiting their highlight beat

## Typography
- **Bold Kinetic Word-by-Word Captions** — Plus Jakarta Sans (OFL), weights 500/600/700/800. Self-host the font files.
- **Script Preset Switcher Chips & Speaker Credit** — Space Grotesk (OFL), weights 600/700. Self-host the font files.
- **Live Timecode, Frequency Readout & Code Drawer** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Full-bleed 100vw x 100dvh deep midnight (#080A12) stage with zero page scroll and zero permanent headers/sidebars/footers. On 1440x900 desktop, a generous glowing frosted audio-caption deck sits dead-center occupying ~84% width x ~68% height: subtle top micro-bar ([BRAND] + [SHOW_BADGE] + live word progress), luminous 48-bar symmetrical equalizer band spanning ~86% card width across the upper half, large expressive auto-wrapped kinetic caption lines (~44px–50px Plus Jakarta Sans 800) with glowing spring underline across the lower center, and a crisp speaker + progress waveform strip below; on 9:16 and 390x844 mobile portrait, the 48-bar symmetrical spectrum adapts cleanly across the full inner card width with tall punchy bars above crisp 24px–28px wrapped captions and >= 72px bottom clearance above the compact floating capsule. Single collapsed bottom-right floating capsule sits 16px inset from viewport edges (<= 40px tall).
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% procedural high-DPI HTML5 Canvas 2D midnight-aurora audio-caption visualizer: soft multi-lobe emerald-cyan-violet ambient aurora glow behind a frosted dark caption deck, 48-bar symmetrical rounded capsule equalizer spectrum with mirrored floor glow reflection and subtle peak caps, bold oversized kinetic word-by-word typography with active halo pill and elastic gradient underline, procedural audio-badge ring avatar, and sleek live timeline progress bar. Zero external images, audio files, or copyrighted lyrics.

## Shapes
- Border radius: 28px playful optical corners on the floating midnight caption chamber (20px on mobile); 999px full capsule on all 48 rounded equalizer bars, the active word glowing halo pill, the gliding spring underline, the script preset badges, and the bottom-right floating capsule; 16px on the Controls/Export popover; 10px on palette swatches, inputs, and code tabs. (token: `full`)

## Components
- Full-Bleed Midnight-Aurora 60fps Waveform & Caption Stage (Fixed 100vw x 100dvh deep midnight (#080A12) container (overflow-hidden) centering the DPR-scaled HTML5 Canvas at >= 82% focal dominance across 1440x900 desktop and 390x844 portrait mobile (responsive 48-bar spectrum, generous >= 24px captions, and >= 72px bottom clearance above the compact capsule) and zero scroll.)
- Collapsed Bottom-Right Floating Action Capsule (Fixed bottom-4 right-4 z-30 wrapper with data-vf-stage-chrome, inline-flex items-center gap-1 h-9 sm:h-10 px-1.5 rounded-full, strictly <= 40px height and compact icon-only layout on 390x844 mobile with zero horizontal overflow.)
- On-Demand Script Presets, Caption Editor & Export Popover (Fixed bottom-16 right-4 z-40 frosted midnight panel (bg-[#101524]/96 backdrop-blur-2xl border border-[#22D3EE]/20 rounded-2xl p-4 shadow-2xl) wrapped in data-vf-stage-chrome with >= 36px touch targets.)
- On-Demand Multi-Engine Slide-Over Code Drawer (Fixed inset-y-0 right-0 z-40 flex flex-col bg-[#0B0F1A]/96 backdrop-blur-2xl border-l border-[#22D3EE]/18 with sticky tab switcher header and independently scrollable JetBrains Mono code viewport.)

## Do's and Don'ts
- Don't: NO permanent top header, NO permanent sidebar, NO permanent heavy bottom timeline deck, and NO page footer on initial load; the full-bleed deep midnight (#080A12) 100dvh stage must center the 48-bar equalizer and kinetic caption bar at >= 82% focal dominance with only ONE collapsed bottom-right floating capsule (<= 40px tall) tagged with data-vf-stage-chrome.
- Don't: NEVER open on flat zero-height bars or blank unhighlighted text during t = 0.00s–0.80s: at t = 0.00s, the luminous 48-bar symmetrical equalizer spectrum MUST already pulse cleanly above bold kinetic captions with an active glowing emerald-cyan highlighted word and spring underline.
- Don't: Render ZERO 'VibeFather' or 'Template by VibeFather' strings anywhere in the UI, floating capsule, canvas, popover, or copyable code snippets (omit [CREDIT] visually in this pure motion stage), and never use the phrase 'Vibe Motion' anywhere.
- Don't: Never use copyrighted song lyrics, real podcast networks, music apps, or social media brand logos (no Spotify, Apple Podcasts, YouTube, TikTok, Descript, CapCut), and never display any calendar dates or years anywhere.
- Don't: No backend, remote API endpoints, analytics scripts, or external HTTP requests at runtime.
- Don't: Never include external CDN URLs (no fonts.googleapis, fonts.gstatic, unpkg, jsdelivr, or cdnjs links) anywhere in index.html, TypeScript source, or the copyable React/Motion, GSAP, and Plain HTML code tabs.
- Don't: Never use href='./' or bare directory links anywhere; use button elements or href='#' only for interactive actions.
- Don't: No source maps in production builds (set build.sourcemap: false in vite.config.ts) and keep dist/ well under 20 MB.
- Don't: Never autoplay Web Audio on initial page load; initialize AudioContext strictly after an explicit user click on the Audio Mute/Unmute toggle, with zero external .mp3/.wav files.
- Don't: Never hide elements with clip-path: inset(...) paired with IntersectionObserver; guarantee zero console errors, crisp centered mobile framing at 390x844 with >= 24px captions and >= 72px bottom clearance above the compact capsule, and zero horizontal overflow.

## Motion
- Pure deterministic 60fps seamless 8.0-second cycle (480 frames, speed-scalable 0.5x–2.0x) computed strictly from elapsed seconds t via renderCaptionFrame(ctx, w, h, t, config) and externally controllable via window.__vfSeek(t) so every equalizer bar height, active word scale pop, electric glow aura, and spring underline position is 100% pixel-reproducible.
- CRITICAL FRAME-0 PRESENCE (0.00s–0.80s): NEVER open on flat bars or dim unhighlighted text! At t = 0.00s, all 48 symmetrical equalizer bars are ALREADY pulsing brightly in a rich harmonic bell-curve profile (electric emerald core tapering to neon cyan and violet tips with subtle mirrored reflection glow), AND the bold kinetic caption is ALREADY vividly highlighted on its active energized word with slight scale pop (1.09x), electric emerald-cyan bloom, and glowing spring underline locked cleanly beneath it.
- 48-Bar Symmetrical Harmonic Equalizer Physics: Bars 0..47 mirror symmetrically around the center axis (indices 23 & 24 peak highest), synthesized deterministically from 5 integer-periodic harmonic oscillators modulated by the current spoken word's syllable attack-decay envelope so every bar dances fluidly with organic musicality and wraps identically at t = 8.0s -> 0.0s.
- Kinetic Word-by-Word Highlight & Elastic Spring Underline: Each word in [SCRIPT_TEXT] receives a syllable-proportional time slot across the 8.0s loop. When a word activates, it springs dynamically to 1.09x scale (-2px micro-lift) with vibrant Electric Emerald (#10B981) to Neon Aurora Cyan (#22D3EE) fill and soft radial bloom; a rounded luminous spring underline glides smoothly horizontally between consecutive words on the same line (and cleanly dissolves/re-springs on line wraps) while spoken words settle to crisp Past Word Silver (#CBD5E1).
- Interactive preset cadence & reduced-motion fallback: Switching between 'Product Launch', 'Podcast Clip', and 'Creator Hook' immediately re-measures word spans and syncs the 48-bar speech rhythm. Under prefers-reduced-motion: reduce, pause deterministically at the expressive mid-phrase showcase frame (t = 2.40s, showing vibrant symmetrical 48-bar spectrum peaks and the bold glowing highlighted focal word with spring underline) while preset switching, live text editing, scrubbing, and exports remain fully interactive.

## Imagery
100% procedural high-DPI HTML5 Canvas 2D midnight-aurora audio-caption visualizer: soft multi-lobe emerald-cyan-violet ambient aurora glow behind a frosted dark caption deck, 48-bar symmetrical rounded capsule equalizer spectrum with mirrored floor glow reflection and subtle peak caps, bold oversized kinetic word-by-word typography with active halo pill and elastic gradient underline, procedural audio-badge ring avatar, and sleek live timeline progress bar. Zero external images, audio files, or copyrighted lyrics.

## Tone
Kinetic creator studio vibrancy, playful elastic rhythm, and luminous midnight-aurora clarity — electric emerald and cyan harmonic waves paired with crisp oversized spoken-word typography.

---
— Prompt by VibeFather · https://vibefather.ai/t/audio-waveform-lyric-caption-bar · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
