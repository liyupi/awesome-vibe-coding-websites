# Code Diff Ship Feature Reel FX

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A pure zero-chrome minimalist obsidian studio-stage 60fps deterministic developer changelog and launch reel motion effect for [BRAND] showcasing '[FEATURE_TITLE]' (diff file '[FILE_PATH]', magnetic CTA '[CTA_LABEL]', primary ship accent [ACCENT_COLOR]) powered by an exported renderAt(ctx, width, height, tSeconds, config) Canvas 2D engine and window.__VF_RENDER_AT__(t). Streams crisp syntax-highlighted red-removal / green-addition code diff lines with exact live +N / -M counts, glides a sleek pointer cursor onto the magnetic '[CTA_LABEL]' button, fires a glowing emerald radial sweep, and cleanly reveals a live shipped feature preview card with mathematically consistent telemetry sparkline, latency delta, and merged diff lineage pill. Automatically defaults to 9:16 on portrait mobile and 16:9 on landscape desktop, and folds live editable diff snippet, title, color presets, watermark-free 60fps WebM & 2x PNG export, and Web / HyperFrames / Remotion code inside one bottom-right data-vf-stage-chrome pill and collapsible Studio drawer.

- Audience: Developer-tool founders, AI engineering teams, open-source maintainers, product marketers, and technical video creators producing crisp 60fps changelog and launch announcement clips.
- Goal: Deliver a deterministic 60fps Canvas 2D code-diff-to-feature-ship motion studio where both the fully streamed syntax-highlighted diff peak frame (t = 2.35s) and the settled live shipped feature preview card (t = 3.45s–7.35s) are razor-sharp with zero sliced headlines, exact arithmetic consistency (+N/-M counts, latency reduction %, regional node average), automatic portrait 9:16 mobile framing with readable CSS-pixel font floors, optical vertical centering on desktop, local WebM/2x PNG export, and zero external network requests.
- Tone: Minimal dark futuristic developer craft: pitch-obsidian precision, razor-crisp monospace syntax legibility, subtle surgical diff washes, magnetic spring micro-detents, and luminous emerald ship radiance.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource-variable/space-grotesk (OFL-1.1), @fontsource-variable/jetbrains-mono (OFL-1.1), @fontsource-variable/inter (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build: { sourcemap: false, target: 'es2020' }.
  - Import @fontsource-variable/space-grotesk, @fontsource-variable/jetbrains-mono, and @fontsource-variable/inter in src/main.tsx and await document.fonts.ready before initial canvas painting so code tokens, gutter indices, and preview titles measure accurately.
  - Centralize all default variables ([BRAND], [FEATURE_TITLE], [FILE_PATH], [CTA_LABEL], [ACCENT_COLOR]), the default editable unified diff snippet (clean TypeScript edge stream cache diff with 3 context lines, 3 '-' removal lines, and 6 '+' addition lines so the computed diff badge reads '+6  -3' accurately), 4 futuristic dark ship palettes (Emerald Ship #10B981, Electric Cyan #22D3EE, Violet Deploy #A78BFA, Amber Release #F59E0B), stage backdrop modes ('obsidian', 'pitch', 'transparent'), and aspect ratios ('16:9', '9:16') in src/content.ts.
  - Initialize aspectRatio automatically to '9:16' when the viewport is portrait (`window.matchMedia('(orientation: portrait)').matches`) and '16:9' on landscape desktop, updating responsively on orientation change until the user manually selects an aspect toggle.
  - Build the deterministic 60fps HTML5 Canvas 2D motion renderer in src/engine/renderCodeShipFx.ts exporting renderAt(ctx, width, height, tSeconds, config) and DURATION_SECONDS = 8.0 with ZERO Math.random() calls and ZERO WebGL dependencies, and mount window.__VF_RENDER_AT__ = (t: number) => void on startup.
  - Implement a lightweight deterministic TypeScript syntax tokenizer inside src/engine/renderCodeShipFx.ts coloring keywords, types, strings, numbers, function names, and comments cleanly while parsing user-edited diff lines dynamically so '+' additions render with emerald gutter wash, '-' removals render with rose gutter wash and subtle strikethrough, and the '+N  -M' badge ALWAYS matches the exact parsed line counts of the current snippet.
  - Pass display CSS scale into renderAt() and enforce crisp CSS-pixel minimum font size floors on narrow 390px 9:16 mobile (>= 11px CSS equivalent for code diff lines with clean right-ellipsis truncation if a line is long, >= 10.5px for file paths and diff badges, >= 11px for preview telemetry labels) so every single character stays legible on mobile with zero overflow or clipping.
  - Guarantee strict mathematical consistency in the Shipped Feature Preview Card: derive the latency improvement percentage directly from `(beforeMs - afterMs) / beforeMs * 100` (e.g. `148ms -> 14ms · -90.5%`), ensure the three regional node latency pills (`US-EAST 12ms`, `EU-WEST 16ms`, `AP-EAST 14ms`) average strictly to `14ms`, and mirror the exact parsed `+N -M` count and `[FILE_PATH]` inside the card's bottom merged-diff lineage bar.
  - Build live parameter-synced code generators for Web (standalone HTML5 Canvas script using local/system font fallbacks with ZERO CDN URLs), HyperFrames (deterministic 8.0s loop), and Remotion (60fps TSX composition using useCurrentFrame) in src/engine/codeExport.ts.

## Variables
- [BRAND] — Fictional developer platform or product name (default: "KESTREL CLOUD"). Invented developer tool or cloud runtime name shown cleanly in the shipped feature card kicker (never a real IDE or cloud brand).
- [FEATURE_TITLE] — Shipped feature card headline (default: "Edge Stream Cache"). Concise 2-4 word feature name revealed inside the live preview card after the Merge & Ship sweep.
- [FILE_PATH] — Code editor diff file path (default: "src/edge/streamCache.ts"). Fictional source module path displayed in the minimal editor window header and merged-diff lineage pill.
- [CTA_LABEL] — Magnetic action button text (default: "Merge & Ship"). Short 2-3 word action label inside the glowing magnetic editor footer button pressed before the emerald sweep.
- [ACCENT_COLOR] — Primary emerald ship & radial sweep hex (default: "#10B981"). Luminous ship accent powering '+' diff highlights, the magnetic CTA aura, the radial sweep ring, and the live feature sparkline.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/code-diff-ship-feature-reel-fx in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/motion/code-diff-ship-feature-reel-fx?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/code-diff-ship-feature-reel-fx · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
