---
name: "Browser Podcast Audiogram Video Maker"
rounded: "full"
colors:
  deep_vinyl_charcoal: "#09080C"
  warm_broadcast_obsidian: "#131118"
  smoked_velvet_surface: "#1C1924"
  ivory_editorial_paper: "#F6F1EA"
  warm_stone_mist: "#9C94A8"
  signal_vermilion: "#FF5436"
  studio_amber_gold: "#F5A623"
  acoustic_teal: "#2DD4BF"
typography:
  editorial_display_episode_titles: { family: "Fraunces", weights: [500, 600, 700] }
  studio_ui_kinetic_karaoke_captions: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  broadcast_timecodes_frequencies_export_specs: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "Broadcast desk workspace grid: 56px top studio header, central live Canvas cinema stage with generous dark matte framing (24px desktop stage padding) stacked above a 116px interactive waveform scrubber & trim dock, paired with a 360px right editorial inspector rail (16px internal padding, 12px control stack gaps). Below the studio desk sits a 64px-padded starter template gallery strip."
radius: "Warm tactile broadcast hardware geometry: 16px audiogram stage frame and starter recipe cards, 12px inspector sections and audio dropzones, 8px visualizer pills and karaoke word capsules, 9999px playhead transport buttons and live indicator badges."
---

# Browser Podcast Audiogram Video Maker — Design System

## Overview
Build a creator-favorite, zero-backend browser podcast audiogram and animated karaoke-caption video studio for [BRAND], preloaded with [SHOW_TITLE] — '[EPISODE_HEADLINE]' hosted by [HOST_NAME]. Creators can load any local MP3/WAV/M4A/OGG audio clip OR test immediately with 3 built-in rich procedural Web Audio spoken-rhythm and ambient-synth podcast demo tracks with synced word-level transcripts. Users switch across 5 reactive waveform visualizers (Circular Halo, Precision Equalizer Bars, Silk Ribbon, Dual Mirror, Pulse Dot Matrix), edit live word-by-word highlighted kinetic karaoke captions, customize episode cover artwork (4 procedural editorial plates or custom image upload), flip between 16:9 landscape, 9:16 vertical reel, and 1:1 square aspect ratios, dial in custom broadcast brand colors, trim clips on an interactive waveform scrubber, and export watermark-free 60fps MediaRecorder WebM videos (muxing live Web Audio when active) plus crisp 2x high-DPI PNG episode cover cards completely offline in the browser.

- Audience: Podcast hosts, independent audio producers, newsletter creators, social media video editors, and creative studios turning spoken highlights into shareable video clips.
- Tone: Dark cinematic editorial broadcast — magazine-grade serif elegance paired with precision audio-desk instrumentation, warm vermilion-and-amber stage lighting, and zero visual clutter.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Deep Vinyl Charcoal** `#09080C` — Primary studio backdrop, cinema stage surround, and editorial contrast anchor
- **Warm Broadcast Obsidian** `#131118` — Header deck, inspector rail, and bottom audio timeline bar with 1px rgba(246,241,234,0.09) borders
- **Smoked Velvet Surface** `#1C1924` — Control cards, visualizer selector tiles, caption editor blocks, and active segmented pills
- **Ivory Editorial Paper** `#F6F1EA` — Fraunces display headlines, active karaoke typography, and primary labels (WCAG AAA on dark)
- **Warm Stone Mist** `#9C94A8` — Timecodes, host subtitles, upcoming karaoke words, and secondary control labels (WCAG AA compliant)
- **Signal Vermilion** `#FF5436` — Signature broadcast accent: active karaoke highlight pill, playhead needle, live waveform energy, and Export WebM CTA
- **Studio Amber Gold** `#F5A623` — Secondary editorial accent: waveform peak harmonic tips, episode number badge, and cover rim lighting
- **Acoustic Teal** `#2DD4BF` — Secondary spectrum highlight, trim handle indicators, and export-complete confirmation state

## Typography
- **Editorial Display & Episode Titles** — Fraunces (OFL), weights 500/600/700. Self-host the font files.
- **Studio UI & Kinetic Karaoke Captions** — Plus Jakarta Sans (OFL), weights 400/500/600/700. Self-host the font files.
- **Broadcast Timecodes, Frequencies & Export Specs** — JetBrains Mono (OFL), weights 400/500. Self-host the font files.

## Layout
- Spacing system: Broadcast desk workspace grid: 56px top studio header, central live Canvas cinema stage with generous dark matte framing (24px desktop stage padding) stacked above a 116px interactive waveform scrubber & trim dock, paired with a 360px right editorial inspector rail (16px internal padding, 12px control stack gaps). Below the studio desk sits a 64px-padded starter template gallery strip.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% procedural HTML5 Canvas2D audiogram rendering, 4 crisp 2x procedural editorial episode cover artworks (Vinyl Grooves, Bauhaus Sunburst, Acoustic Topographic, Nocturne Monogram), 5 code-drawn reactive waveform visualizers, and subtle analog grain overlay, plus local FileReader upload for custom episode cover images and custom MP3/WAV/M4A/OGG audio files. Zero external stock imagery or remote audio URLs.

## Shapes
- Border radius: Warm tactile broadcast hardware geometry: 16px audiogram stage frame and starter recipe cards, 12px inspector sections and audio dropzones, 8px visualizer pills and karaoke word capsules, 9999px playhead transport buttons and live indicator badges. (token: `full`)

## Components
- Top Broadcast Studio Bar (Sticky 56px dark obsidian header (`bg-[#131118]/92 backdrop-blur-xl border-b border-[#F6F1EA]/10`) with three-zone flex spacing. On mobile (`< 768px`), keeps [BRAND], audio toggle, and Export CTA in the primary row while wrapping aspect pills cleanly underneath with zero horizontal overflow.)
- Live 60fps Audiogram Cinema Stage (Fluid main workspace column on desktop (`calc(100vw - 360px)` width) centered vertically and horizontally above the waveform scrubber bar, dynamically fitting `16:9`, `9:16`, or `1:1` aspect canvases cleanly inside the viewport without clipping or vertical scrolling required to see the full frame. Stacks cleanly at top on mobile `390×844`.)
- Interactive Audio Scrubber, Trim Deck & Procedural Track Switcher (Full width of the left main stage column (`min-h-[118px] px-5 py-3 border-t border-[#F6F1EA]/10 bg-[#131118]`), collapsing gracefully into a compact 2-row transport + waveform scrubber on mobile (`< 768px`) with `>= 44px` touch buttons.)
- Editorial Studio Inspector Dock (4 Tabs: Visuals, Captions, Audio, Export) (Fixed 360px right rail on desktop (`h-[calc(100vh-56px)] overflow-y-auto border-l border-[#F6F1EA]/10 bg-[#131118]`), converting to a clean full-width tabbed studio panel beneath the scrubber on mobile (`< 1024px`) with generous touch spacing.)
- One-Click Audiogram Recipes & Studio Highlights Strip (Max-width 1360px centered editorial band (`py-12 px-6 border-t border-[#F6F1EA]/10 bg-[#09080C]`), 4-column desktop grid collapsing to 2 columns on tablet and 1 column on mobile, followed by a 3-column spec row.)
- Minimal Broadcast Footer (Full-width subtle border-top dark footer (`py-6 px-6 border-t border-[#F6F1EA]/10`), flex space-between on desktop and clean stacked layout on mobile.)

## Do's and Don'ts
- Don't: NEVER include any real podcast network names, real show titles, real audio streaming platform logos, or commercial broadcast trademarks anywhere in UI copy, demo tracks, or procedural cover artworks.
- Don't: NEVER hardcode any calendar year or date (no 2024, 2025, 2026, 2027, or month/day release dates) anywhere in episode metadata, transcripts, exported filenames, or footer text.
- Don't: NEVER autoplay audible sound on page load before a user gesture; start in a smooth 60fps silent visual preview loop with pulsing synthetic cadence waveform + live karaoke highlights, and initialize/resume AudioContext strictly on Play or user audio click.
- Don't: NEVER require external MP3/WAV URLs, external CDN fonts, or backend APIs; all 3 built-in demo podcast tracks must synthesize genuine AudioBuffers locally via Web Audio API so they work 100% offline.
- Don't: NEVER allow uploaded cover art or audio files to taint Canvas2D export; decode cover images via FileReader data URLs and audio via ArrayBuffer/decodeAudioData strictly in memory.
- Don't: NEVER leave the initial stage static, blank, or waiting for file upload — open immediately into an animated 1:1 editorial audiogram for [SHOW_TITLE] with active Circular Halo waveform and live word-by-word karaoke highlights.
- Don't: NEVER mention VibeFather (except optional [CREDIT] footer link) or any third-party audiogram/podcast tool competitor in copy or variable defaults.
- Don't: NEVER hide below-the-fold sections with clip-path: inset(0 0 100% 0) or opacity: 0 gated on IntersectionObserver; all content must be visible by default and respect prefers-reduced-motion.

## Motion
- Continuous 60fps HTML5 Canvas reactive waveform animation driven by real AnalyserNode FFT bands during audio playback or deterministic spoken-cadence synthesis during silent preview.
- Word-by-word kinetic karaoke highlight transitions (90ms spring-like scale/capsule slide onto the active spoken word with soft radial warmth).
- Smooth 280ms aspect-ratio stage morph when switching between 16:9 landscape, 9:16 vertical reel, and 1:1 square frames without clearing or flickering the active playback position.
- Subtle pulsing Signal Vermilion broadcast ON-AIR dot and live linear export progress bar during offline 60fps WebM video capture, cleanly honoring prefers-reduced-motion.

## Imagery
100% procedural HTML5 Canvas2D audiogram rendering, 4 crisp 2x procedural editorial episode cover artworks (Vinyl Grooves, Bauhaus Sunburst, Acoustic Topographic, Nocturne Monogram), 5 code-drawn reactive waveform visualizers, and subtle analog grain overlay, plus local FileReader upload for custom episode cover images and custom MP3/WAV/M4A/OGG audio files. Zero external stock imagery or remote audio URLs.

## Tone
Dark cinematic editorial broadcast — magazine-grade serif elegance paired with precision audio-desk instrumentation, warm vermilion-and-amber stage lighting, and zero visual clutter.

---
— Prompt by VibeFather · https://vibefather.ai/t/browser-podcast-audiogram-video-maker · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
