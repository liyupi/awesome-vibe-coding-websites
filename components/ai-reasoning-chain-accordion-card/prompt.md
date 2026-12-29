# AI Reasoning Chain Accordion Card

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A standalone pure-stage AI deep-reasoning trace accordion component centered on a uniform deep obsidian studio canvas. It opens directly in its signature active state with an expanded chronological chain of collapsible thought and tool-call pills, a live streaming thinking timer, directional shimmer highlight, and a crisp synthesized conclusion card beneath.

- Audience: Frontend engineers, AI product designers, and indie founders building agentic interfaces, reasoning chat streams, or copilot diagnostics.
- Goal: Provide a production-ready, immediately drop-in reasoning trace UI component with realistic reusable proportions, tactile spring mechanics, subtle optional Web Audio feedback, and a clean copyable React/Tailwind TSX drawer.
- Tone: Precision dark engineering craft: calm, technical, sharp-edged, and high-contrast.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/inter (OFL-1.1), @fontsource/space-grotesk (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build.sourcemap: false in vite.config.ts so the static bundle runs cleanly from any subpath without source maps.
  - Import @fontsource/inter (400, 500, 600), @fontsource/space-grotesk (500, 600, 700), and @fontsource/jetbrains-mono (400, 500) directly in src/main.tsx with zero external font links.
  - Configure Tailwind theme fontFamily tokens for display (Space Grotesk), sans (Inter), and mono (JetBrains Mono), plus custom shimmer and spring keyframes in src/index.css.
  - Keep all copy, reasoning steps, tool payloads, answer text, and copyable TSX source centralized in src/content.ts so changing variables updates the entire component cleanly.
  - Synthesize optional subtle UI micro-clicks via a self-contained src/audio.ts helper using the browser Web Audio API (no audio files; remains dormant until first user interaction and honors mute state).

## Variables
- [BRAND] — Product name (default: "Kestrel Engine"). Fictional AI assistant or workspace name shown in the subtle model badge and TSX export header.
- [MODEL_LABEL] — Reasoning engine badge (default: "Kestrel-R4 Deep"). Short identifier for the reasoning engine displayed in the trace header.
- [PROMPT_QUERY] — User query prompt (default: "Why did p99 checkout latency spike after sharding the ledger table?"). The question shown in the compact query header above the reasoning chain.
- [ACCENT_HEX] — Primary accent color (default: "#6366F1"). Primary luminous accent hex used for active step glows, shimmer highlights, and focus rings.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/ai-reasoning-chain-accordion-card in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/components/ai-reasoning-chain-accordion-card?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/ai-reasoning-chain-accordion-card · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
