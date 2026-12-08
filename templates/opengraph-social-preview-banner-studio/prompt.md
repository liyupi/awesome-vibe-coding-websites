# OpenGraph Social Preview Banner Studio

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
An offline 2x PNG/SVG 1200x630 OpenGraph social preview banner studio for [BRAND] preloaded with '[DEFAULT_TITLE]' ('[DEFAULT_EYEBROW]', '[DEFAULT_HANDLE]'). Renders crisp vector cards, previews real X/Slack/LinkedIn/iMessage link unfurls, and downloads production-ready PNG & SVG files locally.

- Audience: Indie SaaS founders, open-source maintainers, developer-relations writers, Substack/blog authors, and product marketers launching features.
- Goal: Let anyone craft agency-grade 1200x630 OpenGraph preview cards in under 30 seconds, inspect exactly how they crop across social platforms, and export crisp 2x PNG + meta tags offline.
- Tone: Daylight Swiss creative precision — clean studio drafting table, crisp visual hierarchy, instant WYSIWYG responsiveness.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/instrument-serif (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Always set base: './' and build.sourcemap: false in vite.config.ts so dist/index.html loads relative ./assets/... scripts and stylesheets (never absolute /assets/...).
  - Import @fontsource/space-grotesk (500, 600, 700), @fontsource/instrument-serif (400), @fontsource/inter (400, 500, 600, 700), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx.
  - Render the master 1200x630 banner through a deterministic pure-Canvas + pure-SVG dual renderer so exported 2x PNG (2400x1260), 1x PNG (1200x630), and standalone SVG match the live studio canvas pixel-for-pixel offline.

## Variables
- [BRAND] — OpenGraph studio name (default: "CardForge OG"). Invented design tool name
- [DEFAULT_TITLE] — Default hero headline on starter card (default: "Shipping Sub-10ms SQLite Sync at the Edge"). Starter OpenGraph card headline
- [DEFAULT_EYEBROW] — Default eyebrow tag on starter card (default: "RELEASE v2.4 · ENGINEERING BLOG"). Starter card badge text
- [DEFAULT_HANDLE] — Default domain/author handle (default: "journal.cardforge.dev"). Footer domain shown on card and unfurls
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/opengraph-social-preview-banner-studio in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/opengraph-social-preview-banner-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/opengraph-social-preview-banner-studio · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
