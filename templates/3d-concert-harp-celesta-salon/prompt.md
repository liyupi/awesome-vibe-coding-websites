# 3D Concert Harp & Celesta Salon

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build an exquisite, playable **3D Concert Harp & Celesta Chamber Salon** (`[SALON_NAME]`) performing an intimate recital for `[RECIPIENT]` with dedication `[DEDICATION]`. Palette: deep mahogany chamber twilight (`#160E0B`), warm walnut paneling (`#2A1B14`), antique 24k gold leaf (`#E1B968`), ivory parchment sheet music (`#F6EFE2`), crimson C-string silk (`#C93B4B`), and midnight sapphire F-string (`#3668B8`). Architect 24+ modular TypeScript files: (1) **Full-Viewport Three.js 3D Gilded Concert Grand Harp & Candlelit Salon** — sculpted fluted crown & pillar column, S-curved gilded neck with brass tuning pins, tapered spruce soundboard with warm wood grain & botanical rosette decals, ornate pedal box, and **22 individual interactive 3D strings** (diatonic C3–C6 with authentic crimson C and sapphire F color coding) resting on chevron oak parquet flanked by brass candelabra, velvet drapes, and arched twilight tall windows; (2) **Pointer-Sweep Glissando & Real-Time String Vibration** — click/tap any string OR drag straight across the harp frame to pluck every crossed string in a fluid concert glissando, triggering real sinusoidal damped string vibration, floating golden harmonic motes, and physical **Karplus-Strong plucked-harp + glass celesta Web Audio** with lush selectable `Salon Reverb` (`Intimate`, `Hall`, `Cathedral`) and `Pedal Scale` (`C Major`, `Pentatonic Dream`, `D Minor Winter`, `Lydian Glow`); (3) **4 Auto-Performed Chamber Pieces & Interactive Arpeggio Composer** — press `Perform Recital` to watch strings shimmer and sing through 4 curated compositions, or open the sleek `Compose Roll` drawer to sketch a custom 16-step melody; (4) **Personalized Engraved Chamber Program (`#gift=`), 2x Recital Program PNG & 20s Performance `.webm` Export**.

- Audience: Musicians, creative technologists, luxury holiday gift senders, and interactive web-audio enthusiasts.
- Goal: Make sweeping a mouse or finger across a 3D concert harp feel as effortlessly enchanting and resonant as touching real gilded strings.
- Tone: Intimate Viennese/Parisian chamber elegance: warm candlelight, 24k gold leaf, dark walnut acoustics, and refined serif typography.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: three (MIT), @types/three (MIT), lucide-react (ISC), @fontsource/cormorant-garamond (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './', build: { sourcemap: false }, and split three into its own manualChunk.
  - Bundle local OFL @fontsource/cormorant-garamond (500, 600, 700), @fontsource/plus-jakarta-sans (400, 500, 600), and @fontsource/jetbrains-mono (400, 500) in src/main.tsx.
  - Architect 24+ TypeScript modules across src/salon/ (scene.ts, harpGeometry.ts, stringsSim.ts, roomArchitecture.ts, candelabra.ts, proceduralTextures.ts, cameras.ts, recitals.ts), src/audio/ (harpAudio.ts Karplus-Strong plucked string + celesta overtone layer + convolution reverb + MediaStreamDestination), src/store/ (salonStore.ts with #gift= codec), src/exporters/ (exportRecital.ts 2x Program PNG + 20s WebM), and src/components/ (SalonHeader.tsx, RecitalDock.tsx, ComposeDrawer.tsx, DedicationModal.tsx, ExportModal.tsx).
  - Always initialize standard Three.js WebGLRenderer cleanly (never refuse WebGL2 on failIfMajorPerformanceCaveat or software renderer probes); cap pixelRatio to Math.min(window.devicePixelRatio, 1.5).

## Variables
- [SALON_NAME] — Chamber salon name (default: "Salle Dorée"). Displayed in header and engraved recital program
- [RECIPIENT] — Recital honoree (default: "Clara"). Featured on the chamber program dedication
- [DEDICATION] — Program inscription (default: "Sweep the gilded strings for an evening of warm winter harmony."). Subtitle on the recital program card
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/3d-concert-harp-celesta-salon in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/3d-concert-harp-celesta-salon?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/3d-concert-harp-celesta-salon · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
