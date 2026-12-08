# Fine Dining Culinary Concept Deck

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A 12-slide 16:9 interactive hospitality investor pitch deck for [BRAND] ([CITY_LOCATION]), an intimate [SEAT_COUNT]-seat seasonal tasting-menu dining room led by Chef-Founder [CHEF_NAME]. Editorial fine-dining palette alternating rich smoked espresso (#161210), warm parchment linen (#F6F1E7), burnished brass (#B8925A), and botanical olive (#4B5D45), anchored by 4 original Nano Banana photographs downloaded from https://media.vibefather.ai/assets/439dd089-6a02-4ff4-b7cf-45502766339f/. 12 crisp 16:9 slides with museum-like restraint: (01) Cover Plate using culinary-hero-tasting-plate.webp (sculptural stoneware course on right third, poetic Cormorant Garamond serif title [BRAND] + subtitle on shadowed left); (02) Culinary Thesis & Regional Terroir Philosophy; (03) Spatial Experience & 12-Seat Hearth Counter featuring culinary-chefs-counter-interior.webp + acoustic/lighting cues; (04) Seasonal Micro-Sourcing & Foraging Network featuring culinary-raw-seasonal-ingredients.webp + 4-season farm radius metrics; (05) Nine-Course Tasting Progression (structured act-by-act menu arc with pacing cadence); (06) Cellar & Zero-Proof Pairing Program featuring culinary-sommelier-glassware-cellar.webp + 68% pairing margin callout; (07) Interactive Seat-Turn & Unit Economics Model (GENUINELY INTERACTIVE: live sliders for Counter Seats 10-20, Tasting Price $180-$320, Pairing Attach Rate 40%-85%, and Service Nights/Week 4-6 dynamically recalculating Annual Gross Revenue, Prime Cost %, Annual EBITDA, and Investor Payback Months with a live SVG revenue-mix stacked bar); (08) Capital Allocation & Build-Out Budget (Kitchen Hearth, Travertine Millwork, Cellar Inventory, Working Capital SVG breakdown); (09) Leadership & Culinary Pedigree (invented roles for [CHEF_NAME], Beverage Director, and General Manager); (10) Pre-Opening Milestones & Founding Members Club (Phase 01-04 without calendar years); (11) Offering Structure & Investor Hospitality Privileges (target raise, preferred return, private salon buyout credits); (12) Closing Private Tasting Invitation ([CONTACT_EMAIL]). Complete keyboard (Left/Right/Space/Home/End), touch swipe, bottom progress rail, G slide overview grid, N speaker notes + live timer, F fullscreen, and @media print 1-slide-per-page PDF export.

- Audience: Chef-founders, Michelin-tier hospitality groups, boutique restaurant investors, and culinary concept developers pitching new tasting-menu venues.
- Goal: Deliver a tactile, seductive, financially credible 16:9 culinary investor pitch deck that balances fine-dining photography with live restaurant unit economics.
- Tone: Intimate, poetic, commercially sharp — World's 50 Best monograph meets disciplined hospitality private equity.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/cormorant-garamond (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/ibm-plex-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts.
  - Import @fontsource/cormorant-garamond (400, 500, 600, 700), @fontsource/inter (400, 500, 600), and @fontsource/ibm-plex-mono (400, 500) in src/main.tsx.
  - Download all 4 culinary photographs from https://media.vibefather.ai/assets/439dd089-6a02-4ff4-b7cf-45502766339f/ into public/images/ and reference via ./images/*.webp — never hotlink.
  - Author @media print rules in src/index.css with @page { size: 16in 9in; margin: 0; } printing exactly one clean 16:9 slide per page with UI controls hidden.
  - Centralize all 12 slides, speaker notes, menu progression, and interactive financial model defaults in src/content.ts.

## Variables
- [BRAND] — Restaurant concept name (default: "Hearth & Marrow"). Fictional seasonal fine-dining concept name
- [CITY_LOCATION] — Neighborhood and city (default: "Cobble Hill · Brooklyn"). Venue neighborhood and city
- [CHEF_NAME] — Chef-founder name (default: "Soren Lindqvist"). Fictional executive chef name
- [SEAT_COUNT] — Counter seat capacity (default: "14"). Intimate counter seat number
- [CONTACT_EMAIL] — Investor relations email (default: "partners@hearthmarrow.example"). Fictional hospitality contact email
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/fine-dining-culinary-concept-deck in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/fine-dining-culinary-concept-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/fine-dining-culinary-concept-deck · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
