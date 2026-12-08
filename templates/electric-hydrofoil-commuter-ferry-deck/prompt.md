# Electric Hydrofoil Commuter Ferry Deck

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A 10-slide 16:9 Scandinavian clean-mobility Series B deck for [BRAND] ('[ROUND_BADGE]', '[FOIL_SPEC]', '[HERO_METRIC]'). Pairs crisp submerged active-foil naval engineering schematics with an interactive 3-Corridor Urban Waterway Route Explorer SVG and Municipal Fleet TCO Simulator.

- Audience: Clean-mobility VCs, municipal transit infrastructure funds, port authorities, and urban water-ferry operators.
- Goal: Show how computer-stabilized submerged carbon hydrofoils slash hydrodynamic drag by 80% — unlocking silent, zero-wake, 30-knot battery-electric water transit at half the operating cost of diesel commuter ferries.
- Tone: Scandinavian industrial minimalism — luminous Nordic daylight clarity, crisp marine blueprint elegance, and bankable municipal transit math.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Always set base: './' and build.sourcemap: false in vite.config.ts so dist/index.html loads relative ./assets/... scripts and stylesheets (never absolute /assets/...).
  - Import @fontsource/space-grotesk (500, 600, 700), @fontsource/inter (400, 500, 600, 700), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx.
  - Build all hydrofoil vessel elevations, 3-corridor coastal transit maps, submerged-foil drag curves, and municipal TCO bars in crisp deterministic inline SVG.
  - Include a dedicated @media print stylesheet in src/index.css hiding interactive HUD/modals/notes and printing all 10 slides at exact 16:9 landscape aspect ratio with break-after: page.

## Variables
- [BRAND] — Electric hydrofoil ferry brand name (default: "Skagerak Foil"). Invented Nordic electric marine transit brand
- [BRAND_SLUG] — Lowercase domain handle (default: "skagerakfoil"). Used in municipal transit email
- [ROUND_BADGE] — Financing round eyebrow (default: "Series B · $48M Clean Water Transit"). Confidential deck badge
- [FOIL_SPEC] — Lead vessel capacity & cruise spec (default: "30-Seat Active Carbon Hydrofoil · 28 kt · <5cm Wake"). Hero technical subtitle
- [HERO_METRIC] — Lead energy & commute proof (default: "80% Less Energy vs Diesel · 45% Lower OpEx"). Hero commercial proof
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/electric-hydrofoil-commuter-ferry-deck in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/electric-hydrofoil-commuter-ferry-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/electric-hydrofoil-commuter-ferry-deck · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
