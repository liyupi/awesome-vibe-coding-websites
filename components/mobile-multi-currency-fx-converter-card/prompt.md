# Mobile Multi-Currency FX Converter Card

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A museum-grade standalone Mobile Instant Multi-Currency FX Converter Card UI component centered on a zero-chrome frosted daylight studio stage (#F5F7FA). Engineered for [BRAND], the luminous white card pairs dual interactive currency wells with a spring-rotating swap orb, real-time bidirectional tabular input plus toggleable tactile mobile keypad, live mid-market fee-comparison pill, and a scrubbable SVG 7-point trend sparkline.

- Audience: Fintech product designers, mobile UI engineers, and frontend teams crafting transparent multi-currency converters, remittance cards, and treasury calculators.
- Goal: Deliver a tactile, zero-network-request React and TypeScript FX converter primitive with effortless currency switching, spring swap animation, live fee-savings math, interactive SVG sparkline scrubbing, and a corner Controls and Code inspector.
- Tone: Crisp, transparent, luminous daylight fintech minimalism with calm precision.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource-variable/plus-jakarta-sans (OFL-1.1), @fontsource-variable/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build: { sourcemap: false } so all assets resolve relatively in static hosting with zero source maps.
  - Import '@fontsource-variable/plus-jakarta-sans' and '@fontsource-variable/jetbrains-mono' in src/main.tsx and map them in tailwind.config.ts as sans and mono font families.
  - Store the 6 supported currencies (USD, EUR, GBP, JPY, CHF, SGD), deterministic local mid-market rates, 7-point relative trend series, fee tier configs, and default copy in src/content.ts so zero external FX requests are made.
  - Draw bespoke circular minimalist SVG currency badges in src/components/CurrencyBadges.tsx using crisp geometric motifs and distinct jewel-toned palettes (no external flag CDNs).
  - Guard all swap rotations, keypad slide reveals, and value pulse highlights with @media (prefers-reduced-motion: reduce).

## Variables
- [BRAND] — Fictional fintech or FX brand name (default: "Veridian FX"). Short invented multi-currency brand name; never use real transfer or bank brands.
- [DEFAULT_FROM] — Initial source currency code (default: "USD"). One of USD, EUR, GBP, JPY, CHF, or SGD.
- [DEFAULT_TO] — Initial target currency code (default: "EUR"). One of USD, EUR, GBP, JPY, CHF, or SGD (different from DEFAULT_FROM).
- [DEFAULT_AMOUNT] — Initial numeric send amount (default: "1000"). Plain numeric string without currency symbol, e.g. '1000'.
- [CTA_LABEL] — Primary action button copy (default: "Convert & Lock Rate"). Concise 2-4 word conversion button label.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/mobile-multi-currency-fx-converter-card in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/components/mobile-multi-currency-fx-converter-card?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/mobile-multi-currency-fx-converter-card · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
