# Pricing Tier Comparison Card Studio

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A pure client-side offline 2x PNG and vector SVG SaaS pricing tier comparison card studio ([BRAND], default heading '[SAMPLE_HEADING]', subtitle '[SAMPLE_SUBTITLE]'). Renders crisp 2–4 column pricing tables across 5 editorial themes and 3 aspect ratios with identical live SVG preview, `.svg` export, and 2x HTML5 Canvas `.png` export.

- Audience: SaaS founders, product marketers, indie makers, and developer-tool teams creating clean pricing visuals for decks, READMEs, and announcements.
- Goal: Produce a cohesive, presentation-ready pricing comparison visual at 2x retina resolution in under 30 seconds offline.
- Tone: Swiss graphic-design proofing studio — tactile daylight stone bench, crisp 1px hairlines, tabular currency numerals, and instant tactile export feedback.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Always set base: './' and build.sourcemap: false in vite.config.ts so dist/index.html loads relative ./assets/... scripts and stylesheets (never absolute /assets/...).
  - Import @fontsource/plus-jakarta-sans (500, 600, 700), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx.
  - Build a deterministic SVG generator (`src/lib/pricingCardSvg.ts`) that calculates exact column widths for 2, 3, or 4 pricing tiers, renders currency symbols, monthly/annual strikethrough prices, recommended ribbon badges, feature checkmarks, and optional studio/transparent backdrop so live preview, `.svg` download, and 2x HTML5 Canvas `.png` export match pixel-for-pixel.
  - Include 6 rich starter SaaS presets and a localStorage Saved Pricing Cards shelf.

## Variables
- [BRAND] — Pricing visual studio name (default: "TierCraft"). Invented visual-asset generator brand
- [BRAND_SLUG] — Lowercase filename prefix (default: "tiercraft"). Used in exported .png and .svg filenames
- [SAMPLE_HEADING] — Default pricing card title (default: "Simple, transparent team pricing"). Editable header above the pricing tiers
- [SAMPLE_SUBTITLE] — Default pricing card subhead (default: "No seat traps. Switch cadence or cancel anytime."). Editable concise deck subtitle
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/pricing-tier-comparison-card-studio in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/pricing-tier-comparison-card-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/pricing-tier-comparison-card-studio · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
