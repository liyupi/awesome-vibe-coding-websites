# Mobile Stories Tap Hold Progress Viewer

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build a standalone, zero-chrome Mobile Stories Tap Hold Progress Viewer UI component for [BRAND] centered on a deep solid dark studio canvas (#090A0D). The centerpiece is a luminous 9:16 vertical story card for [CHANNEL_NAME] with 4 buttery 60fps segmented top progress bars, left/right edge tap navigation, press-and-hold anywhere to freeze playback and smoothly fade overlay HUD chrome, 4 bespoke code-drawn tonal gradient and geometric SVG slides ([STORY_ONE_TITLE], [STORY_TWO_TITLE], [STORY_THREE_TITLE], and a closing chapter), plus a frosted bottom reaction bar launching physics-driven floating emoji bursts. Includes a compact floating Controls & Code pill strictly at fixed bottom-4 right-4 tagged with data-vf-stage-chrome.

- Audience: Interaction designers, creative frontend engineers, and mobile web teams building vertical story viewers, editorial onboarding reels, or rich media cards without third-party video dependencies.
- Goal: Deliver a museum-grade vertical mobile story viewer playing live on first paint over a pure dark studio stage, showcasing 60fps segmented progress tracks, effortless tap-skip and press-hold pause physics, buoyant reaction bursts, live timing controls, and one-click TSX export.
- Tone: Luminous editorial glass on deep obsidian — vibrant multi-stop tonal artwork suspended inside a whisper-thin dark glass vessel.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts so dist/ runs as clean static files from any subpath.
  - Import @fontsource/plus-jakarta-sans (500, 600, 700), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (400, 500) directly in src/main.tsx.
  - Centralize the 4 editorial story slides, tonal palettes, SVG artwork parameters, reaction options, and variable bindings ([BRAND], [CHANNEL_NAME], [STORY_ONE_TITLE], [STORY_TWO_TITLE], [STORY_THREE_TITLE]) in src/content.ts.
  - Implement the standalone reusable component in src/components/MobileStoriesViewer.tsx using a requestAnimationFrame delta clock for 60fps segmented progress bars, unified Pointer Events differentiating short left/right edge taps (< 170ms) from press-and-hold pauses (>= 170ms) with smooth HUD opacity fade, keyboard navigation (ArrowLeft, ArrowRight, Space, 1-4), and physics-driven floating reaction particle bursts.
  - Synthesize gentle soft ticks on slide change and warm harmonic pops on reaction bursts purely via Web Audio API in src/audio.ts (starts only after user gesture, toggleable in Controls).
  - Provide a clean copyable standalone MobileStoriesViewer.tsx source snippet in src/codeSnippet.ts for the bottom-right Code drawer.

## Variables
- [BRAND] — Fictional studio brand label (default: "Solstice Frame"). Displayed in the HTML <title> and inside the Code drawer header comment.
- [CHANNEL_NAME] — Story publisher handle displayed in card header (default: "Solstice Journal"). Compact creator or editorial channel name next to the geometric emblem.
- [STORY_ONE_TITLE] — First editorial story slide headline (default: "Twilight Canopy"). 2-3 word title anchoring the opening story slide.
- [STORY_TWO_TITLE] — Second editorial story slide headline (default: "Glass Prism Study"). 2-3 word title anchoring the second story slide.
- [STORY_THREE_TITLE] — Third editorial story slide headline (default: "Crimson Meridian"). 2-3 word title anchoring the third story slide.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/mobile-stories-tap-hold-progress-viewer in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/components/mobile-stories-tap-hold-progress-viewer?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/mobile-stories-tap-hold-progress-viewer · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
