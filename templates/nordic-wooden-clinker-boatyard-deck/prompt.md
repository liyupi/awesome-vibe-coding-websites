# Nordic Wooden Clinker Boatyard Deck

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A 10-slide 16:9 real-photo Nordic wooden clinker boatyard heritage & commissioning presentation deck for [BRAND] ('[FJORD_SITE]', '[CRAFT_SPEC]', '[BUILD_SLOT]'). Pairs 4 atmospheric fjord timber shipyard photographs with full keyboard slide navigation, an interactive Clinker Hull Lapstrake & Hydrodynamic Resistance SVG Explorer, and a live Bespoke Hull Commission Cost & Timber Seasoning Modeler.

- Audience: Maritime heritage patrons, bespoke wooden launch buyers, Nordic hospitality fleets, and craft preservation investors.
- Goal: Present a timeless maritime editorial pitch deck connecting centuries-old clinker oak joinery with zero-emission electric fjord propulsion.
- Tone: Quiet Nordic maritime precision — salt-weathered larch, misted fjord linen, hammered copper warmth, and naval architectural restraint.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/cormorant-garamond (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Always set base: './' and build.sourcemap: false in vite.config.ts so dist/index.html loads relative ./assets/... scripts and stylesheets (never absolute /assets/...).
  - Download all 4 hosted real photography plates from https://media.vibefather.ai/assets/cd6c4d67-a7a5-4dd1-9c6e-e5de45ae6599/ into public/images/ and reference via relative ./images/... paths.
  - Import @fontsource/cormorant-garamond (500, 600, 700), @fontsource/plus-jakarta-sans (400, 500, 600, 700), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx.
  - Build a strict 16:9 locked presentation stage at 1440x900 desktop (Left/Right/Space/Home/End/G overview/N notes) and crisp vertical stacked slides on 390x844 mobile.

## Variables
- [BRAND] — Nordic wooden boatyard name (default: "Skjold & Fjord"). Invented maritime clinker boatyard
- [BRAND_SLUG] — Lowercase domain handle (default: "skjoldfjord"). Used in boatyard contact email
- [FJORD_SITE] — Shipyard fjord location (default: "Sognefjord · Boathouse Slipway III"). Hero coordinate header
- [CRAFT_SPEC] — Core timber & propulsion spec (default: "Steam-Bent Nordic Larch · Hand-Peened Copper Rivets"). Cover subtitle
- [BUILD_SLOT] — Annual custom build capacity (default: "5 Commissions Per Season · 40-Year Hull Warranty"). Scarcity spec without calendar years
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/nordic-wooden-clinker-boatyard-deck in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/nordic-wooden-clinker-boatyard-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/nordic-wooden-clinker-boatyard-deck · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
