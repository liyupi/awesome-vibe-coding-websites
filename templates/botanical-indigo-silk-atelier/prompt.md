# Botanical Indigo Silk Atelier

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Luminous botanical dye-house monograph for [BRAND], a fictional living-vat natural indigo and plant-dyed raw silk textile atelier in [DYE_VALLEY]. Opens into a sunlit timber-courtyard hero anchored by three billowing hand-dyed ombré indigo-to-ivory raw silk panels drying on bamboo poles (./images/hero-indigo-silk-courtyard.webp) with calm sunlit lime-plaster wall negative space on the left framing Fraunces display typography, vat fermentation specs, and primary actions to the Interactive Vat Immersion Chromatic Studio and Swatch Folio Drawer. Flows through a Signature Interactive Living Vat Immersion & Mordant Chromatic Studio (select Botanical Dyestuff Fermented Sukumo Indigo / Rubia Madder Root / Reseda Weld & Walnut Husk, Silk Weave Raw Tussah Slub / 16-Momme Habotai / Heavy Silk Noil, drag an Immersion Dip Count slider from 1 to 12 dips, and toggle Mordant Bath Pure Spring Water / Alum & Oak Gall / Ferrous Iron Shift while live-rendering a dual SVG Botanical Chromatic Visualizer showing (1) Sequential Multi-Dip Swatch Progression Strip Dip 1 → Dip N and (2) CIELAB Lightness L* & Chroma C* Shift Curve alongside momme silk weight, vat oxidation cycles, and per-meter dyeing rate with 'Add Swatch Recipe to Folio' persisted in localStorage), a Three-Plate Natural Chromatic Silk Collection (Raw Tussah Indigo Ombré Weave Macro, Madder Terracotta & Weld Ochre Folded Silk Bolts, Sunlit Granite Courtyard Spring-Water Rinse), a Living Fermentation Vat & Botanical Harvest Protocol (./images/fermented-indigo-vat-foam.webp and ./images/botanical-dyestuffs-still-life.webp), and an Architectural Drapery & Sample Swatch Desk.

- Audience: Interior textile directors, couture ateliers, museum conservationists, and architectural acoustic drapery studios.
- Goal: Reveal the living organic depth of wood-ash fermented indigo and wild plant roots on raw tussah and habotai silk while converting designers into custom yardage commissions and sample swatch folios.
- Tone: Airy, poetic, tactile, botanical — sunlit courtyard breeze meets centuries-old natural vat chemistry.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/fraunces (OFL-1.1), @fontsource/dm-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts.
  - Import @fontsource/fraunces (400, 500, 600), @fontsource/dm-sans (400, 500, 600), and @fontsource/jetbrains-mono (400, 500) in src/main.tsx.
  - Keep all brand variables, 3 botanical dyestuffs with 1-12 dip color ramps and CIELAB L*/C* curves, 3 silk weaves, 3 mordant shifts, 3 textile collection plates, and 4 dye-house stages in src/content.ts.
  - Download all 6 generated photographs into public/images/ and reference via ./images/<file>.

## Variables
- [BRAND] — Botanical dye atelier name (default: "Vat & Gossamer"). Fictional botanical indigo and natural-dye silk atelier name
- [DYE_VALLEY] — Dye-house valley location (default: "Tokushima & Drôme"). Fictional natural dye-house locations
- [HERO_HEADLINE] — Hero headline (default: "Raw tussah silk steeped in living wood-ash indigo vats."). 8-10 word botanical natural-dye silk headline
- [SILK_BASE] — Starting per-meter silk price (default: "$185/m"). Starting hand-dyed architectural silk price per meter
- [DYE_EMAIL] — Swatch folio desk email (default: "vats@vatgossamer.example"). Fictional natural-dye silk atelier email
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/botanical-indigo-silk-atelier in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/botanical-indigo-silk-atelier?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/botanical-indigo-silk-atelier · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
