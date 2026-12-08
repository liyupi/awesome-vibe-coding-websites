# Botanical Skincare Brand Launch Deck

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A 12-slide 16:9 clean-beauty brand launch and luxury department-store buyer deck for [BRAND] ([CITY_ORIGIN]) unveiling '[COLLECTION_NAME]'. Sunlit botanical apothecary palette: pale alabaster plaster (#F8F6F1), honed travertine (#ECE7DC), botanical deep sage (#3F5343), warm apothecary amber (#A86428), and espresso-charcoal ink (#1D1E1B), anchored by 4 original Nano Banana photographs downloaded from https://media.vibefather.ai/assets/8ad8bf7e-9d01-41eb-af05-4414f29a818d/. 12 focused 16:9 editorial slides: (01) Brand Reveal Cover using skin-hero-frosted-serum.webp (frosted sage & amber bottles on travertine right, serene Cormorant Garamond serif [BRAND] + '[COLLECTION_NAME]' on calm sunlit alabaster left); (02) Category Opportunity & Quiet Luxury Beauty Shift (3 scannable market figures + SVG category growth bar); (03) Cold-Pressed Extraction & Barrier Science featuring skin-botanical-droplet-macro.webp + clinical hydration callouts (+42% barrier lock, 0% synthetic fragrance); (04) Single-Origin Botanical Supply Chain featuring skin-raw-botanical-ingredients.webp + 4 active botanicals matrix (Matcha Clay, Sea Buckthorn, Chamomile CO2, Cold-Pressed Camellia); (05) Core 4-SKU Launch Architecture (Cleanse / Essence / Barrier Oil / Balm — unit prices, refillable glass %, gross margin); (06) Interactive Retail Channel & LTV Unit Economics Simulator (GENUINELY INTERACTIVE: live sliders for DTC vs Luxury Retail Mix %, Hero Serum Retail Price $68-$140, and 90-Day Replenishment Repeat Rate 35%-75% dynamically calculating Blended Gross Margin %, 24-Month Customer LTV, Payback Period, and Contribution Profit with live SVG stacked channel bars); (07) Tactile Flagship Sink & Experiential Retail featuring skin-flagship-stone-sink.webp in architectural spread highlighting consultation conversion lift; (08) Refillable Packaging & Carbon Reduction Ledger (glass bottle reuse weight metrics); (09) Press, Esthetician Guild & Seeding Flywheel; (10) Rollout Phases (Lab Stability -> Boutique Apothecary Launch -> Flagship Counter -> Refill Program, Phase 01-04 without calendar years); (11) Seed Raise & Inventory Capital Allocation ([RAISE_TARGET] SVG allocation chart); (12) Closing Sample Kit & Buyer Inquiry ([CONTACT_EMAIL]). Full presentation controls: keyboard (Left/Right/Space/Home/End), touch swipe, subtle sage progress bar + 01/12 counter, G slide overview grid, N speaker notes + live timer, F fullscreen, and dedicated @media print 1-slide-per-page PDF export.

- Audience: Clean-beauty founders, skincare formulation labs, luxury retail buyers, and consumer brand VCs.
- Goal: Deliver an unmistakably sunlit, museum-calm 16:9 skincare launch deck pairing luminous Nano Banana bottle/botanical photography with live retail unit economics.
- Tone: Botanical, serene, clinically credible, commercially sharp — architectural apothecary editorial.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/cormorant-garamond (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/ibm-plex-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts.
  - Import @fontsource/cormorant-garamond (400, 500, 600), @fontsource/plus-jakarta-sans (400, 500, 600), and @fontsource/ibm-plex-mono (400, 500) in src/main.tsx.
  - Download all 4 botanical skincare photographs from https://media.vibefather.ai/assets/8ad8bf7e-9d01-41eb-af05-4414f29a818d/ into public/images/ and reference via ./images/*.webp — never hotlink.
  - Author @media print CSS in src/index.css with @page { size: 16in 9in; margin: 0; } printing 1 clean 16:9 slide per page with UI controls hidden.
  - Centralize all 12 slides, SKU specs, retail margin simulator formulas, and speaker notes in src/content.ts.

## Variables
- [BRAND] — Skincare house name (default: "Verdena Botanica"). Fictional luxury botanical skincare brand name
- [COLLECTION_NAME] — Debut product line title (default: "Stillness Barrier Collection"). Concise launch line name
- [CITY_ORIGIN] — Formulation lab city (default: "Copenhagen · Botanical Lab"). Lab origin subtitle
- [RAISE_TARGET] — Seed funding ask (default: "$2.8M"). Capital raise target
- [CONTACT_EMAIL] — Buyer & investor email (default: "buyers@verdenabotanica.example"). Fictional contact email
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/botanical-skincare-brand-launch-deck in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/botanical-skincare-brand-launch-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/botanical-skincare-brand-launch-deck · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
