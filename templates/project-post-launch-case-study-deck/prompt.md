# Project Post Launch Case Study Deck

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
An 11-slide 16:9 interactive project post-launch impact review and promotion case-study deck documenting [PROJECT_NAME] led by [PRESENTER_NAME] at [ORG_NAME]. Built strictly to VibeFather executive slide-deck craft standards: keyboard navigation (`←`/`→`/`Space`/`Home`/`End`), touch swipe, click arrows, subtle bottom progress bar + mono slide counter (`01 / 11`), `G` thumbnail overview grid, `N` speaker notes drawer with live presentation timer (Start/Pause/Reset), `F` fullscreen toggle, and a dedicated `@media print` stylesheet that prints exactly one clean 16:9 slide per page with UI chrome hidden. Visual design uses crisp Swiss typography, restrained scannable density, and three genuine interactive slides: (1) Interactive Milestone & Trade-off Timeline (click any of 5 delivery phases — Discovery, Architecture RFC, Beta Rollout, Migration Cutover, General Availability — to inspect the exact engineering/product trade-off made), (2) Clickable System & UX Architecture Diagram drawn in SVG (click client/edge/queue/storage nodes to reveal latency wins), and (3) Interactive Cohort Impact Explorer toggling Pre-Launch Baseline vs Post-Launch Cohort metrics with live SVG bar & funnel transitions.

- Audience: Staff engineers, senior product managers, design leads, and engineering managers preparing quarterly impact reviews or promotion packets.
- Goal: Present project ownership, hard trade-offs, and verified post-launch metrics with crisp Swiss clarity that stands out in leadership reviews.
- Tone: Analytical, candid, outcome-driven — zero vanity fluff, honest about trade-offs and lessons learned.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts.
  - Import @fontsource/space-grotesk (500, 600, 700), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (400, 500) in src/main.tsx.
  - Keep all 11 slide payloads, presenter notes, KPI targets vs actuals, 5 milestone trade-offs, architecture diagram node details, cohort comparison datasets, user quotes, and roadmap phases cleanly in src/content.ts.

## Variables
- [PROJECT_NAME] — Launched project title (default: "Checkout Engine v3"). Fictional product initiative name
- [ORG_NAME] — Product team / company (default: "Cinder Commerce · Core Payments"). Fictional team and company name
- [PRESENTER_NAME] — Presenter & role (default: "Jordan Patel · Staff Product Engineer"). Fictional presenter name and role
- [HEADLINE_WIN] — Headline impact summary (default: "+18.4% checkout conversion & -64% p99 latency in 14 weeks."). One-sentence headline metric win
- [CONTACT_HANDLE] — Internal doc / contact (default: "j.patel@cinder.example"). Fictional presenter email
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/project-post-launch-case-study-deck in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

## Design
### Colors
- Swiss Alabaster Canvas `#F7F6F2` — Primary crisp 16:9 slide surface
- Graphite Ink `#14171C` — Primary headlines, cover dark chapter & structural rules
- Electric Indigo `#2B4EFF` — Primary interactive selection, progress bar & architecture highlight
- Outcome Emerald `#15805B` — Beat-target KPI deltas & post-launch improvement bars
- Trade-Off Amber `#D17A22` — Scope cut, risk callout & honest lesson markers
- Stone Panel `#ECEAE3` — Recessed KPI tiles, code/spec boxes & speaker notes bar

### Typography
- Slide titles, giant KPI figures & section numbers: Space Grotesk (OFL), weights 500/600/700
- Crisp slide bullets, trade-off notes & customer quotes: Inter (OFL), weights 400/500/600
- Slide counters (01/11), latency ms, KPI deltas & RFC tags: JetBrains Mono (OFL), weights 400/500

### Layout & motion
- Spacing: Centered 16:9 presentation viewport stage with generous Swiss margins (48px-60px), strict 1px structural dividers, and zero text overflow on 1440x900 desktop or 390px mobile.
- Radius: Crisp 8px cards and 6px monospace badges.
- Motion: Fast, composed slide cross-fade transitions, interactive timeline selection indicator, and animated SVG metric bars; honors prefers-reduced-motion.
- Imagery: Zero stock photographs — visual authority comes from bespoke vector SVG engineering diagrams, conversion funnel & p99 latency charts, interactive milestone nodes, and bold Swiss KPI typography.

## Pages & Sections
### [PROJECT_NAME] — Post-Launch Impact Case Study (`index.html`)
1. **Slide Deck HUD, Grid Overview (G), Speaker Notes + Timer (N), Fullscreen (F) & Print PDF** — Minimal translucent top/bottom deck HUD (hidden in @media print): [PROJECT_NAME] tag, live counter (`01 / 11`), quick buttons for Grid Overview (`G`), Speaker Notes + Live Timer (`N`), Fullscreen (`F`), and `Print / Save PDF`, plus subtle Electric Indigo bottom progress bar and left/right keyboard/touch/click navigation.
   Layout: Fixed low-profile deck chrome framing the 16:9 presentation canvas cleanly.
   Motion: Smooth overlay fade for Grid & Notes drawers.
2. **Slides 01–04: Cover, Executive TL;DR, Baseline Problem & Target vs Actual KPI Scoreboard** — Slide 01 (Cover): Graphite Ink high-contrast cover featuring [PROJECT_NAME], [HEADLINE_WIN], [ORG_NAME], and [PRESENTER_NAME]. Slide 02 (Executive TL;DR): 3 crisp pillar cards (What We Shipped, Business Impact, Engineering Leverage) with oversized Space Grotesk callouts. Slide 03 (Baseline Problem & Goals): Split SVG funnel diagram diagnosing the 31% mobile drop-off bottleneck and 920ms p99 API stall alongside 4 explicit success criteria. Slide 04 (Target vs Actual KPI Scoreboard): Crisp 5-row Target vs Actual ledger showing Beat-Target Emerald pills (+18.4% vs +10% target conversion, 330ms vs 450ms p99, 0 P0 incidents, 99.98% reliability, -42% support tickets).
   Layout: Clean 16:9 Swiss grid frames with restrained text density.
   Motion: Crisp slide transition.
3. **Slides 05–07: Interactive Milestone & Trade-Off Timeline, Clickable Architecture Diagram & Live Cohort Explorer** — Slide 05 (Interactive Milestone & Trade-Off Timeline): Click across 5 horizontal delivery milestones (Week 1 Discovery → Week 3 RFC → Week 7 5% Canary → Week 11 Dual-Write Cutover → Week 14 GA) to inspect the exact product/engineering trade-off, owner decision, and risk mitigated. Slide 06 (Clickable Technical & UX Architecture Deep Dive): Custom SVG system topology (Optimistic Client UI → Edge Validation Worker → Idempotent Payment Queue → Sharded Ledger DB) where clicking any node highlights its data path and reveals latency saved. Slide 07 (Interactive Cohort Impact Explorer): Live toggle between Pre-Launch Baseline, Mobile Web Cohort, and Returning Buyers updating animated SVG bar charts for Conversion, Checkout Time (sec), and Error Rate (%).
   Layout: 16:9 two-column interactive workbenches readable at both 1440x900 and 390px mobile.
   Motion: Animated SVG chart transitions and node highlight rings.
4. **Slides 08–11: User Feedback Highlights, Honest Lessons Learned, Next-Phase Roadmap & Q&A Closing** — Slide 08 (User & Merchant Feedback Matrix): 4 concise verified customer & support-team signal cards paired with a sentiment lift badge (+29 NPS points). Slide 09 (Honest Lessons Learned): Balanced 2-column 'What Worked Well' (Emerald) vs 'What We Would Do Differently' (Trade-Off Amber) demonstrating staff-level self-awareness. Slide 10 (Next-Phase Roadmap): 3-horizon horizontal execution map (Immediate Hardening → Multi-Currency Instant Payouts → Self-Serve Merchant SDK). Slide 11 (Q&A & Appendix Links): Clean Graphite Ink closing slide recapping [HEADLINE_WIN], [PRESENTER_NAME], and tap-to-copy [CONTACT_HANDLE].
   Layout: 16:9 Swiss editorial closing sequence; @media print renders all 11 slides cleanly one-per-page in landscape.
   Motion: Copy-contact feedback.

## Assets
- icon: lucide-react (ISC) for arrows, layout-grid, sticky-note, timer, maximize, printer, git-branch, layers, and check-circle icons.
- font: Self-hosted via @fontsource/space-grotesk, @fontsource/inter, and @fontsource/jetbrains-mono (all OFL-1.1).

## Don'ts
- Do not reference real tech companies, real internal launch metrics, or real employees.
- Do not create text walls inside any 16:9 slide — keep bullets concise, scannable, and anchored by numbers or diagrams.
- Do not render 'Template by VibeFather' or any VibeFather watermark anywhere in the deck or PDF.
- Do not use bare directory links like href='./' — every internal link must be '#slide-N' or './index.html'.
- Do not load external CDN fonts or external image URLs; no source maps in dist/.
- Do not display copyright years or specific calendar years on slides or footers (use relative week numbers like 'Weeks 1–14').

---
— Prompt by VibeFather · https://vibefather.ai/t/project-post-launch-case-study-deck · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
