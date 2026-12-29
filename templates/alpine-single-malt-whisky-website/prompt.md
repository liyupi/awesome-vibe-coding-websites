# Alpine Single-Malt Whisky Website

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A flagship ultra-luxury dark architectural website for a high-altitude Swiss Alpine single-malt whisky distillery. Combines four bespoke full-bleed editorial photographs with an interactive four-stage copper distillation ledger, a custom SVG glacial meltwater mineral-elevation profile, an interactive subterranean cask cellar bay explorer and maturation yield calculator, a curated single-estate release catalog with tasting drawers, an interactive radial SVG spirit flavor wheel, a multi-step private tasting-room reservation drawer, and optional gesture-gated Web Audio tactile feedback.

- Audience: Single-malt whisky collectors, private cask buyers, luxury culinary travelers, spirits importers, and architectural hospitality visitors exploring the stillhouse and booking mountain tastings.
- Goal: Establish immediate architectural and craft authority from the opening twilight stillhouse frame, demonstrate high-altitude maturation provenance through interactive sensory and cellar tools, and convert visitors into private tasting bookings and season allocation requests.
- Tone: Architectural, unhurried, sensory, and authoritative — reading like a Swiss alpine design monograph paired with a master distiller's bonded cellar ledger.

## Stack
- Framework: Vite 6 + React 19 + TypeScript
- Styling: Tailwind CSS 4
- Libraries: lucide-react (ISC), @fontsource/cormorant-garamond (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with @tailwindcss/vite (MIT), base: './', and build: { sourcemap: false } so dist/index.html loads strictly relative ./assets/... bundles with zero source maps.
  - Configure Tailwind CSS 4 via @import 'tailwindcss'; and @theme tokens in src/index.css declaring --font-display ('Cormorant Garamond'), --font-sans ('Plus Jakarta Sans'), --font-mono ('JetBrains Mono'), and the exact eight-token alpine basalt and burnished copper palette.
  - Self-host all typography by importing @fontsource/cormorant-garamond (500, 600, 700), @fontsource/plus-jakarta-sans (400, 500, 600, 700), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx.
  - Download all four hosted photography plates from https://media.vibefather.ai/assets/f3927f6a-1ade-449e-b525-edb99afae0f6/ into public/images/ and reference them via relative ./images/... paths; document all four files and attributions in ASSETS.md at the project root.
  - Structure the application across 22+ focused modular files: src/main.tsx, src/App.tsx, src/index.css, src/content.ts, src/types/distillery.ts, src/utils/audio.ts, src/utils/caskMath.ts, src/hooks/useScrollSpy.ts, src/components/Navbar.tsx, src/components/HeroStillhouse.tsx, src/components/CopperCraftSection.tsx, src/components/AquiferSection.tsx, src/components/ElevationProfileChart.tsx, src/components/CellarSection.tsx, src/components/CaskCellarExplorer.tsx, src/components/CaskMaturationCalculator.tsx, src/components/ReleasesSection.tsx, src/components/ReleaseDetailDrawer.tsx, src/components/SensorySection.tsx, src/components/SpiritFlavorWheel.tsx, src/components/TastingRoomSection.tsx, src/components/TastingBookingDrawer.tsx, src/components/CaskInquiryDrawer.tsx, src/components/FaqSection.tsx, and src/components/Footer.tsx (25 clean modular files total).
  - Keep all copy, elevation waypoints, vault bay cask inventories, single-estate release specs, tasting flights, FAQ items, and image paths centralized in src/content.ts so swapping brand identity requires editing a single file.

## Variables
- [BRAND] — Distillery house name (default: "Valdorn Alpine Distillery"). Invented high-altitude single-malt distillery name; never use a real spirits house.
- [BRAND_SLUG] — Lowercase domain handle (default: "valdorn"). Used in concierge@[BRAND_SLUG].ch, private-casks@[BRAND_SLUG].ch, and reservation reference codes.
- [CRAFT_TAGLINE] — Hero provenance subtitle (default: "Glacial Meltwater · Direct-Fired Copper · 1,780 m Elevation"). Architectural craft line positioned beneath the hero display headline.
- [OFFERING_BADGE] — Season release eyebrow (default: "High-Altitude Single Malt · Season IV"). Timeless season or edition label without calendar years.
- [HERO_METRIC] — Lead estate scarcity proof (default: "140 Casks / Season · 1.4% Alpine Angel's Share"). Headline maturation proof displayed in the hero architectural telemetry bar.
- [ALTITUDE_BAND] — Mountain elevation and valley coordinate (default: "1,780 m · Upper Engadin Granite Ridge"). Geographic provenance shown in the header badge, aquifer profile, and visitor ledger.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/alpine-single-malt-whisky-website in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/alpine-single-malt-whisky-website?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/alpine-single-malt-whisky-website · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
