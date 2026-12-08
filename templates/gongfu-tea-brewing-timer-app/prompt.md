# Gongfu Tea Brewing Timer App

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A serene zero-bezel warm ceramic and washi paper mobile PWA ([BRAND], default cultivar '[DEFAULT_TEA]', vessel '[DEFAULT_VESSEL]'). Combines a tactile circular steep timer with progressive multi-infusion scheduling, leaf-to-water ratio math, Web Audio bronze singing-bowl chime, and offline tasting notes.

- Audience: Loose-leaf tea drinkers, gongfu tea practitioners, mindful craft enthusiasts, and calm lifestyle app users.
- Goal: Create a quiet, unhurried, tactile mobile companion that handles multi-infusion gongfu steep timings effortlessly without ever cluttering the tea table.
- Tone: Kyoto/Taipei ceramic studio quietude — warm handmade washi paper, muted celadon glaze, unglazed clay terracotta accents, generous whitespace, and calm editorial typography.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/cormorant-garamond (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Always set base: './' and build.sourcemap: false in vite.config.ts so dist/index.html loads relative ./assets/... scripts and stylesheets (never absolute /assets/...).
  - Import @fontsource/cormorant-garamond (500, 600, 700), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (400, 500) in src/main.tsx (pure Latin fonts only — never CJK font bundles!).
  - Render a genuine zero-bezel mobile PWA layout (`max-w-[430px] min-h-screen mx-auto` on desktop resting over `#ECE8E0` warm stone, edge-to-edge on 390x844 mobile — NEVER render fake iPhone bezels, notches, Dynamic Islands, or OS status bars).
  - Synthesize a warm, realistic multi-partial Web Audio API bronze singing-bowl chime (`src/lib/bowlChime.ts`, unlocked cleanly on Start Steep click) alongside deterministic leaf-gram ratio calculations, `°C`/`°F` temperature toggle, progressive multi-infusion timing curves, and localStorage tasting journal.

## Variables
- [BRAND] — Tea brewing ritual app name (default: "GaiwanNote"). Invented calm tea-table utility brand
- [DEFAULT_TEA] — Default loaded tea cultivar (default: "Wuyi Rock Oolong"). Initial cultivar pre-selected on load
- [DEFAULT_VESSEL] — Default vessel subtitle (default: "120 ml Clay Gaiwan"). Displayed beneath active brew header
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/gongfu-tea-brewing-timer-app in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/gongfu-tea-brewing-timer-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/gongfu-tea-brewing-timer-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
