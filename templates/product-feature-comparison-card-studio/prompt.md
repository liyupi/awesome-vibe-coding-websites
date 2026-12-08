# Product Feature Comparison Card Studio

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
An offline 2x PNG/SVG side-by-side product feature comparison card studio for [BRAND] preloaded with '[HEADLINE]' comparing '[HERO_PRODUCT]' vs '[LEGACY_LABEL]'. Lets makers edit rows, pick skins, toggle aspect ratios, and download crisp Retina PNG and SVG graphics locally.

- Audience: SaaS founders, product marketing managers, DevRel authors, and indie makers shipping launch threads, pitch slides, and comparison pages.
- Goal: Produce scroll-stopping, typographically balanced product comparison graphics in 30 seconds offline — ready for X, LinkedIn, Product Hunt, or investor decks.
- Tone: Daylight Swiss editorial clarity — clean drafting stage, crisp check/metric badges, zero cheesy stock gradients.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Always set base: './' and build.sourcemap: false in vite.config.ts so dist/index.html loads relative ./assets/... scripts and stylesheets (never absolute /assets/...).
  - Import @fontsource/space-grotesk (500, 600, 700), @fontsource/inter (400, 500, 600, 700), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx.
  - Render the comparison graphic through a deterministic pure-Canvas + standalone-SVG dual renderer so 2x Retina PNG, 1x PNG, and SVG downloads match the live stage pixel-for-pixel offline.

## Variables
- [BRAND] — Comparison card studio name (default: "MatrixCraft"). Invented design tool name
- [HERO_PRODUCT] — Starter highlighted product name (default: "PulseFlow Engine"). Invented product shown in highlighted column
- [LEGACY_LABEL] — Starter comparison baseline label (default: "Legacy Automation"). Generic category baseline (no real brands)
- [HEADLINE] — Starter comparison card headline (default: "Zero-Latency Workflows Built for Modern Teams"). Top headline on exported comparison graphic
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/product-feature-comparison-card-studio in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/product-feature-comparison-card-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/product-feature-comparison-card-studio · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
