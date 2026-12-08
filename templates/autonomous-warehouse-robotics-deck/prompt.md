# Autonomous Warehouse Robotics Deck

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A 10-slide 16:9 interactive Series B investor pitch deck for [BRAND], an industrial autonomous mobile robotics (AMR) fleet company shipping the [BOT_MODEL]. Combines crisp telemetry visual hierarchy with three genuinely interactive slides (Live Warehouse Pathfinding Simulator, Clickable Sensor Safety Stack, and Live RaaS Payback Calculator) plus complete keyboard, speaker notes, overview grid, fullscreen, and Print-to-PDF presentation ergonomics.

- Audience: Deep-tech venture partners, industrial growth equity investors, and global supply-chain enterprise executives evaluating robotics unit economics and fleet safety.
- Goal: Present a high-conviction investment narrative where partners can immediately stress-test fleet routing density, inspect hardware safety redundancy, and model warehouse payback months live during the pitch.
- Tone: Precision industrial engineering — disciplined, data-dense without clutter, authoritative, and unmistakable.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build.sourcemap: false in vite.config.ts so dist/index.html always emits relative ./assets/... paths
  - Import @fontsource/space-grotesk (500, 600, 700), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx with zero external font links
  - Centralize all slide copy, telemetry datasets, RaaS formula defaults, and speaker notes in src/content.ts keyed off [BRAND], [BRAND_SLUG], [BOT_MODEL], [ROUND_LABEL], and [HERO_METRIC]
  - Include a dedicated @media print stylesheet in src/index.css that hides all interactive chrome (top bar, bottom rail, modals, notes drawer) and renders every slide sequentially at exact 16:9 landscape page dimensions with break-after: page

## Variables
- [BRAND] — Robotics company name (default: "VektorLift"). Invented autonomous robotics brand name
- [BRAND_SLUG] — Lowercase slug for CLI/domain (default: "vektorlift"). Lowercase handle used in email/domain
- [BOT_MODEL] — Flagship robot chassis name (default: "VL-900 Omni-Drive AMR"). Primary hardware unit featured in deck
- [ROUND_LABEL] — Funding stage eyebrow label (default: "Series B · Autonomous Fulfillment"). Confidential deck badge
- [HERO_METRIC] — Headline performance claim (default: "3.8x Pick Velocity per Bay"). Anchor proof point on cover slide
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/autonomous-warehouse-robotics-deck in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/autonomous-warehouse-robotics-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/autonomous-warehouse-robotics-deck · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
