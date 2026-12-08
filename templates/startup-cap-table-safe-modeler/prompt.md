# Startup Cap Table & SAFE Modeler

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A crisp daylight Swiss SaaS cap table & SAFE dilution modeling workspace ([BRAND], default sample '[COMPANY_SAMPLE]', '[ROUND_NAME]', '[POOL_RULE]'). Lets founders add/edit co-founders, stack multiple post-money SAFEs with valuation caps/discounts, toggle pre- vs post-round option pool expansion, inspect exact Series A share prices & dilution percentages, and test exit payouts from $15M to $500M.

- Audience: Startup founders negotiating seed SAFEs or Series A term sheets, angel syndicates, seed VC analysts, and startup CFOs.
- Goal: Demystify hidden post-money SAFE stacking dilution and option-pool shuffles with transparent share-level math, crisp Swiss data visualization, and instant scenario snapshots.
- Tone: Institutional Swiss daylight clarity — crisp white surfaces, tabular monospace precision, zero dark-mode hype, and zero marketing fluff.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Always set base: './' and build.sourcemap: false in vite.config.ts so dist/index.html loads relative ./assets/... scripts and stylesheets (never absolute /assets/...).
  - Import @fontsource/inter (400, 500, 600, 700) and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx.
  - Implement genuine share-level math in a dedicated pure module (`src/lib/capTableMath.ts`): post-money SAFE ownership % = safeAmount / effectiveCap (taking min of valuation cap vs Series A discounted price), option pool expansion sizing solved algebraically so final unallocated pool equals target post-Series-A %, and 1x non-participating liquidation preference vs pro-rata conversion in the Exit Waterfall.
  - Persist custom scenarios in localStorage and provide real one-click CSV Cap Table download (`Blob`) and Copy Markdown Summary.

## Variables
- [BRAND] — Equity modeling app name (default: "CapLedger"). Invented Swiss fintech console brand
- [BRAND_SLUG] — Lowercase domain handle (default: "capledger"). Used in CSV filename prefix
- [COMPANY_SAMPLE] — Preloaded startup sample name (default: "Helios Robotics Inc."). Default editable startup name
- [ROUND_NAME] — Preloaded priced round label (default: "Series A · $10.0M @ $40.0M Pre"). Active financing round subtitle
- [POOL_RULE] — Default option pool rule badge (default: "10% Post-Money ESOP Refresh"). Pool shuffle mode indicator
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/startup-cap-table-safe-modeler in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/startup-cap-table-safe-modeler?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/startup-cap-table-safe-modeler · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
