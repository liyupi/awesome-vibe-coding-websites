# New Year Savings Net-Worth Goal Lab

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build an evergreen, frosted-daylight New Year savings challenge and personal net-worth accelerator web application for [BRAND], pre-configured for [OWNER_NAME]'s [SPRINT_NAME] toward [ANNUAL_GOAL] with core investment jar [PRIMARY_JAR]. Open immediately onto a luminous wealth workspace with realistic pre-populated balances and zero empty states: a live tabular-nums net-worth and progress odometer strip, an interactive 52-week progressive savings ladder (W01-W52) with tap-to-complete tiles and scale presets, four visual translucent SVG savings goal jars (Emergency Reserve, Global Travel, [PRIMARY_JAR], Home Downpayment) featuring smooth animated liquid wave fill levels and quick-deposit controls, an interactive SVG compound-growth curve slider comparing baseline versus accelerated monthly savings rates over evergreen horizons (+5Y, +10Y, +15Y, +20Y), and a live interactive SVG asset allocation donut chart with target-drift diagnostics. Include subtle procedural Web Audio tactile chimes with a persistent header mute toggle, automatic localStorage persistence for all mutations, offline HTML5 Canvas 2x PNG wealth snapshot export, and one-click JSON and CSV ledger export plus JSON restore. Centralize all copy, starting jar balances, ladder presets, currency formatting options, and target weights in one clean src/content.ts file. Never print any hardcoded four-digit calendar year or fixed calendar date strings anywhere.

- Audience: Salaried professionals, indie hackers, freelancers, and detail-oriented personal finance planners seeking a crisp, motivating local-first web studio to run a 52-week savings challenge and model long-term compound wealth.
- Goal: Transform weekly saving into a high-craft tactile ritual where tapping a weekly tile visibly fills a translucent goal jar, rolls the progress odometer, shifts the compound-growth curve and asset allocation donut, persists locally, and exports crisp PNG/CSV/JSON snapshots offline.
- Tone: Luminous, Swiss-fintech precise, encouraging, and serene—crystal-clear numbers on frosted daylight glass with understated oceanic emerald and cobalt accents, free of casino-style hype.

## Stack
- Framework: Vite 6 + React 19 + TypeScript
- Styling: Tailwind CSS 4
- Libraries: lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build: { sourcemap: false } so static assets resolve relatively with zero source maps.
  - Import self-hosted @fontsource/space-grotesk (500, 600, 700), @fontsource/inter (400, 500, 600, 700), and @fontsource/jetbrains-mono (400, 500, 600) directly inside src/main.tsx so zero external CDN font requests happen.
  - Centralize all brand variables, currency definitions (USD $, EUR €, GBP £), 52-week challenge scale presets, 4 default savings goal jars (Emergency Reserve, Global Travel, [PRIMARY_JAR], Home Downpayment) with starting balances, targets, target allocation weights, compound simulator defaults, and UI labels inside a single src/content.ts file.
  - Pre-populate realistic first-load wealth data: 31 of 52 weekly challenge tiles completed (W01-W28 plus W29, W30, W31 totaling $10,480 banked on the Accelerator scale, with W32-W52 open to tap), Emergency Reserve at $14,800/$18,000, Global Travel at $4,650/$6,000, [PRIMARY_JAR] at $38,200/$50,000, and Home Downpayment at $27,000/$45,000 (totaling $84,650 across jars plus ladder tracking).
  - Implement deterministic financial compound math in src/lib/finance.ts computing monthly-compounded growth curves across evergreen horizons (+1Y through +20Y), separating total principal contributed, baseline portfolio curve, and accelerated boost portfolio curve with exact compound-interest gain deltas.
  - Implement src/lib/storage.ts to persist completed week indices, active challenge preset and custom base/step settings, auto-route target jar selection, all 4 goal jar balances and custom targets, compound simulator sliders, selected currency symbol, and sound mute toggle in localStorage with safe schema migration and Reset Sample / Start Blank actions.
  - Implement src/lib/sound.ts using pure Web Audio API oscillators and gentle low-pass envelopes (zero external audio files): crystalline glass chime rising subtly in pitch with weekly tile number (W01-W52), liquid droplet harmonic when adding to a goal jar, crisp micro-detent tick on slider steps, and radiant major-9th arpeggio when a jar reaches 100% funded—strictly initialized after first user gesture with a persistent header mute button.
  - Implement src/lib/export.ts for 100% offline exports: (1) high-DPI 2x PNG Wealth Snapshot Card (2400x1350px offscreen HTML5 Canvas) drawing frosted daylight background, subtle radial mesh glow, [OWNER_NAME] header, net-worth KPI strip, 52-week completion matrix, 4 liquid-jar fill bars, and compound projection summary using bundled local fonts with zero canvas taint; (2) clean RFC-4180 CSV ledger covering all 52 weekly slots, 4 goal jars, and horizon projection milestones; (3) complete JSON state export and JSON file import restore.

## Variables
- [BRAND] — Savings app name (default: "VaultClimb"). Fictional frosted-daylight personal wealth and savings lab brand name.
- [SPRINT_NAME] — Evergreen savings challenge title (default: "52-Week Wealth Sprint"). Short evergreen label displayed in the top badge without any calendar year.
- [OWNER_NAME] — Default wealth planner owner (default: "Maya Lin"). Fictional owner name printed on the exported 2x PNG wealth snapshot card.
- [ANNUAL_GOAL] — Headline net-worth target label (default: "$120,000 Net Worth Milestone"). Evergreen headline milestone displayed in the goal odometer header.
- [PRIMARY_JAR] — Primary investment jar name (default: "Index Core"). Name of the flagship long-term compounding jar among the four savings goal jars.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/new-year-savings-net-worth-goal-lab in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/new-year-savings-net-worth-goal-lab?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/new-year-savings-net-worth-goal-lab · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
