# Video Thumbnail Banner Studio

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A high-velocity visual asset studio for [BRAND], helping creators and indie founders craft crisp 16:9 video thumbnails (1280x720), 1:1 podcast covers (1200x1200), and Open Graph share banners (1200x630) completely offline in the browser. Opens immediately above the fold at 1440x900 into a sharp split-screen studio: (1) Sticky 56px Top Creator Bar with play-frame geometric emblem + [BRAND], Format Switcher pills (16:9 Thumbnail / 1:1 Podcast Cover / 1200x630 OG Banner), Safe-Zone Grid toggle (shows bottom-right duration pill zone and title crop guides on preview without baking into export), 'Export Crisp PNG' CTA (renders the exact high-DPI artwork via non-tainting HTML5 Canvas 2D with bundled fonts & downloads immediately), and 'Presets (N)' localStorage drawer toggle; (2) Left Live Art-Direction Rail (410px desktop, Edit/Preview tabs on 390px mobile) offering 6 High-CTR Visual Style Presets (Split Metric Versus / Editorial Bold Type / Terminal Code Reveal / Neon Gradient / Documentary Band / Studio Minimal), 6 curated color themes, editable Eyebrow Badge ([DEFAULT_BADGE]), Main Punchline Headline ([DEFAULT_HEADLINE]), Highlight Accent Word, Comparison Metric Pills (e.g. '420ms -> 38ms' or '$0 -> $18K MRR'), Speaker/Channel Tag ([CHANNEL_NAME]), optional Local Photo Upload dropzone (reads local image via FileReader, lets user toggle circular/framed cutout or background blend cleanly on canvas — and defaults to crisp code-drawn geometric/UI visual anchor so it looks stunning on load without upload); (3) Right Live Artboard Preview Stage showing the exact scaled artwork + mini 'Feed Context Preview' toggle (preview how your thumbnail looks at feed card size next to dark/light UI chrome); (4) Slide-Over Saved Presets Drawer pre-seeded with 4 distinct starter designs persisted in localStorage.

- Audience: Video creators, technical educators, podcast hosts, developer advocates, and indie hackers needing consistent high-CTR thumbnails and OG cards without heavy design tools.
- Goal: Deliver an instant, tactile thumbnail and social banner generator whose live canvas preview and exported high-DPI PNG match pixel-for-pixel completely offline.
- Tone: Punchy, high-CTR, studio-sharp, creator-first — built for speed and unmistakable visual clarity at thumbnail scale.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/bricolage-grotesque (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts.
  - Import @fontsource/bricolage-grotesque (600, 700, 800), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (500, 700) in src/main.tsx.
  - Implement src/lib/renderBannerCanvas.ts drawing all 6 visual styles across 1280x720, 1200x1200, and 1200x630 directly onto HTML5 Canvas 2D (using bundled fonts via document.fonts.ready and optional FileReader local image) so preview and downloaded PNG are 100% identical and never taint.
  - Centralize the 6 style configs, 6 color themes, and 4 starter presets in src/content.ts; persist saved banners in localStorage.

## Variables
- [BRAND] — Thumbnail studio name (default: "Framehook"). Fictional creator thumbnail studio name
- [CHANNEL_NAME] — Default creator or show label (default: "SYSTEMS WEEKLY"). Fictional channel or podcast name
- [DEFAULT_BADGE] — Default thumbnail kicker badge (default: "DEEP DIVE · BENCHMARK"). Short uppercase attention badge
- [DEFAULT_HEADLINE] — Default high-CTR headline (default: "Why One SQLite File Beat Our Cluster"). 4-7 word high-CTR video headline
- [DEFAULT_METRIC] — Default comparison pill metric (default: "420ms -> 19ms"). Punchy before/after or delta metric pill
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/video-thumbnail-banner-studio in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/video-thumbnail-banner-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/video-thumbnail-banner-studio · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
