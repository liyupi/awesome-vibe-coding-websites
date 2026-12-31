# Luxury Eco-Resort Investment Pitch Deck

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A 12-slide 16:9 editorial architectural investment pitch deck for [BRAND], a fictional ultra-luxury cliffside coastal sanctuary eco-resort in [REGION] sponsored by [SPONSOR_GROUP]. Blends collectible warm-paper architectural monograph aesthetics with institutional hospitality underwriting: full keyboard/click/swipe presentation ergonomics, overview thumbnail grid, timed speaker notes drawer, 16:9 print-to-PDF mode, three cohesive coastal architectural photographs, and four interactive sandboxes covering topographic elevation contours, tactile FF&E materiality, RevPAR x Occupancy x ADR sensitivity modeling, and 5-year IRR cash-yield waterfall analysis.

- Audience: Hospitality private equity investment committees, family office real-estate principals, sovereign development partners, and luxury resort debt lenders reviewing a capital raise.
- Goal: Communicate irreplaceable coastal site scarcity, architectural craft, regenerative off-grid resilience, and institutional downside-protected return metrics inside a serene, interactive 16:9 presentation experience.
- Tone: Composed, institutional, monograph-grade architectural restraint; precise financial underwriting paired with understated coastal luxury elegance.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: react (MIT), react-dom (MIT), lucide-react (ISC), @fontsource/cormorant-garamond (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts so static assets and images resolve cleanly under any subpath with zero source maps.
  - Import @fontsource/cormorant-garamond (500, 600, 700), @fontsource/plus-jakarta-sans (400, 500, 600), and @fontsource/jetbrains-mono (400, 500) in src/main.tsx and map them in tailwind.config.js to font-serif, font-sans, and font-mono.
  - Download the 3 VibeFather-generated WebP architectural photographs listed in Assets into public/images/ (cliffside-sanctuary-hero.webp, travertine-pavilion-suite.webp, thermal-bathhouse-courtyard.webp) and reference them via relative ./images/<file> paths; document all three in ASSETS.md.
  - Centralize all brand variables, 12 slide headlines, speaker notes, peer benchmarks, topographic contour zones, material FF&E swatches, circadian wellness steps, RevPAR defaults, 5-year IRR scenarios, and capital stack tranches inside a single typed src/content.ts module.
  - Implement a clean @media print stylesheet with @page { size: 16in 9in; margin: 0; } and print-color-adjust: exact that hides interactive HUD chrome and renders a dedicated off-screen print stack of all 12 slides (one crisp 16:9 slide per page with break-after: page).
  - Honor prefers-reduced-motion: reduce by disabling slide glide transforms and animated chart transitions while keeping every interactive control, photo, and SVG diagram immediately visible.

## Variables
- [BRAND] — Sanctuary Resort Name (default: "Solara Sanctuary"). Fictional luxury coastal eco-resort name used across slides, cover crest, and financial models.
- [REGION] — Coastal Geography (default: "Cycladic Coast"). Coastal region or peninsula name displayed on cover, thesis, and site topography slides.
- [SUBTITLE] — Monograph Cover Subtitle (default: "A 38-Key Cliffside Limestone Eco-Resort & Thermal Retreat"). Concise architectural positioning line shown on Slide 01.
- [SPONSOR_GROUP] — Development Sponsor Entity (default: "Aurelia Coastal Partners"). Fictional hospitality investment sponsor name shown on capital stack and closing offering slides.
- [CONTACT_EMAIL] — Investor Relations Email (default: "ir@solara-sanctuary.example"). Fictional investor relations inquiry address displayed on Slide 12.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/luxury-eco-resort-investment-pitch-deck in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/luxury-hospitality-resort-pitch-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/luxury-hospitality-resort-pitch-deck · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
