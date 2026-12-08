# Architecture Book Publisher Deck

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A 10-slide 16:9 warm museum-linen independent architecture book publisher catalog & editorial pitch deck for [BRAND] ('[SEASON_LIST]', '[PRINT_CRAFT]', '[DIST_BADGE]'). Features an interactive Swiss Lay-Flat Binding & Paper GSM Spine-Width Visualizer SVG, curated monograph spotlight cards, and a live Offset Print-Run & Patron Pre-Order Margin Modeler.

- Audience: Museum bookstore buyers, architectural studios commissioning monographs, art-book distributors, and print-edition patrons.
- Goal: Showcase physical print craft and transparent book-publishing unit economics with the tactile restraint of a Zurich architectural press catalog.
- Tone: Museum monograph quietness — warm uncoated cotton paper, crisp serif bookmaking typography, vermilion cloth-spine accents, and tactile craft honesty.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/cormorant-garamond (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Always set base: './' and build.sourcemap: false in vite.config.ts so dist/index.html loads relative ./assets/... scripts and stylesheets (never absolute /assets/...).
  - Import @fontsource/cormorant-garamond (500, 600, 700), @fontsource/plus-jakarta-sans (400, 500, 600, 700), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx.
  - Lock desktop 1440x900 viewport strictly into a zero-overflow 16:9 stage supporting Left/Right/Space/Home/End keys, Slide Overview Grid ('G'), Presenter Notes ('N'), and responsive vertical slide stack on 390x844 mobile.

## Variables
- [BRAND] — Architecture book publisher name (default: "Quarto & Spine"). Invented independent architectural press
- [BRAND_SLUG] — Lowercase domain handle (default: "quartospine"). Used in trade catalog contact email
- [SEASON_LIST] — Catalog seasonal title (default: "Autumn Edition · Architectural Monographs"). Season label without calendar years
- [PRINT_CRAFT] — Core bookmaking print specification (default: "Tritone Offset · Exposed Linen Spine · 150 gsm"). Cover craft subtitle
- [DIST_BADGE] — Bookshop distribution credential (default: "58 Museum Bookshops · Editions of 2,500"). Reach pill without years
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/architecture-book-publisher-deck in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/architecture-book-publisher-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/architecture-book-publisher-deck · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
