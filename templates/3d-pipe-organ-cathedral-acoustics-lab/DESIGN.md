---
name: "3D Cathedral Pipe Organ Acoustics Lab"
rounded: "full"
colors:
  nave_midnight_obsidian: "#06070B"
  smoked_oak_glass: "#101219"
  burnished_bronze_hairline: "#232634"
  ivory_parchment: "#F5EFE4"
  pewter_organ_tin: "#A4AAB8"
  gilded_cathedral_gold: "#D9A441"
  harmonic_resonance_cyan: "#4ECDC4"
  reed_trumpet_vermilion: "#C85A3A"
typography:
  monumental_organ_hall_title_and_opus_plaques: { family: "Cinzel", weights: [500, 600, 700] }
  console_ui_controls_stop_descriptions_and_hall_copy: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  acoustic_frequencies_rt60_decay_pipe_lengths_and_wind_pressure: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Viewport-anchored cathedral stage layout: 56px top hall navigation bar (showing [BRAND] and [HALL_CITY] visibly on both desktop and mobile), full-bleed interactive 3D organ stage (100vw × 100vh on desktop with a 368px collapsible right acoustics dock inset by 16px and a compact 2-octave playable keyboard bar docked at bottom-left; on mobile < 768px, a generously framed 48vh interactive 3D stage showing the full organ facade spanning ~92% of width, followed by a clean 3×2 camera preset grid without mid-pill overflow, compact playable keyboard, and non-overlapping tabbed acoustics panel with >= 44px touch targets)."
radius: "Carved architectural refinement: 14px console dock shell, 10px stop cards and spectrum viewport, 6px technical meters and ivory key bevels, 999px camera and stop status pills."
---

# 3D Cathedral Pipe Organ Acoustics Lab — Design System

## Overview
Build a museum-grade, full-viewport Three.js 3D grand architectural pipe organ facade and live multi-stop Web Audio acoustic concert laboratory for [BRAND], featuring the monumental [ORGAN_OPUS] instrument. Procedurally sculpt a gleaming 64+ pipe brushed-tin, brass, and gilded-oak facade with vaulted cathedral hall lighting, an illuminated carved console with a clickable 2-octave playable keyboard, 5 physically animated mechanical stop drawknobs (Principal 8', Flute 4', Bourdon 16', Trumpet 8', Mixture IV), pulsing mechanical wedge bellows, real polyphonic Web Audio additive pipe synthesis + procedural stereo cathedral convolution reverb, luminous rising air-column visualization inside every sounding 3D pipe, live harmonic spectrum and RT60 acoustic decay charts, built-in auto-play classical recitals, and offline acoustic registration poster PNG and print PDF export.

- Audience: Acoustic engineers, conservatory musicians, interactive audio designers, creative technologists, and luxury cultural venues building unforgettable interactive 3D sound showcases.
- Tone: Monumental, liturgical-concert luxury, acoustically precise — warm gilded craftsmanship balanced against crisp laboratory telemetry, never kitschy or cluttered.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Nave Midnight Obsidian** `#06070B` — Primary full-bleed dark cathedral vault background and WebGL nave atmosphere
- **Smoked Oak Glass** `#101219` — Translucent acoustics console dock, keyboard chassis, and floating HUD panels
- **Burnished Bronze Hairline** `#232634` — 1px architectural dividers, stop jamb borders, and acoustic spectrum grids
- **Ivory Parchment** `#F5EFE4` — Primary Cinzel display titles, active stop labels, ivory keyboard keys, and high-contrast values
- **Pewter Organ Tin** `#A4AAB8` — Secondary labels, acoustic units (Hz, dB, RT60, mmWG), and WCAG-AA supporting copy
- **Gilded Cathedral Gold** `#D9A441` — Signature architectural gilding, active Principal/console glow, primary export CTA, and warm rising air-column aura
- **Harmonic Resonance Cyan** `#4ECDC4` — Flute 4' and Mixture IV upper-harmonic shimmer, live FFT spectrum peaks, and RT60 decay envelope
- **Reed Trumpet Vermilion** `#C85A3A` — Trumpet 8' brass reed indicator, high wind-pressure bellows load highlight, and active recital accent

## Typography
- **Monumental organ hall title and opus plaques** — Cinzel (OFL), weights 500/600/700. Self-host the font files.
- **Console UI controls, stop descriptions, and hall copy** — Plus Jakarta Sans (OFL), weights 400/500/600/700. Self-host the font files.
- **Acoustic frequencies, RT60 decay, pipe lengths, and wind pressure** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Viewport-anchored cathedral stage layout: 56px top hall navigation bar (showing [BRAND] and [HALL_CITY] visibly on both desktop and mobile), full-bleed interactive 3D organ stage (100vw × 100vh on desktop with a 368px collapsible right acoustics dock inset by 16px and a compact 2-octave playable keyboard bar docked at bottom-left; on mobile < 768px, a generously framed 48vh interactive 3D stage showing the full organ facade spanning ~92% of width, followed by a clean 3×2 camera preset grid without mid-pill overflow, compact playable keyboard, and non-overlapping tabbed acoustics panel with >= 44px touch targets).
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% procedural museum-grade Three.js 3D architectural pipe organ and dark cathedral concert hall with offscreen canvas PBR maps — zero external photos, HDRIs, or 3D models. The organ facade spans five sculpted symmetrical divisions in dark quarter-sawn oak accented with gilded moldings, carved gold cornices, and pierced pipe-shades: two soaring flanking 16' Bass Pedal Towers (large-scale gleaming spotted-tin pipes), two intermediate angled Flats with multi-tier graduating pipes, and a towering central 8' Principal Crown Tower, backed by inner gilded-oak Bourdon pipes and flared horizontal brass Trumpet reeds — totaling 64+ distinct graduated 3D pipes, each with conical foot, chamfered labium mouth, brushed-tin or brass cylindrical body, and internal rising air-column glow mesh. Directly below sits the illuminated wooden console featuring a carved oak music stand with procedural score parchment, a 25-key (C3–C5) 3D ivory/ebony manual, 5 flanking mechanical drawknobs with engraved ivory faces, and a visible glass-bay wedge bellows assembly breathing on the lower right flank — all framed against tall arched dark-stone acoustic piers and soft warm-amber vertical light shafts so the silhouette reads with breathtaking architectural majesty on frame 1.

## Shapes
- Border radius: Carved architectural refinement: 14px console dock shell, 10px stop cards and spectrum viewport, 6px technical meters and ivory key bevels, 999px camera and stop status pills. (token: `full`)

## Components
- Hall Top Bar & Architectural Camera Preset Strip (Fixed top flex bar (h-14, px-4 lg:px-6, bg-[#06070B]/84 backdrop-blur-md border-b border-[#232634], z-30) with strict zero horizontal overflow at 1440px and 390px.)
- Interactive Three.js 3D Cathedral Pipe Organ Stage & Rising Air-Column Visualizer (Desktop: fixed full-viewport stage (inset-0) with camera framed so the entire towering pipe organ facade and console sit centered and completely unoccluded in the open left ~72% canvas area when the 368px right dock is open. Mobile (< 768px): generously framed 48vh (min-h-[340px]) 3D stage where the pipe organ spans ~90% of viewport width with crisp framing and touch OrbitControls.)
- Playable 2-Octave Organ Manual & Live Acoustic Bar (Desktop: floating bottom-left translucent smoked-oak glass chassis (left-5 bottom-5, max-w-[690px], bg-[#101219]/88 backdrop-blur-xl border border-[#232634] rounded-[14px] p-3, z-20). Mobile: full-width horizontally comfortable touch manual (key height >= 76px for effortless thumb play) with compact note/sustain strip above.)
- Right Acoustics & Registration Dock — Tab 1: Stops, Presets & Recital (Right floating dock panel (w-[368px], top-[72px] bottom-5 right-5 on desktop, rounded-[14px], bg-[#101219]/88 backdrop-blur-xl border border-[#232634], flex-col with pinned 4-tab bar; full-width stacked panel on mobile with clean scroll margins so headers never collide with sticky chrome).)
- Right Acoustics & Registration Dock — Tab 2: Cathedral Reverb & Live Spectrum (Structured stacked laboratory cards inside the dock body with crisp mono Hz/dB/sec labels (>= 12px in #A4AAB8 for high contrast) and 1px #232634 borders.)
- Right Acoustics & Registration Dock — Tab 3: Pipe Architecture & Rank Spec (Clean architectural specification cards with click-to-focus camera rows and tabular engineering specs.)

## Do's and Don'ts
- Don't: No real cathedral names, historical organ-builder trademarks, or copyrighted real-world organ casework copies anywhere in UI copy, code, or 3D geometry.
- Don't: No hardcoded calendar years, inauguration years (such as 1742, 1890, 2025, 2026, 2027), or publication dates anywhere on the frontend or exported dossier.
- Don't: No external CDN scripts, Google Fonts links, external HDRI/EXR environment maps, external GLTF/GLB models, external MP3/WAV impulse responses or audio samples, or third-party stock images.
- Don't: No PMREMGenerator + HalfFloatType / FloatType render targets or fragile post-processing shader passes that can produce a black WebGL screen under headless Chromium (SwiftShader/ANGLE); always use calibrated warm/cool multi-point architectural lights plus safe 8-bit UnsignedByte procedural CanvasTexture reflection maps.
- Don't: No backend, external API calls, form submissions, analytics, or authentication — every pipe synthesizer voice, stereo convolution reverb impulse, recital sequencer, FFT spectrum, and PNG/PDF export must work 100% offline in static dist/.
- Don't: No source maps in production build (build.sourcemap: false) and keep total dist/ size under 20 MB with Vite base: './'.
- Don't: No auto-playing audible Web Audio before the first user gesture (respect browser autoplay policy); clicking any key, stop, or Play Recital unlocks AudioContext cleanly with a prominent top-bar Audio On/Muted toggle.
- Don't: No mid-pill clipped horizontal bars on 390px mobile, no sticky tabs slicing headings during scroll, and no hidden content behind clip-path/zero-opacity observers; desktop (1440×900) and mobile (390×844) must load cleanly with the towering 3D pipe organ vividly lit and zero console errors or horizontal overflow.
- Don't: No mentioning VibeFather (except the optional [CREDIT] footer link) or any competitor product names anywhere in copy, code comments, or exported files.

## Motion
- Smooth damped OrbitControls (enableDamping: true, dampingFactor: 0.06) paired with 800ms cubic-ease-in-out camera transitions across six architectural viewpoints ('Grand Facade', 'Console Manual', 'Stop Jambs', 'Pipe Crown', 'Wedge Bellows', 'Nave Low Angle').
- Luminous rising air-column visualization inside every sounding 3D organ pipe: glowing additive core beam and rising harmonic shimmer rings ascend from pipe labium mouth to crown in real time while notes are held, color-blended by active stop registrations, then softly decay in sync with the selected cathedral RT60 tail.
- Physical 3D mechanical actuation: pressed 2-octave console keys depress smoothly downward, engaged stop drawknobs slide physically outward from the oak console jambs (260ms spring curve), optional 3D swell shutters angle open/closed with the Swell slider, and rear/side wedge bellows continuously breathe and compress proportionally to active voice wind consumption.
- Subtle ambient cathedral dust motes drifting gently through warm clerestory light shafts above the pipe towers (automatically paused under prefers-reduced-motion).
- Live 60fps harmonic FFT spectrum bars and wind-pressure needle smoothly driven by real Web Audio AnalyserNode data (with deterministic additive-harmonic math fallback when audio is muted so visual responsiveness never stalls).

## Imagery
100% procedural museum-grade Three.js 3D architectural pipe organ and dark cathedral concert hall with offscreen canvas PBR maps — zero external photos, HDRIs, or 3D models. The organ facade spans five sculpted symmetrical divisions in dark quarter-sawn oak accented with gilded moldings, carved gold cornices, and pierced pipe-shades: two soaring flanking 16' Bass Pedal Towers (large-scale gleaming spotted-tin pipes), two intermediate angled Flats with multi-tier graduating pipes, and a towering central 8' Principal Crown Tower, backed by inner gilded-oak Bourdon pipes and flared horizontal brass Trumpet reeds — totaling 64+ distinct graduated 3D pipes, each with conical foot, chamfered labium mouth, brushed-tin or brass cylindrical body, and internal rising air-column glow mesh. Directly below sits the illuminated wooden console featuring a carved oak music stand with procedural score parchment, a 25-key (C3–C5) 3D ivory/ebony manual, 5 flanking mechanical drawknobs with engraved ivory faces, and a visible glass-bay wedge bellows assembly breathing on the lower right flank — all framed against tall arched dark-stone acoustic piers and soft warm-amber vertical light shafts so the silhouette reads with breathtaking architectural majesty on frame 1.

## Tone
Monumental, liturgical-concert luxury, acoustically precise — warm gilded craftsmanship balanced against crisp laboratory telemetry, never kitschy or cluttered.

---
— Prompt by VibeFather · https://vibefather.ai/t/3d-cathedral-pipe-organ-acoustics-lab · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
