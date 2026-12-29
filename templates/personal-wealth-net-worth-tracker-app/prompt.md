# Personal Wealth Net Worth Tracker App

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build a true responsive mobile-first personal wealth and net worth tracker PWA for [BRAND] in an Electric Volt Dark Fintech aesthetic. The browser viewport itself is the live app with zero fake phone bezel or device frame. Users land immediately on a pre-populated multi-currency portfolio for [PORTFOLIO_NAME] featuring a scrubbable SVG net-worth area chart, an interactive asset allocation donut, a live compound growth simulator toward [WEALTH_GOAL], and a persistent localStorage quick transaction composer.

- Audience: Financially literate professionals, independent founders, and global earners tracking multi-currency assets, cash yields, and long-term compounding milestones across mobile and desktop.
- Goal: Deliver immediate clarity on total net worth, asset mix, currency exposure, and future compounding trajectories while letting users log new transactions or valuation updates offline in seconds.
- Tone: High-voltage, precise, calm under pressure, and tactile — engineered like a modern personal wealth instrument rather than a cluttered trading terminal.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build: { sourcemap: false } so static assets load cleanly from any subpath with zero source maps.
  - Import self-hosted weights from @fontsource/space-grotesk (500, 600, 700), @fontsource/inter (400, 500, 600, 700), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx; never link external font CDNs.
  - Configure Tailwind theme fontFamily tokens: display ('Space Grotesk', sans-serif), sans ('Inter', sans-serif), and mono ('JetBrains Mono', monospace), and apply font-variant-numeric: tabular-nums on all numeric figures.
  - Centralize all default brand copy, fictional accounts, historical net-worth series, FX rates, and initial ledger entries in src/content.ts so swapping variables updates the entire workspace cleanly.
  - Isolate all browser persistence and mocked FX conversion helpers inside src/storage.ts using a versioned localStorage key with a clean Reset Demo Data action.
  - Ensure zero horizontal overflow at 390x844 mobile and 1440x900 desktop, keep all interactive navigation targets at least 44x44px on touch viewports, and never use bare href='./' links.

## Variables
- [BRAND] — App brand name (default: "VoltLedger"). Short invented fintech product name shown in the top bar and rail.
- [PORTFOLIO_NAME] — Default workspace owner (default: "Clara Voss Household"). Fictional person or household name displayed in the portfolio header.
- [BASE_CURRENCY] — Initial display currency (default: "USD"). One of USD, EUR, GBP, or JPY used as the active default currency.
- [WEALTH_GOAL] — Target net worth milestone (default: "1500000"). Numeric target milestone used in the progress indicator and compound simulator.
- [TAGLINE] — Short product subtitle (default: "Every account, currency, and compound horizon in one zero-friction vault."). Concise subtitle used in the desktop rail header and page title metadata.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/personal-wealth-net-worth-tracker-app in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/personal-wealth-net-worth-tracker-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/personal-wealth-net-worth-tracker-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
