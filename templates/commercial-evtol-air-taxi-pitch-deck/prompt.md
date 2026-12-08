# Commercial eVTOL Air Taxi Pitch Deck

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A 10-slide 16:9 aerospace-editorial eVTOL Series C investor deck for [BRAND] scaling the [AIRCRAFT_CODE] ('[ROUND_BADGE]', '[HERO_SPEC]'). Combines flight-manual precision typography with an interactive Metro Vertiport Corridor Map, live Aircraft Turnaround & Unit Economics Simulator, and Acoustic Footprint comparison.

- Audience: Deep-tech venture funds, sovereign infrastructure investors, airline fleet partners, and airport authorities.
- Goal: Convey unmistakable aerospace engineering discipline, regulatory certification rigor, and high-utilization urban air-taxi unit economics.
- Tone: Swiss flight operations manual meets commercial aviation briefing — razor-crisp, telemetry-rich, zero hype.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Always set base: './' and build.sourcemap: false in vite.config.ts so dist/index.html loads relative ./assets/... scripts and stylesheets (never absolute /assets/...).
  - Import @fontsource/space-grotesk (500, 600, 700), @fontsource/inter (400, 500, 600, 700), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx.
  - Include a dedicated @media print stylesheet in src/index.css hiding interactive HUD/modals/notes and outputting all 10 slides at exact 16:9 landscape aspect ratio with break-after: page.

## Variables
- [BRAND] — eVTOL aviation company name (default: "AeroVert"). Invented electric air-taxi brand
- [BRAND_SLUG] — Lowercase domain handle (default: "aerovert"). Used in investor contact email
- [AIRCRAFT_CODE] — Flagship eVTOL aircraft designation (default: "VX-400 5-Seat Tilt-Prop"). Invented aircraft model name
- [ROUND_BADGE] — Financing round eyebrow (default: "Series C · $165M Type Certification"). Confidential deck badge
- [HERO_SPEC] — Lead flight spec callout (default: "185 mph Cruise · 44 dBA Whisper Rotor"). Headline engineering proof
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/commercial-evtol-air-taxi-pitch-deck in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/commercial-evtol-air-taxi-pitch-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/commercial-evtol-air-taxi-pitch-deck · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
