---
name: "AI Voice Dubbing Cloud SaaS Website"
rounded: "full"
colors:
  warm_alabaster: "#FAF6F0"
  studio_parchment: "#F1E8DC"
  crisp_ivory: "#FFFDF9"
  espresso_ink: "#1F1815"
  umber_slate: "#5B4C43"
  warm_sand_rule: "#DFD2C3"
  studio_vermilion: "#D94E28"
  acoustic_cobalt: "#1D5299"
  warm_ochre: "#C9851E"
typography:
  display_serif_headings: { family: "Fraunces", weights: [500, 600, 700] }
  ui_and_body_copy: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  timecodes_telemetry_and_sdk_code: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Max container width 1240px with 20px horizontal padding on 390px mobile and 32px on desktop; generous 88px–112px vertical rhythm between major bands, 24px internal card padding, and crisp 1px #DFD2C3 dividers."
radius: "16px outer studio panels and bento cards, 12px inner track lanes and inputs, 9999px pill buttons and language filter chips, 6px monospace keycap tags."
---

# AI Voice Dubbing Cloud SaaS Website — Design System

## Overview
A flagship warm-humanist SaaS website for [BRAND], an AI multilingual voice dubbing and acoustic studio cloud platform featuring a real Web Audio synthesized voice previewer, an interactive multi-language lip-sync timeline scrubber, developer SDK showcase, and live minute/seat pricing calculator.

- Audience: Media localization teams, documentary filmmakers, creator studios, and product engineers integrating multilingual voice dubbing APIs.
- Tone: Warm, articulate, tactile, editorial studio craft — confident like an analog mastering console rather than clinical enterprise software.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Warm Alabaster** `#FAF6F0` — Primary page background with warm editorial paper feel
- **Studio Parchment** `#F1E8DC` — Secondary banded section surface and console tray background
- **Crisp Ivory** `#FFFDF9` — Elevated interactive card and studio console surface
- **Espresso Ink** `#1F1815` — Primary display headlines, active labels, and high-contrast body text
- **Umber Slate** `#5B4C43` — Secondary paragraphs, technical metadata, and subtle captions
- **Warm Sand Rule** `#DFD2C3` — 1px architectural hairlines, track dividers, and card borders
- **Studio Vermilion** `#D94E28` — Primary hero accent: primary CTA fill, active record LED, live playhead, and source waveform
- **Acoustic Cobalt** `#1D5299` — Secondary hero accent: dubbed harmonic track bars, active language pills, and lip-sync telemetry
- **Warm Ochre** `#C9851E` — Formant energy peak highlights, prosody markers, and savings callouts

## Typography
- **Display serif headings** — Fraunces (OFL), weights 500/600/700. Self-host the font files.
- **UI and body copy** — Plus Jakarta Sans (OFL), weights 400/500/600/700. Self-host the font files.
- **Timecodes, telemetry, and SDK code** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Max container width 1240px with 20px horizontal padding on 390px mobile and 32px on desktop; generous 88px–112px vertical rhythm between major bands, 24px internal card padding, and crisp 1px #DFD2C3 dividers.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% code-drawn studio visuals: live HTML Canvas dual-channel waveform oscilloscope, bespoke SVG viseme mouth articulation indicator, vector acoustic room-tone spectrogram, minimal geometric studio certification seals, and warm duotone vector editorial portraits for customer quotes — zero external images or photos.

## Shapes
- Border radius: 16px outer studio panels and bento cards, 12px inner track lanes and inputs, 9999px pill buttons and language filter chips, 6px monospace keycap tags. (token: `full`)

## Components
- Sticky Editorial Header (Sticky top bar height 72px, bg #FAF6F0/92 with backdrop-blur, 1px bottom border #DFD2C3, max-w-[1240px] centered flex row.)
- Hero & Interactive Web Audio Voice Studio (12-column responsive grid (5/7 split on lg+, stacked cleanly on mobile with zero horizontal overflow), py-12 lg:py-20, subtle warm radial studio glow behind the right console.)
- Multi-Language Lip-Sync Timeline Scrubber (Full-width rounded-2xl studio deck inside max-w-[1240px], top split (Viseme Monitor + Transport HUD) above stacked responsive timeline lanes with horizontal drag-scrubbing and compact mobile track stack.)
- Acoustic Craft Bento & Pronunciation Lexicon (12-column bento grid (7/5 row then full-width or balanced 3-card grid on lg+, single column stack on mobile) with 24px gap and crisp #DFD2C3 borders.)
- Developer Voice API & Streaming SDK (12-column split (5/7 on lg+, stacked on mobile); code block wraps cleanly with overflow-x-auto inside its own rounded container so page never overflows at 390px.)
- Interactive Usage & Localization Pricing Calculator (Calculator split card (7/5 on lg+) directly above a 3-column tier grid (1 col mobile, 3 cols lg+), all aligned to 1240px container.)

## Do's and Don'ts
- Don't: No backend, API calls, external audio MP3/WAV files, or third-party scripts — synthesize all voice previews cleanly in client-side Web Audio API after explicit user gesture.
- Don't: Never auto-play sound on page load; audio stays strictly muted until the user clicks Play.
- Don't: Zero external image URLs, stock photos, CDN fonts, or external stylesheets — bundle all fonts locally via @fontsource.
- Don't: Never mention any real AI voice, cloud, or media company names, nor any competitor names.
- Don't: Never render calendar years or specific dates anywhere in copy, copyright notices, or timeline metadata.
- Don't: Never use bare directory links like href='./' or broken relative links; every link must target a valid anchor (#section) or ./index.html.
- Don't: Never hide sections with opacity: 0 or clip-path: inset(0 0 100% 0) awaiting IntersectionObserver; keep all content visible by default.
- Don't: Build minified static output into dist/ with base: './' and sourcemap: false; ensure zero horizontal overflow and zero console errors at both 1440x900 and 390x844.

## Motion
- Hero Canvas waveform oscilloscope animates smoothly at 60fps during Web Audio playback and displays a serene breathing standing wave while idle.
- Tactile 160ms spring press detents (scale 0.98) on voice persona chips, transport buttons, and track mute switches.
- Smooth playhead scrubbing and SVG viseme lip-shape morph transitions (120ms ease-out) as timecode advances across phonetic blocks.
- Subtle translateY(8px) hover lift and border darkening on capability cards; all content remains opacity: 1 visible by default without scroll-hiding.

## Imagery
100% code-drawn studio visuals: live HTML Canvas dual-channel waveform oscilloscope, bespoke SVG viseme mouth articulation indicator, vector acoustic room-tone spectrogram, minimal geometric studio certification seals, and warm duotone vector editorial portraits for customer quotes — zero external images or photos.

## Tone
Warm, articulate, tactile, editorial studio craft — confident like an analog mastering console rather than clinical enterprise software.

---
— Prompt by VibeFather · https://vibefather.ai/t/ai-voice-dubbing-cloud-saas-website · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
