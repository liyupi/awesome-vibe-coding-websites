---
name: "Digital Business Card Vcard Designer"
colors:
  desk_slate: "#F3F2EE"
  panel_pure: "#FFFFFF"
  obsidian_card: "#141518"
  brass_foil: "#C6A15B"
  ink_primary: "#111317"
  hairline_gray: "#E3E1DA"
typography:
  cardholder_name_monogram_studio_title: { family: "Space Grotesk", weights: [500, 600, 700] }
  editor_controls_card_role_copy: { family: "Plus Jakarta Sans", weights: [400, 500, 600] }
  phone_numbers_urls_vcard_preview_qr_telemetry: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "Full-viewport split studio above the fold on 1440x900 desktop (370px left control column + spacious right 3D card workbench), stacking card-first on 390x844 mobile."
radius: "14px realistic physical card corners, 8px studio inputs and buttons."
---

# Digital Business Card Vcard Designer — Design System

Apply this design system to an existing project. It describes the look and feel only; for the full site, use prompt.md.

## Colors
- **desk-slate** `#F3F2EE` — Warm gallery workbench backdrop
- **panel-pure** `#FFFFFF` — Crisp left control rail & action toolbar
- **obsidian-card** `#141518` — Default Matte Obsidian card surface
- **brass-foil** `#C6A15B` — Warm metallic foil accent & active rings
- **ink-primary** `#111317` — Primary UI typography
- **hairline-gray** `#E3E1DA` — Fine 1px panel dividers

## Typography
- **Cardholder name, monogram & studio title** — Space Grotesk (OFL), weights 500/600/700. Self-host the font files.
- **Editor controls & card role copy** — Plus Jakarta Sans (OFL), weights 400/500/600. Self-host the font files.
- **Phone numbers, URLs, vCard preview & QR telemetry** — JetBrains Mono (OFL), weights 400/500. Self-host the font files.

## Spacing & shape
- Spacing: Full-viewport split studio above the fold on 1440x900 desktop (370px left control column + spacious right 3D card workbench), stacking card-first on 390x844 mobile.
- Radius: 14px realistic physical card corners, 8px studio inputs and buttons.

## Motion
- Smooth 3D Y-axis card flip (rotateY 180deg with preserve-3d and backface-visibility) plus subtle pointer tilt sheen on hover
- Instant material finish crossfade across Obsidian, Brushed Titanium, Swiss Cotton, and Deep Pine Linen

## Imagery
100% vector & procedural HTML5 Canvas 2D: realistic tactile card grain/foil gradients, live generated SVG QR matrix (pure TypeScript QR encoder or deterministic clean Reed-Solomon matrix), and clean geometric monogram emblems. Zero external images.

## Tone
Refined stationery & industrial craft—clean tactile surfaces, razor-sharp typography, and zero bloat.

---
— Prompt by VibeFather · https://vibefather.ai/t/digital-business-card-vcard-designer · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
