# Mobile Fridge Pantry Expiry Mini-App

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build [BRAND], a mobile-first zero-waste smart fridge, freezer, and pantry freshness countdown mini-app for [HOUSEHOLD_NAME], tracking [STREAK_GOAL], [SAVINGS_GOAL], and [KITCHEN_NOTE] storage cues. At viewports <=640px it renders 100% edge-to-edge as a native mobile mini-program with zero outer frame; on desktop (>640px) it presents a clean minimalist framed interactive mobile viewport alongside a synchronized calm kitchen overview rail. All shelf items, quick-added groceries, tap-to-consume streaks, rescued grocery savings, one-tap cooked recipes, and restock items persist to localStorage with zero external network calls.

- Audience: Home cooks reducing household food waste, wellness-oriented families tracking fresh produce and pantry staples, and indie makers building calm everyday mobile utilities.
- Goal: Help people glance at color-coded Use-Soon freshness countdown bars across Fridge, Freezer, and Pantry zones, log new groceries in seconds via a category drawer, celebrate tap-to-consume streaks, and turn expiring ingredients into instant Rescue Recipes.
- Tone: Warm paper, biophilic calm workspace, sunlit botanical clarity, encouraging and clutter-free.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/fraunces (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts so relative static asset paths resolve cleanly without source maps.
  - Import @fontsource/fraunces (500, 600, 700), @fontsource/plus-jakarta-sans (400, 500, 600, 700), and @fontsource/jetbrains-mono (500, 600, 700) in src/main.tsx and map them in tailwind.config.ts as serif, sans, and mono.
  - Centralize all brand variables ([BRAND], [HOUSEHOLD_NAME], [SAVINGS_GOAL], [STREAK_GOAL], [KITCHEN_NOTE]), 13 pre-populated realistic kitchen items across Fridge (6), Freezer (3), and Pantry (4) with relative daysLeft countdowns and estimated item dollar values, 6 quick-add category presets, 5 Rescue Recipes referencing exact item tags, and 4 crisper storage tips in src/content.ts.
  - Persist inventory items, consumed rescue history (with undo support), active zero-waste streak count, saved grocery dollars, cooked recipes, and restock checklist items in localStorage keyed by [BRAND].
  - Synchronize the 4 screens via hash routes (#/shelves, #/recipes, #/streak, #/planner), defaulting cleanly to #/shelves when opened with no hash.

## Variables
- [BRAND] — Smart fridge & pantry app name (default: "CrispShelf"). Fictional zero-waste kitchen companion brand displayed in the header, streak ring, and desktop rail.
- [HOUSEHOLD_NAME] — Kitchen workspace subtitle (default: "Sunroom Kitchen · 3 Zones"). Short fictional household kitchen label displayed beneath the brand mark.
- [SAVINGS_GOAL] — Zero-waste grocery savings target (default: "$80 / Cycle Saved"). Friendly grocery savings benchmark shown on the zero-waste streak dashboard.
- [STREAK_GOAL] — Zero-waste habit streak milestone (default: "14-Day Zero-Waste Goal"). Encouraging target label displayed inside the botanical streak progress ring.
- [KITCHEN_NOTE] — Active storage climate badge (default: "4°C Fridge · 62% RH"). Subtle calm telemetry chip displayed on the desktop overview rail and shelf guide.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/mobile-fridge-pantry-expiry-mini-app in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

## Design
### Colors
- Warm Oat Parchment `#F5F3EC` — Primary warm-paper mobile app canvas providing calm eye-friendly contrast
- Crisp Ceramic Surface `#FCFBF7` — Elevated inventory cards, rescue recipe cards, streak widgets, and quick-add drawer
- Sunlit Sage Meadow `#E7ECE3` — Desktop architectural studio backdrop, soft botanical chip fills, and zone switcher wells
- Deep Pine Canopy `#1E2B22` — Primary Fraunces headings, item names, tabular countdown digits, and WCAG AAA body copy
- Soft Lichen Gray `#5A6B5E` — Secondary shelf storage hints, quantity captions, prep times, and inactive tab labels
- Fresh Basil Green `#2E7D4F` — Peak freshness bars (5d+), tap-to-consume checkmarks, streak growth ring, and primary Add CTA
- Ripening Honey Amber `#D48A1F` — Use-Soon freshness bars (2–4d left), medium urgency pills, and recipe match accents
- Persimmon Rescue Rust `#C84E31` — Use-Today critical freshness bars (<=1d left), urgent rescue count pill, and priority ingredient chips

### Typography
- Brand wordmark, calm screen headings, recipe titles, and big streak numerals: Fraunces (OFL), weights 500/600/700
- Zone tabs, inventory cards, storage tips, quick-add form controls, and recipe steps: Plus Jakarta Sans (OFL), weights 400/500/600/700
- Countdown tags (Use Today, 2d left), streak counters, savings totals, and match percentages: JetBrains Mono (OFL), weights 500/600/700

### Layout & motion
- Spacing: Calm 4px grid inside the 390px viewport: 16px outer horizontal gutters, 12px vertical card rhythm, 14px internal card padding, generous breathing whitespace around freshness bars, and >=44px tap targets on every zone tab, Used consume button, Add Item trigger, recipe action, and bottom nav tab. On desktop (>640px), balanced 40px padding centering a 410px kitchen overview rail and a 390px minimalist mobile viewport shell separated by 52px.
- Radius: 18px on inventory cards and rescue recipe panels, 12px on botanical produce icon tiles and zone selector tabs, 9999px on freshness countdown bars, urgency chips, and category presets, 24px top radius on the Quick Category Add bottom drawer, and 34px clean outer corner radius on the desktop architectural mobile shell.
- Motion: Switching Fridge, Freezer, and Pantry zone tabs glides the warm ceramic pill indicator in 200ms cubic-bezier(0.22, 1, 0.36, 1) while smoothly transitioning shelf items.
- Motion: Tapping the Used button on an expiring item triggers a gratifying 220ms Fresh Basil checkmark pop, collapses the consumed card cleanly, and briefly elevates the Streak badge.
- Motion: Opening the Quick Category Add drawer slides the warm-paper sheet up over 240ms cubic-bezier(0.16, 1, 0.3, 1); dragging the shelf-life countdown slider smoothly shifts the live preview freshness bar color across Persimmon Rust, Honey Amber, and Fresh Basil.
- Motion: Cooking a Rescue Recipe animates a calm confirmation banner and updates all matched ingredient pills in 180ms.
- Motion: All transitions and botanical ring progress animations respect prefers-reduced-motion: reduce.
- Imagery: 100% custom code-drawn botanical and kitchen SVG vector artwork and Lucide icons with zero external image fetches. Includes a minimalist sprouted-leaf-on-shelf SVG emblem for [BRAND], 12 charming warm-paper botanical SVG produce & pantry icons (spinach leaves, oat milk carton, halved avocado, scored sourdough boule, yogurt bowl, crisp apple, wild berries, broth cubes, edamame pods, vine cherry tomatoes, tahini jar, oat grain bowl), 5 overhead plated Rescue Recipe SVG illustrations, and a circular botanical SVG Zero-Waste Streak Growth Ring.

## Pages & Sections
### [BRAND] — Fridge & Pantry Freshness Countdown & Rescue Recipes Mini-App (`index.html`)
1. **Responsive Mobile Shell & Desktop Architectural Showcase** — At viewports <=640px (390x844 mobile), render [BRAND] completely edge-to-edge filling 100vw x 100dvh with zero outer bezel, zero extraneous chrome, and zero horizontal overflow. At viewports >640px (1440x900 desktop), render a calm biophilic Sunlit Sage Meadow studio backdrop (#E7ECE3 with subtle fine botanical blueprint hairlines and soft warm daylight glow) centering two synchronized columns: on the left, a tranquil kitchen overview rail displaying the [BRAND] sprouted-shelf emblem, [HOUSEHOLD_NAME], '[KITCHEN_NOTE]' telemetry pill, four synchronized view-switcher pills (Freshness Shelves, Rescue Recipes, Zero-Waste Streak, Restock & Guide), three live state summary cards mirroring Use-Soon urgent count, top matched Rescue Recipe name & match percentage, and current Zero-Waste Streak + Estimated Saved Groceries, plus a Reset Demo button and single-line [CREDIT] link; on the right, a clean minimalist architectural mobile viewport shell (390px wide, max-height 820px, crisp 1px pine-ink hairline border, gentle warm shadow, strictly no fake smartphone notch, Dynamic Island, or hardware brand logo) hosting the complete interactive mini-app.
   Layout: Mobile <=640px: full-viewport flex column with sticky 58px warm-paper header, scrollable main content area, and fixed 68px bottom tab bar. Desktop >640px: centered max-w-[980px] min-h-screen flex items-center justify-center gap-12 px-8 py-6 comfortably fitting inside 1440x900.
   Motion: Desktop overview pills stay bidirectionally synced with mobile bottom tabs over 200ms.
2. **Sticky Botanical Top Bar & Live Streak Pill** — Calm warm-paper sticky top header inside the mobile viewport displaying the [BRAND] sprouted-shelf SVG emblem and Fraunces wordmark, subtle subtitle '[HOUSEHOLD_NAME]', a live Fresh Basil streak badge ('12d Streak' — taps to #/streak), and a tactile Fresh Basil '+ Add' pill button (opens the Quick Category Add drawer from anywhere).
   Layout: 58px sticky header (bg-[#F5F3EC]/94 backdrop-blur-md border-b border-[#1E2B22]/8) with crisp single-line alignment and zero text wrap at 390px.
   Motion: Streak badge gently bounces 160ms whenever a user marks an item consumed.
3. **Color-Coded Use-Soon Freshness Shelves (#/shelves)** — Default landing screen opening immediately into an organized, visually rich kitchen inventory pre-populated with 13 items sorted by soonest expiry. Top summary banner highlights active expiring items ('3 Use-Soon Items · Save ~$16') with a quick 'See Rescue Recipes' pill linking to #/recipes. Beneath sits a smooth 3-zone segmented tab switcher ('Fridge · 6', 'Freezer · 3', 'Pantry · 4') plus an optional 'Use Soon Only' filter chip. Each shelf card renders on Crisp Ceramic (#FCFBF7) with a custom botanical SVG produce icon tile, item name & quantity (e.g., 'Heirloom Baby Spinach · 1 Clamshell · Crisper High-RH'), a full-width color-coded **Use-Soon Freshness Countdown Bar** (Persimmon Rescue Rust #C84E31 for Use Today / 1d left; Ripening Honey Amber #D48A1F for 2–4d left; Fresh Basil Green #2E7D4F for 5d+ left) with crisp JetBrains Mono relative badge ('Use Today', '1d left', '2d left', '6d left' — strictly zero calendar dates/years), and two clean thumb actions: a >=44px '✓ Used' tap-to-consume button (increments zero-waste streak, adds item value to saved groceries, optionally offers a 1-tap 'Add to Restock' pill in a bottom toast) and a subtle '+2d' freshness check adjust button.
   Layout: Compact urgency callout banner, 3-zone segmented switcher, and breathable 12px-gapped ceramic cards with horizontal freshness bars and clear right-aligned consume controls.
   Motion: Marking an item Used animates a Fresh Basil check state and smoothly reflows remaining shelf items in 220ms.
4. **Quick Category Add Bottom Drawer** — Slide-up bottom drawer anchored inside the mobile viewport shell, opened via '+ Add' in the top bar or inline button. Provides 6 visual botanical category pills ('Greens & Veg', 'Dairy & Eggs', 'Fresh Fruit', 'Bakery', 'Frozen', 'Dry Pantry'), one-tap Quick Presets ('Fresh Cilantro · 3d', 'Firm Tofu · 5d', 'Strawberries · 2d', 'Pesto Jar · 6d', 'Oat Milk · 5d') that pre-fill name, zone, value, and countdown in a single tap, a clean text input for custom item name & quantity, Storage Zone selector ('Fridge', 'Freezer', 'Pantry'), and an interactive **Freshness Countdown Slider** ('Use Today (0d)' through '30d+') paired with a live color-coded freshness bar preview. Tapping 'Place on Shelf' saves the item directly to the chosen zone in localStorage and focuses that zone tab.
   Layout: Warm-paper modal bottom sheet (rounded-t-[24px], max-h-[84%], overflow-y-auto, p-5) with 44px+ pill controls and generous vertical breathing room.
   Motion: Slides upward in 240ms cubic-bezier(0.16, 1, 0.3, 1); slider smoothly interpolates the live freshness bar color.
5. **Instant Expiring-Ingredient Rescue Recipes (#/recipes)** — Dynamic meal matcher that continuously scores 5 original fictional recipes against whatever ingredients currently sit in your Fridge, Freezer, and Pantry with <=3d left. Top strip summarizes active rescue opportunity (e.g. '4 Expiring Ingredients Ready to Cook') with quick filter chips ('All · 5', '15-Min Fast', 'Plant-Forward', 'Breakfast'). Each recipe card showcases a custom code-drawn overhead botanical plated-dish SVG illustration, recipe title in Fraunces (e.g., 'Smashed Avocado & Wilted Spinach Sourdough Toast', 'Blistered Cherry Tomato & Miso Broth Bowl', 'Creamy Oat-Yogurt Berry Parfait', 'Warm Lentil & Tahini Harvest Skillet', 'Crisp Apple & Steel-Cut Cinnamon Oats'), prep time pill ('12 min'), a live Persimmon/Basil match badge ('Rescues 3 Expiring · 100% Match'), color-coded ingredient chips highlighting which items are currently in your kitchen and expiring soon, expandable 3-step concise prep notes, and a tactile Fresh Basil 'Cook & Mark Ingredients Used' CTA that consumes all matched expiring items in one tap, boosts your zero-waste streak, and updates shelf counts across the app.
   Layout: Horizontal filter pills over spacious 18px-radius recipe cards combining crisp SVG dish vignettes, scannable ingredient match chips, and full-width cook buttons.
   Motion: Expanding recipe steps unfolds smoothly in 180ms; cooking triggers a calm Fresh Basil rescued-ingredients toast.
6. **Tap-to-Consume Streak & Waste Impact (#/streak)** — Calm habit reinforcement view anchored by a large custom SVG **Botanical Zero-Waste Streak Ring** displaying your live streak ('12 Days · [STREAK_GOAL]'), radial completion arc in Fresh Basil Green, and sprouted herb emblem. Beneath sits a crisp 3-tile KPI strip ('Items Rescued', 'Groceries Saved' vs '[SAVINGS_GOAL]', and 'CO2e Avoided') that recalculates instantaneously every time an item is marked Used or a recipe is cooked. Below renders a clean **Weekly Rescue Rhythm** 7-day dot tracker ('Mon'–'Sun', zero calendar dates) and a live **Recently Rescued Log** listing consumed items with one-tap 'Undo to Shelf' buttons so users can test consuming and restoring items freely with full localStorage persistence.
   Layout: Centered botanical SVG progress ring card, 3-column mono KPI grid, compact 7-day dot strip card, and hairline-divided rescued log with Undo pills.
   Motion: SVG streak arc strokes smoothly to the updated percentage over 300ms.
7. **Smart Restock List & Crisper Storage Guide (#/planner)** — Practical everyday companion pairing a live **Restock Checklist** (pre-seeded with 3 staples like 'Organic Baby Spinach', 'Oat Barista Milk', 'Sourdough Loaf' plus any items queued from the consume toast, with tap-to-check completion and an inline quick-add input) and an expandable **Biophilic Storage Cheat Sheet** (4 concise guides: 'Leafy Greens · Damp linen towel in High-RH crisper (+4d)', 'Avocados · Counter until yielding, then Fridge (+3d)', 'Berries · Unwashed in ventilated ceramic bowl (+2d)', 'Fresh Herbs · Trim stems in water jar (+5d)'), concluding with a single restrained [CREDIT] link.
   Layout: Interactive checklist card with >=44px check rows followed by softly tinted Sunlit Sage storage tip accordions above the bottom tab bar.
   Motion: Checking a restock item smoothly strikes through the label and fades opacity in 160ms.
8. **Calm Warm-Paper Bottom Navigation Bar** — Fixed 4-tab bottom navigation bar inside the mobile viewport shell: 'Shelves', 'Recipes', 'Streak', and 'Restock', pairing crisp 1.7px Lucide icons with Deep Pine Canopy active labels, a soft Sunlit Sage pill indicator, and live mini count dot on Shelves (Use-Soon items) and Recipes (100% matched recipes).
   Layout: 68px fixed warm-paper bar (bg-[#FCFBF7]/95 backdrop-blur-md border-t border-[#1E2B22]/8) with 4 equal >=44px tap areas and strict 0px horizontal overflow at 390px.
   Motion: Active sage pill glides cleanly between tabs over 200ms.

## Assets
- icon: Use lucide-react (ISC license) for crisp 1.7px stroke leaf, plus, check, flame, utensils, shopping-basket, snowflake, package, sparkles, rotate-ccw, chevron-down, x, and clock icons.
- image: Draw the [BRAND] sprouted-shelf SVG emblem, 12 warm-paper botanical SVG produce and pantry item icons, 5 overhead plated Rescue Recipe SVG illustrations, and the circular botanical SVG Zero-Waste Streak Growth Ring purely in React/SVG code with zero external image fetches.
- font: Self-host Fraunces, Plus Jakarta Sans, and JetBrains Mono via @fontsource npm packages bundled directly into dist/.

## Don'ts
- Do NOT use any real grocery chains, appliance manufacturers, food brands, recipe networks, or commercial super-app names; keep every brand, item, and recipe 100% fictional or generic.
- Do NOT make any external network requests, CDN font links, external image fetches, or backend API calls; bundle everything locally and persist state in localStorage.
- Do NOT draw a fake commercial smartphone bezel, notch, Dynamic Island, or hardware brand logo on the desktop showcase shell; keep desktop framing a clean minimalist architectural viewport container, and render 100% edge-to-edge with zero outer chrome at <=640px.
- Do NOT display any calendar years, specific calendar dates, or copyright years anywhere in the UI (use strictly relative countdowns such as 'Use Today', '1d left', '2d left', '6d left', 'Mon–Sun').
- Do NOT emit source maps in dist/ or cause any horizontal overflow at 390x844 mobile or 1440x900 desktop.
- Do NOT mention VibeFather anywhere inside the app content other than the optional [CREDIT] attribution.

---
— Prompt by VibeFather · https://vibefather.ai/t/mobile-fridge-pantry-expiry-mini-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
