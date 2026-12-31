# Mobile Gesture Lock Pattern Pad

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A pure zero-chrome standalone Mobile 3x3 Tactile Gesture Pattern Unlock Pad component for [BRAND] ('[PAD_TITLE]', default sequence [DEFAULT_PATTERN], verified state '[UNLOCK_LABEL]', max [MAX_ATTEMPTS] attempts) centered cleanly on a pitch obsidian studio canvas (#07090E). Features a precision 3x3 magnetic node matrix with collinear midpoint auto-capture, smooth elastic dual-layer SVG beam connectors following the active pointer, concentric node snap ripples, emerald verification shockwave vs crimson damped spring error shake, two-step Draw-to-Set custom pattern enrollment, and animated Auto-Demo replay — paired with ONE compact collapsed dark-glass Controls & Code pill strictly at fixed bottom-4 right-4 tagged with data-vf-stage-chrome.

- Audience: Design engineers, mobile UI specialists, and frontend developers building tactile security gestures, vault authentication widgets, and spring-physics SVG micro-interactions in React, TypeScript, and Tailwind CSS.
- Goal: Deliver one singular, museum-grade dark futuristic 3x3 tactile gesture lock pattern pad at authentic mobile touch proportions with zero outer chrome, butter-smooth pointer/touch SVG beam elasticity, distinct success/error physical feedback, custom pattern enrollment, Auto-Demo playback, and copyable React/Tailwind/shadcn TSX code.
- Tone: Dark futuristic precision instrumentation combining machined aerospace hardware tactility, crisp electric-cyan optical beams, emerald/crimson feedback clarity, and restrained high-contrast studio focus.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build: { sourcemap: false, target: 'es2020' } so the static production bundle works under any subpath with zero source maps.
  - Import @fontsource/space-grotesk (500, 600, 700) and @fontsource/jetbrains-mono (400, 500, 600, 700) in src/main.tsx and map sans/display and mono font families in tailwind.config.ts.
  - Centralize all default variables ([BRAND], [PAD_TITLE], [UNLOCK_LABEL], [DEFAULT_PATTERN], [MAX_ATTEMPTS]), trail palette presets (Laser Cyan #22D3EE, Plasma Violet #A78BFA, Amber Forge #F59E0B), collinear midpoint lookup map (all 8 skip pairs on a 0..8 3x3 grid), and clean copyable React/Tailwind/shadcn GestureLockPad TSX & CSS snippets inside src/content.ts.
  - Implement the standalone GestureLockPad component in src/components/GestureLockPad.tsx using Pointer Events (pointerdown, pointermove, pointerup, pointercancel) with setPointerCapture and touch-action: none so mouse and mobile touch gestures track cleanly at 60fps without page scrolling. Compute exact node centers inside a normalized 288x288 SVG coordinate space, include a spring-smoothed trailing beam tip to the active pointer, fire expanding concentric CSS/SVG snap ripples on each newly linked node, render subtle directional chevrons between sequential nodes, and enforce a minimum 4-node pattern length.
  - Implement an authentic zero-dependency Web Audio API tactile sound synthesizer in src/lib/padAudio.ts (strictly muted until the user enables audio via a gesture): ascending pentatonic mechanical tick on each captured node (pitch climbs smoothly with node index in the trace), shimmering major-ninth emerald chord on unlock verification, and muted dual-thud low-frequency pulse on pattern mismatch.
  - Support full keyboard accessibility (arrow keys + Enter/Space or digit keys 1-9 to link nodes, Enter to submit, Escape to clear) and honor @media (prefers-reduced-motion: reduce) by replacing continuous shimmer/shake animations with crisp high-contrast state transitions.

## Variables
- [BRAND] — Fictional vault or security product brand (default: "Kestrel Vault"). Short invented security or hardware vault brand displayed subtly in the pad header.
- [PAD_TITLE] — Pattern pad header title (default: "Vault Pattern Lock"). Concise instrument title beside the security emblem.
- [UNLOCK_LABEL] — Verified unlock status headline (default: "Vault Unlocked"). Short confirmation text displayed when the drawn pattern matches.
- [DEFAULT_PATTERN] — Default saved 3x3 pattern indices (0-8 hyphenated) (default: "0-1-4-5-8"). Hyphen-separated sequence of 4 to 9 unique 0-indexed grid positions (0 top-left through 8 bottom-right).
- [MAX_ATTEMPTS] — Maximum verification attempts before temporary cooldown (default: "5"). Integer retry budget displayed in the security status readout.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/mobile-gesture-lock-pattern-pad in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/components/mobile-gesture-lock-pattern-pad?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/mobile-gesture-lock-pattern-pad · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
