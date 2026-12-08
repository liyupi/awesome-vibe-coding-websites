# Changelog Release Card PNG Studio

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A pure client-side offline 2x PNG and vector SVG SaaS changelog & release-note announcement card studio ([BRAND], sample '[SAMPLE_PRODUCT]', '[SAMPLE_VERSION]', '[SAMPLE_METRIC]'). Lets founders curate tagged `NEW`/`IMPROVED`/`FIXED` bullet items, toggle 5 architectural graphic themes and 3 social aspect ratios, and export pixel-faithful 2x PNG + standalone `.svg` graphics offline.

- Audience: Indie SaaS founders, DevRel teams, open-source maintainers, and product marketers publishing weekly changelog drops.
- Goal: Transform plain git release notes into agency-grade social launch cards in under 30 seconds with guaranteed crisp offline 2x PNG and SVG downloads.
- Tone: Swiss graphic editorial studio — clean proofing backdrop, punchy release typography, color-coded semantic badges, and zero bloated design chrome.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/inter (OFL-1.1), @fontsource/fraunces (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Always set base: './' and build.sourcemap: false in vite.config.ts so dist/index.html loads relative ./assets/... scripts and stylesheets (never absolute /assets/...).
  - Import @fontsource/inter (400, 500, 600, 700), @fontsource/fraunces (500, 600, 700), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx.
  - Build a shared deterministic SVG generator (`src/lib/changelogRenderer.ts`) with smart multi-line text wrapping so the live preview, standalone `.svg` download, and offscreen 2x HTML5 Canvas `.png` export (`2400×1350`, `2160×2160`, `2160×2700`) match pixel-for-pixel with zero text overflow.
  - Persist saved changelog cards in localStorage and provide real 1-click Copy Markdown Changelog.

## Variables
- [BRAND] — Changelog card studio name (default: "ShipCard"). Invented visual-asset release studio
- [BRAND_SLUG] — Lowercase domain handle (default: "shipcard"). Used in exported PNG/SVG filename
- [SAMPLE_PRODUCT] — Sample SaaS product on card (default: "Meridian Edge API"). Editable product name
- [SAMPLE_VERSION] — Sample release version tag (default: "Release v2.8 · Weekly Dispatch"). Editable version badge without years
- [SAMPLE_METRIC] — Sample hero performance metric (default: "-62% P99 Query Latency"). Editable metric callout box
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/changelog-release-card-png-studio in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/changelog-release-card-png-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/changelog-release-card-png-studio · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
