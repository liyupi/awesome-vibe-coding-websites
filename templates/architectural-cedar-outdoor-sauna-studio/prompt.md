# Architectural Cedar Outdoor Sauna Studio

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A bespoke real-photo architectural outdoor cedar sauna & cold-plunge studio website for [BRAND] in [CITY] ('[TIMBER_NOTE]', '[QUEUE_BADGE]'). Pairs 4 serene misty-forest architectural photographs with an interactive Cabin Footprint / Heater Configurator SVG, a Web Audio Hot-Cold Contrast Session Timer, and a localStorage Millwork Allocation Drawer.

- Audience: Design-conscious homeowners, landscape architects, boutique retreat developers, and Nordic-Japanese thermal wellness enthusiasts.
- Goal: Evoke the stillness of warm hinoki steam and cold mossy stone while giving prospective buyers an effortless architectural cabin configurator with transparent prefab dimensions, electrical/wood-stove specs, and installed pricing.
- Tone: Nordic-Japanese architectural quietude — warm pale cedar, charred timber contrast, crisp orthographic joinery plans, and unhurried thermal ritual.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/cormorant-garamond (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Always set base: './' and build.sourcemap: false in vite.config.ts so dist/index.html loads relative ./assets/... scripts and stylesheets (never absolute /assets/...).
  - Download all 4 hosted real architectural sauna photography plates from https://media.vibefather.ai/assets/fd966017-b9af-4964-86dd-5c82e50a1988/ into public/images/ and reference via relative ./images/... paths.
  - Import @fontsource/cormorant-garamond (500, 600, 700), @fontsource/plus-jakarta-sans (400, 500, 600, 700), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx.
  - Synthesize the calm copper singing-bowl harmonic transition chime natively with Web Audio API and persist saved cabin configurations cleanly in localStorage.

## Variables
- [BRAND] — Architectural cedar sauna studio name (default: "Kumo & Cedar"). Invented architectural outdoor sauna house
- [BRAND_SLUG] — Lowercase domain handle (default: "kumoandcedar"). Used in studio inquiry email
- [CITY] — Workshop origin region (default: "Vancouver & Kyoto"). Millwork studio region
- [TIMBER_NOTE] — Core timber & joinery specification (default: "Knot-Free Hinoki & Shou Sugi Ban · Mortise Joinery"). Hero architectural tagline
- [QUEUE_BADGE] — Current millwork production queue (default: "Millwork Slot #042 · 8-Week Prefab Build"). Scarcity build status without calendar years
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/architectural-cedar-outdoor-sauna-studio in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/architectural-cedar-outdoor-sauna-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/architectural-cedar-outdoor-sauna-studio · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
