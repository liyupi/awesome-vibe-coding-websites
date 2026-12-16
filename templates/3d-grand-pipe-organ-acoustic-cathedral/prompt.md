# 3D Grand Pipe Organ Acoustic Cathedral

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build a monumental, deeply resonant 3D Grand Pipe Organ Acoustic Cathedral for [STUDIO_NAME], centering on '[ORGAN_TITLE]' ('[ACOUSTIC_TAG]', '[RECITAL_SPEC]'). Stage an atmospheric limestone-and-oak concert cathedral loft (`#0E0C0B` reverent sanctuary dark chrome, burnished gold-brass `#D6A954`, stained-glass sapphire `#3B82F6` & ruby `#E11D48` light beams drifting slowly through sunlit dust motes): (1) **Monumental Sculpted 3D Pipe Organ & Vaulted Architecture** — tiered Gothic-modernist oak organ case housing **48 graduated burnished-tin & polished-brass speaking pipes** with beveled pipe mouths (`labium`) that subtly glow and emit delicate rising golden acoustic shimmer particles whenever their pitch sounds! Below the towers sits an articulated 2-manual ebony-and-ivory keyboard console + curved oak foot pedalboard whose individual 3D keys physically depress during live play or automated recitals; (2) **Authentic Multi-Rank Additive Pipe Organ Synthesizer + Cathedral Convolution Reverb (Web Audio)** — toggle **8 physical draw-knob organ stops** (`Principal 8'`, `Bourdon 16'`, `Octave 4'`, `Flute 4'`, `Trumpet 8' Reed`, `Voix Celeste Detuned`, `Mixture IV Shimmer`, `Sub-Bass 32' Pedal`), dial **Swell Box Expression Shutter (`0%–100%` low-pass brilliance)**, **Tremulant Vibrato**, and **Cathedral Hall Reverb Decay (`1.2s Chamber → 6.5s Grand Nave`)** synthesized via a procedural stereo impulse response `ConvolverNode` — PLUS a live real-time Harmonic Overtones FFT Spectrum visualizer!; (3) **Playable Live Console + 4 Original Baroque & Romantic Concert Preludes** — play polyphonically via computer keyboard (`A–L`, `W–P`) OR clicking 3D/2D manual keys, OR press Play on 4 original multi-voice recitals (`D-Minor Toccata Study`, `Grand Chorale in C`, `Vesper Adagio`, `Cathedral Fanfare`) watching both manual keys, foot pedals, and towering brass pipes light up in majestic harmony; (4) **3 Atmospheric Lighting Moods** (`Golden Stained-Glass Afternoon`, `Candlelit Vesper Evening`, `Morning Limestone Clarity`) & 4 Cameras (`Grand Nave Hero`, `Console Keyboards Close-Up`, `Brass Pipe Towers Macro`, `20s Concert Cinema Orbit`); and (5) **Real Offline Exports** — 20s Cathedral Organ Recital `.webm` Video (camera sweep + animated pipes/keys + full cathedral Web Audio!) and 2x Architectural Still `.png` export.

- Audience: Musicians, classical/organ enthusiasts, sound designers, architectural visualization artists, and interactive web fans.
- Goal: Deliver a breathtaking audiovisual 3D cathedral pipe organ that looks like a sunlit European concert hall on frame 0 and sounds genuinely majestic when played.
- Tone: Reverent architectural grandeur: soaring vaulted stone, gleaming burnished brass pipes, warm resonant oak.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: three (MIT), @types/three (MIT), lucide-react (ISC), @fontsource/cormorant-garamond (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build: { sourcemap: false }.
  - Bundle @fontsource/cormorant-garamond (500, 600, 700), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (400, 500) locally in src/main.tsx.
  - Architect 28–36+ modular TypeScript files across src/organ/ (ranks.ts 8 authentic pipe-stop harmonic profiles & registration presets, scores.ts 4 original multi-voice Baroque/Romantic concert preludes with manual+pedal note events, organState.ts live active notes, draw-stops, swell pedal & reverb state), src/scene/ (cathedralHall.ts vaulted limestone arches, rose window stained-glass glow & volumetric angled light shafts with floating dust motes, pipeFacade.ts 48 graduated burnished-tin & brass pipes with beveled mouths & reactive glowing acoustic shimmer emitters, consoleDeck.ts carved oak console, dual depressible 3D manuals & pedalboard, organEngine.ts Three.js 60fps lighting, raycast key play, 20s concert camera splines & preserveDrawingBuffer), src/audio/ (cathedralSynth.ts polyphonic multi-rank additive Web Audio organ synthesizer + procedural stereo ConvolverNode cathedral hall reverb + AnalyserNode FFT + MediaStreamDestination), src/exporters/ (webmRecital.ts), and src/components/ (TopBar.tsx, CathedralViewport.tsx, StopRegistrationDrawer.tsx, ManualKeyboardBar.tsx, ExportModal.tsx).
  - Open pre-composed on an unforgettable sunlit Grand Nave Hero angle with golden stained-glass sunbeams slicing diagonally across the 48 gleaming brass & tin organ pipes and carved oak console, with several bass & treble facade pipes softly glowing in mid-chord resonance!
  - Run exhaustive Playwright verification across 1440x900, 1920x1080, and 390x844 mobile testing all 8 draw-knob stops, registration presets, clicking keyboard keys, playing all 4 Concert Preludes, switching 3 Lighting Moods & 4 Camera views, and Export modal with ZERO console or WebGL errors.

## Variables
- [STUDIO_NAME] — Organ studio brand (default: "VoxMagna"). Invented acoustic instrument brand
- [ORGAN_TITLE] — Default organ model (default: "Opus IX · IV-Manual Grand Organ"). Instrument title
- [ACOUSTIC_TAG] — Acoustic spec badge (default: "8 Pipe Ranks · 4.8s Cathedral Reverb"). Sound engine badge
- [RECITAL_SPEC] — Recital capability tag (default: "Playable Keys + 4 Concert Preludes"). Interactive capability badge
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/3d-grand-pipe-organ-acoustic-cathedral in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/3d-grand-pipe-organ-acoustic-cathedral?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/3d-grand-pipe-organ-acoustic-cathedral · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
