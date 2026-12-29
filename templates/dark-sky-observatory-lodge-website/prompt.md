# Dark-Sky Observatory Lodge Website

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A museum-grade editorial hospitality website for [BRAND], a private eight-pavilion Patagonian Bortle-1 dark-sky observatory lodge and wilderness architectural sanctuary perched at [LOCATION]. Combining four cohesive full-bleed architectural photographs with genuinely functional astronomy tools — a live Canvas/SVG Bortle-1 sky clarity and star-magnitude simulator, a four-season Southern Hemisphere celestial expedition calendar, interactive pavilion floorplan blueprints, a zero-backend stay and private dome reservation configurator with printable dossier export, an astronomer red-shift night-vision toggle, and optional synthesized Web Audio nocturnal chimes — the site turns a boutique hospitality showcase into an atmospheric interactive observatory experience.

- Audience: Discerning astrotourism travelers, amateur astronomers, architecture and wilderness hospitality collectors, private expedition planners, and boutique resort developers seeking a bespoke digital flagship.
- Goal: Immerse visitors in the nocturnal quietude and architectural precision of [BRAND], demonstrate real Bortle-1 optical value through interactive astronomical tools, and convert interest into customized multi-night stay dossiers through an effortless client-side reservation configurator.
- Tone: Architectural monograph meets field observatory logbook: restrained, sensory, scientifically literate, warm around the hearth, never breathless or filled with generic resort clichés.

## Stack
- Framework: Vite 6 + React 19 + TypeScript
- Styling: Tailwind CSS 4
- Libraries: @tailwindcss/vite (MIT), lucide-react (ISC), @fontsource/cormorant-garamond (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './', plugins: [react(), tailwindcss()], and build: { sourcemap: false, target: 'es2022' } so static hosting works cleanly under any subpath.
  - Import self-hosted font weights in src/main.tsx: @fontsource/cormorant-garamond/400.css, 500.css, 600.css, 400-italic.css; @fontsource/plus-jakarta-sans/400.css, 500.css, 600.css; and @fontsource/jetbrains-mono/400.css, 500.css.
  - Define Tailwind CSS 4 @theme design tokens in src/index.css (--color-obsidian: #090C11, --color-slate-surface: #121721, --color-basalt-line: #242D3D, --color-hearth-amber: #D89B48, --color-twilight-cobalt: #2D5E9E, --color-plaster-parchment: #EFE9DE, --color-glacial-mist: #9AA6B8, --color-crimson-night: #B84A39) plus font family variables and tabular-nums utility rules.
  - Support an optional Astronomer Night-Vision Mode via a data-night-vision='true' attribute on document.documentElement that softly shifts primary accents and hairline highlights toward 650nm Dark-Adapted Crimson (#B84A39) while keeping all text above WCAG AA contrast.
  - Organize the codebase cleanly across 18+ focused TypeScript modules: src/types/sanctuary.ts, src/content.ts, src/lib/audio.ts (pure Web Audio API harmonic chime & tactile click synthesizer), src/lib/celestial.ts (Bortle magnitude, lunar glare, seeing arcsecond, and southern catalog calculations), src/lib/pricing.ts (live stay rate & reservation code engine), src/components/Navbar.tsx, src/components/TelemetryStrip.tsx, src/components/StarfieldCanvas.tsx, src/components/SkySimulator.tsx, src/components/HorizonAltitudeChart.tsx, src/components/SuiteFloorplanSvg.tsx, src/components/DossierModal.tsx, src/sections/HeroSection.tsx, src/sections/ArchitectureSection.tsx, src/sections/ObservatorySection.tsx, src/sections/SuitesSection.tsx, src/sections/SeasonsSection.tsx, src/sections/HearthGastronomySection.tsx, src/sections/ConciergeConfiguratorSection.tsx, src/sections/CharterFaqFooterSection.tsx, src/App.tsx, and src/main.tsx.
  - Add a dedicated @media print block in src/index.css that hides navigation chrome, canvases, and interactive forms while rendering the active Expedition Dossier card on clean white/parchment paper with crisp dark ink and zero awkward page breaks.
  - Download all four verified WebP architectural photographs from the Assets section into public/images/ (hero-observatory.webp, lounge-dusk.webp, telescope-dome.webp, suite-morning.webp), reference them via ./images/<filename>, and document every asset with source URL and license in ASSETS.md at the repository root.

## Variables
- [BRAND] — Observatory lodge name (default: "Aurelia Australis Lodge"). Displayed in the navbar wordmark, page <title>, dossier confirmation, and footer.
- [LOCATION] — Geographic ridge & coordinates (default: "Lago Belgrano Ridge, Santa Cruz Patagonia · 49°18'S 72°54'W"). Used in the arrival logistics bar, hero telemetry eyebrow, and footer coordinates.
- [ELEVATION_AND_SKY] — Elevation & Bortle sky rating (default: "1,420 m Elevation · Bortle Class 1 · 21.98 mag/arcsec²"). Displayed in the hero metadata strip and observatory telemetry header.
- [PRIMARY_CTA] — Primary reservation call to action (default: "Reserve Your Dark-Sky Window"). Used on the hero primary button and top navigation reservation CTA.
- [CONCIERGE_EMAIL] — Private concierge contact email (default: "concierge@aureliaaustralis.example"). Invented contact address shown on the expedition dossier and footer.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/dark-sky-observatory-lodge-website in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/dark-sky-observatory-lodge-website?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/dark-sky-observatory-lodge-website · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
