# Mobile Biometric PIN Keypad Sheet

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A pure zero-chrome standalone UI component stage presenting the [BRAND] Mobile Biometric PIN Keypad Sheet centered on a deep matte obsidian studio backdrop (#0A0B0F). Inside a sculpted smoked dark-glass sheet sit a geometric vault status orb, [SHEET_TITLE] heading, subtle monospace demo code cue ([DEMO_PIN]), 6 animated circular PIN dot indicators, and a tactile 3x4 circular glass keypad featuring pointer-localized radial press ripples, wrong-PIN damped horizontal spring shake, a one-tap biometric pulse-ring scan authentication flow (Fingerprint or Optical Face icon), luminous emerald (#10B981) unlock morph, and synthesized Web Audio feedback. All playground triggers, copyable TSX code, and optional credit live strictly inside a compact bottom-right floating Controls & Code pill tagged with data-vf-stage-chrome.

- Audience: Fintech design engineers, security product teams, and dark-mode UI developers crafting tactile authentication sheets and passcode micro-interactions.
- Goal: Showcase a museum-grade, immediately interactive obsidian dark-glass biometric and 6-digit PIN keypad primitive with crisp ripple physics, spring error shake, luminous emerald unlock morph, and copyable React + Tailwind TSX code.
- Tone: Precision dark security craft, smoked obsidian optical glass, restrained luminous feedback.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource-variable/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build: { sourcemap: false } so static output runs cleanly from any relative subpath with zero source maps.
  - Import @fontsource-variable/plus-jakarta-sans and @fontsource/jetbrains-mono directly in src/main.tsx; configure Tailwind fontFamily sans and mono with tabular-nums styling for keypad digits.
  - Store [BRAND], [SHEET_TITLE], [DEMO_PIN], [ACCENT_HEX], keypad layout data (digits 1-9 with letter sub-captions ABC..WXYZ, biometric action slot, 0, backspace), accent glow presets, and code-drawer template text in src/content.ts.
  - Implement a procedural Web Audio synthesizer in src/lib/audio.ts (lazy AudioContext unlocked on first pointer/keyboard gesture) producing soft damped glass key clicks, muted backspace taps, soft concentric radar pulse pings during biometric scan, low double-thud rejection cues on wrong PIN, and an ascending emerald triad chime on unlock.
  - Set document <title> to '[BRAND] — Mobile Biometric PIN Keypad Sheet' and include an inline geometric obsidian shield/dot SVG favicon in index.html.

## Variables
- [BRAND] — Vault or app brand name (default: "Sable"). Fictional security or finance app name used in the page title, accessible aria labels, and the generated TSX snippet inside the Code drawer.
- [SHEET_TITLE] — Passcode sheet prompt heading (default: "Enter Passcode"). Concise 2-3 word prompt shown above the 6 animated PIN dot indicators inside the sheet.
- [DEMO_PIN] — Six-digit working demo passcode (default: "248019"). Exactly 6 digits shown subtly as a test hint below the heading so users can trigger the emerald unlock morph (any other 6 digits trigger the spring shake).
- [ACCENT_HEX] — Primary luminous glass accent hex (default: "#38BDF8"). Luminous accent driving active dot cursor ring, biometric scan radar rings, and subtle glass specular highlights.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/mobile-biometric-pin-keypad-sheet in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/components/mobile-biometric-pin-keypad-sheet?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/mobile-biometric-pin-keypad-sheet · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
