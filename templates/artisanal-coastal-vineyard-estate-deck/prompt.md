# Artisanal Coastal Vineyard Estate Deck

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A 10-slide 16:9 interactive Mediterranean coastal organic vineyard & carved-limestone cellar prospectus deck anchored by four sun-drenched and twilight photographs, keyboard/touch/grid navigation, collapsible presenter speaker notes, an interactive Single-Parcel Terroir Map slide, a Vessel Aging Comparator slide, a Collector Allocation Calculator slide, and full-deck PDF Print export.

- Audience: Fine-wine collectors, sommelier buyers, hospitality partners, and agricultural estate investors reviewing a boutique coastal vineyard and cellar allocation.
- Goal: Present terroir provenance, architectural cellar craft, and scarce allocation economics inside a tactile, cinema-grade 16:9 browser deck.
- Tone: Sun-warmed, restrained, agricultural yet architectural—rooted in chalk soil, sea salt wind, clay amphorae, and patient low-intervention craft.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/cormorant-garamond (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/ibm-plex-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist`. No backend, no server code, no external APIs.
- Setup:
  - npm install

## Variables
- [BRAND] — Vineyard estate name (default: "Tenuta Calce"). Invented Mediterranean organic coastal vineyard estate
- [ESTATE_REGION] — Coastal wine region (default: "Ligurian Limestone Coast"). Mediterranean coastal hills or maritime ridge
- [WINEMAKER] — Estate vigneron (default: "Elena Moretti, Estate Vigneron"). Invented head winemaker name and title
- [CASE_ALLOCATION_PRICE] — Six-bottle allocation price (default: "$780"). Starting price for a 6-bottle collector wooden case
- [RELEASE_LABEL] — Prospectus release label (default: "Release IX · Collector & Partner Deck"). Timeless harvest release label (no calendar year)
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/artisanal-coastal-vineyard-estate-deck in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/artisanal-coastal-vineyard-estate-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/artisanal-coastal-vineyard-estate-deck · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
