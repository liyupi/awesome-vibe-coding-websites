# Mobile Dual Calendar Night Stay Picker

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A pure zero-chrome warm stone studio stage (#F5F2EA) centering one standalone Mobile Boutique Hotel Dual-Calendar Night Stay Picker component. The picker displays two consecutive months labeled strictly with Month names and day numbers 1–30/31 (never any calendar year), supports tap-to-select Check-In and Check-Out dates with a continuous capsule range fill, renders per-day nightly rate micro-labels and sold-out blackout cells, calculates live total nights and stay pricing in an integrated summary bar with Clear and Reserve actions, and houses optional settings plus copyable React/TSX code inside a compact floating pill strictly pinned at fixed bottom-4 right-4.

- Audience: Product designers, hospitality startups, and frontend engineers building refined mobile and responsive stay reservation pickers.
- Goal: Showcase a tactile, zero-clutter editorial date-range and nightly-rate picker component that balances print-inspired warmth with effortless thumb ergonomics.
- Tone: Warm architectural paper, quiet editorial hospitality, precise and unhurried.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/fraunces (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build.sourcemap: false in vite.config.ts so dist/ runs cleanly as static files from any subpath.
  - Import @fontsource/fraunces (400/500/600), @fontsource/plus-jakarta-sans (400/500/600/700), and @fontsource/jetbrains-mono (400/500/600) directly in src/main.tsx with zero remote font requests.
  - Centralize all copy, fictional seasonal month schedules (month names and day lengths only, zero calendar years), nightly rate curves, currency presets, and copyable TSX snippet in src/content.ts; isolate the picker in src/components/DualStayPicker.tsx and Web Audio taps in src/lib/sound.ts.
  - Add subtle tactile spring keyframes, invalid-span micro-shake, and reduced-motion fallbacks in src/index.css.

## Variables
- [BRAND] — Boutique property name (default: "Casa Marlow"). Fictional boutique hotel, cabin, or retreat name shown subtly in the picker header.
- [SUITE_NAME] — Room or suite category (default: "Courtyard Terrace Suite"). Short suite title paired beneath the property name.
- [BASE_RATE] — Baseline midweek nightly rate (numeric) (default: "225"). Numeric base nightly rate used to derive realistic weekday, weekend, and off-peak per-day micro-rates.
- [CURRENCY_SYMBOL] — Default currency symbol (default: "$"). Prefix displayed in nightly micro-labels and the live total stay price.
- [STAY_PERK] — Included stay detail (default: "Morning pastry & late checkout"). Short hospitality note shown in the summary bar.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/mobile-dual-calendar-night-stay-picker in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/components/mobile-dual-calendar-night-stay-picker?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/mobile-dual-calendar-night-stay-picker · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
