# Wireless Headphones Launch Keynote

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A flagship 12-slide 16:9 interactive launch keynote for [BRAND] unveiling [MODEL_NAME], an audiophile wireless studio headphone engineered in [HQ_CITY] at [PRICE_USD]. Styled like an anodized obsidian hardware reveal stage accented with acoustic signal vermilion and warm amber rim lighting, the deck features a live Three.js rotating machined headphone and acoustic wavefront hero, an interactive 0-100% exploded 5-layer driver inspector, a real-time ANC and frequency-response curve lab, a live retail/margin unit-economics calculator, subtle opt-in Web Audio stage ticks, keyboard/swipe/G-grid/N-notes-timer/F-fullscreen controls, and clean 1-slide-per-page landscape PDF print output.

- Audience: Consumer-tech founders, hardware product designers, press briefings, retail buyers, and seed/Series A hardware investors.
- Goal: Deliver an unforgettable, cinema-paced browser keynote that proves acoustic craft interactively while doubling as a crisp printable PDF leave-behind.
- Tone: Precision-engineered, architectural, restrained, confident, and tactile — zero marketing fluff, every claim anchored in acoustic measurements.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: three (MIT), @types/three (MIT), lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts so all assets resolve cleanly from any subdirectory.
  - Import @fontsource/space-grotesk (500, 600, 700), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (400, 500) directly in src/main.tsx — never load remote Google Fonts or CDN scripts.
  - Centralize all 12 slides' headlines, telemetry figures, driver layer details, ANC mode profiles, unit-economics defaults, speaker notes, and variable values in a single src/content.ts module.
  - Synthesize subtle opt-in mechanical slide-advance clicks and detent ticks purely in src/audio.ts via the Web Audio API (initialized strictly after the first user gesture, muted/unmuted via a visible top-right sound toggle).
  - Include a dedicated @media print stylesheet with @page { size: 16in 9in landscape; margin: 0; }, print-color-adjust: exact, hiding interactive chrome/notes and rendering all 12 slides as exactly one crisp 16:9 page each.
  - Guard the Three.js WebGL hero canvas with graceful resize handling, clean disposal on unmount, pointer parallax tilt, and a crisp high-craft Canvas2D/SVG acoustic sculpture fallback if WebGL initialization fails, producing zero console errors.

## Variables
- [BRAND] — Audio brand name (default: "Solis Audio"). Invented consumer hardware brand name
- [MODEL_NAME] — Flagship headphone model (default: "Reference One"). Hero product model title
- [TAGLINE] — Launch keynote tagline (default: "Silence, machined to the micron."). Short stage-reveal punchline
- [PRICE_USD] — Retail launch price (default: "$549"). Launch MSRP shown on pricing and finale slides
- [HQ_CITY] — Design & engineering city (default: "Copenhagen"). Acoustic lab location on cover and closing slides
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/wireless-headphones-launch-keynote in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/wireless-headphones-launch-keynote?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/wireless-headphones-launch-keynote · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
