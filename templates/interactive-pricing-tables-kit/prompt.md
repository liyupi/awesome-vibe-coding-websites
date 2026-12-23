# Interactive Pricing Tables Kit

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build an immediately usable **8-Pattern Interactive SaaS Pricing Component Gallery** for '[BRAND_NAME]' (Pro tier anchored at '[PRO_PRICE]' with '[ANNUAL_DISCOUNT]' badge). Top studio bar lets users switch patterns via crisp tabs (`All 8 / 3-Tier Classic / Usage Slider / Dark Flagship / Add-on Builder / Comparison Matrix / Credit Packs / Indie Split / Enterprise Split`), toggle Light/Dark mode, switch currency (`USD $ / EUR € / GBP £`), and toggle Monthly vs Annual with **animated rolling odometer digits** across every pricing pattern. All 8 patterns are fully interactive (draggable seat/API-call sliders updating totals in real time, selectable add-on checkboxes, expandable feature category rows, interactive plan selection state) and each includes an `Inspect & Copy TSX` drawer with clean React/Tailwind source and AI prompt.

- Audience: SaaS founders, indie makers, and growth engineers optimizing checkout conversion.
- Goal: Let visitors test 8 proven pricing layouts with rolling price numbers, live usage calculators, and 1-click React/Tailwind code export.
- Tone: High-trust conversion clarity: crisp hierarchy, zero gimmicks, unmistakable visual emphasis on the recommended plan.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/plus-jakarta-sans (OFL), @fontsource/inter (OFL), @fontsource/jetbrains-mono (OFL)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build: { sourcemap: false }.
  - Self-host all @fontsource font packages imported in src/main.tsx; zero external font or CDN requests.
  - Architect 16+ modular files across src/components/patterns/ (8 dedicated interactive pricing pattern components + AnimatedPrice.tsx rolling digit counter), src/data/ (pricingSnippets.ts TSX & prompt exports), and src/components/ (PatternToolbar.tsx, CodeModal.tsx).
  - Display Pattern 1 (3-Tier Classic with highlighted flagship card and rolling annual toggle) immediately crisp above the 1440x900 desktop fold.
  - In any copyable code snippet UI, always show clean npm/ESM imports (e.g. `import ... from 'react'`) and NEVER include external CDN URLs (no jsdelivr, unpkg, cdnjs, or fonts.googleapis strings anywhere in source).
  - Zero console errors, zero calendar years, zero trademarked brand names, and zero <a href='./'> links. Ensure clean responsive alignment on both 1440x900 desktop and 390x844 mobile viewports.

## Variables
- [BRAND_NAME] — Product name (default: "TierCraft"). Invented SaaS product name
- [PRO_PRICE] — Monthly Pro price (default: "$29"). Anchor monthly price
- [ANNUAL_DISCOUNT] — Annual savings badge (default: "Save 20%"). Pill badge next to annual toggle
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/interactive-pricing-tables-kit in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

## Design
### Colors
- Porcelain Paper `#F8FAFC` — Light mode gallery background
- Deep Ink `#0B1120` — Dark mode background and high-contrast featured tier
- Slate Text `#0F172A` — Primary price numerals and plan headings
- Emerald Trust `#059669` — Recommended plan border, checkmarks, and savings badge
- Warm Gold `#D97706` — Enterprise & lifetime highlight accent

### Typography
- Display: Plus Jakarta Sans (OFL), weights 600/700
- Body: Inter (OFL), weights 400/500/600
- Mono: JetBrains Mono (OFL), weights 500/600

### Layout & motion
- Spacing: 32px section separation between patterns, 28px tier card internal padding, clean single-row toolbar.
- Radius: 18px pricing cards, 10px CTA buttons, 999px billing toggle.
- Motion: Spring-animated pill indicator on Monthly/Annual toggle
- Motion: Smooth vertical rolling digits on currency and billing-cycle changes
- Imagery: Pure crisp vector icons, checkmarks, subtle radial spotlight behind featured tiers; zero external images.

## Pages & Sections
### Interactive Pricing Tables Kit (`index.html`)
1. **Interactive Pricing Control Header** — Pattern jump tabs, global Monthly/Annual spring toggle, Currency switcher (USD/EUR/GBP), and Light/Dark surface toggle.
   Layout: Sticky compact studio header
2. **8 Playable Pricing Pattern Showcases** — Clean vertical gallery where every pricing pattern can be clicked, dragged, and configured live, with Copy TSX and Copy Prompt actions.
   Layout: Centered 1280px stacked showcase frames
3. **Code & Prompt Copy Modal** — Clean syntax-formatted React + Tailwind source and AI prompt modal for the selected pricing pattern.
   Layout: Centered modal

## Assets
- font: Self-hosted @fontsource OFL typefaces bundled locally via Vite.
- icon: Crisp lucide-react ISC vector icons plus custom inline procedural SVG filters and diagrams.

## Don'ts
- Never include external CDN links (no unpkg, jsdelivr, cdnjs, or Google Fonts URLs) even inside display-only code snippets.
- Never use real company, OS, or commercial hardware brand names or calendar years.
- Never emit <a href='./'> or broken relative routes; keep every interactive state self-contained.
- No fake scarcity timers or cluttered badge overload; keep conversion hierarchy dignified and razor-sharp.

---
— Prompt by VibeFather · https://vibefather.ai/t/interactive-pricing-tables-kit · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
