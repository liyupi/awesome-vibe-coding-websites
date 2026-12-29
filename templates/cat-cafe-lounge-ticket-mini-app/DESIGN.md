---
name: "Cat Cafe Lounge Ticket Mini-App"
rounded: "full"
colors:
  warm_cotton_paper: "#FAF5EC"
  cream_postcard: "#FFFDF9"
  linen_hairline: "#E9DEC9"
  espresso_cocoa_ink: "#2C211B"
  roasted_chestnut: "#6B574A"
  matcha_whisk_sage: "#3F7D5E"
  apricot_peach_blush: "#F08C6E"
  buttercream_honey: "#F8DF9C"
  berry_plum_stamp: "#8A466B"
typography:
  cafe_wordmark_screen_headings_resident_cat_names_and_ticket_pass_titles: { family: "Fraunces", weights: [500, 600, 700] }
  feline_personality_cards_slot_descriptions_treat_menu_items_and_gentle_ui_labels: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  hourly_slot_times_open_spot_counts_treat_prices_and_qr_pass_booking_codes: { family: "JetBrains Mono", weights: [500, 600, 700] }
spacing: "Cozy 4px tactile rhythm inside the 390px viewport: 16px horizontal screen gutters, 12px vertical card gaps, 14px postcard padding, and >=44px tap targets on every mood filter pill, cat heart toggle, hourly slot tile, treat stepper, and bottom nav tab. On desktop (>640px), generous 40px studio margins centering a 410px lounge overview rail and a 390px minimalist architectural mobile viewport shell separated by 52px."
radius: "22px on warm-paper cat bio cards and scalloped ticket passes, 14px on hourly slot tiles and treat menu rows, 9999px on mood filter pills, energy/affection badges, and cart steppers, 24px top radius on cat detail sheets, and 36px clean outer corner radius on the desktop architectural mobile shell."
---

# Cat Cafe Lounge Ticket Mini-App — Design System

## Overview
Build [BRAND], a mobile-first boutique cat cafe lounge session booking, resident feline guide, artisanal matcha plus cat-treat bundle cart, and check-in QR pass mini-app located at [NEIGHBORHOOD], hosted by [CAT_STEWARD], with [LOUNGE_RATE] hourly sunroom admission and signature [SIGNATURE_BUNDLE] pairings. At viewports <=640px it renders 100% edge-to-edge as a native mobile mini-program with zero outer bezel; on desktop (>640px) it presents a clean minimalist architectural mobile viewport showcase beside a synchronized lounge overview rail. All favorited resident cats, hourly lounge slot bookings, sunroom seating preferences, matcha and cat-treat cart quantities, and scalloped QR check-in passes persist to localStorage with zero external network calls.

- Audience: Cat lovers visiting boutique feline lounges, independent cat cafe and tea room owners modernizing mobile check-in, and playful hospitality UX designers.
- Tone: Warm-paper tactile, pastel playful, gentle boutique hospitality, cozy sunlit storybook charm with crisp mobile legibility.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Warm Cotton Paper** `#FAF5EC` — Primary tactile warm-paper background for the mobile canvas and stationery surface
- **Cream Postcard** `#FFFDF9` — Elevated resident cat bio cards, lounge slot cards, and scalloped QR ticket stubs
- **Linen Hairline** `#E9DEC9` — Fine warm-paper card borders, perforated ticket dividers, and soft progress track fills
- **Espresso Cocoa Ink** `#2C211B` — Primary Fraunces headings, cat names, ticket codes, and WCAG AAA readable copy
- **Roasted Chestnut** `#6B574A` — Secondary feline bios, petting tips, brew tasting notes, and inactive tab labels
- **Matcha Whisk Sage** `#3F7D5E` — Primary booking CTAs, available lounge capacity pills, ceremonial matcha tags, and hero foliage
- **Apricot Peach Blush** `#F08C6E` — Affection badge fills, playful cat-ear accents, favorite heart highlights, and treat badges
- **Buttercream Honey** `#F8DF9C` — Energy meter highlights, sunlit window-seat badges, and warm playful sticker backgrounds
- **Berry Plum Stamp** `#8A466B` — Checked-in ticket stamp seal, quiet-zone badge, and favorite treat ribbon contrast

## Typography
- **Cafe wordmark, screen headings, resident cat names, and ticket pass titles** — Fraunces (OFL), weights 500/600/700. Self-host the font files.
- **Feline personality cards, slot descriptions, treat menu items, and gentle UI labels** — Plus Jakarta Sans (OFL), weights 400/500/600/700. Self-host the font files.
- **Hourly slot times, open spot counts, treat prices, and QR pass booking codes** — JetBrains Mono (OFL), weights 500/600/700. Self-host the font files.

## Layout
- Spacing system: Cozy 4px tactile rhythm inside the 390px viewport: 16px horizontal screen gutters, 12px vertical card gaps, 14px postcard padding, and >=44px tap targets on every mood filter pill, cat heart toggle, hourly slot tile, treat stepper, and bottom nav tab. On desktop (>640px), generous 40px studio margins centering a 410px lounge overview rail and a 390px minimalist architectural mobile viewport shell separated by 52px.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% custom code-drawn pastel warm-paper SVG artwork and Lucide icons with zero external image fetches. Includes a bespoke cat-ears-on-matcha-teacup SVG emblem for [BRAND], 6 charming multi-layered pastel vector cat portraits (each with unique coat markings, ear tufts, blush cheeks, and expression), an interactive top-down SVG Sunroom Lounge Floorplan with window cushions, cat trees, and floating cat location markers, 6 handcrafted pastel SVG illustrations for matcha lattes, salmon puffs, and paw madeleines, and a crisp deterministic SVG check-in QR matrix inside a scalloped stationery ticket stub.

## Shapes
- Border radius: 22px on warm-paper cat bio cards and scalloped ticket passes, 14px on hourly slot tiles and treat menu rows, 9999px on mood filter pills, energy/affection badges, and cart steppers, 24px top radius on cat detail sheets, and 36px clean outer corner radius on the desktop architectural mobile shell. (token: `full`)

## Components
- Responsive Mobile Shell & Desktop Stationery Showcase (Mobile <=640px: full-viewport flex column with sticky 58px warm-paper header, independently scrollable screen, and fixed 68px pastel bottom tab bar. Desktop >640px: centered max-w-[980px] min-h-screen flex items-center justify-center gap-12 px-8 py-6 comfortably fitting within 1440x900.)
- Sticky Warm-Paper Header & Live Sunroom Capacity Pill (58px sticky header (bg-[#FAF5EC]/92 backdrop-blur-md border-b border-[#E9DEC9]) with clean single-line alignment and zero text wrap at 390px.)
- Resident Feline Guide & Energy/Affection Bio Cards (#/cats) (Vibrant pastel hero banner card, horizontally scrollable filter pills, and crisp 12px-spaced cream postcard cat cards (rounded-[22px], p-4, border-[#E9DEC9]) with 64px bespoke vector portraits and tabular meter badges.)
- Hourly Lounge Slot Picker & Interactive Sunroom Floorplan (#/lounge) (176px interactive SVG sunroom floorplan card, compact 2-row guest/duration controls, 2-column >=48px hourly slot buttons with mono remaining-spots badges, and sticky-feeling subtotal CTA card.)
- Artisanal Matcha & Cat-Treat Bundle Cart (#/treats) (Filter capsule strip, 12px-spaced cream postcard menu cards with 54px custom vector art and right-aligned pill steppers, plus a compact Matcha Sage cart summary bar.)
- Scalloped Check-In QR Lounge Pass & Paw Stamp Card (#/pass) (Hero scalloped cream postcard ticket with crisp SVG QR block and perforated divider, itemized total rows in JetBrains Mono, primary confirm/copy buttons, and compact 5-paw loyalty card.)

## Do's and Don'ts
- Don't: Do NOT use any real cat cafe chains, real tea brands, commercial pet food trademarks, or famous internet cat names; keep every cafe, resident cat, treat, and drink 100% fictional.
- Don't: Do NOT draw a fake commercial smartphone bezel, notch, Dynamic Island, or hardware brand logo on the desktop showcase shell; keep desktop framing a clean minimalist architectural viewport container, and render 100% edge-to-edge with zero outer chrome at <=640px.
- Don't: Do NOT display any calendar years, full dates, or copyright years anywhere in the UI (use only relative time labels like 'Next Slot +15m', 'Today 14:00', 'Tomorrow 11:00').
- Don't: Do NOT make any external network requests, CDN font links, external image fetches, or backend API calls; bundle everything locally and persist state in localStorage.
- Don't: Do NOT emit source maps in dist/ or cause any horizontal overflow at 390x844 mobile or 1440x900 desktop.
- Don't: Do NOT mention VibeFather anywhere inside the app content other than the optional [CREDIT] attribution.

## Motion
- Filtering resident cats by mood pill (All / Playful / Lap Cats / Treat Lovers / Favorites) glides the pastel indicator pill over 200ms cubic-bezier(0.22, 1, 0.36, 1) and settles cards without layout jump.
- Tapping the heart favorite icon on any resident cat card triggers a playful 180ms peach-blush pop bounce and updates the synced desktop overview rail count.
- Selecting a sunroom seating zone on the top-down SVG floorplan highlights the cushion silhouette with a soft 220ms Matcha Sage ring and pulses nearby resident cat pins.
- Confirming or updating the lounge ticket stamps the Berry Plum 'CONFIRMED' wax-ink seal onto the scalloped QR pass card with a crisp 240ms settle animation.
- All micro-bounces, gentle mood pulses, and transitions strictly respect prefers-reduced-motion: reduce.

## Imagery
100% custom code-drawn pastel warm-paper SVG artwork and Lucide icons with zero external image fetches. Includes a bespoke cat-ears-on-matcha-teacup SVG emblem for [BRAND], 6 charming multi-layered pastel vector cat portraits (each with unique coat markings, ear tufts, blush cheeks, and expression), an interactive top-down SVG Sunroom Lounge Floorplan with window cushions, cat trees, and floating cat location markers, 6 handcrafted pastel SVG illustrations for matcha lattes, salmon puffs, and paw madeleines, and a crisp deterministic SVG check-in QR matrix inside a scalloped stationery ticket stub.

## Tone
Warm-paper tactile, pastel playful, gentle boutique hospitality, cozy sunlit storybook charm with crisp mobile legibility.

---
— Prompt by VibeFather · https://vibefather.ai/t/cat-cafe-lounge-ticket-mini-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
