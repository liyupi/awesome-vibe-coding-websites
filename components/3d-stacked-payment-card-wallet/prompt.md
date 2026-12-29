# 3D Stacked Payment Card Wallet

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A standalone pure-stage interactive 3D stacked physical and virtual payment card wallet centered on a uniform deep studio canvas. Clicking, arrow-keying, or wheeling springs any of the four metallic and electric-volt cards to the front with pointer-tracked specular glare, live balance peek, card freeze frost state, and spend limit telemetry.

- Audience: Fintech product teams, indie developers, and UI designers crafting neobank card managers, virtual card portals, or premium tactile billing widgets.
- Goal: Deliver an unmistakably tactile, zero-dependency-bloat 3D card wallet component with realistic proportions, smooth spring depth layering, optional procedural Web Audio feedback, and drop-in copyable React/Tailwind TSX.
- Tone: High-voltage industrial fintech luxury: obsidian carbon, razor-sharp electric volt, brushed metal sheen, and crisp tabular precision.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build.sourcemap: false in vite.config.ts so dist/ is fully static with relative paths and zero source maps.
  - Import @fontsource/space-grotesk (500, 600, 700), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (400, 500, 600) locally in src/main.tsx.
  - Configure Tailwind fontFamily utilities (display: Space Grotesk, sans: Inter, mono: JetBrains Mono) and 3D perspective / specular glare utilities in src/index.css.
  - Centralize all four fictional card definitions (names, finishes, balances, limits, last-four digits, tags) and copyable TSX code inside src/content.ts.
  - Implement src/audio.ts using the browser Web Audio API to synthesize soft tactile card-shuffling snaps, balance-reveal clicks, and crisp frost-lock chimes (dormant until first gesture, with mute control).

## Variables
- [BRAND] — Wallet brand name (default: "Zircon Vault"). Fictional fintech issuer name embossed on the cards and shown in the wallet header.
- [CARDHOLDER] — Cardholder name (default: "Devon Sato"). Fictional cardholder name printed in uppercase mono across the active card.
- [CURRENCY_SYMBOL] — Currency symbol (default: "$"). Currency symbol used in available balances and spend limits.
- [PRIMARY_CARD_LABEL] — Featured front card label (default: "Volt Reserve"). Name of the lead electric-volt card displayed at the front of the 3D stack on load.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/3d-stacked-payment-card-wallet in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/components/3d-stacked-payment-card-wallet?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/3d-stacked-payment-card-wallet · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
