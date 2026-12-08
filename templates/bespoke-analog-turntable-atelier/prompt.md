# Bespoke Analog Turntable Atelier

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Architectural industrial-luxury precision analog monograph for [BRAND], a fictional solid-slate and phosphor-bronze reference turntable workshop in [WORKSHOP_CITY]. Opens into a sunlit warm travertine and walnut-slat listening hero anchored by a sculptural matte dark slate and brushed phosphor-bronze belt-drive turntable with titanium tonearm (./images/hero-slate-bronze-turntable.webp) with uncluttered warm travertine plaster negative space on the left framing Syne/DM Sans & JetBrains Mono typography, platter mass specs, and primary actions to the Interactive Tracking Geometry Studio and Spec Dossier Drawer. Flows through a Signature Interactive Platter Inertia & Tonearm Tracking Geometry Studio (select Plinth Architecture Monolith Slate & Bronze / Layered Composite & Aluminum / Dual-Arm Reference Deck, Tonearm Effective Length 9-Inch Gimbal / 10.5-Inch Oil-Damped / 12-Inch Transcription, and Cartridge Compliance Low-Compliance MC / Medium-Compliance Reference while live-plotting a dual SVG Analog Engineering Visualizer showing (1) Baerwald Null-Point Tracking Error Curve deg/mm across 60mm–146mm groove radius and (2) Tonearm-Cartridge System Resonance Peak Hz & Platter Moment of Inertia kg·cm² alongside deck mass kg, wow-and-flutter %, and bespoke quote with 'Save Deck Spec to Dossier' persisted in localStorage), a Three-Plate Reference Engineering & Listening Room Archive (Walnut-Slat Acoustic Listening Room, Titanium Gimbal Bearing & Phosphor-Bronze Counterweight, Machined Record Stabilizer & Slate Plinth), a Bearing Lapping & Microgroove Protocol (./images/bronze-platter-bearing-spindle.webp and ./images/stylus-vinyl-microgrooves-macro.webp), and a Private Listening Room & Commission Desk.

- Audience: Reference analog audiophiles, industrial design collectors, architectural listening room designers, and mastering engineers.
- Goal: Celebrate sub-micron hydrodynamic bronze bearings, high-inertia platter silence, and mathematically verified tonearm tracking alignment while converting listeners into private auditions and bespoke turntable commissions.
- Tone: Exact, quiet, monolithic, tactile — Swiss-Japanese horological machining meets serene acoustic architecture.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/cormorant-garamond (OFL-1.1), @fontsource/dm-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts.
  - Import @fontsource/cormorant-garamond (400, 500, 600), @fontsource/dm-sans (400, 500, 600), and @fontsource/jetbrains-mono (400, 500) in src/main.tsx.
  - Keep all brand variables, 3 plinth architectures, 3 tonearm lengths with SVG Baerwald tracking error curves (60mm-146mm) and resonance curves (Hz), 2 cartridge compliances, 3 reference plates, and 4 machining stages in src/content.ts.
  - Download all 6 generated photographs into public/images/ and reference via ./images/<file>.

## Variables
- [BRAND] — Turntable workshop name (default: "Plinth & Gimbal"). Fictional precision analog turntable engineering workshop name
- [WORKSHOP_CITY] — Machining workshop city (default: "Winterthur & Nagano"). Fictional Swiss-Japanese precision workshop cities
- [HERO_HEADLINE] — Hero headline (default: "Solid slate and phosphor bronze machined to silent rotational stillness."). 8-11 word precision analog turntable headline
- [DECK_BASE] — Starting reference deck price (default: "$18,400"). Starting bespoke analog turntable build price
- [WORKSHOP_EMAIL] — Listening room desk email (default: "bench@plinthgimbal.example"). Fictional analog turntable workshop email
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/bespoke-analog-turntable-atelier in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/bespoke-analog-turntable-atelier?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/bespoke-analog-turntable-atelier · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
