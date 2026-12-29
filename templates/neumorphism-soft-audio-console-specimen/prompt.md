# Neumorphism Soft Audio Console Specimen

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
An ultra-refined, museum-grade Neumorphism (Soft UI) smart-home and acoustic console specimen website for [BRAND] in [STUDIO_LOCATION]. Molded on a calibrated cool porcelain matte ground (#E8ECF2) using precision dual light/shadow extrusions (#FFFFFF top-left highlight and #C5CDD9 bottom-right shadow), the showcase features an interactive Hero Master Console with recessed rotary acoustic and climate dials, soft concave toggle pills with recessed emerald (#10B981) and amber (#D97706) LED indicator pips, a live Canvas waveform oscilloscope, a multi-channel Web Audio API Room Ambience Mixer (procedural ambient soundscapes + scene presets + visible top-bar mute toggle), a Live 360-degree Light-Angle Shadow Inspector that recalculates neumorphic CSS custom properties and copyable box-shadow tokens in real time, and bespoke inline SVG modular hardware elevations.

- Audience: Product designers, industrial UI engineers, smart-home hardware teams, and creative developers looking for an accessible, museum-grade Neumorphism design system and tactile audio interface.
- Goal: Demonstrate how precision directional highlights, carved concave grooves, micro-LED status pips, and crisp dark-slate typography achieve authentic physical softness without sacrificing usability or WCAG contrast.
- Tone: Calm, tactile, precision-milled, and serene—concrete decibel readings, Celsius thermal gradations, light-elevation angles, and quiet industrial engineering with zero marketing fluff or calendar years.

## Stack
- Framework: Vite 6 + React 19 + TypeScript
- Styling: Tailwind CSS v4
- Libraries: @tailwindcss/vite (MIT), lucide-react (ISC), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/dm-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './', build: { sourcemap: false }, and @tailwindcss/vite alongside @vitejs/plugin-react.
  - Import @fontsource/plus-jakarta-sans (500, 600, 700), @fontsource/dm-sans (400, 500, 600), and @fontsource/jetbrains-mono (400, 500, 600) directly in src/main.tsx so all fonts bundle locally inside dist/ with zero CDN requests.
  - Define dynamic CSS custom properties on :root in src/index.css (--neu-bg: #E8ECF2, --neu-x, --neu-y, --neu-blur, --neu-spread, --neu-light: #FFFFFF, --neu-shadow: #C5CDD9) powering reusable classes (.neu-raised, .neu-raised-sm, .neu-concave, .neu-pressed, .neu-groove, .neu-led-emerald, .neu-led-amber) so rotating the Light-Angle Shadow Inspector updates live extruded geometry seamlessly.
  - Build src/lib/soundscape.ts using the Web Audio API to synthesize both soft mechanical porcelain switch/dial detent clicks and a 4-channel continuous ambient soundscape mixer (Porcelain Rain filtered pink noise, Cedar Breeze LFO low-pass wind, Analog Tape Warmth harmonic drone, Hearth Embers subtle warm crackle) plus 3-band master EQ, initialized strictly on first user gesture and controlled by a visible top-bar Audio On/Off switch.
  - Centralize all console metadata, ambience presets, fader defaults, modular acoustic hardware specs, and design tokens inside src/content.ts, persisting active scene preset, mixer faders, room toggles, and light-angle parameters in localStorage.

## Variables
- [BRAND] — Tactile smart-home and acoustic studio name (default: "Aera Tactile Living"). Fictional acoustic console and calm living hardware studio name.
- [TAGLINE] — Hero descriptive sentence below display headline (default: "Molded matte porcelain controls, recessed acoustic dials, and tranquil room soundscapes tuned by light and shadow."). One calm, concrete sentence explaining the tactile console philosophy.
- [STUDIO_LOCATION] — Fictional listening studio city and quarter (default: "Copenhagen Acoustic Lab · Studio 04"). Fictional architectural studio location for eyebrow and footer.
- [PRIMARY_CTA] — Primary header and hero button label (default: "Launch Ambience Mixer"). Smoothly scrolls to the interactive Web Audio room ambience mixer.
- [CONTACT_EMAIL] — Fictional studio inquiry email (default: "console@aera-tactile.example"). Use a fictional .example email address.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/neumorphism-soft-audio-console-specimen in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/neumorphism-soft-audio-console-specimen?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/neumorphism-soft-audio-console-specimen · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
