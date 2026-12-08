# Pre Seed Startup Teaser Deck

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A punchy 10-slide 16:9 pre-seed founder teaser deck for [BRAND] ([ONE_LINE_HOOK]), built for 90-second angel investor conviction. High-contrast kinetic editorial palette: pitch ink (#0C0E12), paper chalk (#F7F6F2), electric acid volt (#C6FF00), and cobalt signal (#2563EB). All 10 focused slides maintain zero wall-of-text density: (01) Bold One-Sentence Hook Cover with [BRAND], [ONE_LINE_HOOK], '[RAISE_AMOUNT] Pre-Seed SAFE' pill, and keyboard cue; (02) The Visceral Problem (3 oversized pain-cost numerals + SVG friction timeline); (03) The Contrarian Insight (why incumbent workflows broke + before/after architectural shift diagram); (04) Interactive Clickable Prototype Preview (GENUINELY INTERACTIVE: embedded mini clickable product UI mockup right inside Slide 04 allowing angels to toggle 3 live workflow steps and watch real-time output cards update); (05) Early Proof & Pilot Pull (waitlist velocity curve SVG, design-partner logos drawn as minimal geometric invented marks, pilot conversion quotes); (06) Interactive Bottom-Up Market Sizing Calculator (GENUINELY INTERACTIVE: sliders for Target Mid-Market Accounts 5K-100K, Annual Contract Value $4K-$36K, and Realistic 3-Yr Capture 1%-8% dynamically computing Bottom-Up TAM, SAM, and Year-3 ARR with animated concentric SVG bars); (07) Why Now & Unfair Distribution Wedge; (08) Founder-Market Fit (two invented co-founders with crisp prior execution milestones, zero calendar years); (09) The Pre-Seed Ask & 18-Month Milestones ([RAISE_AMOUNT] SAFE allocation SVG donut across Engineering, Pilot GTM, Infrastructure + 3 clear unlock gates); (10) Closing Direct Angel Contact ([FOUNDER_EMAIL] + quick 'Copy Investor Memo Link' interaction). Complete deck navigation: Left/Right/Space/Home/End keys, touch swipe, bottom acid-volt progress hairline + slide counter (01/10), G thumbnail grid, N speaker notes + stopwatch timer, F fullscreen, and dedicated @media print 1-slide-per-page PDF export.

- Audience: Technical pre-seed founders, solo hackers, and seed-stage builders pitching angels and micro-VCs.
- Goal: Deliver a razor-sharp, high-conviction 10-slide teaser deck that angels can skim in 90 seconds, interact with directly on slides 4 and 6, and print cleanly to PDF.
- Tone: Direct, energetic, high-signal, zero-fluff — sharp technical founder conviction.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/syne (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts.
  - Import @fontsource/syne (600, 700, 800), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx.
  - Author @media print CSS in src/index.css with @page { size: 16in 9in; margin: 0; } outputting 1 clean 16:9 slide per page with UI controls hidden.
  - Centralize all 10 slides, prototype steps, market-sizing defaults, and speaker notes in src/content.ts.

## Variables
- [BRAND] — Startup brand name (default: "RelayMesh"). Fictional pre-seed startup name
- [ONE_LINE_HOOK] — One-sentence pitch hook (default: "Zero-touch billing reconciliation for multi-region logistics fleets."). Crisp 8-12 word angel pitch hook
- [RAISE_AMOUNT] — Pre-seed raise target (default: "$1.5M"). SAFE round size
- [FOUNDER_EMAIL] — Founder contact email (default: "founders@relaymesh.example"). Fictional founder email
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/pre-seed-startup-teaser-deck in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

## Design
### Colors
- Pitch Obsidian `#0C0E12` — Primary dramatic slide background and ink on light slides
- Paper Chalk `#F7F6F2` — Alternating high-contrast light slide background
- Electric Acid Volt `#C6FF00` — High-energy key metric highlight, progress bar, and active prototype tabs
- Signal Cobalt `#2563EB` — Secondary chart series and bottom-up SOM highlight
- Graphite Panel `#161922` — Embedded prototype mockup frame and calculator surface
- Subtle Hairline `#272C3A` — 1px grid lines and table rules

### Typography
- Bold high-impact slide titles and hero numbers: Syne (OFL), weights 600/700/800
- Scannable bullet points, prototype labels, and speaker notes: Inter (OFL), weights 400/500/600
- SAFE terms, ARR calculations, slide counter (01/10), and data tags: JetBrains Mono (OFL), weights 400/500/600

### Layout & motion
- Spacing: Crisp centered 16:9 theater at 1440x900 with generous breathing room; clean swipeable slide card at 390x844.
- Radius: Sharp 6px-8px founder-modern geometric framing.
- Motion: Fast 200ms slide transitions, real-time SVG market bar growth, interactive prototype step highlights, honoring prefers-reduced-motion.
- Imagery: Pure code-drawn architectural SVG charts, clickable live product UI mockup, concentric bottom-up TAM/SAM/SOM bars, and custom geometric marks.

## Pages & Sections
### [BRAND] — Pre-Seed Teaser Deck (`index.html`)
1. **16:9 Teaser Deck Theater & Floating Presenter Bar** — Navigates all 10 high-contrast slides smoothly with keyboard (Left/Right/Space/Home/End), touch swipe, acid-volt bottom progress rail, 01/10 counter, Grid (G), Notes & Timer (N), Fullscreen (F), and Print PDF button.
   Layout: Centered 16:9 frame at 1440x900; swipeable full-height slide layout at 390x844.
   Motion: Crisp 200ms fade-slide.
2. **Interactive Slide 04 (Prototype) & Slide 06 (Market Sizing Calculator)** — Slide 04 embeds a live 3-step clickable UI workflow demo of [BRAND]; Slide 06 embeds real-time Target Accounts / ACV / Capture % sliders calculating TAM, SAM, and Year-3 ARR live.
   Layout: 2-column split interactive modules inside the 16:9 canvas.
   Motion: Instant reactive state updates.
3. **Overview Grid (G) & Speaker Notes Drawer (N)** — 5x2 thumbnail grid jump modal (G) + collapsible speaker script and live stopwatch (N), hidden in @media print.
   Layout: Clean translucent dark overlays.
   Motion: Subtle scale fade.

## Assets
- image: Drawn in code (SVG/CSS): Interactive product workflow mockup, friction timeline, traction curve, TAM/SAM/SOM visualizer, and SAFE allocation donut.
- icon: lucide-react (ISC) for chevron-left, chevron-right, grid, file-text, maximize-2, printer, sliders, copy, check, zap, and x.
- font: Self-hosted via @fontsource/syne, @fontsource/inter, and @fontsource/jetbrains-mono (all OFL-1.1).

## Don'ts
- Do not reference real VC funds, accelerators, or startups (e.g. Y Combinator, Sequoia, a16z, Stripe, Uber, Airbnb, OpenAI).
- Do not display specific calendar years anywhere on slides, milestones, or footers — use Month 1-18 or Year 1-3.
- Do not render 'Template by VibeFather' or any VibeFather watermark anywhere.
- Do not use bare directory links like href='./' — every internal link must be '#section' or './index.html'.

---
— Prompt by VibeFather · https://vibefather.ai/t/pre-seed-startup-teaser-deck · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
