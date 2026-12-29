# Browser URL Search Typing Intro FX

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A pure studio-stage 60fps frosted daylight browser search-bar typing opener motion studio where a minimalist optical-glass search pill zooms center stage, types an editable query character by character with realistic Web Audio keystroke foley, glides a pointer to click Search with a tactile ripple, and bursts smoothly into a docked URL bar above a clean product hero result banner — complete with Transparent/Solid backdrop switching, watermark-free 60fps WebM and 2x PNG local export, and Web / HyperFrames / Remotion code snippets.

- Audience: SaaS founders, indie product makers, growth marketers, and design engineers crafting crisp startup launch trailers and social demo openers.
- Goal: Render a calm, effortless, high-DPI 60fps browser-search typing intro occupying 85%+ of the viewport with live text and color customization, frame-accurate scrubbing, genuine transparent WebM/PNG export, and zero external requests.
- Tone: Airy frosted-daylight calm workspace minimalism: luminous optical glass surfaces, restrained cobalt accents, refined typographic hierarchy, and tactile micro-mechanical polish.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/plus-jakarta-sans (OFL), @fontsource/inter (OFL), @fontsource/jetbrains-mono (OFL)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure base: './' and build.sourcemap: false in vite.config.ts so relative paths resolve cleanly and zero source maps ship.
  - Import @fontsource/plus-jakarta-sans (weights 500, 600, 700), @fontsource/inter (weights 400, 500, 600), and @fontsource/jetbrains-mono (weights 500, 600) locally in src/main.tsx and await document.fonts.ready before initial canvas rendering.
  - Centralize default brand, query, domain, hero headline, subtitle, accent presets, aspect ratios, and backdrop modes in a single src/content.ts file.
  - Build a deterministic HTML5 Canvas 2D renderer in src/engine/renderSearchIntroFx.ts exposing renderAt(ctx, width, height, tSeconds, config) so live 60fps playback, timeline scrubbing, 2x PNG snapshots, and 60fps WebM MediaRecorder export share the exact same frame output.
  - Synthesize soft low-profile mechanical keystroke clicks, a crisp cursor click detent, and an airy two-note daylight reveal chime in src/engine/sound.ts via Web Audio API unlocked strictly after user interaction.
  - Build live parameter-synced code snippet generators for Web (Canvas/JS), HyperFrames, and Remotion (TSX) in src/engine/codeExport.ts.

## Variables
- [BRAND] — Product or studio name (default: "ClarityDesk"). Fictional product name shown beside the procedural geometric mark inside the revealed hero result card.
- [SEARCH_QUERY] — Typed search query (default: "calm modular workspace app"). Query string typed character by character inside the glass search pill.
- [DOMAIN] — Target domain URL (default: "claritydesk.app"). Clean domain shown in the autocomplete suggestion chip and docked URL bar after clicking Search.
- [HERO_HEADLINE] — Revealed hero headline (default: "Focus flows where clutter ends."). Concise display headline revealed inside the unfolding hero result banner.
- [HERO_SUBLINE] — Revealed hero subtitle (default: "Modular notes, focus timers & live team canvas — built for quiet momentum."). One crisp supporting sentence displayed beneath the hero headline.
- [ACCENT_COLOR] — Primary accent hex (default: "#2563EB"). Accent hue used for the Search action button, typing caret, click ripple, and verified result badge.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/browser-url-search-typing-intro-fx in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/browser-url-search-typing-intro-fx?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/browser-url-search-typing-intro-fx · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
