# Annual Recap Story Card Studio

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A bold, offline-first annual recap poster and story-card studio named [BRAND], pre-populated with a 5-card season-in-review deck for [SUBJECT_NAME] ([SUBJECT_HANDLE]) highlighting '[HERO_NUMBER] [HERO_UNIT]'. Lets users customize every stat, switch between 9:16 Story and 1:1 Square formats, toggle 6 vivid designer palettes, and export genuine 2x PNG artwork locally via HTML5 Canvas.

- Audience: Creators, developers, founders, fitness trackers, and SaaS marketing teams generating viral shareable year-in-review graphics.
- Goal: Produce vibrant, publication-grade 1080x1920 (9:16) or 1080x1080 (1:1) recap cards in seconds completely offline without account walls.
- Tone: High-energy celebratory editorial — striking color contrast, crisp monumental numerals, zero corporate blandness.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/bricolage-grotesque (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build.sourcemap: false in vite.config.ts so dist/index.html always emits relative ./assets/... paths
  - Import @fontsource/bricolage-grotesque (500, 600, 700, 800), @fontsource/inter (400, 500, 600, 700), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx so HTML5 Canvas rendering stays 100% local and untainted
  - Build a dedicated pure HTML5 2D Canvas renderer in src/canvasExporter.ts that accurately renders all 5 card templates (Headline Stat, Top 3 Ranked Bars, Rhythm Spark Chart, Streak Seal, Archetype Persona) across all 6 visual styles at 1080x1920 (9:16) or 1080x1080 (1:1) and triggers real .png downloads via canvas.toBlob()
  - Centralize the 5 pre-populated recap cards, 6 visual theme presets, and archetype presets in src/content.ts keyed off [BRAND], [SUBJECT_NAME], [SUBJECT_HANDLE], [HERO_NUMBER], and [HERO_UNIT], with localStorage draft persistence

## Variables
- [BRAND] — Recap studio name (default: "RecapPress"). Invented recap card creator name
- [SUBJECT_NAME] — Creator or team name (default: "Leo Navarro"). Shown on recap cards
- [SUBJECT_HANDLE] — Creator handle (default: "@leoships"). Shown in card footer
- [HERO_NUMBER] — Card 1 monumental metric (default: "428"). Headline recap count
- [HERO_UNIT] — Card 1 metric label (default: "Design Commits Merged"). Subtitle under hero stat
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/annual-recap-story-card-studio in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/annual-recap-story-card-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/annual-recap-story-card-studio · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
