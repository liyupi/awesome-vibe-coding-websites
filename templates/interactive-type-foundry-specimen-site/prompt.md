# Interactive Type Foundry Specimen Site

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Collector-grade independent Swiss type foundry and interactive specimen site for [BRAND], a fictional boutique type studio in [FOUNDRY_CITY] publishing four open-licensed self-hosted font families (branded as [FAMILY_ONE], [FAMILY_TWO], Syne Display, and JetBrains Mono). Grounded in archival proof cream (#F5F3EE), foundry ink black (#111111), proof-mark vermilion (#D9381E), dark proof slate (#141517), and crisp 1px grid rules (#DCD9D0). Opens immediately above the fold at 1440x900 into: (1) Sticky 60px Swiss Foundry Header with geometric 'Aa' grid mark + [BRAND] wordmark, crisp section anchors (#tester Type Tester, #families Families, #glyphs Glyph Anatomy, #licensing Licensing), Light/Dark Proof Sheet toggle, 'Print Specimen' trigger, and License Bag Drawer count persisted in localStorage; (2) Monumental Above-the-Fold Live Interactive Type Tester — switch between the 4 bundled typefaces, click or type directly into the full-width editorial canvas, scrub live Font Size (24px–156px), Weight (400–700), Letter-Spacing (-0.06em to +0.12em), Line-Height (0.88–1.60), Alignment, Case, and OpenType Feature pills (Tabular Numerals `tnum`, Ligatures `liga`, Uppercase Tracking), with instant preset phrases (Editorial Headline, Financial Ledger, Brutalist Poster, Code Block); (3) Four-Family Catalogue & Editorial Pairing Showcase comparing each release's optical role, character set count, weight ladder, and one-click 'Load in Tester' + 'Add License'; (4) Interactive Glyph Map & Optical Anatomy Inspector — click any glyph in an A–Z / a–z / 0–9 / punctuation grid to inspect it at 260px inside a live SVG metric drafting cage displaying Ascender, Cap-Height, X-Height, Baseline, Descender, and synthetic stem/ratio measurements; (5) Commercial Foundry License Calculator & Specimen Bag Drawer (select Usage: Desktop + Web + App, Company Tier: Indie 1–5 / Studio 6–25 / Enterprise 26–100, calculating transparent one-time perpetual pricing with Add to Bag & Trial Download summary persisted in localStorage) + clean @media print A4 Type Specimen Poster layout and minimalist foundry footer ([FOUNDRY_EMAIL], zero dates/years).

- Audience: Brand designers, independent type foundries, editorial art directors, creative studios, and design-systems teams.
- Goal: Create a jaw-dropping, zero-stock-photo typographic showcase where typography itself IS the hero and every interactive slider feels like a Swiss print proof press.
- Tone: Razor-sharp, architectural, typographically obsessive, collector-grade — Swiss monograph meets interactive digital specimen.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/fraunces (OFL-1.1), @fontsource/space-grotesk (OFL-1.1), @fontsource/syne (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts.
  - Import @fontsource/fraunces (400, 500, 600, 700), @fontsource/space-grotesk (400, 500, 600, 700), @fontsource/syne (500, 600, 700, 800), and @fontsource/jetbrains-mono (400, 500, 700) in src/main.tsx.
  - Centralize all 4 foundry release definitions, specimen phrases, glyph anatomy metrics, and licensing tier tables in src/content.ts; persist License Bag in localStorage.
  - Include a clean @media print specimen poster stylesheet formatting the active typeface showcase cleanly onto A4.

## Variables
- [BRAND] — Type foundry name (default: "Kerne Foundry"). Fictional independent European type foundry name
- [FOUNDRY_CITY] — Foundry city (default: "Basel · Antwerp"). Fictional type foundry locations
- [FAMILY_ONE] — Flagship serif release name (default: "Alba Optical Serif"). Fictional release name backed by self-hosted Fraunces
- [FAMILY_TWO] — Flagship sans release name (default: "Satz Grotesk"). Fictional release name backed by self-hosted Space Grotesk
- [FOUNDRY_EMAIL] — Licensing desk email (default: "licensing@kernefoundry.example"). Fictional foundry licensing contact email
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/interactive-type-foundry-specimen-site in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/interactive-type-foundry-specimen-site?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/interactive-type-foundry-specimen-site · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
