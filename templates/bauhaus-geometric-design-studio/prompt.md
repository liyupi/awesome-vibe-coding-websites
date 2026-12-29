# Bauhaus Geometric Design Studio

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A living, museum-grade Bauhaus functionalist design studio and kinetic poster foundry website for [BRAND] in [CITY]. Grounded on warm ivory drafting paper (#F5F2EA) and pitch-black (#111111) structural rules with razor-sharp 0px corners and bold geometric blocks of signal crimson (#D62828), cobalt (#1D4ED8), and cadmium yellow (#EAB308). Combines an interactive geometric hero composition, a full browser-based Bauhaus Poster Composer with local 2x high-DPI PNG export, an interactive kinetic typographic specimen plate, a primary color-form philosophy matrix, a filterable studio works archive with inspection drawer, and subtle gesture-gated Web Audio mechanical click feedback with a persistent mute toggle.

- Audience: Design directors, independent graphic designers, architectural curators, creative technologists, and design-system teams commissioning modernist identity systems or studying primary-color grid craft.
- Goal: Demonstrate disciplined geometric functionalism through hands-on studio tools—letting visitors compose and export crisp exhibition posters, test typographic geometry live, inspect archived studio plates, and submit a commission inquiry.
- Tone: Architectural, decisive, disciplined, and intellectually lucid—concrete grid measurements, geometric ratios, and workshop precision with zero marketing fluff or calendar years.

## Stack
- Framework: Vite 6 + React 19 + TypeScript
- Styling: Tailwind CSS v4
- Libraries: @tailwindcss/vite (MIT), lucide-react (ISC), @fontsource/jost (OFL-1.1), @fontsource/dm-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './', build.sourcemap: false, and the @tailwindcss/vite plugin alongside @vitejs/plugin-react.
  - Import @fontsource/jost (500, 600, 700), @fontsource/dm-sans (400, 500, 700), and @fontsource/jetbrains-mono (400, 500) directly in src/main.tsx so all typography is 100% self-hosted in dist/.
  - Define CSS custom properties and Tailwind v4 @theme tokens in src/index.css matching every exact hex color and font family from the Design section, enforcing border-radius: 0px across all UI primitives.
  - Keep all copy, poster presets, works archive metadata, material specs, and contact details centralized in src/content.ts, keyed by section, so replacing [VARIABLES] updates the entire site cleanly.
  - Implement a dedicated src/audio.ts module synthesizing soft mechanical detent ticks and shutter clicks purely via Web Audio API (AudioContext initialized lazily on first user pointer/key gesture, never auto-played, controlled by a persistent header mute toggle).

## Variables
- [BRAND] — Design studio and poster foundry name (default: "Klangwerk Weimar Atelier"). Fictional modernist design studio name; appears in header wordmark, hero, poster composer defaults, and footer.
- [TAGLINE] — Hero editorial positioning statement (default: "Form Follows Structure: Kinetic Poster Foundry & Spatial Systems"). Concise architectural studio thesis displayed in the hero.
- [CITY] — Studio city (default: "Weimar"). Used in studio header coordinates, workshop colophon, and contact block.
- [PRIMARY_CTA] — Primary hero button label (default: "Open Poster Composer"). Scrolls smoothly to the interactive poster composer workbench.
- [STUDIO_EMAIL] — Fictional studio inquiry address (default: "atelier@klangwerk-weimar.example"). Use a fictional .example domain.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/bauhaus-geometric-design-studio in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/bauhaus-geometric-design-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/bauhaus-geometric-design-studio · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
