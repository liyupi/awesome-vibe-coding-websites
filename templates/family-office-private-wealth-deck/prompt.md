# Family Office Private Wealth Deck

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A 10-slide 16:9 institutional private-wealth and family office investment mandate deck for [BRAND] ('[MANDATE_TAG]', '[AUM_BADGE]', target '[TARGET_RETURN]'). Pairs heirloom private-banking typography with a live 20-Year Endowment Compounding Simulator, interactive Correlation Heatmap, and Tax-Alpha Waterfall.

- Audience: Principals of single-family and multi-family offices, private banking CIOs, foundation trustees, and ultra-high-net-worth families.
- Goal: Command immediate fiduciary authority through disciplined typography, transparent risk-adjusted asset allocation modeling, and enduring multi-generational stewardship.
- Tone: Geneva private-bank monograph — composed, authoritative, deeply analytical, zero retail fintech gimmicks.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/cormorant-garamond (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Always set base: './' and build.sourcemap: false in vite.config.ts so dist/index.html loads relative ./assets/... scripts and stylesheets (never absolute /assets/...).
  - Import @fontsource/cormorant-garamond (500, 600, 700), @fontsource/inter (400, 500, 600, 700), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx.
  - Include a dedicated @media print stylesheet in src/index.css hiding interactive HUD/modals/notes and outputting all 10 slides at exact 16:9 landscape aspect ratio with break-after: page.

## Variables
- [BRAND] — Private wealth firm name (default: "Alder & Crest"). Invented family office advisory name
- [BRAND_SLUG] — Lowercase domain handle (default: "aldercrest"). Used in fiduciary contact email
- [MANDATE_TAG] — Confidential header eyebrow (default: "Fiduciary Mandate · Private Wealth Office"). Top deck eyebrow
- [AUM_BADGE] — Institutional scale indicator (default: "$6.2B Advised · 44 Multi-Gen Families"). Hero credibility proof
- [TARGET_RETURN] — Real return mandate headline (default: "CPI + 5.2% Net Real Compounding"). Long-horizon objective
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/family-office-private-wealth-deck in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/family-office-private-wealth-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/family-office-private-wealth-deck · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
