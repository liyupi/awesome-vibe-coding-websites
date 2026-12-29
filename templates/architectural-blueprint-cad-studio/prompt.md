# Architectural Blueprint CAD Studio

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A museum-grade architectural blueprint and CAD drafting studio specimen website for [BRAND], anchored by a deep cyanotype Prussian blue drafting table, exposed millimeter coordinate rulers, an interactive multi-layer structural CAD viewport with live point-to-point distance measurement, selectable orthographic scale plates, structural schedule specifications, and an offline ISO drafting sheet exporter with crisp Web Audio mechanical relay feedback.

- Audience: Structural architects, civil engineers, civic infrastructure commissioners, industrial designers, and design-minded engineering studios.
- Goal: Demonstrate architectural drafting authority through an immediately usable cyanotype CAD workbench and convert technical inquiries into structural consultation commissions or specification downloads.
- Tone: Exact, unsentimental, instrument-grade, and quietly authoritative — written like a senior structural engineer annotating a signed drawing plate.

## Stack
- Framework: React 18 + Vite 5 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/ibm-plex-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build: { sourcemap: false } so static assets load reliably from any subpath without exposing source maps.
  - Import @fontsource/space-grotesk (400, 500, 600, 700), @fontsource/ibm-plex-sans (400, 500, 600), and @fontsource/jetbrains-mono (400, 500, 600) directly in src/main.tsx with zero external CDN font requests.
  - Define CSS custom properties and Tailwind theme tokens for every Prussian blue, chalk white, drafting cyan, cobalt grid, and calibrated amber swatch in src/index.css and tailwind.config.ts.
  - Build a lightweight procedural Web Audio synthesizer in src/lib/audio.ts that starts only after explicit user interaction, defaults to muted with a clearly visible top-bar toggle, and synthesizes crisp 18ms mechanical relay ticks, 40ms caliper snap clicks, and soft 120ms dual-tone export confirmation chimes.
  - Keep all copy, structural layers, orthographic plates, material schedules, studio commissions, and drafting sheet metadata inside src/content.ts so swapping [VARIABLES] updates the whole site cleanly.
  - Include a clean @media print stylesheet that formats the active ISO drafting plate and structural specification table cleanly onto landscape paper.

## Variables
- [BRAND] — Architectural drafting studio name (default: "Nordvault Structural Atelier"). Fictional architectural engineering or drafting studio name.
- [STUDIO_LOCATION] — Studio coordinates and drafting room location (default: "Oslo Timber Dock · Grid 59.91°N 10.75°E"). Fictional district and coordinates printed in the ISO title block.
- [FEATURED_PROJECT] — Flagship interactive blueprint structure name (default: "Fjordline Cantilever Pavilion"). Name of the primary building shown inside the interactive CAD viewport.
- [PRIMARY_CTA] — Primary header and hero call-to-action label (default: "Export Spec Sheet"). Short action phrase that opens the drafting sheet specification exporter.
- [CONTACT_EMAIL] — Technical inquiry email address (default: "plates@nordvault-atelier.example"). Fictional studio drafting desk email shown in the ISO title block and commission drawer.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/architectural-blueprint-cad-studio in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/architectural-blueprint-cad-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/architectural-blueprint-cad-studio · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
