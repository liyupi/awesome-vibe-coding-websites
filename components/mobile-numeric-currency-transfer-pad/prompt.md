# Mobile Numeric Currency Transfer Pad

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A standalone, zero-chrome dark fintech mobile currency transfer numeric keypad component for [BRAND] centered on a pure obsidian studio canvas (#090A0E). Features massive auto-scaling rolling currency digits with spring character entry, additive quick-amount chips (+25, +100, Max), a tactile 3x4 numeric keypad with radial ripples and Web Audio ticks, real-time balance overflow validation shake, and a draggable volt-lime slide-to-send confirmation pill.

- Audience: Fintech product designers, mobile web engineers, and design-system teams building high-trust payment entry flows.
- Goal: Showcase one reusable, tactile mobile currency keypad component at crisp studio scale with live numeric physics, realistic validation, draggable send confirmation, and instant code copy.
- Tone: High-precision, kinetic, tactile, confident, and distraction-free.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: motion (MIT), lucide-react (ISC), @fontsource-variable/space-grotesk (OFL-1.1), @fontsource-variable/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build: { sourcemap: false, target: 'es2020' }.
  - Import @fontsource-variable/space-grotesk and @fontsource-variable/jetbrains-mono directly in src/main.tsx.
  - Centralize all configurable defaults (brand, recipient, currency, initial amount, balance, presets) inside src/content.ts.
  - Isolate pure Web Audio API tactile click, error thud, and completion chime synthesis inside src/lib/sound.ts unlocked only after user gesture.
  - Keep the reusable transfer pad cleanly encapsulated in src/components/CurrencyTransferPad.tsx and expose copyable TSX/CSS snippets in src/components/StageControls.tsx.

## Variables
- [BRAND] — Fintech app brand name (default: "Arclight"). Short invented fintech workspace or wallet name displayed subtly in the transfer pad header.
- [RECIPIENT_NAME] — Recipient display name (default: "Maya Chen"). Fictional recipient full name shown in the transfer header pill.
- [RECIPIENT_HANDLE] — Recipient handle (default: "@maya.chen"). Fictional peer handle shown beside the recipient name.
- [CURRENCY_SYMBOL] — Default currency symbol (default: "$"). Single currency glyph such as $, €, or £.
- [AVAILABLE_BALANCE] — Starting available balance (default: "1480.00"). Numeric wallet balance used for live limit checks and the Max preset chip.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/mobile-numeric-currency-transfer-pad in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/components/mobile-numeric-currency-transfer-pad?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/mobile-numeric-currency-transfer-pad · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
