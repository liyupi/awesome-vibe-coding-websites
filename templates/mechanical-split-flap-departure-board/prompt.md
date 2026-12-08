# Mechanical Split Flap Departure Board

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A tactile vintage 3D mechanical split-flap departure and message board ([BRAND], initial preset '[DEFAULT_STATION]', housing finish '[DEFAULT_FRAME]'). Features realistic cascading 3D hinged character drum animations, procedural Web Audio mechanical flap clatter, 6 curated animated board themes, custom 6×22 board composer with color flaps, localStorage saved boards, and Fullscreen Kiosk mode.

- Audience: Industrial design lovers, studios, cafes, creative technologists, and frontend enthusiasts looking for an iconic kinetic typography display.
- Goal: Create an immediately hypnotic mechanical flip-board that makes visitors grin the moment they click a preset and hear/watch 132 hinged tiles cascade into place.
- Tone: Midcentury European railway terminal hardware — milled dark aluminum bezel, precision split hinge gap, warm ivory condensed transit typography, and crisp anodized toggle switches.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/oswald (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Always set base: './' and build.sourcemap: false in vite.config.ts so dist/index.html loads relative ./assets/... scripts and stylesheets (never absolute /assets/...).
  - Import @fontsource/oswald (500, 600, 700), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx so split-flap tiles render authentic tall condensed European transit lettering.
  - Build a true 3D CSS perspective split-flap tile component (`src/components/SplitFlapTile.tsx`) splitting each cell into stationary top half (next char), stationary bottom half (current char), and animated hinged folding flaps with center mechanical seam & shadow gradient, stepping sequentially across a realistic drum sequence (` ABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789:-/.!?#` + solid color tiles) with natural left-to-right wave stagger.
  - Synthesize authentic soft mechanical plastic-flap clack sounds via Web Audio API filtered noise bursts (`src/lib/flapAudio.ts`) throttled cleanly so 132 flipping tiles produce a rich realistic railway-station wave without clipping; unlock cleanly on user click.

## Variables
- [BRAND] — Split-flap hardware board name (default: "FlapGrid"). Invented kinetic display hardware brand
- [DEFAULT_STATION] — Default active board preset title (default: "GRAND CENTRAL EXPRESS"). Starter board loaded on first paint
- [DEFAULT_FRAME] — Initial aluminum frame finish (default: "Matte Anodized Obsidian"). Default enclosure aesthetic option
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/mechanical-split-flap-departure-board in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/mechanical-split-flap-departure-board?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/mechanical-split-flap-departure-board · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
