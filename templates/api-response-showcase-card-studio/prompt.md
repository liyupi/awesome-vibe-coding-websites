# API Response Showcase Card Studio

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A pure client-side offline 2x PNG and vector SVG HTTP request & JSON response showcase card studio ([BRAND], sample endpoint '[SAMPLE_ENDPOINT]', telemetry '[SAMPLE_LATENCY]'). Uses a deterministic JSON tokenizer & SVG renderer producing pixel-identical live proofing, `.svg` export, and 2x HTML5 Canvas `.png` downloads across 5 themes and 3 aspect ratios.

- Audience: API-first SaaS founders, developer advocates, SDK authors, and backend teams showcasing endpoints in landing pages, changelogs, and social posts.
- Goal: Produce ultra-legible, publication-grade 2x retina HTTP/JSON API showcase cards completely offline in 20 seconds.
- Tone: Swiss typography meets precision developer proofing bench — neutral daylight proofing table, sharp semantic JSON token colors, crisp HTTP method/status badges, and zero visual bloat.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Always set base: './' and build.sourcemap: false in vite.config.ts so dist/index.html loads relative ./assets/... scripts and stylesheets (never absolute /assets/...).
  - Import @fontsource/plus-jakarta-sans (500, 600, 700), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx.
  - Build a deterministic JSON syntax tokenizer & card SVG renderer (`src/lib/apiCardSvg.ts`) handling keys, strings, numbers, booleans, nulls, line numbers, HTTP method pills, status pills, optional split cURL Request + Response panes, and backdrop presets so live preview, `.svg` export, and 2x HTML5 Canvas `.png` export match 100% cleanly.
  - Include real JSON syntax validation + Format JSON button, 6 rich starter API presets, and localStorage Saved API Cards.

## Variables
- [BRAND] — API visual card studio name (default: "PayloadPlate"). Invented developer visual-asset studio brand
- [BRAND_SLUG] — Lowercase filename prefix (default: "payloadplate"). Used in exported .png and .svg filenames
- [SAMPLE_ENDPOINT] — Default HTTP endpoint bar (default: "POST https://api.solaris.dev/v1/tokens/mint"). Invented API endpoint displayed on frame 1
- [SAMPLE_LATENCY] — Default telemetry status badge (default: "42 ms · 200 OK"). Shown cleanly on response header bar
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/api-response-showcase-card-studio in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/api-response-showcase-card-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/api-response-showcase-card-studio · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
