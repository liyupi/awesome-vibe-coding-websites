# Scroll-Linked Text Opacity Highlighter

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A museum-grade, zero-chrome standalone Scroll-Linked Text Opacity Highlighter UI component for [BRAND] ([PASSAGE_LABEL]), centered on an obsidian stark-grid studio backdrop (#090A0D) where large display manifesto words illuminate continuously from 18% muted ink to 100% white with gradient accent emphasis, controlled via mouse wheel, click-to-seek words, an integrated tactile scrubber rail, and an auto-glide toggle.

- Audience: Frontend developers, design engineers, and dark SaaS product teams building scroll-driven narrative typography reveals with tactile polish.
- Goal: Present one unmistakable, zero-chrome scroll-linked typography reveal component initialized in a striking mid-reveal state (~56%) with interactive wheel scrubbing, draggable rail, live tuning controls, and drop-in copyable TSX source code.
- Tone: Precision dark editorial engineering — stark, calm, luminous, and rhythmically paced.

## Stack
- Framework: Vite 6 + React 19 + TypeScript
- Styling: Tailwind CSS 4
- Libraries: lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build: { sourcemap: false } so static subpath hosting works cleanly with zero source maps.
  - Import @fontsource/space-grotesk (500, 600, 700), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (400, 500) directly in src/main.tsx with zero external CDN links.
  - Implement smooth critically damped progress interpolation and optional auto-glide playback inside src/hooks/useScrollHighlight.ts using requestAnimationFrame while respecting prefers-reduced-motion.
  - Centralize the 3 original manifesto passages (with structured emphasis token spans), gradient presets, variable defaults, and copyable TSX snippet in src/content.ts.
  - Synthesize subtle optional Web Audio micro-ticks in src/utils/sound.ts as discrete word thresholds cross 0.85 illumination, initializing AudioContext strictly on first user gesture.
  - Attach the HTML attribute data-vf-stage-chrome to the outer fixed bottom-4 right-4 floating Controls/Code/Credit wrapper so automated thumbnail and video capture hides stage chrome cleanly.

## Variables
- [BRAND] — Product or studio name (default: "Vektor Engine"). Displayed in the page title and compact passage status eyebrow.
- [PASSAGE_LABEL] — Manifesto section tag (default: "Architecture Note"). Concise 2-word technical label shown inside the top stark-grid component hairline cell.
- [ACCENT_START] — Gradient accent start hex (default: "#38BDF8"). Leading color stop for emphasized manifesto phrases and the tactile scrubber fill.
- [ACCENT_END] — Gradient accent end hex (default: "#A78BFA"). Trailing color stop for emphasized manifesto phrases and scrubber luminance.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/scroll-linked-text-opacity-highlighter in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/components/scroll-linked-text-opacity-highlighter?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/scroll-linked-text-opacity-highlighter · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
