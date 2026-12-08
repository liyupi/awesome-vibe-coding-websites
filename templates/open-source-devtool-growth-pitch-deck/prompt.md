# Open Source DevTool Growth Pitch Deck

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A 10-slide 16:9 interactive Series A investor deck for [BRAND] (`[CLI_CMD]`, '[HERO_METRIC]'). Combines crisp light-mode Swiss-terminal clarity with three live interactive modules (Open-Core PLG Conversion Funnel Simulator, Clickable Open-Core vs Commercial Cloud Boundary, Developer Seat Expansion ARR Model) plus complete keyboard and Print-to-PDF ergonomics.

- Audience: Developer-tools venture partners, open-source seed/Series A investors, and engineering founders.
- Goal: Demonstrate bottom-up developer adoption turning predictably into high-NDR enterprise cloud expansion with live interactive PLG modeling.
- Tone: Engineering transparency — Swiss editorial clarity, monospace precision, zero corporate buzzwords.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build.sourcemap: false in vite.config.ts so dist/index.html always emits relative ./assets/... paths
  - Import @fontsource/space-grotesk (500, 600, 700), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx
  - Centralize all 10 slides, PLG funnel math, open-core vs cloud boundary layers, seat-expansion ARR defaults, and speaker notes inside src/content.ts keyed off [BRAND], [BRAND_SLUG], [CLI_CMD], [ROUND_LABEL], and [HERO_METRIC]
  - Include a dedicated @media print stylesheet in src/index.css hiding interactive UI bars/modals/notes and outputting all 10 slides at exact 16:9 landscape dimensions with break-after: page

## Variables
- [BRAND] — Open-core DevTool name (default: "ForgeKit"). Invented developer tooling brand
- [BRAND_SLUG] — Lowercase CLI/domain handle (default: "forgekit"). Used in email and install command
- [CLI_CMD] — Signature CLI command snippet (default: "forgekit dev --cache"). Shown on cover terminal box
- [ROUND_LABEL] — Funding stage eyebrow (default: "Series A · Open-Core Developer Platform"). Confidential deck badge
- [HERO_METRIC] — Headline adoption & NDR claim (default: "34k Stars · 152% Net Dollar Retention"). Anchor proof on cover slide
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/open-source-devtool-growth-pitch-deck in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/open-source-devtool-growth-pitch-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/open-source-devtool-growth-pitch-deck · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
