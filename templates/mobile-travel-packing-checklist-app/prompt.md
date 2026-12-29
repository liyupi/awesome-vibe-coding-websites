# Mobile Travel Packing Checklist App

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build [BRAND], a mobile-first smart trip packing checklist and carry-on weight planner pre-configured for [TRIP_NAME] under a [CARRYON_LIMIT] cabin allowance in a [BAG_SHELL] tuned for [CLIMATE_PRESET]. At viewports <=640px it renders 100% edge-to-edge as a native mobile app with zero outer bezel; on desktop (>640px) it presents a clean minimalist frosted-daylight architectural mobile viewport container beside a synchronized trip and carry-on weight overview rail. Core workflows include trip-climate and duration preset chips, a live segmented carry-on kg weight bar, satisfying tap-to-pack category cards (Clothing / Tech / Docs / Toiletries), an interactive SVG packing cube blueprint with heavy-item trim controls, and custom item quick-add — all persisted to localStorage with zero external calls and zero calendar dates.

- Audience: One-bag travelers, remote workers planning carry-on trips, frequent flyers managing cabin weight limits, and calm minimal mobile UI builders.
- Goal: Help a traveler dial in climate and trip length, check off Clothing, Tech, Docs, and Toiletries with crisp tactile feedback, stay strictly inside their carry-on kg limit, and add custom gear in seconds.
- Tone: Calm modular daylight workspace, airy frosted translucency, peaceful Scandinavian editorial clarity, crisp tabular weight precision, and zero visual noise.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts so relative static asset paths resolve cleanly without source maps.
  - Import @fontsource/plus-jakarta-sans (500, 600, 700), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (500, 600, 700) in src/main.tsx and map them in tailwind.config.ts as display, sans, and mono.
  - Centralize all brand variables ([BRAND], [TRIP_NAME], [CARRYON_LIMIT], [CLIMATE_PRESET], [BAG_SHELL]), 16 pre-populated packing items across Clothing, Tech, Docs, and Toiletries with exact gram weights, 4 climate presets, 4 duration presets, 3 cabin weight allowance limits, and 6 one-tap common travel add-ons in src/content.ts.
  - Persist packed item states, item quantities, custom user-added items, active climate and duration presets, selected carry-on weight limit (7 / 10 / 12 kg), bag tare weight mode, and Hide Packed toggle in localStorage keyed by [BRAND].
  - Synchronize the 4 screens via hash routes (#/checklist, #/presets, #/weight, #/add), defaulting cleanly to #/checklist when opened with no hash.

## Variables
- [BRAND] — Travel packing app brand name (default: "PackLite"). Fictional smart packing list and carry-on weight planner app name.
- [TRIP_NAME] — Active fictional trip title (default: "Kyoto Autumn Sprint"). Short dateless trip name displayed in the top bar and overview rail.
- [CARRYON_LIMIT] — Default cabin carry-on weight limit (default: "10.0 kg"). Primary carry-on kilogram allowance shown on the live weight bar.
- [CLIMATE_PRESET] — Default trip climate label (default: "Temperate 16°C"). Initial active climate preset pill shown on load.
- [BAG_SHELL] — Default carry-on luggage label (default: "38L Cabin Roller"). Fictional carry-on bag type shown in the weight breakdown blueprint.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/mobile-travel-packing-checklist-app in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

## Design
### Colors
- Morning Alabaster Mist `#F3F6FA` — Primary calm frosted-daylight canvas for the mobile screen and desktop stage
- Frosted Daylight Glass `#FFFFFF` — Translucent white category cards, live carry-on weight meter card, preset tiles, and quick-add panel
- Soft Cloud Hairline `#DEE6F0` — Delicate 1px modular card borders, weight bar tracks, and subtle category dividers
- Deep Slate Ink `#111827` — Primary headings, item titles, weight numerals, and high-contrast readable copy
- Calm Horizon Gray `#5A677A` — Secondary gram labels, climate tags, subtitles, and inactive tab icons
- Nordic Sky Blue `#2563EB` — Primary active preset chips, Clothing weight segment, active tab highlights, and quick-add CTA
- Eucalyptus Packed Green `#10B981` — Checked-off item fill state, Toiletries segment, and under-limit cabin readiness badge
- Indigo Tech Slate `#6366F1` — Tech category badge and carry-on weight bar segment accent
- Carry-On Caution Amber `#D97706` — Approaching weight ceiling (>85%) warning pill and Docs category indicator
- Overweight Coral `#E11D48` — Over-allowance (>100%) weight alert bar and trim suggestion highlight

### Typography
- App wordmark, trip title, category headers, and primary action buttons: Plus Jakarta Sans (OFL), weights 500/600/700
- Packing item labels, preset descriptions, quick-add form fields, and cabin checklist tips: Inter (OFL), weights 400/500/600
- Carry-on weight telemetry (6.42 / 10.0 kg), item gram weights (240 g), packed ratios (9/16), and climate temps: JetBrains Mono (OFL), weights 500/600/700

### Layout & motion
- Spacing: Airy 4px calm modular spacing inside the 390px viewport: 16px side gutters, 12px card rhythm, 14px frosted card padding, and >=44px touch targets on every checklist item row, quantity stepper, climate/duration chip, category pill, and bottom nav tab. On desktop (>640px), balanced 40px outer padding centering a 410px synchronized packing overview rail and a 390px minimalist frosted architectural mobile viewport shell separated by 52px.
- Radius: 20px on frosted category cards and weight meter panels, 14px on preset tiles, quick-add inputs, and packing cube compartments, 9999px on climate/duration chips and packed check badges, and 36px clean outer corner radius on the desktop architectural mobile shell.
- Motion: Tapping any packing item row triggers a crisp 180ms eucalyptus checkbox fill, subtle horizontal settle, and live recalculation of packed count and weight progress.
- Motion: Adjusting quantities or adding/removing items smoothly interpolates each category segment inside the live carry-on kg weight bar over 240ms.
- Motion: Switching trip-climate or duration presets highlights updated clothing recommendations in 200ms with a calm confirmation pill.
- Motion: Tapping compartments inside the SVG Carry-On Packing Cube Blueprint highlights matching category rows and weight shares in 180ms.
- Motion: All spring checks and progress bar animations strictly respect prefers-reduced-motion: reduce.
- Imagery: 100% custom code-drawn calm frosted-daylight SVG artwork and Lucide icons with zero external image fetches. Includes a crisp minimalist folded-tag geometric emblem for [BRAND], a proportional interactive SVG Top-Down Carry-On Packing Cube Blueprint showing Clothing, Tech, Docs, and Toiletries compartment weights, clean hairline climate iconography (sun, clouds, snowflake, raindrop), and a circular SVG packed-progress ring.

## Pages & Sections
### [BRAND] — Smart Trip Packing Checklist & Carry-On Weight Planner (`index.html`)
1. **Responsive Mobile Shell & Desktop Calm Showcase** — At viewports <=640px (390x844 mobile), render [BRAND] 100% edge-to-edge filling 100vw x 100dvh with zero outer bezel, zero extra chrome, and zero horizontal overflow. At viewports >640px (1440x900 desktop), render a serene Morning Alabaster Mist canvas (#EDF2F8 accented with delicate daylight frosted gradients and soft hairline grid dots) framing two synchronized columns: on the left, a minimalist calm-workspace trip overview rail displaying [BRAND]'s geometric emblem, [TRIP_NAME], active climate/duration badge ('[CLIMATE_PRESET] · 5 Days'), four synchronized view-switcher pills (Checklist, Trip Presets, Weight Map, Quick Add), three live telemetry cards mirroring packed completion (e.g. '9 / 16 Packed'), live carry-on weight vs [CARRYON_LIMIT] allowance, and remaining weight headroom, a Reset Demo List button, and a single restrained [CREDIT] link; on the right, a clean minimalist frosted architectural mobile viewport shell (390px wide, max-height 820px, crisp 1px translucent glass border, soft daylight shadow, strictly no fake commercial smartphone notch, Dynamic Island, or hardware brand logo) hosting the complete interactive packing app.
   Layout: Mobile <=640px: full-viewport flex column with sticky 58px frosted header, independently scrollable active screen, and fixed 68px frosted bottom tab bar. Desktop >640px: centered max-w-[980px] min-h-screen flex items-center justify-center gap-12 px-8 py-6 comfortably fitting within 1440x900.
   Motion: Desktop overview telemetry cards and view switcher pills stay synchronized with mobile checklist mutations in 180ms.
2. **Sticky Frosted Header & Trip Climate Chip** — Translucent daylight top bar inside the mobile viewport displaying [BRAND]'s geometric mark, '[TRIP_NAME]' subtitle, and a compact interactive climate/duration badge ('[CLIMATE_PRESET] · 5d') that routes straight to `#/presets`.
   Layout: 58px sticky frosted header (bg-white/90 backdrop-blur-md border-b border-[#DEE6F0]) with crisp alignment and zero wrap at 390px.
   Motion: Crisp subtle press detent on the climate/duration chip.
3. **Live Carry-On Weight Bar & Tap-to-Pack Category Cards (#/checklist)** — Signature landing screen opening immediately with a prominent frosted **Live Carry-On kg Weight Bar Card** showing total planned weight including bag shell (`6.42 kg / [CARRYON_LIMIT]`), remaining headroom pill (`3.58 kg Left · Cabin Safe` in Eucalyptus Packed Green, turning Carry-On Caution Amber >85% or Overweight Coral >100%), an animated 4-segment horizontal weight bar (Clothing, Tech, Docs, Toiletries), and a compact circular SVG packed-progress ring (`9/16`). Directly underneath sits a scrollable row of **Trip-Climate & Duration Quick Chips** (`Temperate`, `Warm`, `Alpine`, `Rainy` + `3d / 5d / 7d`) and category filter pills (`All`, `Clothing`, `Tech`, `Docs`, `Toiletries`) plus a `Hide Packed` toggle. Below render four tactile frosted **Tap-to-Pack Category Cards** pre-loaded with 16 realistic fictional essentials (9 pre-checked as packed, 7 ready to tap): **Clothing (5)** — `Merino Base Tee x3 (480 g, packed)`, `Lightweight Chinos x2 (720 g, packed)`, `Packable Shell Jacket (480 g)`, `Running Trainers (640 g)`, `Sleepwear & Socks Set (310 g, packed)`; **Tech (4)** — `14-inch Ultrabook (1.28 kg, packed)`, `65W USB-C GaN Charger & Cables (240 g, packed)`, `ANC Over-Ear Headphones (290 g)`, `10,000mAh Power Bank (195 g, packed)`; **Docs (3)** — `Passport & Boarding Folio (95 g, packed)`, `Travel Insurance Card & Copy (25 g, packed)`, `Multi-Currency Travel Card (20 g, packed)`; **Toiletries (4)** — `Clear 100ml Liquids Pouch (220 g)`, `Electric Travel Toothbrush (110 g)`, `SPF 50 Mineral Sun Balm (75 g)`, `Mini First-Aid & Lip Care Kit (60 g)`. Every row supports single-tap check/uncheck, inline `-`/`+` quantity tuning, and trash removal, with a floating `+ Add Custom Item` button routing to `#/add`.
   Layout: Sticky-feel top weight meter card (rounded-[20px], p-4, bg-white/94, border-[#DEE6F0]), horizontal preset & category filter pills, and stacked frosted category cards with >=48px tappable item rows.
   Motion: Tapping an item smoothly fills its eucalyptus check circle in 180ms and animates the top weight bar and progress ring in 240ms.
4. **Trip-Climate & Duration Preset Studio (#/presets)** — Modular trip configurator letting travelers re-tune their checklist in two taps with zero calendar dates. Features a 2x2 grid of **Trip-Climate Preset Cards** with custom minimalist SVG weather graphics (`Temperate 16°C` pre-selected, `Coastal Warm 28°C`, `Alpine Cold 4°C`, `Rainy City 12°C`), a 4-column **Trip Duration Preset Strip** (`3 Days`, `5 Days` pre-selected, `7 Days`, `10 Days`), and a **Cabin Weight Allowance Selector** (`7.0 kg Light`, `10.0 kg Standard` pre-selected, `12.0 kg Extended`) plus **Empty Bag Tare Weight Toggle** (`[BAG_SHELL] · 1.45 kg`, `30L Soft Pack · 0.95 kg`, `Gear Only · 0.00 kg`). Includes a live **Preset Diff Preview Card** summarizing exact clothing count adjustments and climate-specific additions (e.g., thermal mid-layer for Alpine or compact rain umbrella for Rainy City) and a Nordic Sky Blue `Apply Preset to Checklist` button persisted to localStorage.
   Layout: 2x2 frosted climate cards, 4-pill duration segmented control, 3-pill weight ceiling row, tare toggle strip, and diff preview card with primary Apply CTA.
   Motion: Selecting any climate or duration chip highlights the active border in Nordic Sky Blue in 180ms and previews updated target weight immediately.
5. **Carry-On Weight Breakdown & SVG Packing Cube Map (#/weight)** — Visual cabin weight analyzer led by an **Interactive SVG Top-Down Carry-On Packing Cube Blueprint** representing [BAG_SHELL] split into 4 proportional rounded cubes (`Clothing`, `Tech`, `Docs`, `Toiletries`) with crisp tabular gram/kg labels and tap-to-inspect highlight. Beneath sits a **Category Weight Distribution Panel** showing exact kilograms and % share of [CARRYON_LIMIT] (including bag shell tare weight), a **Cabin 100ml Liquids Compliance Strip** verifying carry-on liquids status (`4 Items · Clear 100ml Bag Ready`), and a **Top 3 Heaviest Items Trim Deck** displaying the three heaviest packed items (`14-inch Ultrabook · 1.28 kg`, `Lightweight Chinos · 720 g`, `Running Trainers · 640 g`) with one-tap `Move to Worn / Remove` buttons that immediately drop carry-on weight.
   Layout: Frosted 210px SVG packing cube blueprint card, category share progress rows, cabin liquids status pill, and heavy-item trim action rows.
   Motion: Tapping a packing cube highlights its matching category bar over 180ms; trimming a heavy item smoothly shrinks the live weight meter in 240ms.
6. **Custom Item Quick-Add & One-Tap Extras Shelf (#/add)** — Fast minimalist item composer enabling instant additions to any category: clean Item Name input, 4-pill Category picker (`Clothing`, `Tech`, `Docs`, `Toiletries`), **Weight Preset Chips** (`50 g`, `150 g`, `300 g`, `500 g`, `1.0 kg`) paired with a numeric gram input, Quantity stepper (`1–10`), `Already Packed` toggle, and Nordic Sky Blue `Add Item to Carry-On` button showing immediate weight-impact preview (`New Total: 6.57 / 10.0 kg`) and saving to localStorage. Directly beneath sits a **One-Tap Common Extras Shelf** (`Foldable Daypack · 210 g`, `Universal Plug Adapter · 115 g`, `Compact Rain Umbrella · 260 g`, `Travel Steamer · 420 g`, `Refillable Titanium Flask · 185 g`, `Sleep Mask & Earplugs · 45 g`) for single-tap additions, an `Uncheck All for Return Trip` reset utility, and a single restrained `[CREDIT]` line.
   Layout: Clean frosted composer form with >=44px touch inputs and preset weight pills, 2-column quick-add extras chips, return-trip utility button, and subtle credit footer.
   Motion: Adding an item pops a crisp eucalyptus confirmation toast and increments the Checklist tab badge in 180ms.
7. **Frosted Calm Bottom Navigation Bar** — Fixed 4-tab frosted-daylight bottom navigation bar inside the mobile viewport shell: 'Checklist', 'Presets', 'Weight', and 'Quick Add', with crisp Lucide icons, active Nordic Sky Blue highlight, and compact remaining-items count badge on 'Checklist'.
   Layout: 68px fixed frosted bottom bar (bg-white/94 backdrop-blur-lg border-t border-[#DEE6F0]) with 4 equal >=44px touch targets and strict 0px horizontal overflow at 390px.
   Motion: Active Nordic Sky Blue capsule glides smoothly across tabs in 180ms.

## Assets
- icon: Use lucide-react (ISC license) for crisp 1.75px stroke luggage, check, check-circle-2, shirt, laptop, file-text, droplets, sliders, scale, plus, minus, trash-2, sun, cloud-rain, snowflake, wind, and rotate-ccw icons.
- image: Draw the [BRAND] geometric luggage-tag emblem, the circular SVG packed-progress ring, the interactive SVG Top-Down Carry-On Packing Cube Blueprint with 4 proportional compartments, and crisp minimalist weather icons purely in React/SVG code with zero external image URLs.
- font: Self-host Plus Jakarta Sans, Inter, and JetBrains Mono via @fontsource npm packages bundled directly into dist/.

## Don'ts
- Do NOT use any real luggage, airline, consumer electronics, or outdoor apparel brand names or trademarks; keep every bag, gadget, garment, and app label 100% fictional.
- Do NOT draw a fake commercial smartphone bezel, notch, Dynamic Island, or hardware brand logo on the desktop showcase shell; keep desktop framing a clean minimalist frosted architectural viewport container, and render 100% edge-to-edge with zero outer chrome at <=640px.
- Do NOT display any calendar years, specific calendar dates, or copyright years anywhere in the UI (use strictly relative labels like '3 Days', '5 Days', '7 Days', 'Return Trip').
- Do NOT make any external network requests, CDN font links, external image fetches, or backend API calls; bundle everything locally and persist state in localStorage.
- Do NOT emit source maps in dist/ or cause any horizontal overflow at 390x844 mobile or 1440x900 desktop.
- Do NOT mention VibeFather anywhere inside the app content other than the optional [CREDIT] attribution.

---
— Prompt by VibeFather · https://vibefather.ai/t/mobile-travel-packing-checklist-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
