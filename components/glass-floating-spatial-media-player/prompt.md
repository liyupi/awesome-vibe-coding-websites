# Glass Floating Spatial Media Player

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A Pure Studio Stage standalone UI component for [BRAND] centered on a uniform deep obsidian canvas (#060911) with zero permanent headers, navbars, hero copy, sidebars, or footers. Presents ONE refractive liquid-glass floating mini media player featuring a crisp hairline 1px specular Fresnel rim, generative procedural aurora gradient album cover art drawn locally on canvas/SVG, a real Web Audio API polyphonic ambient/lo-fi chord progression synthesizer powering 3 selectable fictional tracks that genuinely play pleasant warm music when unmuted and Play is clicked, a live animated frequency bar equalizer fed by an AnalyserNode, a smooth pointer-draggable glass progress scrubber with tabular timecodes, and an expandable mini track-queue drawer nested cleanly inside the card. Mute toggle, optical glass Controls popover, and copyable shadcn/Tailwind React TypeScript Code drawer sit neatly inside ONE collapsed bottom-right floating corner pill wrapped in data-vf-stage-chrome.

- Audience: Design engineers, creative frontend developers, and audio product teams crafting refractive spatial glass media widgets in React and Tailwind CSS.
- Goal: Present one iconic refractive liquid-glass spatial media player centered on a pitch obsidian stage where optical Fresnel rim craft, procedural aurora album artwork, real playable Web Audio ambient chords, live frequency bars, draggable scrubbing, and an inline queue drawer feel cohesive and effortless.
- Tone: Luminous, spatial, nocturnal obsidian, calm acoustic warmth, and precision refractive glass minimalism.

## Stack
- Framework: Vite 6 + React 19 + TypeScript
- Styling: Tailwind CSS 4
- Libraries: react (MIT), react-dom (MIT), lucide-react (ISC), tailwindcss (MIT), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './', plugins: [react(), tailwindcss()], and build: { sourcemap: false }.
  - Import self-hosted @fontsource/plus-jakarta-sans (500, 600, 700), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx; zero external CDN links.
  - Organize cleanly into modular files: src/content.ts, src/types/player.ts, src/lib/ambientSynth.ts, src/lib/exportTsx.ts, src/hooks/useReducedMotion.ts, src/components/ProceduralCoverArt.tsx, src/components/FrequencyEqualizer.tsx, src/components/GlassScrubber.tsx, src/components/GlassSpatialMediaPlayer.tsx, src/components/StageCornerChrome.tsx, src/components/ControlsPopover.tsx, src/components/CodeDrawer.tsx, src/App.tsx, src/main.tsx, and src/index.css.
  - CRITICAL: Pin the outer bottom-right floating corner chrome container (holding the Mute toggle, Controls trigger/popover, and Code drawer trigger/slide-over) at fixed bottom-4 right-4 (16px inset) and ALWAYS put the exact HTML attribute data-vf-stage-chrome on that outer fixed wrapper so card thumbnails and hover videos cleanly hide corner chrome while keeping it 100% interactive in the live demo.
  - Keep the outer 100dvh studio backdrop strictly pure uniform solid #060911 with zero viewport-wide radial gradients, wide ambient blobs, or colored vignette halos touching the viewport perimeter! Keep all luminous aurora gradients strictly inside the procedural album art and tight localized glass edge refraction within the player card silhouette.
  - Build src/lib/ambientSynth.ts as a genuine, pleasant Web Audio API ambient/lo-fi chord progression engine with ZERO external audio files: support 3 distinct fictional tracks (1: '[TRACK_ONE_TITLE]' by [TRACK_ONE_ARTIST] — warm Fmaj9 -> Em7 -> Dm9 -> Cmaj9 dreamy pad at 72 BPM; 2: 'Rain on Cobalt' by Kaelen Drift — mellow Am9 -> Fmaj7 -> Dm9 -> E7sus4 lo-fi electric keys at 68 BPM; 3: 'Orbital Drift' by Tova Lin — airy Dmaj9 -> Bm11 -> Gmaj9 -> A6 crystalline synth pad at 64 BPM). Route warm detuned triangle/sine chord voices and subtle bell arpeggios through a smooth low-pass filter (1.6 kHz–2.4 kHz), soft stereo delay feedback loop, master GainNode (respecting Mute), and real AnalyserNode (fftSize 64) driving the live frequency equalizer bars. Strictly initialize/resume AudioContext inside user gesture handlers (Play, Next/Prev, Track select).
  - Build src/components/ProceduralCoverArt.tsx using an inline HTML5 <canvas> (or layered animated procedural SVG) rendering bespoke multi-stop aurora liquid-silk artwork unique to each track's palette (Cyan/Indigo, Violet/Rose, Emerald/Teal), gently drifting at 60fps when playing and softly breathing when paused, framed by a hairline 1px inner specular bevel.
  - Build src/components/FrequencyEqualizer.tsx displaying 18 sleek vertical rounded aurora frequency bars: when playing unmuted, sample live FFT magnitudes from the Web Audio AnalyserNode (with graceful smooth fallback harmonic motion when muted while playing so the player always feels visibly alive during silent playback; resting gently at sculpted low bars when paused).
  - Build src/components/GlassScrubber.tsx with true pointer capture dragging (onPointerDown/Move/Up) and keyboard seek (ArrowLeft/ArrowRight) along a refractive glass channel filled with a subtle aurora gradient and glowing 12px specular glass bead thumb, updating elapsed/total JetBrains Mono tabular timecodes live (opening pre-positioned at 01:14 / 03:20 so the luminous progress fill and bead are immediately visible on load).
  - Include a smoothly animated expandable mini track-queue drawer nested cleanly inside the bottom of GlassSpatialMediaPlayer.tsx (toggled by the Queue button or 'Up Next · 3 tracks' hairline footer strip) showing all 3 tracks with mini procedural palette badges, durations, active spectrum indicator, and 1-click track switch.
  - Keep GlassSpatialMediaPlayer.tsx and its subcomponents/synth cleanly decoupled from StageCornerChrome so the Code drawer's 1-click Copy TSX exports a clean standalone shadcn/Tailwind + React TypeScript snippet.

## Variables
- [BRAND] — Fictional Spatial Audio Studio (default: "Lumenfield Audio"). Invented audio studio brand used in page title and exported TSX header.
- [TRACK_ONE_TITLE] — Default Featured Track Title (default: "Nocturne in Glass"). Fictional title for the opening ambient track.
- [TRACK_ONE_ARTIST] — Default Featured Artist Name (default: "Mara Solis"). Invented ambient composer name displayed under the track title.
- [AUDIO_BADGE] — Spatial Format Micro-Badge (default: "SPATIAL · 48kHz"). Compact monospace audio fidelity pill shown beside the cover art.
- [QUEUE_LABEL] — Mini Queue Drawer Label (default: "Up Next"). Compact heading for the expandable mini track-queue drawer inside the player.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/glass-floating-spatial-media-player in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/components/glass-floating-spatial-media-player?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/glass-floating-spatial-media-player · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
