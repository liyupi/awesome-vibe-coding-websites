# Custom Titanium Gravel Bike Framebuilder

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A bespoke real-photo custom titanium gravel bike framebuilder showcase for [BRAND] in [CITY] ('[TUBE_SPEC]', '[QUEUE_BADGE]'). Pairs 4 aerospace-metalwork studio & field photographs with an interactive Orthographic Frame Geometry CAD SVG, custom finish/groupset weight configurator, and localStorage Jig Queue Reservation Drawer.

- Audience: Endurance gravel cyclists, ultra-distance bikepackers, industrial-design collectors, and bespoke custom frame workshops.
- Goal: Fuse the raw, rust-proof permanence of hand-welded titanium with an authentic precision geometry CAD lab where riders dial in their exact fit, tire clearance, finish, and complete bike weight before reserving a weld jig slot.
- Tone: Aerospace industrial craft — brushed matte titanium clarity, razor-sharp technical geometry tables, and mountain endurance romance.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Always set base: './' and build.sourcemap: false in vite.config.ts so dist/index.html loads relative ./assets/... scripts and stylesheets (never absolute /assets/...).
  - Download all 4 hosted real photography plates from https://media.vibefather.ai/assets/0b493a57-7aca-4f44-a51f-1334a8590a51/ into public/images/ and reference via relative ./images/... paths.
  - Import @fontsource/space-grotesk (500, 600, 700), @fontsource/inter (400, 500, 600, 700), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx.
  - Persist the rider's custom frame geometry specs, anodized finish selection, and build allocation cleanly in localStorage with zero backend calls.

## Variables
- [BRAND] — Titanium framebuilder name (default: "Valkyrie Ti Cycles"). Invented bespoke titanium bike brand
- [BRAND_SLUG] — Lowercase domain handle (default: "valkyrieti"). Used in builder studio email
- [CITY] — Frame workshop city (default: "Bend & Portland"). Fabrication workshop region
- [TUBE_SPEC] — Core titanium alloy & weld proof (default: "Seamless 3Al-2.5V Ti · Dual-Pass Argon TIG"). Hero engineering subtitle
- [QUEUE_BADGE] — Current weld jig queue slot (default: "Jig Slot #088 · 12-Week Purge-Weld Queue"). Scarcity allocation badge without calendar years
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/custom-titanium-gravel-bike-framebuilder in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/custom-titanium-gravel-bike-framebuilder?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/custom-titanium-gravel-bike-framebuilder · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
