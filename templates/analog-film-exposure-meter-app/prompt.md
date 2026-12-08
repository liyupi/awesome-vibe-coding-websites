# Analog Film Exposure Meter App

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A zero-bezel mobile-first mechanical film exposure meter PWA ([BRAND], default emulsion '[DEFAULT_STOCK]', active roll '[DEFAULT_ROLL]'). Features coupled ISO/Aperture/Shutter knurled dials, Sunny-16 EV scene presets, ND & push/pull compensation, Schwarzschild long-exposure reciprocity timer, and offline 36-frame roll logging.

- Audience: 35mm, 120 medium-format, and large-format analog film photographers shooting with vintage meterless mechanical cameras.
- Goal: Deliver the most authentic, tactile mechanical rangefinder light-meter and film-roll notebook experience on mobile and desktop with zero fake device frames.
- Tone: Precision brass-and-anodized-black German/Japanese mechanical camera craft — crisp engraved numerals, vermilion index markers, machined knurled dial detents, and tactile micro-feedback.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Always set base: './' and build.sourcemap: false in vite.config.ts so dist/index.html loads relative ./assets/... scripts and stylesheets (never absolute /assets/...).
  - Import @fontsource/space-grotesk (500, 600, 700), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx.
  - Design a true zero-bezel mobile-app shell (`max-w-[430px] min-h-screen mx-auto` on desktop resting on a quiet matte-graphite studio surface, filling 100% edge-to-edge on 390x844 mobile — NEVER render fake iPhone bezels, status bars, notches, or Dynamic Islands).
  - Implement accurate photographic exposure math (`EV100 = log2(N^2 / t) - log2(ISO / 100)`), coupled EV-Lock Aperture/Shutter reciprocity shifting, ND filter stop math, Schwarzschild reciprocity correction (`t_corr = t^p` with p in `1.26–1.34` per generic film stock), optional gentle Web Audio mechanical shutter click on dial step/frame log, and localStorage 36-frame roll persistence with CSV export.

## Variables
- [BRAND] — Film light meter app name (default: "LuxDial"). Invented mechanical photography utility name
- [DEFAULT_STOCK] — Default generic film emulsion (default: "Panchromatic 400 (B&W)"). Generic film stock without real brand names
- [DEFAULT_ROLL] — Default active film roll title (default: "ROLL #12 · HARBOR FOG"). Sample roll title without calendar years
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/analog-film-exposure-meter-app in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/analog-film-exposure-meter-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/analog-film-exposure-meter-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
