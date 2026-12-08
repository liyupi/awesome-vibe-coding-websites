# Bespoke Mechanical Fountain Pen Atelier

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A tactile, museum-grade bespoke Urushi lacquer & solid brass fountain pen atelier website anchored by four studio photographs, an interactive HTML5 Canvas Nib Grind & Line-Width Simulator, a custom Pen Barrel & Nib Commission Configurator, an archival ink gallery, and a persistent localStorage Commission Bag.

- Audience: Collectors, architects, calligraphers, and luxury stationery enthusiasts commissioning a hand-turned writing instrument tuned to their hand posture.
- Goal: Elevate bespoke stationery craft into an irresistible interactive storefront that proves tactile precision before a customer reserves a numbered production slot.
- Tone: Quiet, obsessive, precision-engineered, and deeply tactile—like an archival watchmaking & nibmeister technical monograph.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/cormorant-garamond (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/ibm-plex-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist`. No backend, no server code, no external APIs.
- Setup:
  - npm install

## Variables
- [BRAND] — Atelier name (default: "Kuroda & Brass"). Invented bespoke fountain pen foundry name
- [CITY] — Workshop city (default: "Kanazawa & Kyoto"). Atelier craft city or dual location
- [NIBMEISTER] — Master nibmeister (default: "Takashi Kuroda, Master Nibmeister"). Invented lead craftsman name and title
- [FLAGSHIP_MODEL] — Flagship pen model (default: "Model IV Urushi & Satin Brass"). Hero commissioned writing instrument name
- [BASE_COMMISSION_PRICE] — Base commission price (default: "$580"). Starting price for a bespoke hand-turned pen
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/bespoke-mechanical-fountain-pen-atelier in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/bespoke-mechanical-fountain-pen-atelier?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/bespoke-mechanical-fountain-pen-atelier · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
