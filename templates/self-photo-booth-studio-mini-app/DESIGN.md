---
name: "Self Photo Booth Studio Mini-App"
rounded: "full"
colors:
  gallery_paper_ivory: "#F7F6F2"
  contact_sheet_white: "#FFFFFF"
  darkroom_ink_black: "#111111"
  silver_halide_gray: "#5A5A55"
  archival_hairline: "#E4E2DA"
  shutter_flash_coral: "#FF4D2E"
  studio_cobalt_pop: "#2B59FF"
  sprocket_marigold: "#E8C547"
typography:
  editorial_studio_wordmark_screen_hero_titles_and_4_cut_lookbook_headers: { family: "Playfair Display", weights: [600, 700] }
  booth_specs_backdrop_labels_print_add_on_descriptions_and_interactive_buttons: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  exposure_numbers_exp_04_15m_30m_slot_times_prices_frame_dimensions_and_unlock_pass_codes: { family: "JetBrains Mono", weights: [500, 600, 700] }
spacing: "Editorial 4px Swiss-zine spacing inside the 390px viewport: 16px horizontal margins, 14px vertical rhythm between crisp bordered cards, 14px internal card padding, and >=44px touch targets on every backdrop swatch, B&W/Color switch, booth time slot, frame swatch, stamp toggle, add-on checkbox, and bottom nav tab. On desktop (>640px), generous 40px breathing room centering a 410px synchronized editorial booking overview rail and a 390px clean monochrome architectural mobile viewport shell separated by 52px."
radius: "18px on editorial studio cards and the booth unlock pass, 12px on time slots, frame layout buttons, and add-on rows, 9999px on film mode toggles, swatch rings, and status chips, and 34px clean outer corner radius on the desktop architectural mobile shell."
---

# Self Photo Booth Studio Mini-App — Design System

## Overview
Build [BRAND], a mobile-first unmanned self-shoot monochrome and color portrait studio booking mini-program at [STUDIO_LOFT], starting from [SESSION_PRICE] per 15-minute session with [BOOTH_COUNT] and signature [FILM_SIGNATURE] lighting. At viewports <=640px it renders 100% edge-to-edge as a native mobile mini-program with zero outer bezel; on desktop (>640px) it presents a clean minimalist editorial monochrome architectural mobile viewport showcase beside a synchronized studio-booking overview rail. Core workflows include an interactive SVG studio backdrop color & B&W/Color film previewer with live shutter-flash button, a 15/30-minute booth slot booking picker across relative arrival times, a live 4-cut photo-strip border frame, stamp & caption customizer, and a print add-on checkout generating an unmanned booth QR unlock code — all persisted to localStorage with zero backend calls and zero calendar dates.

- Audience: Friends, couples, and solo creatives booking unmanned self-portrait booths, boutique 4-cut photo studios launching mobile booking, and editorial playful UI builders.
- Tone: Editorial darkroom contact-sheet clarity paired with playful tactile color swatches: high-contrast monochrome ink and gallery paper punctuated by cheerful studio accents.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Gallery Paper Ivory** `#F7F6F2` — Primary warm editorial monochrome background for the mobile canvas and desktop gallery stage
- **Contact Sheet White** `#FFFFFF` — Crisp elevated studio cards, booth time tiles, 4-cut frame swatches, and print receipt card
- **Darkroom Ink Black** `#111111` — High-contrast editorial headlines, primary action buttons, crisp 1.5px borders, and classic strip borders
- **Silver Halide Gray** `#5A5A55` — Secondary lens specs, room descriptions, exposure counters, and inactive bottom tab labels
- **Archival Hairline** `#E4E2DA` — Refined 1px contact-sheet dividers, recessed control tracks, and secondary card borders
- **Shutter Flash Coral** `#FF4D2E` — Playful shutter trigger accent, active status dots, popular booth tags, and live frame badges
- **Studio Cobalt Pop** `#2B59FF` — Signature playful backdrop swatch, Color Pop film badge, and digital gallery pack accent
- **Sprocket Marigold** `#E8C547` — Playful stamp accents, strip highlight chips, and warm editorial spot color

## Typography
- **Editorial studio wordmark, screen hero titles, and 4-cut lookbook headers** — Playfair Display (OFL), weights 600/700. Self-host the font files.
- **Booth specs, backdrop labels, print add-on descriptions, and interactive buttons** — Plus Jakarta Sans (OFL), weights 400/500/600/700. Self-host the font files.
- **Exposure numbers (EXP 04), 15m/30m slot times, prices, frame dimensions, and unlock pass codes** — JetBrains Mono (OFL), weights 500/600/700. Self-host the font files.

## Layout
- Spacing system: Editorial 4px Swiss-zine spacing inside the 390px viewport: 16px horizontal margins, 14px vertical rhythm between crisp bordered cards, 14px internal card padding, and >=44px touch targets on every backdrop swatch, B&W/Color switch, booth time slot, frame swatch, stamp toggle, add-on checkbox, and bottom nav tab. On desktop (>640px), generous 40px breathing room centering a 410px synchronized editorial booking overview rail and a 390px clean monochrome architectural mobile viewport shell separated by 52px.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% custom code-drawn editorial monochrome & playful vector SVG artwork and Lucide icons with zero external image fetches. Includes a minimalist camera-aperture monogram emblem for [BRAND], an interactive SVG Self-Shoot Studio Stage depicting overhead softbox lighting, seamless backdrop paper curve, tripod camera lens, floor stool, and playful stylized geometric Solo/Duo portrait silhouettes, a live 4-frame interactive 4-Cut Photo-Strip preview with custom SVG pose vignettes, sprocket perforations, and playful sticker stamps, and a deterministic SVG unmanned door-entry QR matrix.

## Shapes
- Border radius: 18px on editorial studio cards and the booth unlock pass, 12px on time slots, frame layout buttons, and add-on rows, 9999px on film mode toggles, swatch rings, and status chips, and 34px clean outer corner radius on the desktop architectural mobile shell. (token: `full`)

## Components
- Responsive Mobile Shell & Desktop Editorial Gallery Stage (Mobile <=640px: full-viewport flex column with sticky 58px editorial top bar, independently scrollable view body, and fixed 68px bottom navigation dock. Desktop >640px: centered max-w-[980px] min-h-screen flex items-center justify-center gap-12 px-8 py-6 comfortably fitting within 1440x900.)
- Sticky Darkroom Header & Live Booth Availability Pill (58px sticky header (bg-[#F7F6F2]/94 backdrop-blur-md border-b border-[#111111]/15) with crisp tabular status chip and zero wrapping at 390px.)
- Interactive Studio Backdrop & Film Previewer (#/studio) (238px bordered editorial SVG studio stage card (rounded-[18px] border-[#111111]/20), 6 circular >=44px backdrop swatches, film/pose segmented toggles, flash button, and ink CTA.)
- 15/30-Min Unmanned Booth Slot Booking (#/slots) (2-card duration toggle, compact horizontal/stacked booth selector cards, 2-column >=52px relative arrival slot tiles, and primary Darkroom Ink CTA.)
- Live 4-Cut Photo-Strip Border Frame Customizer (#/strip) (Crisp live photo-strip preview stage framed on archival paper, 3-pill layout toggle, 6 tactile frame color buttons, 5 stamp capsules, clean text input, and Darkroom Ink CTA.)
- Print Add-On Checkout & Unmanned Booth Unlock Pass (#/pass) (4 toggleable print add-on cards with tabular pricing, clean editorial monochrome receipt ledger, high-contrast confirm button, and perforated-style QR unlock ticket card.)

## Do's and Don'ts
- Don't: Do NOT use any real 4-cut photo booth chains, camera manufacturer trademarks, film stock brand names, or celebrity likenesses; keep every studio, booth, and film tone 100% fictional.
- Don't: Do NOT draw a fake commercial smartphone bezel, notch, Dynamic Island, or hardware brand silhouette on the desktop showcase container; keep desktop framing a clean minimalist editorial monochrome architectural viewport shell, and render 100% edge-to-edge with zero outer chrome at <=640px.
- Don't: Do NOT display any calendar years, calendar dates, or copyright years anywhere in the UI (including inside the photo-strip bottom caption — use strictly relative labels like 'Walk-In · In 10m', 'Today 15:30', 'Tomorrow 11:30').
- Don't: Do NOT make any external network requests, CDN font links, external image fetches, or backend API calls; bundle everything locally and persist state in localStorage.
- Don't: Do NOT emit source maps in dist/ or cause any horizontal overflow at 390x844 mobile or 1440x900 desktop.
- Don't: Do NOT mention VibeFather anywhere inside the app content other than the optional [CREDIT] attribution.

## Motion
- Tapping any of the 6 studio backdrop swatches cross-fades the seamless SVG studio backdrop roll and lighting reflection smoothly in 220ms.
- Pressing 'Test Shutter Flash' triggers a crisp 160ms softbox white flash pulse inside the SVG studio preview and increments the tabular exposure counter.
- Switching between B&W Silver and Color Pop instantaneously re-grades both the studio previewer and all 4 frames of the live photo-strip customizer in 200ms.
- Changing 4-cut strip border color, layout format, or playful stamp pack updates the live photo-strip preview with crisp tactile micro-settle in 180ms.
- All flash pulses and transitions strictly respect prefers-reduced-motion: reduce.

## Imagery
100% custom code-drawn editorial monochrome & playful vector SVG artwork and Lucide icons with zero external image fetches. Includes a minimalist camera-aperture monogram emblem for [BRAND], an interactive SVG Self-Shoot Studio Stage depicting overhead softbox lighting, seamless backdrop paper curve, tripod camera lens, floor stool, and playful stylized geometric Solo/Duo portrait silhouettes, a live 4-frame interactive 4-Cut Photo-Strip preview with custom SVG pose vignettes, sprocket perforations, and playful sticker stamps, and a deterministic SVG unmanned door-entry QR matrix.

## Tone
Editorial darkroom contact-sheet clarity paired with playful tactile color swatches: high-contrast monochrome ink and gallery paper punctuated by cheerful studio accents.

---
— Prompt by VibeFather · https://vibefather.ai/t/self-photo-booth-studio-mini-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
