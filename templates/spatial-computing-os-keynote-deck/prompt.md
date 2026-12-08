# Spatial Computing OS Keynote Deck

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A 10-slide 16:9 interactive hardware & OS launch keynote for [BRAND] running [OS_NAME] ('[HEADLINE_SPEC]', '[KEYNOTE_TAG]'). Pairs optical-glass presentation craft with live spatial-depth exploration, interactive optical acuity sliders, and exploded hardware schematics.

- Audience: Hardware product teams, spatial computing developers, industrial designers, and deep-tech investors.
- Goal: Deliver an unmistakably authoritative hardware keynote stage that turns dense optical, silicon, and latency specifications into hands-on interactive demonstrations.
- Tone: Precision industrial engineering — optical clarity, razor-sharp typography, zero gimmicks.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Always set base: './' and build.sourcemap: false in vite.config.ts so dist/index.html loads relative ./assets/... scripts and stylesheets (never absolute /assets/...).
  - Import @fontsource/space-grotesk (500, 600, 700), @fontsource/inter (400, 500, 600, 700), and @fontsource/jetbrains-mono (400, 500) in src/main.tsx.
  - Add a dedicated @media print stylesheet in src/index.css hiding navigation HUD/modals/notes and printing all 10 slides at exact 16:9 landscape aspect ratio with break-after: page.

## Variables
- [BRAND] — Spatial hardware product name (default: "Lumina Arc"). Invented headset / spatial computer name
- [BRAND_SLUG] — Lowercase domain handle (default: "luminaarc"). Used in SDK CLI & press contact
- [OS_NAME] — Operating system name (default: "ArcOS 3.0"). Spatial operating system label
- [HEADLINE_SPEC] — Flagship optical spec line (default: "72 PPD Micro-OLED · 9.4ms Motion-to-Photon"). Hero engineering callout
- [KEYNOTE_TAG] — Keynote eyebrow badge (default: "Product Keynote · Spatial Architecture"). Top deck eyebrow
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/spatial-computing-os-keynote-deck in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/spatial-computing-os-keynote-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/spatial-computing-os-keynote-deck · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
