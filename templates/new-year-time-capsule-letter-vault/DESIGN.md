---
name: "New Year Time Capsule Letter Vault"
rounded: "full"
colors:
  sunlit_atelier_parchment: "#F2EAE0"
  heirloom_cotton_rag: "#FBF7F0"
  antique_walnut_blotter: "#2A1F19"
  archival_slate_ink: "#5A4B3F"
  burnished_brass: "#B98A3E"
  champagne_specular: "#E7CA8B"
  imperial_vermilion_wax: "#A42828"
  botanical_verdigris: "#2E5848"
  linen_hairline: "#D8C9B6"
typography:
  stationery_crest_titles_letter_salutation_handwritten_feel_italic_letter_prose_ceremonial_headlines: { family: "Cormorant Garamond", weights: [400, 500, 600, 700] }
  studio_navigation_inspector_tabs_promise_editor_controls_modal_settings: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  brass_combination_dial_numerals_dynamic_countdown_digits_vault_serial_numbers_hash_status: { family: "IBM Plex Mono", weights: [400, 500, 600] }
spacing: "Balanced atelier desk layout (`max-w-[1320px] mx-auto px-4 sm:px-6 lg:px-8`) with a slim 60px top brass-accented bar and an asymmetric 12-column desk stage (7 columns for the heirloom cotton letter folio on a stitched walnut blotter mat, 5 columns for the mechanical brass combination dial & compact craft console) so both the letter and brass vault dial fit generously above the fold at 1440x900 and stack naturally with 20px vertical rhythm at 390x844 mobile."
radius: "Stationery-authentic precision: subtle 2px deckle-bordered paper corners on the cotton letter folio, 16px chamfered walnut vault cabinet shell, full circular 9999px rotary brass dial and organic molten wax seal silhouette, and 8px recessed brass-framed form controls."
---

# New Year Time Capsule Letter Vault — Design System

## Overview
Build [BRAND], a museum-grade heirloom mechanical brass-dial New Year time capsule & letter-to-future-self vault studio. Visitors compose a heartfelt letter, three structured annual promises, and keepsake intention tags on procedural cotton rag stationery, stamp a molten gold or vermilion wax seal with custom engraved emblems, spin an interactive tactile rotary brass combination dial with procedural Web Audio safe clicks to seal and lock the vault, share the complete sealed capsule via a self-contained #capsule= URL hash with live dynamic countdown and ceremonial wax-break unseal animation, and export a print-ready 2x PNG keepsake card or clean @media print heirloom letter.

- Audience: Thoughtful gift-givers, journalers, couples, families, and creative studios crafting an unforgettable digital New Year letter-to-future-self keepsake or interactive time-locked greeting.
- Tone: Quiet luxury bookbinder and horological atelier — warm sunlit cotton rag paper, stitched dark walnut leather blotter, anisotropic brushed brass hardware, molten sealing wax, and deeply human, unhurried prose.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Sunlit Atelier Parchment** `#F2EAE0` — Primary sunlit studio desk surface and outer page canvas
- **Heirloom Cotton Rag** `#FBF7F0` — Primary tactile deckle-edge stationery sheet and printable letter surface
- **Antique Walnut Blotter** `#2A1F19` — Stitched leather desk blotter accents, vault housing bevel, and primary high-contrast ink
- **Archival Slate Ink** `#5A4B3F` — Ruled line labels, secondary stationery metadata, and control captions (WCAG AA)
- **Burnished Brass** `#B98A3E` — Interactive rotary combination dial ring, engraved nameplate, tumbler clasps, and gold wax base
- **Champagne Specular** `#E7CA8B` — Metallic brushed-brass specular highlight, foil hairline rules, and engraved dial ticks
- **Imperial Vermilion Wax** `#A42828` — Glossy molten sealing wax stamp, ribbon accent, and primary ceremonial Seal CTA
- **Botanical Verdigris** `#2E5848` — Kept-promise verification stamp, forest wax preset, and unlock ready indicator
- **Linen Hairline** `#D8C9B6` — Subtle cotton sheet borders, ruled stationery lines, and hairline control dividers

## Typography
- **Stationery crest titles, letter salutation, handwritten-feel italic letter prose, ceremonial headlines** — Cormorant Garamond (OFL), weights 400/500/600/700. Self-host the font files.
- **Studio navigation, inspector tabs, promise editor controls, modal settings** — Plus Jakarta Sans (OFL), weights 400/500/600/700. Self-host the font files.
- **Brass combination dial numerals, dynamic countdown digits, vault serial numbers, hash status** — IBM Plex Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Balanced atelier desk layout (`max-w-[1320px] mx-auto px-4 sm:px-6 lg:px-8`) with a slim 60px top brass-accented bar and an asymmetric 12-column desk stage (7 columns for the heirloom cotton letter folio on a stitched walnut blotter mat, 5 columns for the mechanical brass combination dial & compact craft console) so both the letter and brass vault dial fit generously above the fold at 1440x900 and stack naturally with 20px vertical rhythm at 390x844 mobile.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% bespoke procedural SVG and HTML5 Canvas artisanal surfaces: procedural cotton rag paper grain via subtle inline SVG feTurbulence filter overlay, blind-debossed double-rule stationery border, anisotropic conic-gradient brushed brass combination safe dial with 36 engraved vernier ticks and knurled outer rim, organic hand-poured molten wax seal shapes with specular sheen and 5 crisp vector relief emblems (North Star, Laurel Wreath, Hourglass, Wax Rose, Maritime Compass), stitched dark walnut leather desk blotter texture, and an offline 2x Canvas archival PNG compositor. Zero stock photography, zero external CDN images, zero clipart.

## Shapes
- Border radius: Stationery-authentic precision: subtle 2px deckle-bordered paper corners on the cotton letter folio, 16px chamfered walnut vault cabinet shell, full circular 9999px rotary brass dial and organic molten wax seal silhouette, and 8px recessed brass-framed form controls. (token: `full`)

## Components
- Atelier Masthead & Ceremonial Stage Switcher (Sticky top bar (`max-w-[1320px] mx-auto px-4 sm:px-6 h-15 flex items-center justify-between gap-3`) collapsing cleanly on 390px mobile into a compact brand + sound/export top row and full-width 3-stage pill strip below with >= 44px tap targets.)
- Heirloom Cotton Stationery Folio (Compose Stage Left) (7-column primary stage on desktop (`lg:col-span-7`) maintaining authentic vertical letter proportion with subtle layered edge sheets underneath; full-width responsive paper sheet on 390px mobile with comfortable 16px+ serif body typography.)
- Interactive Mechanical Brass Combination Dial & Vault Console (Compose Stage Right) (5-column companion instrument column (`lg:col-span-5`) sticky on desktop so the brass dial stays beside the letter while scrolling; stacks smoothly below the letter on 390px mobile with touch-action: none on the dial ring and accessible stepper buttons.)
- Sealed Vault & Ceremonial Wax-Break Unlock Stage (Centered ceremonial showcase (`max-w-3xl mx-auto py-4`) keeping the sealed envelope, dynamic countdown, share link, and unlock trigger cleanly framed within a single desktop viewport and compact mobile column.)
- Unsealed Keepsake Reader, Promise Check-In & 2x PNG / Print Export Studio (Centered archival reading desk (`max-w-4xl mx-auto`) with clean action bar below; Export Modal uses a balanced 2-column preview + download specs grid on desktop and vertical stack on mobile.)

## Do's and Don'ts
- Don't: NEVER hardcode any four-digit calendar year (no 20xx numerals) or fixed calendar month-day strings anywhere in page titles, stationery crests, letter presets, countdown displays, PNG exports, or print views; compute every unlock countdown dynamically from new Date() using evergreen phrasing ('Next New Year Midnight', 'Unlocks in 365 Days', 'New Chapter').
- Don't: NEVER mention or imitate real stationery houses, watchmakers, luxury fashion labels, or recognizable commercial hardware silhouettes.
- Don't: NEVER load external Google Fonts CDN links, stock photography, remote audio MP3/WAV files, or backend APIs; synthesize every paper texture, brass dial surface, 2x PNG keepsake, and Web Audio foley sound offline in code.
- Don't: NEVER make the rotary brass combination dial unusable on touch or keyboard devices: support pointer drag rotation, scroll wheel nudges, keyboard Left/Right arrows, AND explicit tactile '-' / '+' pin steppers.
- Don't: NEVER break #capsule= URL sharing on malformed hashes or long UTF-8 letters: safely decode with try/catch fallback to the default heirloom letter and keep URL payloads compact.
- Don't: NEVER leave UI toolbars, modals, or buttons visible inside the 2x PNG keepsake export or @media print output.
- Don't: NEVER ship source maps (`build.sourcemap: false`), absolute root asset paths (`base: './'`), horizontal overflow at 390px mobile, or console errors.

## Motion
- Interactive rotary brass combination dial responds smoothly to circular pointer drag, mouse wheel nudges, and keyboard arrow keys with spring-damped rotational inertia and discrete 10-degree vernier detent snapping (00 to 35).
- Sealing the time capsule executes a 680ms ceremonial sequence: molten wax stamp presses down with tactile compression spring, brass locking pins slide home into the 3 tumbler slots, and the folio folds smoothly into the sealed archival envelope.
- Ceremonial Unseal animation fractures the molten SVG wax seal along three bespoke crack paths with subtle drifting gold-leaf motes, opens the beveled envelope flap using 3D rotateX perspective spring physics, and unfurls the letter sheet.
- Live tabular-nums countdown ticks crisply every second with subtle brass pulse on seconds while staying completely calm under prefers-reduced-motion.
- All spring motions, wax fracture bursts, and envelope 3D folds gracefully degrade to instant crisp crossfades when prefers-reduced-motion: reduce is active.

## Imagery
100% bespoke procedural SVG and HTML5 Canvas artisanal surfaces: procedural cotton rag paper grain via subtle inline SVG feTurbulence filter overlay, blind-debossed double-rule stationery border, anisotropic conic-gradient brushed brass combination safe dial with 36 engraved vernier ticks and knurled outer rim, organic hand-poured molten wax seal shapes with specular sheen and 5 crisp vector relief emblems (North Star, Laurel Wreath, Hourglass, Wax Rose, Maritime Compass), stitched dark walnut leather desk blotter texture, and an offline 2x Canvas archival PNG compositor. Zero stock photography, zero external CDN images, zero clipart.

## Tone
Quiet luxury bookbinder and horological atelier — warm sunlit cotton rag paper, stitched dark walnut leather blotter, anisotropic brushed brass hardware, molten sealing wax, and deeply human, unhurried prose.

---
— Prompt by VibeFather · https://vibefather.ai/t/new-year-time-capsule-letter-vault · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
