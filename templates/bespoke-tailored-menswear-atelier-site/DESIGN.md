---
name: "Bespoke Tailored Menswear Atelier Site"
rounded: "none"
colors:
  gallery_chalk: "#F8F7F4"
  atelier_obsidian: "#111111"
  worsted_charcoal: "#2B2B2E"
  sartorial_oxblood: "#7A1F2B"
  champagne_chalk: "#C5A87A"
  slate_silver: "#6B6B70"
  pattern_hairline: "#DCD9D2"
typography:
  runway_display_serif: { family: "Bodoni Moda", weights: [400, 500, 600, 700] }
  architectural_ui_sans: { family: "Inter", weights: [400, 500, 600] }
  look_numbers_gsm_weights_and_measurements: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "Razor-disciplined runway lookbook grid with max-w-[1360px] container, 24px mobile / 48px desktop margins, sharp 1px Pattern Hairline (#DCD9D2) structural framing, and generous 96px–128px editorial chapter cadence."
radius: "Pure architectural precision: 0px sharp corners on editorial lookbook frames, swatch boards, and architectural dividers; 2px micro-bevels on form inputs and spec badges; no soft bubbly pill cards."
---

# Bespoke Tailored Menswear Atelier Site — Design System

## Overview
A high-fashion bespoke menswear tailoring house flagship designed in a sharp Runway Lookbook aesthetic. Features bespoke full-bleed editorial suit and cloth photography, an interactive wool/cashmere fabric swatch loupe inspector, a live lapel and interior monogram configurator, a numbered lookbook dossier, and a private fitting appointment booking flow.

- Audience: Bespoke menswear clients, executives commissioning tailored wardrobes, grooms, stylists, and luxury textile connoisseurs.
- Tone: Razor-sharp, authoritative, unhurried, and architectural—evoking European and Milanese pattern-cutting rooms in crisp monochrome with silk-lining warmth.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Gallery Chalk** `#F8F7F4` — Primary stark runway-editorial paper ground
- **Atelier Obsidian** `#111111` — Primary high-contrast headlines, razor borders, dark editorial bands, and primary buttons
- **Worsted Charcoal** `#2B2B2E` — Secondary dark swatch workbench and jacket specification cards
- **Sartorial Oxblood** `#7A1F2B` — Signature silk-lining crimson accent in hero collection index, active lapel trim, and stitch markers
- **Champagne Chalk** `#C5A87A` — Secondary warm tailor-chalk accent in hero hairline rule, monogram thread highlight, and brass indices
- **Slate Silver** `#6B6B70` — Lookbook figure numbers, GSM telemetry, and secondary captions
- **Pattern Hairline** `#DCD9D2` — Crisp 1px editorial grid borders

## Typography
- **Runway display serif** — Bodoni Moda (OFL), weights 400/500/600/700. Self-host the font files.
- **Architectural UI sans** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **Look numbers, GSM weights, and measurements** — JetBrains Mono (OFL), weights 400/500. Self-host the font files.

## Layout
- Spacing system: Razor-disciplined runway lookbook grid with max-w-[1360px] container, 24px mobile / 48px desktop margins, sharp 1px Pattern Hairline (#DCD9D2) structural framing, and generous 96px–128px editorial chapter cadence.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: Three unified high-fashion studio editorial photographs downloaded locally into public/images/: hero.webp (16:9 double-breasted charcoal tailored jacket on matte torso bust in stark sunlit gallery), cloth.webp (4:3 draped worsted wool, herringbone, camel flannel, and oxblood silk bolts with brass shears), and atelier.webp (4:3 sunlit chalk-plaster fitting salon with blackened-steel mirror and basted suit forms).

## Shapes
- Border radius: Pure architectural precision: 0px sharp corners on editorial lookbook frames, swatch boards, and architectural dividers; 2px micro-bevels on form inputs and spec badges; no soft bubbly pill cards. (token: `none`)

## Components
- Runway Masthead Header (Sticky 72px full-width masthead in Gallery Chalk (#F8F7F4/95) with 1px solid Atelier Obsidian bottom rule.)
- Runway Lookbook Editorial Hero (Asymmetric 12-column magazine-grid hero separated by 1px architectural hairlines, ensuring the hero tailoring photograph commands the first viewport cleanly.)
- Interactive Wool & Cashmere Fabric Swatch Loupe Inspector (Dark Worsted Charcoal (#2B2B2E) full-bleed workbench band with Gallery Chalk text: 5 cols swatch list + cloth.webp inset / 7 cols interactive optical loupe viewport and JetBrains Mono fabric dossier.)
- Custom Lapel, Lining & Monogram Jacket Configurator (12-column Gallery Chalk split framed by 1px Pattern Hairlines (6 cols structured selectors / 6 cols architectural schematic & live monogram pocket preview).)
- The Three-Fitting Atelier Process & Salon Lookbook (12-column asymmetric gallery spread (7 cols atelier.webp at 4:3 with FIG. 03 caption / 5 cols numbered fitting dossier).)
- Private Fitting Booking Drawer, Atelier FAQ & Obsidian Footer (12-column FAQ ledger above a razor-clean 4-column obsidian runway footer; 440px slide-over fitting drawer.)

## Do's and Don'ts
- Don't: Do not connect any backend, appointment API, or payment gateway; store bespoke jacket configs and fitting dossiers purely in React state and localStorage.
- Don't: Do not load Google Fonts or hotlink stock photography from Unsplash, Pexels, or Pixabay; download all 3 bespoke .webp photographs locally into public/images/ and document them in ASSETS.md.
- Don't: Do not emit source maps or root-relative URLs (/images/...); always use relative paths (./images/hero.webp) and Vite base: './'.
- Don't: Do not show calendar dates or years anywhere on collection labels, lookbooks, or footers.
- Don't: Do not reference real European heritage tailoring houses, trademarked cloth mills, recognizable runway models, or retail discount banners.
- Don't: Do not hide sections with clip-path or opacity: 0 waiting on IntersectionObserver; keep all content visible by default.
- Don't: Do not mention VibeFather in site copy except the optional [CREDIT] footer link.

## Motion
- Real-time pointer-tracking circular Optical Loupe (2.6× zoom magnifier ring with crosshair reticle) inside the fabric swatch inspector, plus an accessible keyboard/touch focus toggle for mobile.
- Crisp 240ms transition when switching lapel silhouettes, button stances, and silk lining shades in the bespoke jacket preview SVG.
- Smooth 300ms right-docked Private Fitting Dossier drawer with clean confirmation state.
- Strict prefers-reduced-motion compliance keeping all sections immediately visible.

## Imagery
Three unified high-fashion studio editorial photographs downloaded locally into public/images/: hero.webp (16:9 double-breasted charcoal tailored jacket on matte torso bust in stark sunlit gallery), cloth.webp (4:3 draped worsted wool, herringbone, camel flannel, and oxblood silk bolts with brass shears), and atelier.webp (4:3 sunlit chalk-plaster fitting salon with blackened-steel mirror and basted suit forms).

## Tone
Razor-sharp, authoritative, unhurried, and architectural—evoking European and Milanese pattern-cutting rooms in crisp monochrome with silk-lining warmth.

---
— Prompt by VibeFather · https://vibefather.ai/t/bespoke-tailored-menswear-atelier-site · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
