# Mobile Smart Tip Split Calculator Card

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A standalone, zero-chrome mobile interactive restaurant tip and split-bill receipt card for [BRAND], centered on a warm alabaster (#F7F4EE) studio canvas. Features an editable tabular bill input, spring-animated tactile tip percentage pills (10% / 15% / 18% / 22% + Custom), a diner headcount stepper with optional Round Up toggle, an animated serrated-edge rag-paper receipt slip with a rolling digit odometer for the per-person share, a Copy Split Summary CTA with crisp inline toast feedback, optional gesture-unlocked Web Audio paper ticks, and a compact fixed bottom-4 right-4 Controls & Code pill.

- Audience: Mobile UI engineers, product designers, and consumer dining or fintech teams building tactile calculators, split-check flows, and micro-interactive receipt components.
- Goal: Present one singular, museum-grade standalone mobile tip and split-bill receipt card centered cleanly with generous breathing room and zero clipped bottom edge across 1440x900 desktop and 390x844 mobile.
- Tone: Warm cotton-paper craft, tactile hospitality minimalism, quiet editorial restraint, and precision numeric legibility.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: motion (MIT), lucide-react (ISC), @fontsource-variable/plus-jakarta-sans (OFL-1.1), @fontsource-variable/newsreader (OFL-1.1), @fontsource-variable/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build: { sourcemap: false, target: 'es2020' }.
  - Import @fontsource-variable/plus-jakarta-sans, @fontsource-variable/newsreader, and @fontsource-variable/jetbrains-mono directly in src/main.tsx.
  - Centralize configurable defaults ([BRAND], [CHECK_LABEL], [CURRENCY_SYMBOL], [DEFAULT_BILL], [DEFAULT_DINERS]), tip preset definitions with micro-labels, quick-scenario presets, stage themes, and copyable TSX/CSS snippets inside src/content.ts.
  - Isolate pure Web Audio API tactile paper-tick, stepper-detent, and receipt-stamp confirmation chime synthesis inside src/lib/sound.ts, unlocked strictly on the first user gesture and silent when muted.
  - Build the rolling digit drum component in src/components/RollingOdometer.tsx, the standalone tip calculator and animated SVG serrated receipt card in src/components/TipSplitReceiptCard.tsx, and the floating bottom-right Controls & Code pill in src/components/StageControls.tsx.

## Variables
- [BRAND] — Fictional bistro or dining venue name (default: "Alder & Salt Bistro"). Invented neighborhood restaurant or cafe name printed cleanly at the top of the receipt card.
- [CHECK_LABEL] — Short table and check identifier (default: "TABLE 08 · CHECK #412"). Concise monospace check tag with zero calendar dates or timestamps.
- [CURRENCY_SYMBOL] — Currency symbol (default: "$"). Currency symbol displayed before the bill amount, receipt breakdown rows, and per-person odometer.
- [DEFAULT_BILL] — Initial bill subtotal (default: "148.50"). Default numeric check total loaded on first paint so the receipt preview opens immediately populated.
- [DEFAULT_DINERS] — Initial diner headcount (default: "4"). Default number of people splitting the check (1–12).
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/mobile-smart-tip-split-calculator-card in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/components/mobile-smart-tip-split-calculator-card?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/mobile-smart-tip-split-calculator-card · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
