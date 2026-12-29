# Mobile Floating AI Assistant Orb Bar

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A standalone, zero-chrome dark luminous AI voice orb and morphing prompt pill component for [BRAND] centered on a pure obsidian studio canvas (#090A0E). Features a breathing layered iridescent plasma orb that morphs smoothly via spring physics between a compact floating orb pill and an expanded frosted-glass listening waveform bar with live simulated streaming transcript, quick suggestion chips, inline prompt typing, and synthesized Web Audio chimes.

- Audience: Mobile product designers, AI interface engineers, and frontend teams prototyping voice-first assistant bars and morphing command primitives.
- Goal: Present one reusable, tactile mobile AI assistant orb bar at generous studio scale with fluid morphing physics, realistic streaming transcript simulation, and clean copyable React/Tailwind code.
- Tone: Luminous, serene, tactile, responsive, and zero-clutter.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: motion (MIT), lucide-react (ISC), @fontsource-variable/plus-jakarta-sans (OFL-1.1), @fontsource-variable/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build: { sourcemap: false, target: 'es2020' }.
  - Import @fontsource-variable/plus-jakarta-sans and @fontsource-variable/jetbrains-mono directly in src/main.tsx.
  - Centralize all configurable defaults (brand, assistant role, simulated transcript scripts, quick suggestion chips, and orb color themes) in src/content.ts.
  - Isolate pure Web Audio API chime, activation swell, and soft tick synthesis in src/lib/sound.ts unlocked strictly after the first user gesture.
  - Build the procedural breathing iridescent orb in src/components/LuminousOrb.tsx, the morphing assistant bar in src/components/FloatingOrbBar.tsx, and the corner Controls/Code drawer in src/components/StageControls.tsx.

## Variables
- [BRAND] — Assistant workspace name (default: "Lumora"). Short invented product name shown subtly in the assistant status header.
- [ASSISTANT_ROLE] — Assistant specialty label (default: "Finance Voice Copilot"). Concise 2-3 word label describing the assistant's domain.
- [DEFAULT_PROMPT] — Initial streaming voice query (default: "Summarize my monthly burn rate and flag the top three spend shifts"). Simulated live transcript shown when the listening bar opens.
- [CHIP_ONE] — First suggestion chip (default: "Compare runway tiers"). Short tappable quick-prompt chip below the transcript.
- [CHIP_TWO] — Second suggestion chip (default: "Draft board memo"). Second short tappable quick-prompt chip.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/mobile-floating-ai-assistant-orb-bar in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/components/mobile-floating-ai-assistant-orb-bar?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/mobile-floating-ai-assistant-orb-bar · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
