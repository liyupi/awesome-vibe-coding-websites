# App Store Screenshot Mockup Studio

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A vibrant panoramic 5-slide mobile store screenshot designer for [BRAND] preloaded with a complete 5-slide launch campaign for '[SAMPLE_APP]' using '[DEFAULT_PALETTE]' ('[EXPORT_SPEC]'). Lets users edit every slide's copy, pose, mesh backdrop, and app screen (built-in procedural UI or uploaded PNG/JPG) and export crisp 2x HTML5 Canvas PNGs offline.

- Audience: Indie mobile app developers, product marketers, and design studios shipping iOS and Android store listings.
- Goal: Replace paid recurring screenshot SaaS tools with an instant, visually joyful panoramic studio that outputs crisp, agency-quality store screenshots at 2x resolution.
- Tone: Bright Swiss-meets-App-Launch design studio — energetic color craft, crisp typography, tactile control precision.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/bricolage-grotesque (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Always set base: './' and build.sourcemap: false in vite.config.ts so dist/index.html loads relative ./assets/... scripts and stylesheets (never absolute /assets/...).
  - Import @fontsource/bricolage-grotesque (600, 700, 800), @fontsource/plus-jakarta-sans (400, 500, 600, 700), and @fontsource/jetbrains-mono (400, 500) in src/main.tsx.
  - Build a true HTML5 Canvas 2x export renderer that draws the exact active slide (or full 5-slide panoramic showcase sheet) including gradient mesh, typography, floating pill callout, frameless glass phone silhouette, and either the user-uploaded screenshot or the selected procedural app UI screen.

## Variables
- [BRAND] — Studio tool name (default: "LaunchStrip"). Invented screenshot studio brand
- [BRAND_SLUG] — Export filename prefix (default: "launchstrip"). Prefix for exported PNG files
- [SAMPLE_APP] — Preloaded sample mobile app name (default: "Noma Wealth"). Fictional mobile app shown on initial load
- [DEFAULT_PALETTE] — Initial panoramic backdrop theme (default: "Electric Cobalt & Coral"). Default color scheme label
- [EXPORT_SPEC] — Canvas resolution spec label (default: "6.7" Display · 2x Crisp PNG"). Header resolution pill
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/app-store-screenshot-mockup-studio in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/app-store-screenshot-mockup-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/app-store-screenshot-mockup-studio · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
