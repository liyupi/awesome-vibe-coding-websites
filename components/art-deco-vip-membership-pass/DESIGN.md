---
name: "Art Deco VIP Membership Pass"
rounded: "full"
colors:
  deep_obsidian_emerald: "#0B1211"
  lacquered_emerald_card: "#0F1B18"
  champagne_gold_foil: "#D8B25C"
  antique_brass_accent: "#A9853B"
  luminary_pale_gold: "#F0DCAA"
  ivory_champagne_ink: "#F7F3E8"
  muted_sage_brass: "#96A39B"
  velvet_obsidian_chrome: "#121C1A"
typography:
  brand_title_tier_headlines_engraved_member_name_art_deco_crest_numerals: { family: "Cinzel", weights: [500, 600, 700] }
  member_privileges_list_tier_switcher_pills_flip_pass_button_controls_ui: { family: "Inter", weights: [400, 500, 600] }
  pass_serial_number_verification_token_exported_tsx_code: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Full-bleed 100dvh centered flexbox studio stage displaying ONE compact vertical Art Deco pass assembly: top segmented tier switcher ('Patron', 'Founder', 'Luminary'), centered horizontal VIP pass card (width clamp(340px, 36vw, 480px), aspect-ratio 1.586/1 ≈ 468px×295px on desktop), and subtle 'Flip Pass' pill 18px below, leaving generous uniform #0B1211 emerald-obsidian gallery whitespace around all sides. Mobile 390x844 renders pass cleanly at calc(100vw - 24px) (~366px×236px) with legible reverse privileges + crisp vector QR and 0px horizontal overflow. Outer bottom-right corner chrome pins strictly at 16px inset (bottom-4 right-4)."
radius: "16px precision chamfered-feel card corners cradling crisp stepped rectangular inner Art Deco double-gold borders; 9999px segmented tier pills, Flip Pass button, and bottom-right corner chrome capsule; 8px gilded QR emblem frame."
---

# Art Deco VIP Membership Pass — Design System

## Overview
A Pure Studio Stage standalone UI component for [BRAND] centered on a uniform deep obsidian-emerald solid canvas (#0B1211) with zero permanent headers, navbars, marketing hero copy, sidebars, or footers. Presents ONE gilded Art Deco digital membership pass card framed with stepped double champagne-gold borders (#D8B25C), an original geometric sunburst SVG crest, real pointer-reactive 3D tilt + anisotropic brass specular sheen, an interactive tier switcher ('Patron', 'Founder', 'Luminary'), and a smooth 180-degree 3D perspective card flip revealing tier-specific member privileges plus a crisp custom vector QR emblem on the reverse face, accompanied by soft gesture-gated Web Audio harp plucks. Audio mute, Controls popover (Auto-Sheen Shimmer toggle, Flip Face button, Reset to Founder), and a copyable shadcn/Tailwind + React TypeScript Code drawer sit neatly inside ONE collapsed bottom-right floating corner capsule carrying data-vf-stage-chrome on its outer fixed wrapper.

- Audience: Luxury hospitality brands, private clubs, boutique cultural institutions, and design engineers crafting collector-grade digital membership passes in React and Tailwind CSS.
- Tone: Architectural Art Deco luxury, champagne-gold metallic refinement, lacquered emerald depth, and ceremonial tactile poise.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Deep Obsidian Emerald** `#0B1211` — Uniform 100dvh pure solid studio stage canvas
- **Lacquered Emerald Card** `#0F1B18` — Art Deco membership pass front and reverse lacquer surface
- **Champagne Gold Foil** `#D8B25C` — Stepped double Art Deco borders, sunburst SVG crest, active tier ring, and vector QR accents
- **Antique Brass Accent** `#A9853B` — Secondary stepped inner hairline, corner ziggurat depth, and muted metallic rules
- **Luminary Pale Gold** `#F0DCAA` — Anisotropic brass sheen highlight peak, engraved serif titles, and Luminary tier accent
- **Ivory Champagne Ink** `#F7F3E8` — Member name, privilege text, and active switcher label (>13:1 contrast)
- **Muted Sage Brass** `#96A39B` — Secondary pass subtitle, inactive tier labels, and helper captions (>5.8:1 contrast)
- **Velvet Obsidian Chrome** `#121C1A` — Tier switcher track, Flip Pass pill, and bottom-right corner chrome capsule

## Typography
- **Brand title, tier headlines, engraved member name & Art Deco crest numerals** — Cinzel (OFL), weights 500/600/700. Self-host the font files.
- **Member privileges list, tier switcher pills, Flip Pass button & Controls UI** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **Pass serial number, verification token & exported TSX code** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Full-bleed 100dvh centered flexbox studio stage displaying ONE compact vertical Art Deco pass assembly: top segmented tier switcher ('Patron', 'Founder', 'Luminary'), centered horizontal VIP pass card (width clamp(340px, 36vw, 480px), aspect-ratio 1.586/1 ≈ 468px×295px on desktop), and subtle 'Flip Pass' pill 18px below, leaving generous uniform #0B1211 emerald-obsidian gallery whitespace around all sides. Mobile 390x844 renders pass cleanly at calc(100vw - 24px) (~366px×236px) with legible reverse privileges + crisp vector QR and 0px horizontal overflow. Outer bottom-right corner chrome pins strictly at 16px inset (bottom-4 right-4).
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% pure code inline SVG Art Deco stepped double-border frame, original geometric 16-ray sunburst SVG crest, deterministic custom vector QR emblem, and Lucide vector icons — zero external images or CDN assets.

## Shapes
- Border radius: 16px precision chamfered-feel card corners cradling crisp stepped rectangular inner Art Deco double-gold borders; 9999px segmented tier pills, Flip Pass button, and bottom-right corner chrome capsule; 8px gilded QR emblem frame. (token: `full`)

## Components
- Deep Obsidian-Emerald Pure Studio Stage (min-h-[100dvh] w-full bg-[#0B1211] flex items-center justify-center p-3 sm:p-8 overflow-x-hidden relative.)
- Interactive Tier Switcher (Patron · Founder · Luminary) (mb-5 inline-flex items-center p-1 rounded-full bg-[#121C1A] border border-[#D8B25C]/28 gap-1.)
- 3D Flip Gilded Art Deco Pass Card (Sunburst Front & Privileges + Vector QR Reverse) (relative w-[min(468px,calc(100vw-24px))] aspect-[1.586/1] [perspective:1400px] cursor-pointer.)
- Corner Stage Chrome Pill, Controls & Copyable TSX Drawer (data-vf-stage-chrome) (Outer wrapper carries data-vf-stage-chrome with fixed bottom-4 right-4 z-30; Controls popover fixed bottom-[62px] right-4 w-[296px] max-w-[calc(100vw-24px)]; Code drawer fixed inset-y-0 right-0 w-full max-w-[540px] z-50.)

## Do's and Don'ts
- Don't: Do NOT omit the exact HTML attribute data-vf-stage-chrome on the outer fixed bottom-right floating corner chrome wrapper (pinned at fixed bottom-4 right-4).
- Don't: Do NOT render any permanent top navbar, membership portal header, marketing hero copy, sidebar, or page footer outside the centered VIP pass assembly.
- Don't: Do NOT paint viewport-wide radial gradients, repeating wallpaper patterns, or edge vignettes touching the perimeter of the #0B1211 obsidian-emerald stage; keep the outer viewport strictly uniform solid #0B1211.
- Don't: Do NOT render any 'VibeFather' or 'Template by VibeFather' credit text, badge, or link anywhere in the live UI — omit [CREDIT] rendering on this pure-stage standalone component.
- Don't: Do NOT display any calendar years (e.g. 2024, 2025, 2026), 'Member Since 202X', or expiration dates anywhere on the front or reverse of the pass.
- Don't: Do NOT use external QR code image APIs or third-party SVG emblems; render both the sunburst crest and the deterministic vector QR emblem cleanly in inline SVG.
- Don't: Do NOT make external network requests, load CDN fonts, or import external audio files; synthesize harp clicks via gesture-gated Web Audio API and bundle fonts locally with Vite base: './' and build.sourcemap: false.
- Don't: Do NOT allow unreadable reverse text, backface Z-fighting, or horizontal overflow at 390x844 mobile or 1440x900 desktop.
- Don't: Do NOT import demo chrome inside ArtDecoPassCard.tsx or the exported Copy TSX snippet.

## Motion
- Pointer-reactive 3D tilt & anisotropic brass sheen: 60fps damped perspective tilt (±8 deg) paired with a smoothly sliding diagonal champagne-gold anisotropic foil reflection across both borders and lacquer.
- 3D perspective card flip: 680ms cubic-bezier(0.22, 1, 0.36, 1) Y-axis 180-degree rotation with subtle depth lift and clean backface visibility swap between sunburst front and privileges + vector QR reverse.
- Tier foil morph: 320ms smooth color-variable interpolation shifting foil luster, active pill indicator, serial readout, and privileges across Patron, Founder, and Luminary.
- Harp click Web Audio: gesture-gated soft plucked harmonic chord on tier selection and resonant flip chime on 3D card turn.
- Reduced-motion compliance: under prefers-reduced-motion: reduce, pointer tilt and ambient sheen sweep disable cleanly and card flip resolves crisply.

## Imagery
100% pure code inline SVG Art Deco stepped double-border frame, original geometric 16-ray sunburst SVG crest, deterministic custom vector QR emblem, and Lucide vector icons — zero external images or CDN assets.

## Tone
Architectural Art Deco luxury, champagne-gold metallic refinement, lacquered emerald depth, and ceremonial tactile poise.

---
— Prompt by VibeFather · https://vibefather.ai/t/art-deco-vip-membership-pass · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
