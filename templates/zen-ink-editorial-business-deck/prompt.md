# Zen Ink Editorial Business Deck

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Serene East-meets-West 12-slide 16:9 cultural brand & architectural strategy keynote for [BRAND], a fictional design house and cultural hospitality collective in [STUDIO_CITY]. Opens on a breathable unbleached xuan rice-paper canvas (#F5F1E8) framed by hairline sumi-ink rules, vertical mono slide index (01 / 12), cinnabar vermilion hanko seal emblem (#C13B2A), and restrained Cormorant Garamond display typography ([DECK_TITLE]). Flows cleanly across 12 uncrowded 16:9 presentation slides: (01) Cover Monograph with subtle animated ink-wash horizon SVG and deck metadata; (02) Cultural Thesis & The Case for Quiet Permanence; (03) Portfolio Architecture across 3 Pillars (Spatial Pavilions, Tactile Objects, Listening Rooms); (04) Audience & Collector Profile with clean SVG concentric proportion ring; (05) Material & Craft Sourcing Principles; (06) Spatial Design Grammar (asymmetric 2-column architectural elevation diagram in pure SVG); (07) Interactive Cultural Flagship & Spatial Cadence Simulator (toggle Format: Boutique Tea Pavilion / Urban Design Gallery / Multi-Floor Cultural House, adjust Exhibition Cycles per Year slider 2–8, and Hospitality Mix % slider 15%–60% to live-update an SVG architectural floorplate partition diagram, annual visitor capacity, and revenue-per-sqm yield curve); (08) Flagship Commissioning Economics & Payback Bridge; (09) Brand Experience Rituals (Arrival, Tactile Study, Tea Salon, Private Archive); (10) Strategic Expansion Phases (Phase I Anchor → Phase II Sister Cities → Phase III Monograph Press, zero calendar years); (11) Leadership & Studio Craft Advisors (monogram seals + roles); (12) Closing Seal, Inquiry Contact ([CONTACT_EMAIL]), and Print-to-PDF Action. Includes full presenter ergonomics: Arrow/Space/Home/End keys, touch swipe, subtle bottom hairline progress bar + slide counter, G thumbnail overview grid, N speaker notes drawer with Start/Pause live timer, F fullscreen toggle, and dedicated @media print CSS outputting exactly one clean 16:9 slide per landscape page.

- Audience: Cultural brand founders, architecture studios, luxury hospitality directors, museum curators, and design consultancies pitching patrons or partners.
- Goal: Deliver an extraordinary, calm, museum-grade East-meets-West interactive slide deck that stands radically apart from generic corporate PowerPoint templates while printing cleanly to 16:9 PDF.
- Tone: Poetic, disciplined, unhurried, architectural — Japanese xuan-paper quietude meets modern boardroom clarity.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/cormorant-garamond (OFL-1.1), @fontsource/dm-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts.
  - Import @fontsource/cormorant-garamond (400, 500, 600), @fontsource/dm-sans (400, 500, 600), and @fontsource/jetbrains-mono (400, 500) in src/main.tsx.
  - Download all 3 generated architectural photographs into public/images/ and reference via ./images/<file> (hero cover pavilion ./images/zen-pavilion-cedar-light.webp, material/craft plate ./images/sumi-ink-stone-xuan-paper.webp, guest ritual & tea salon plate ./images/quiet-tea-salon-stone-vessel.webp).
  - Keep all 12 slides' copy, metrics, interactive simulator presets, and speaker notes centralized in src/content.ts so presenters can customize the entire deck in minutes.
  - Include a dedicated @media print stylesheet (@page { size: 16in 9in landscape; margin: 0; }) rendering all 12 slides cleanly one per page with toolbar/controls hidden.

## Variables
- [BRAND] — Cultural house or studio name (default: "Kuro & Ma"). Fictional East-meets-West cultural brand or architecture studio name
- [DECK_TITLE] — Presentation title (default: "Spaces of Quiet Permanence"). 4-6 word poetic editorial keynote headline
- [STUDIO_CITY] — Anchor studio cities (default: "Kyoto · Zurich"). Fictional studio cities displayed on cover slide
- [TARGET_RAISE] — Capital or budget headline (default: "$6.4M Flagship Allocation"). Key capital or project allocation figure
- [CONTACT_EMAIL] — Partner desk email (default: "atelier@kuroma.example"). Fictional contact email on closing slide
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/zen-ink-editorial-business-deck in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/zen-ink-editorial-business-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/zen-ink-editorial-business-deck · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
