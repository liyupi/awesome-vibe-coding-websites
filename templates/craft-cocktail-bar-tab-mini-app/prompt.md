# Craft Cocktail Bar Tab Mini-App

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A dark luxury, tactile speakeasy craft cocktail bar table-ordering, interactive 2D flavor-compass recommender, and shared tab-splitting mini-app for [BRAND] in [CITY]. Adapts natively across three breakpoints (mobile bottom tab bar and slide-up customizer sheets under 768px; tablet/desktop left navigation rail and persistent live table tab summary at 768px and above — never wrapped in a fake phone bezel). Highlights an interactive 2D Spirit x Flavor compass (Smoky / Botanical / Citrus / Spirit-Forward), 100% procedural multi-layered SVG glass silhouette illustrations with dynamic garnish and ice states, bartender modifier sheets (hand-carved ice sphere, smoked cloche, zero-proof swap), live table ordering queue, and multi-guest tab splitter with an instant itemized digital receipt stored in localStorage.

- Audience: Cocktail enthusiasts seated at boutique speakeasies, groups splitting craft bar tabs without friction, and hospitality founders or developers launching dark-luxury table-ordering web apps.
- Goal: Help seated guests discover bespoke cocktails tailored to their palate via an interactive 2D compass, customize ice/proof/garnish details, fire rounds to the bar queue, and split and settle their shared table check effortlessly.
- Tone: Atmospheric, apothecary, unhurried luxury hospitality — tactile sensory tasting notes, concise craft terminology, warm and hospitable without gimmicky slang.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/cormorant-garamond (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build.sourcemap: false so all static assets resolve cleanly on any subpath.
  - Import @fontsource/cormorant-garamond (500, 600, 700), @fontsource/plus-jakarta-sans (400, 500, 600, 700), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx.
  - Configure Tailwind theme tokens in tailwind.config.ts with custom apothecary color tokens, font families (serif: Cormorant Garamond, sans: Plus Jakarta Sans, mono: JetBrains Mono), and copper/emerald ambient shadows.
  - Centralize all brand variables, 10 bespoke cocktails (with 2D compass coordinates, glassware type, liquid gradient colors, garnish spec, and 4-axis tasting scores), 3 zero-proof botanical elixirs, 4 late-night bar bites, modifier pricing, tasting flights, and initial seeded table seats and rounds in a single src/content.ts file.
  - Implement browser persistence in src/lib/storage.ts using versioned localStorage keys (nocturne_tab_state_v1) storing active seats, draft round, fired queue rounds, service requests, tip rate, split mode, and paid seat IDs with safe fallback hydration so initial load always presents rich, pre-populated table activity.
  - Implement optional procedural Web Audio tactile feedback in src/lib/sound.ts (subtle crystal glass clink, compass detent tick, and warm brass confirmation harmonic) unlocked strictly on user gesture and controlled by a visible top-bar mute/unmute toggle (defaults muted).
  - Use hash-based client routing (#/compass, #/menu, #/queue, #/tab) with default fallback to #/compass so index.html renders identically when opened directly or refreshed on any hash route.
  - Include clean @media print CSS styling specifically for the checkout receipt view so clicking 'Print / Save Receipt' produces a crisp monochrome itemized bar check.

## Variables
- [BRAND] — Cocktail bar brand name (default: "Nocturne Apothecary"). Fictional speakeasy or cocktail lounge name shown in the navigation crest, page title, and checkout receipt.
- [CITY] — Neighborhood & city (default: "Lower East Side, New York"). Displayed in the location badge, venue info drawer, and receipt header.
- [TABLE_LABEL] — Active seated table label (default: "Booth 04 · Velvet Corner"). Shown in the live table status pill, ordering queue header, and check ledger.
- [TAGLINE] — Editorial bar tagline (default: "Bespoke spirit alchemy, live flavor compass & effortless shared table tabs"). Short one-line description shown beneath the hero title.
- [ADDRESS] — Bar cellar address (default: "118 Orchard Cellar, Side Door B"). Fictional street address printed on the navigation rail footer and itemized checkout receipt.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/craft-cocktail-bar-tab-mini-app in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/craft-cocktail-bar-tab-mini-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/craft-cocktail-bar-tab-mini-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
