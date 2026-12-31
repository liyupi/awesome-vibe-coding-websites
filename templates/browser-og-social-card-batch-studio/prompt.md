# Browser Open Graph Card Batch Studio

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A zero-backend, client-side Open Graph and multi-platform social cover card batch studio ([BRAND]) featuring 8 deterministic Canvas 2D editorial and technical layout engines, simultaneous 1200x630 / 1600x900 / 1080x1080 live preview, CSV/list batch contact-sheet rendering with 2x retina PNG and local ZIP export, plus live HTML metadata snippet generation and link unfurl simulation.

- Audience: Developers, SaaS launch teams, technical writers, newsletter editors, podcast producers, and indie creators shipping blog posts, changelogs, and release announcements.
- Goal: Let visitors customize social cover cards live, compare all three core aspect ratios side by side, batch-render dozens of headlines from CSV in seconds, and export crisp 2x PNG images plus copy-ready meta tags completely offline in the browser.
- Tone: Precision dark editorial glass studio: crisp Swiss typographic hierarchy, tactile hardware-like studio controls, luminous warm amber and electric cobalt highlights, zero marketing fluff.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/instrument-serif (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts so all bundled assets and self-hosted fonts resolve via relative paths without source maps.
  - Import @fontsource/instrument-serif/400.css, @fontsource/instrument-serif/400-italic.css, @fontsource/plus-jakarta-sans/400.css, 500.css, 600.css, 700.css, 800.css, and @fontsource/jetbrains-mono/400.css, 500.css, 600.css, 700.css directly inside src/main.tsx.
  - Configure tailwind.config.js fontFamily tokens: serif -> 'Instrument Serif', sans -> 'Plus Jakarta Sans', mono -> 'JetBrains Mono'.
  - Centralize all brand copy, default card state, 4 quick sample scenarios, 6 studio color palettes, 8 layout preset descriptors, and 6 default CSV batch rows inside a single src/content.ts file so changing variables cleanly rebrands the entire studio.
  - Implement a pure deterministic HTML5 Canvas 2D renderer in src/canvas/renderCard.ts supporting exact logical dimensions (1200x630, 1600x900, 1080x1080) with configurable scale (1x for thumbnails, 2x for 2400x1260 / 3200x1800 / 2160x2160 retina PNG downloads), awaiting document.fonts.ready before painting.
  - Implement a zero-dependency pure TypeScript uncompressed ZIP archive writer (CRC-32 + standard local/central directory headers) in src/utils/zip.ts so batch 2x PNG export downloads a single crisp .zip archive offline with zero external libraries or server calls, alongside individual per-card PNG download buttons.
  - Implement a subtle optional Web Audio API tactile tick synthesizer in src/utils/sound.ts that stays silent until first user gesture and respects a visible top-bar Mute/Unmute toggle.
  - Persist current card edits, selected theme, and CSV batch text to localStorage with a clean Reset Studio action.

## Variables
- [BRAND] — Studio product name (default: "MetaFrame OG"). Fictional name of the browser Open Graph card studio shown in the top bar and footer.
- [DOMAIN] — Default domain shown on cards and meta tags (default: "metaframe.studio"). Fictional domain printed in card footers and generated HTML metadata URLs.
- [DEFAULT_EYEBROW] — Default card kicker / eyebrow label (default: "ARCHITECTURE RELEASE"). Short uppercase category or release label displayed above the main headline.
- [DEFAULT_HEADLINE] — Default featured card headline (default: "Ship Zero-Latency Edge Workers Without Cold Starts"). Compelling 6–10 word headline shown on the initial studio cards.
- [DEFAULT_AUTHOR] — Default author or host name on cards (default: "Nadia Okafor"). Fictional creator or author name paired with a handle derived from it.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/browser-open-graph-card-batch-studio in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/browser-og-social-card-batch-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/browser-og-social-card-batch-studio · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
