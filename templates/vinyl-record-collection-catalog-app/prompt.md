# Vinyl Record Collection Catalog App

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A zero-bezel archival daylight vinyl record collection catalog PWA ([BRAND], crate subtitle '[DEFAULT_SHELF]', cartridge '[DEFAULT_CARTRIDGE]'). Pairs bespoke modernist geometric SVG album sleeves with RPM/condition filtering, interactive vinyl-peek sheet, 'Spin Random Record' roulette, live turntable stylus wear-hours gauge, and localStorage persistence.

- Audience: Vinyl record collectors, hi-fi listening-room enthusiasts, crate diggers, and analog music lovers.
- Goal: Make browsing your personal vinyl shelf, choosing tonight's record, and tracking stylus cartridge hours feel as warm and tactile as flipping through cardboard record jackets.
- Tone: Midcentury record-sleeve archive — warm uncoated museum paper, deep vinyl-groove charcoal, burnt ochre & cobalt Bauhaus cover accents, and tactile catalog typography.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Always set base: './' and build.sourcemap: false in vite.config.ts so dist/index.html loads relative ./assets/... scripts and stylesheets (never absolute /assets/...).
  - Import @fontsource/space-grotesk (500, 600, 700), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx.
  - Render a genuine zero-bezel mobile PWA layout (`max-w-[430px] min-h-screen mx-auto` over quiet `#ECE8DF` paper backdrop on desktop, native edge-to-edge on 390x844 mobile — NEVER render fake iPhone bezels, notches, Dynamic Islands, or fake OS status bars).
  - Create a procedural Midcentury Modernist geometric SVG album cover generator (`src/components/ModernistSleeve.tsx`) generating 12+ unmistakably distinct, gallery-worthy Swiss/Constructivist/Jazz-poster vinyl sleeves for our invented records, plus interactive vinyl disc slide-out on tap, Spin Random Record roulette, live Stylus Wear Hours tracker (`localStorage`), Add Pressing drawer, and CSV export.

## Variables
- [BRAND] — Vinyl catalog app name (default: "GrooveShelf"). Invented analog music collector PWA brand
- [DEFAULT_SHELF] — Collection header subtitle (default: "LISTENING ROOM · 16 PRESSINGS"). Crate summary tag without calendar years
- [DEFAULT_CARTRIDGE] — Default turntable cartridge label (default: "Nude Shibata Moving-Coil"). Generic cartridge type without real brand names
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/vinyl-record-collection-catalog-app in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/vinyl-record-collection-catalog-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/vinyl-record-collection-catalog-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
