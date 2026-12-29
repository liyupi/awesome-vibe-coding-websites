# Physics Card Deck Swipe Stack

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A pure zero-chrome standalone spring-physics draggable and throwable Card Deck Swipe Stack UI component centered on a warm alabaster (#F5F2EC) studio canvas, featuring bespoke geometric architectural SVG cards, real pointer velocity throw-off, dynamic tilt, directional Save/Skip ink stamps, continuous stacked depth scaling, keyboard controls, instant Undo and Shuffle, optional Web Audio paper-flick synthesis, and collapsible bottom-right Controls and Code drawers.

- Audience: Interaction designers, frontend engineers, and product builders crafting tactile card triage, curation decks, onboarding flows, or editorial discovery UIs.
- Goal: Deliver one immediately grabbable, museum-grade physical card stack centered cleanly on a warm alabaster studio stage with zero outer page chrome.
- Tone: Warm humanist editorial tactile craft: alabaster studio canvas (#F5F2EC), archival ivory card stock (#FFFDF9), crisp terracotta and forest-emerald ink stamps, responsive 60fps physical momentum.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: react (MIT), react-dom (MIT), motion (MIT), lucide-react (ISC), @fontsource/fraunces (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build.sourcemap: false in vite.config.ts so static assets work from any subpath with zero source maps.
  - Import @fontsource/fraunces (500, 600, 700), @fontsource/plus-jakarta-sans (400, 500, 600, 700), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx for self-hosted editorial display, UI sans, and tabular numeric counters with zero CDN links.
  - Use motion/react (from the MIT-licensed motion package) with shared MotionValue dragX/dragY transforms so dragging the top card continuously drives tilt rotation, directional Save/Skip stamp opacity/scale, and underlying stack depth interpolation at 60fps without React re-render jitter.
  - Centralize the 7 architectural folio cards, default labels, stamp text, and physics defaults in src/content.ts so changing template variables updates both the card deck and generated TSX code snippet cleanly.
  - Implement procedural Web Audio API cardstock flick, soft whoosh, spring snap-back, and undo swoosh synthesis in src/engine/cardAudio.ts with zero external audio files, unlocking strictly after user interaction and gated by the sound toggle.
  - Keep the outer bottom-right Controls and Code trigger bar and their collapsible drawers strictly marked with data-vf-stage-chrome so clean thumbnails and hover videos frame only the centered card stack.

## Variables
- [BRAND] — Editorial collection mark (default: "ATELIER FOLIO"). Short fictional curatorial imprint printed delicately inside the card metadata.
- [TOP_CARD_TITLE] — First card title (default: "Solstice Bathhouse"). Title of the top architectural sanctuary card visible immediately on load.
- [TOP_CARD_LOCATION] — First card location (default: "Fjord Coast, North"). Short fictional region or subtitle shown beneath the top card title.
- [SAVE_LABEL] — Right-swipe stamp label (default: "SAVE"). Short uppercase stamp shown when dragging or throwing a card right.
- [SKIP_LABEL] — Left-swipe stamp label (default: "SKIP"). Short uppercase stamp shown when dragging or throwing a card left.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/physics-card-deck-swipe-stack in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/components/physics-card-deck-swipe-stack?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/physics-card-deck-swipe-stack · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
