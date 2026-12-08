# Boutique Hotel Concept Proposal Deck

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Sun-warmed Mediterranean 12-slide 16:9 boutique hotel concept and hospitality investor feasibility deck for [PROPERTY_NAME], a fictional [KEY_COUNT] coastal limestone sanctuary in [DESTINATION] developed by [HOSPITALITY_GROUP]. Grounded in raw limestone plaster (#F5F0E6), handmade terracotta (#B55A3C), deep cypress shadow (#1F2722), coastal slate pool (#3A5F6B), and brushed olive-brass hairlines (#C9BFA9) with Fraunces + DM Sans + JetBrains Mono hospitality monograph typography. Pairs four zero-text Nano Banana hospitality photographs (./images/hotel-cover-limestone-courtyard.webp, ./images/hotel-terracotta-suite-interior.webp, ./images/hotel-rooftop-dining-terrace.webp, ./images/hotel-tactile-finishes-board.webp) across 12 breathable 16:9 slides: (01) Concept Monograph Cover (./images/hotel-cover-limestone-courtyard.webp with calm left lime-plaster negative space framing [PROPERTY_NAME], [DESTINATION], [KEY_COUNT], and [TARGET_CAPITAL]); (02) Hospitality Thesis & Underserved Coastal Design Market; (03) Site Masterplan & Architectural Arrival Sequence (SVG courtyard + reflection pool plan); (04) Guest Suite Typologies & Room Mix (./images/hotel-terracotta-suite-interior.webp — 16 Courtyard Suites 48m2, 12 Sea-Terrace Suites 64m2, 6 Plunge-Pool Villas 110m2); (05) Culinary & Rooftop Terrace Program (./images/hotel-rooftop-dining-terrace.webp — wood-fired coastal kitchen, sunset aperitivo bar, high-margin F&B capture); (06) Tactile Material & Interior Specification Palette (./images/hotel-tactile-finishes-board.webp — Lime Plaster, Handmade Terracotta, Belgian Linen, Olive Wood, Unlacquered Brass); (07) Wellness, Thermal Bathhouse & Slow-Living Programming; (08) Signature Interactive Slide — Room-Mix, Occupancy & ADR RevPAR Yield Modeler (toggle Seasonality Scenario: Conservative / Stabilized Base / Peak Coastal and drag Average Daily Rate €380–€720, Annual Occupancy 58%–86%, and F&B Spend per Occupied Room €85–€220 sliders to live-update an SVG 12-Month Seasonality RevPAR Curve, Stabilized Annual Revenue €, Gross Operating Profit Margin %, and Projected Cash-on-Cash Yield %); (09) Development Capex & Uses of [TARGET_CAPITAL]; (10) Development Phasing & Pre-Opening Roadmap (Acquisition → Restoration → Soft Launch → Stabilized Year, zero calendar years); (11) Operating Leadership, Architect & Culinary Partners; (12) Investor Data Room & Hospitality Desk ([INVESTOR_EMAIL]) with Print-to-PDF button. Full presenter ergonomics: Arrow/Space/Home/End keys, touch swipe, bottom terracotta progress rail, G overview grid, N speaker notes + live timer, F fullscreen, and clean @media print 16:9 landscape PDF export.

- Audience: Hospitality developers, boutique hotel founders, interior architecture studios, and real estate equity partners.
- Goal: Fuse irresistible Mediterranean architectural photography with an interactive ADR/RevPAR yield modeler that closes hospitality investors in the room.
- Tone: Sun-warmed, tactile, composed, financially fluent — architectural travel magazine meets disciplined hotel underwriting.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/fraunces (OFL-1.1), @fontsource/dm-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts.
  - Import @fontsource/fraunces (400, 500, 600), @fontsource/dm-sans (400, 500, 600), and @fontsource/jetbrains-mono (400, 500) in src/main.tsx.
  - Download all 4 generated Mediterranean hotel photographs into public/images/ and reference via ./images/<file>.
  - Centralize all 12 slides, suite mixes, RevPAR financial formulas, and speaker notes in src/content.ts.
  - Include a dedicated @media print stylesheet rendering all 12 16:9 slides cleanly one per landscape page with UI chrome hidden.

## Variables
- [PROPERTY_NAME] — Boutique hotel name (default: "Casa Calma"). Fictional Mediterranean boutique hotel name
- [DESTINATION] — Coastal destination (default: "Menorca · Cala Nord"). Fictional coastal island or hillside destination
- [KEY_COUNT] — Suite count & scale (default: "34 Suites & Coastal Villas"). Concise hotel scale summary
- [TARGET_CAPITAL] — Equity or project budget (default: "€14.5M Equity & Restoration"). Headline project budget figure
- [INVESTOR_EMAIL] — Development desk email (default: "partners@casacalma.example"). Fictional hospitality investment email
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/boutique-hotel-concept-proposal-deck in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/boutique-hotel-concept-proposal-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/boutique-hotel-concept-proposal-deck · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
