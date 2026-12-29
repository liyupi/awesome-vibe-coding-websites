---
name: "New Year Couple Memory Postcard Atelier"
rounded: "full"
colors:
  heirloom_linen_desk: "#F3ECE1"
  600gsm_warm_cotton_stock: "#FBF8F1"
  charcoal_letterpress_ink: "#231B16"
  embossed_champagne_foil: "#B88A3E"
  venetian_wax_crimson: "#A5382F"
  prussian_airmail_blue: "#2D4C64"
  botanical_pine_olive: "#4D6352"
  sepia_correspondence_slate: "#6A5B4F"
typography:
  refined_editorial_letterpress_serif_for_atelier_wordmark_gold_foil_postcard_front_title_and_print_sheet_headings: { family: "Cormorant Garamond", weights: [500, 600, 700] }
  expressive_fountain_pen_handwriting_for_salutation_personal_correspondence_letter_and_sender_signature: { family: "Caveat", weights: [500, 600, 700] }
  clean_warm_geometric_sans_for_hud_buttons_atelier_drawer_controls_stamp_picker_labels_and_mobile_bottom_sheet: { family: "DM Sans", weights: [400, 500, 600, 700] }
  engraved_postal_monospace_for_circular_city_postmarks_airmail_registry_codes_and_2x_print_dimension_readouts: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Full-bleed 100vw x 100dvh sunlit linen stationery desk stage with 16px outer HUD margin (12px on 390px mobile), 52px warm-cotton top bar, generously centered 3:2 physical postcard (max-width 740px on desktop, full-bleed framed with 16px margin on 390px mobile), centered lower tactile action dock, 392px collapsible right-side Atelier drawer, and >= 44px mobile touch targets."
radius: "12px warm-paper editorial rounding on HUD bars and atelier drawer; 3px crisp letterpress card corner precision on the 600gsm cotton postcard (or subtle scalloped SVG mask when Deckled Rag edge is active); 9999px sleek capsules on view pills and primary actions."
---

# New Year Couple Memory Postcard Atelier — Design System

## Overview
Build an intimate, heirloom-grade double-sided heavyweight cotton-paper New Year postcard and city postmark stamp studio ('[BRAND]') crafted for couples and close friends, styled in Heirloom Linen Desk, 600gsm Warm Cotton Stock, Charcoal Letterpress Ink, Embossed Champagne Foil, Venetian Wax Crimson, Prussian Airmail Blue, and Botanical Pine Olive, showcasing a bespoke card titled '[FRONT_TITLE]' postmarked from '[ORIGIN_CITY]' to '[RECIPIENT_NAME]' from '[SENDER_NAME]' ('[LETTER_BODY]'). Architect a clean modular TypeScript project with all editable defaults, curated vector print metadata, collectible stamp catalog, letter presets, and UI strings centralized in `src/content.ts`: (1) **Weighted 3D Flippable 600gsm Cotton Postcard Desk Stage** — float a crisp, physically tactile 3:2 heavyweight cotton postcard centered over a sunlit woven-linen stationery desk (`#F3ECE1` with delicate soft botanical shadow and warm brass stationery framing accents); smooth pointer-responsive 3D spring tilt sweeps a realistic metallic gold-foil specular sheen across the embossed front lettering while soft multi-layer desk contact shadows respond to tilt; visitors click the card, swipe horizontally, press `Space`, or click **`Flip Postcard`** to smoothly flip the card 180 degrees in 3D perspective (`preserve-3d` with slight mid-flip lift and realistic cotton-paper edge thickness) between the **Editorial Front Collage** and **Classic Airmail Back**, or toggle **`Side-by-Side Desk View`** to inspect both faces simultaneously; (2) **Editorial Front Collage (5 Original Fine-Art Vector Prints OR Local-Browser Photo Drop + Embossed Gold-Foil Title)** — craft five rich, museum-grade inline SVG fine-art illustrations from scratch (`Midnight Balcony`, `Winter Train Window`, `Harbor Fireworks`, `Botanical Solstice`, `Rooftop Lanterns`) with layered architectural depth, stippled nocturnal shading, and gilded starlight motifs; allow optional 100% client-side drag-and-drop or file-picker photo upload (`FileReader`, zero network requests, instant warm film-grain framing & one-click `Restore Art Print`); support 3 editorial front layouts (`Gallery Passepartout`, `Full-Bleed Foil`, `Diptych Split`), 4 cotton paper tints (`Warm Cotton`, `Ivory Rag`, `Blush Parchment`, `Dove Linen`), 3 physical edge styles (`Classic Cut`, `Deckled Rag`, `Gilded Rim`), and live metallic gold-foil embossed `[FRONT_TITLE]` + evergreen `'MIDNIGHT EDITION · FIRST ISSUE'` caption (zero calendar years or dates); (3) **Classic Airmail Reverse (Handwritten Letter, Custom City Postmark Cancellation Stamp, Wax Seal & Collectible Postage Stamp Picker)** — design an authentic divided-back cotton postcard featuring subtle Venetian crimson and Prussian blue `PAR AVION` border stripes, ruled correspondence lines, and archival `'NEW YEAR PRESS · FIRST ISSUE'` micro-imprint; the left correspondence column displays `Dear [RECIPIENT_NAME],`, heartfelt `[LETTER_BODY]` set in natural fountain-pen `Caveat` handwriting (3 selectable ink hues: `Espresso Ink`, `Prussian Blue`, `Burgundy Plum`), signature `Always, [SENDER_NAME]`, and a clickable embossed **Venetian Wax Seal** (`Crescent Star`, `Pine Sprig`, `Twin Hearts`, `Monogram Crest`); the right postal column features a **Collectible Perforated Postage Stamp Picker** (6 original engraved SVG stamps with scalloped serrated edges: `Celestial Moon`, `Alpine Express`, `Golden Camellia`, `Midnight Lantern`, `Paper Dove`, `Coastal Beacon`), an interactive overlapping **Custom City Postmark Cancellation Stamp** displaying circular double-ring ink typography with `[ORIGIN_CITY]` and `'WINTER POST · MIDNIGHT EDITION'` + wavy cancellation lines (clicking **`Restamp Postmark`** animates a physical rubber-stamp impression with slight organic angle jitter and fresh ink grain, zero calendar years/dates), and crisp ruled recipient address lines; (4) **Tactile Web Audio Stationery Foley (Zero External Audio Files)** — synthesize delicate, realistic analog paper & stationery sounds purely via Web Audio API (`src/audio/stationeryAudio.ts`): crisp cotton-paper flip swish synced to card rotation, weighted rubber postmark stamp ink thud, gentle wax-seal press resonance, and soft stamp-peel tick; strictly begins only after the first user gesture with an immediately visible mute/unmute button in the top header; (5) **Collapsible Postcard Atelier Drawer, `#card=` Share Links, Crisp 2x Front/Back PNG & Print-Ready `@media print` PDF Export** — a collapsible right-side warm-cotton editorial drawer (strictly closed on initial page load) lets senders customize front art/photo, layout, foil title, paper stock, letter body, ink shade, `[ORIGIN_CITY]` postmark, postage stamp, and wax seal; generate and copy a compact base64url `#card=` shareable URL (`Copy #card= Link` + `Preview Recipient Arrival`, opening with a warm wax-sealed envelope ribbon so recipients can click `Unseal & Flip Postcard` to read their exact card); export crisp offline 2x high-DPI (`2400×1600`) front and back PNG keepsakes rendered cleanly on Canvas2D (including dropped local photos or vector prints without canvas taint, zero calendar years/dates); and export a genuine duplex print-ready **PDF via `@media print`** hiding all studio chrome and placing crisp Front & Back 6in × 4in postcard faces with fine printer trim crop marks onto a clean printable page.

- Audience: Couples, long-distance partners, close friends, stationery lovers, and thoughtful gift givers crafting an intimate New Year memory postcard to share online or print on heavyweight cotton paper.
- Tone: Warm heirloom editorial stationery: tactile 600gsm cotton paper, champagne gold-foil sheen, handwritten fountain-pen intimacy, classic European airmail nostalgia, and quiet New Year romance.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Heirloom Linen Desk** `#F3ECE1` — Sunlit warm correspondence desk backdrop with subtle woven linen paper grain.
- **600gsm Warm Cotton Stock** `#FBF8F1` — Physical double-sided heavyweight cotton postcard faces, atelier drawer body, and print sheet stock.
- **Charcoal Letterpress Ink** `#231B16` — High-contrast editorial serif headings, crisp stationery lines, and primary readable body ink (WCAG AAA).
- **Embossed Champagne Foil** `#B88A3E` — Metallic hot-stamped gold-foil front title with tilt sheen, gilded postcard frame rules, and brass HUD hairlines.
- **Venetian Wax Crimson** `#A5382F` — Classic airmail border accents, sculpted wax seal emblem, vintage stamp detailing, and primary tactile CTA.
- **Prussian Airmail Blue** `#2D4C64` — Par-avion diagonal airmail stripes, fountain-pen ink swatch option, and engraved circular postmark ring.
- **Botanical Pine Olive** `#4D6352` — Editorial botanical print highlights, collectible postage stamp ink, and archival confirmation accents.
- **Sepia Correspondence Slate** `#6A5B4F` — Ruled postal lines, archival First Issue colophon text, and secondary UI captions maintaining >= 5.2:1 WCAG AA legibility.

## Typography
- **Refined editorial letterpress serif for atelier wordmark, gold-foil postcard front title, and print sheet headings** — Cormorant Garamond (OFL), weights 500/600/700. Self-host the font files.
- **Expressive fountain-pen handwriting for salutation, personal correspondence letter, and sender signature** — Caveat (OFL), weights 500/600/700. Self-host the font files.
- **Clean warm geometric sans for HUD buttons, atelier drawer controls, stamp picker labels, and mobile bottom sheet** — DM Sans (OFL), weights 400/500/600/700. Self-host the font files.
- **Engraved postal monospace for circular city postmarks, airmail registry codes, and 2x/print dimension readouts** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Full-bleed 100vw x 100dvh sunlit linen stationery desk stage with 16px outer HUD margin (12px on 390px mobile), 52px warm-cotton top bar, generously centered 3:2 physical postcard (max-width 740px on desktop, full-bleed framed with 16px margin on 390px mobile), centered lower tactile action dock, 392px collapsible right-side Atelier drawer, and >= 44px mobile touch targets.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% original inline SVG museum-grade editorial art prints (5 themed nocturnal & winter compositions), 6 engraved perforated SVG postage stamps, procedural circular ink postmark & wavy cancellation marks, embossed SVG wax seals, subtle CSS cotton-fiber noise grain, optional client-side local photo framing, and Lucide icons — zero external media URLs.

## Shapes
- Border radius: 12px warm-paper editorial rounding on HUD bars and atelier drawer; 3px crisp letterpress card corner precision on the 600gsm cotton postcard (or subtle scalloped SVG mask when Deckled Rag edge is active); 9999px sleek capsules on view pills and primary actions. (token: `full`)

## Components
- Warm-Cotton Atelier Top Bar, View Mode & Audio Toggle (Fixed 52px floating warm-cotton translucent bar (`rgba(251, 248, 241, 0.88)` with `backdrop-filter: blur(14px)` and 1px `#B88A3E` champagne hairline) inset 12px–16px from viewport edges (`data-no-print`).)
- Interactive 3D Double-Sided 600gsm Cotton Postcard Desk Stage (Centered full-height responsive stationery desk canvas with generous desk breathing room around the postcard so both 1440×900 desktop and 390×844 mobile keep the entire postcard crisp, unobstructed, and zero-overflow.)
- Tactile Correspondence & Export Action Dock (Centered floating warm-cotton capsule with 1px champagne-foil hairline and soft editorial shadow on desktop; wraps cleanly into a compact thumb-friendly full-width dock on 390px mobile with >= 44px touch targets and zero horizontal overflow.)
- Postcard Atelier Customizer Drawer (Front Collage, Photo Drop, Letter, Stamps & Export) (392px floating warm-cotton editorial drawer (`top: 76px; bottom: 84px; right: 16px`) with crisp sticky tab bar and smooth internal scroll on desktop; rounded scrollable bottom sheet below 768px.)
- Shared `#card=` Recipient Envelope Arrival Ribbon (Compact max-w-md warm-cotton banner bordered in `#B88A3E` embossed champagne foil with a miniature crimson wax seal, floating gracefully above the lower dock without obscuring the postcard.)
- Print-Ready Duplex `@media print` Postcard Sheet (Dedicated `@media print` full-page flex column centering both 6in × 4in postcard faces with 0.35in spacing and razor-sharp 0.5pt crop marks.)

## Do's and Don'ts
- Don't: NEVER display any four-digit calendar year or specific calendar month/day date stamp anywhere on the postcard front, airmail back, circular city postmark, postage stamps, recipient banner, 2x PNG exports, or print PDF sheet; always use evergreen stamps like 'MIDNIGHT EDITION', 'NEW YEAR PRESS', 'FIRST ISSUE', and 'WINTER POST'.
- Don't: Never use real postal services, courier trademarks, real stationery brands, copyrighted artworks, or external stock photos anywhere in code, stamps, or copy.
- Don't: Never upload user-dropped photos to any backend or external server; keep optional photo drop 100% local in the browser via FileReader/ObjectURL and never taint the offline 2x PNG canvas export.
- Don't: Never load fonts, icons, textures, scripts, or audio files from external CDNs; bundle every font via @fontsource/* and synthesize cotton-paper flip swishes, rubber postmark thuds, wax-seal presses, and stamp clicks purely via the Web Audio API.
- Don't: Never play Web Audio before the first user gesture; always display an immediately visible mute/unmute toggle in the top header bar.
- Don't: Never use <a href='./'> or <a href='.'> for header brand reset links; use <button type='button'> or href='#top' so static object-storage hosting never hits bare-directory 404 errors.
- Don't: Never open the Postcard Atelier Drawer by default on initial page load; ensure both 1440x900 desktop and 390x844 mobile open cleanly on the sunlit linen desk with the tactile 3D cotton postcard centered and zero horizontal overflow.
- Don't: Never let CSS 3D backface visibility leak mirrored text through the cotton postcard during flips; apply crisp backface-visibility: hidden on both faces and test smooth flip transitions in Chromium.
- Don't: Never ship source maps, backend APIs, or analytics; never mention VibeFather anywhere in copy or variable defaults except the optional [CREDIT] footer link.

## Motion
- Weighted 3D perspective postcard flip (720ms cubic-bezier(0.22, 1, 0.36, 1)) with subtle vertical lift, deepening desk shadow at 90 degrees, and synchronized Web Audio cotton-paper swish.
- Smooth pointer-tracked spring 3D card tilt (±7 deg) driving a dynamic diagonal champagne gold-foil specular shimmer across the embossed front title and gilded edge bevel.
- Physical rubber postmark stamp impact animation: brief stamp press descent, crisp ink-grain appearance with subtle natural angle jitter (-7 deg to +6 deg), and synchronized Web Audio rubber thud.
- Tactile wax seal press pulse and perforated postage stamp pop-in transition when swapping stamps.
- Honors prefers-reduced-motion by replacing 3D spring tilt and flip overshoot with clean direct crossfade/flip transitions.

## Imagery
100% original inline SVG museum-grade editorial art prints (5 themed nocturnal & winter compositions), 6 engraved perforated SVG postage stamps, procedural circular ink postmark & wavy cancellation marks, embossed SVG wax seals, subtle CSS cotton-fiber noise grain, optional client-side local photo framing, and Lucide icons — zero external media URLs.

## Tone
Warm heirloom editorial stationery: tactile 600gsm cotton paper, champagne gold-foil sheen, handwritten fountain-pen intimacy, classic European airmail nostalgia, and quiet New Year romance.

---
— Prompt by VibeFather · https://vibefather.ai/t/new-year-couple-memory-postcard-atelier · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
