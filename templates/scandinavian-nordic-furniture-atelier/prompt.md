# Scandinavian Nordic Furniture Atelier

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A serene Copenhagen architectural furniture and timber craft gallery specimen website for [BRAND] at [ATELIER_ADDRESS]. Built on pale birch paper (#F7F5F0), warm oat linen (#EAE5DC), muted fjord slate (#4A5D6A), and deep spruce charcoal (#1D211F), the layout honors generous gallery whitespace and crisp humanist sans typography. Its centerpiece is an Interactive Bespoke Timber & Textile Configurator featuring precision inline SVG architectural elevation drawings of original Nordic chairs, tables, and benches that switch live between White Oak, Smoked Ash, and Oiled Walnut timber grains and four woven Boucle fabric swatches, updating millimeter dimensions, provenance specifications, and live pricing in real time with a persistent localStorage Specification Folio.

- Audience: Furniture ateliers, bespoke woodworkers, interior architects, Scandinavian lifestyle brands, and UI designers seeking serene daylight warmth, architectural elevation craftsmanship, and restrained minimal elegance.
- Goal: Present architectural timber furniture with calm museum clarity, tactile timber-and-Boucle live configuration, exact millimeter precision, and effortless bespoke inquiry preparation without visual noise.
- Tone: Serene, measured, honest, and tactile—exact millimeter tolerances, Nordic timber grain descriptions, unbleached wool weights, and unhurried architectural craft with zero hype or calendar years.

## Stack
- Framework: Vite 6 + React 19 + TypeScript
- Styling: Tailwind CSS v4
- Libraries: @tailwindcss/vite (MIT), lucide-react (ISC), @fontsource/manrope (OFL-1.1), @fontsource/source-sans-3 (OFL-1.1), @fontsource/ibm-plex-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './', build: { sourcemap: false }, and @tailwindcss/vite alongside @vitejs/plugin-react.
  - Import @fontsource/manrope (300, 400, 500, 600), @fontsource/source-sans-3 (400, 500, 600), and @fontsource/ibm-plex-mono (400, 500) directly in src/main.tsx so every font bundles locally into dist/ with zero CDN network calls.
  - Define calm Scandinavian surface tokens, whisper-thin 1px architectural hairlines (#D9D2C5), and subtle inline SVG birch-paper grain texture (2% opacity, pointer-events: none) in src/index.css.
  - Craft reusable parametric inline SVG elevation components in src/components/FurnitureElevationSvg.tsx with subtle SVG linearGradient + fine grain stroke patterns for White Oak (#D6BE9B), Smoked Ash (#8E7F70), and Oiled Walnut (#5C4332) plus subtle dotted SVG woven Boucle upholstery patterns and crisp #4A5D6A fjord slate millimeter dimension lines.
  - Keep all furniture silhouettes, timber species metadata, Boucle fabric specs, dimension scales, pricing rules, collection items, and showroom hours centralized in src/content.ts, persisting the user's Specification Folio items in localStorage.

## Variables
- [BRAND] — Nordic furniture workshop and gallery name (default: "Soren & Lind Atelier"). Fictional Copenhagen architectural furniture studio name.
- [TAGLINE] — Calm gallery introduction sentence (default: "Architectural solid-timber chairs and dining tables shaped with quiet Nordic proportion and tactile woven wool."). Restrained, concrete studio thesis placed beneath the display headline.
- [ATELIER_ADDRESS] — Fictional Copenhagen showroom street and district (default: "Bredgade Courtyard 18 · Copenhagen"). Fictional Nordic street address shown in the eyebrow and footer.
- [PRIMARY_CTA] — Primary header and hero call to action (default: "Configure Timber"). Smoothly scrolls to the interactive bespoke timber & textile configurator.
- [ATELIER_EMAIL] — Fictional workshop inquiry email (default: "showroom@soren-lind.example"). Use a fictional .example domain.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/scandinavian-nordic-furniture-atelier in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/scandinavian-nordic-furniture-atelier?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/scandinavian-nordic-furniture-atelier · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
