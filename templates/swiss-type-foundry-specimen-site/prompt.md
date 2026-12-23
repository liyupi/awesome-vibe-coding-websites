# Swiss Type Foundry Specimen Site

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build an iconic **Swiss International Typographic Style Foundry & Interactive Specimen Website** for '[FOUNDRY_NAME]' in '[CITY_NAME]' spotlighting flagship typeface '[FLAGSHIP_FAMILY]'. Strict 12-column Swiss grid with exposed hairline black rules, pure archival off-white paper (`#F5F4F0`), jet ink (`#111111`), and single Swiss signal vermilion accent (`#E03C28`), plus an instant **Invert Paper/Ink Dark Mode** switch. Sections deliver genuine typographic utility: (1) **Monumental Editable Hero Specimen** — visitors can literally click and type directly into the 160px hero headline with live instant Weight, Tracking (`-0.06em` to `+0.12em`), Leading, and Alignment switches; (2) **4-Family Interactive Type Tester** comparing bundled OFL families (`Space Grotesk`, `Syne`, `Instrument Serif`, `JetBrains Mono`) with editable sample copy, pangram presets (`Editorial / Code / Numerals / German / French`), and real-time OpenType tabular-numerals & case toggles; (3) **Interactive 96-Glyph Anatomical Inspector** — clicking any character magnifies it onto an architectural coordinate canvas showing live Cap Height, X-Height, Baseline, Descender, Sidebearings, and Unicode hex code; (4) **Live Swiss Poster Composition Playground** — customize headline, grid columns, and vermilion/ink/paper colorway, then export a crisp 2x PNG poster; (5) **Transparent Seat & Web-Traffic Licensing Calculator** (Desktop / Web / App checkboxes + company size slider updating price live + interactive Trial Pack cart drawer); (6) **Print-Ready `@media print` A4 Specimen Sheet**.

- Audience: Type designers, brand studios, creative agencies, and editorial designers who live for precision typography.
- Goal: Deliver a razor-sharp Swiss typographic experience where every headline, glyph, and specimen chart is genuinely interactive.
- Tone: Zurich museum monograph: relentless grid alignment, monumental scale contrast, bold vermilion accents, zero ornamental fluff.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/space-grotesk (OFL), @fontsource/syne (OFL), @fontsource/instrument-serif (OFL), @fontsource/jetbrains-mono (OFL)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build: { sourcemap: false }.
  - Self-host all @fontsource font packages imported in src/main.tsx; zero external font or CDN requests.
  - Architect 18+ modular files across src/data/ (typeFamilies.ts 4 bundled OFL families metadata + glyph set + pangram presets, pricingMatrix.ts licensing logic), src/components/ (SwissHeader.tsx, EditableHeroSpecimen.tsx, TypeTesterLab.tsx, GlyphAnatomyInspector.tsx, PosterGenerator.tsx, LicenseCalculator.tsx, CartDrawer.tsx).
  - Ensure `@media print` formats a crisp monochrome + vermilion A4 specimen sheet cleanly.
  - In any copyable code snippet (HTML+GSAP / Remotion TSX / CSS), ALWAYS write clean ESM package imports (e.g. `import gsap from 'gsap'` or `import { useCurrentFrame, interpolate } from 'remotion'`) and NEVER write external CDN URLs (no jsdelivr, unpkg, cdnjs, or fonts.googleapis strings anywhere in source).
  - Zero console errors, zero calendar years, zero trademarked brand names, and zero <a href='./'> links. Ensure crisp responsive layout on both 1440x900 desktop and 390x844 mobile viewports.

## Variables
- [FOUNDRY_NAME] — Type foundry name (default: "Atelier Grotesk"). Invented independent foundry name
- [FLAGSHIP_FAMILY] — Lead typeface name (default: "Basler Neue"). Displayed in the monumental hero specimen
- [CITY_NAME] — Foundry city (default: "Zurich, Switzerland"). Shown in editorial colophon
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/swiss-type-foundry-specimen-site in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/swiss-type-foundry-specimen-site?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/swiss-type-foundry-specimen-site · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
