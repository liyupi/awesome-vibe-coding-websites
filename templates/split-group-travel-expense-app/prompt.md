# Split Group Travel Expense App

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build [BRAND], a playful tactile minimal responsive mobile web application for multi-currency group travel expense splitting and minimum-transfer smart settlement. The browser viewport itself IS the application across mobile, tablet, and desktop—never framed inside a fake phone bezel. Travelers log bills across USD, EUR, JPY, GBP, and CNY with instant base-currency conversion, split expenses evenly, by exact amounts, by percentage, or by itemized shares, visualize simplified who-pays-whom transfers on an interactive SVG flow graph, explore an interactive category donut chart, and export CSV, JSON, printable receipts, and copyable chat summaries completely offline with localStorage persistence.

- Audience: Friend groups on international trips, travel organizers, digital nomads, roommates, and indie makers seeking a frictionless, zero-login group bill splitter that works instantly in any mobile or desktop browser.
- Goal: Open immediately into a vivid, mathematically accurate pre-populated group trip ([TRIP_NAME]) where visitors can switch display currencies in one tap, add a multi-currency split expense, watch the minimum-transfer settlement graph recalculate live, mark transfers settled, slice category insights, and export real CSV/JSON/chat summaries.
- Tone: Playful, tactile, crisp, upbeat, and transparent—like a cleanly printed boarding pass paired with precision pocket fintech hardware.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: react (MIT), react-dom (MIT), lucide-react (ISC), @fontsource/outfit (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build.sourcemap: false so static files run cleanly from any relative subdirectory without source maps.
  - Import @fontsource/outfit (500, 600, 700), @fontsource/plus-jakarta-sans (400, 500, 600, 700), and @fontsource/jetbrains-mono (400, 500, 600) locally in src/main.tsx; never load external CDN fonts.
  - Centralize all brand variables, currency definitions (USD, EUR, JPY, GBP, CNY) and default reference FX rates, 5 fictional travelers, 8 realistic multi-currency seed expenses spanning all 4 split modes, and category metadata in a single src/content.ts file.
  - Implement pure deterministic currency conversion, split share calculation (even, exact, percent, itemized), and the minimum-transfer greedy debt-simplification graph algorithm in src/lib/settlement.ts so balances always reconcile to the cent.
  - Persist trip members, expenses, editable FX rates, selected base currency, and settled transfer flags in localStorage via src/storage/tripStore.ts with safe schema fallback and one-click reset to sample trip.
  - Implement optional ultra-subtle Web Audio API tactile UI click and settle-chime feedback in src/lib/uiSound.ts (lazily unlocked only after first user gesture, muted/unmuted via a visible top-bar toggle, zero external audio files).
  - Use hash-based client routing (#/, #/settle, #/insights, #/export) synced with window.location.hash, defaulting cleanly to Expenses when opened without a hash, and include a clean @media print stylesheet in src/index.css for the printable settlement receipt.

## Variables
- [BRAND] — App name (default: "EvenTrip"). Fictional bill-splitting app name shown in the top bar, rail, and browser title
- [TRIP_NAME] — Sample trip title (default: "Kyoto & Alps Rail Loop"). Name of the pre-populated multi-currency group trip
- [BASE_CURRENCY] — Default display currency (default: "USD"). Initial base currency code (USD, EUR, JPY, GBP, or CNY)
- [CREW_LEAD] — Lead organizer name (default: "Maya"). First traveler in the sample group roster
- [TAGLINE] — Short product subtitle (default: "Split every currency, settle in the fewest transfers"). Concise subtitle displayed inside the trip banner and export receipt
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/split-group-travel-expense-app in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

## Design
### Colors
- Warm Paper Cloud `#F6F7FB` — Primary sunlit light-mode viewport canvas providing clean breathing room behind elevated tactile cards
- Boarding Ticket White `#FFFFFF` — Primary elevated card surfaces, bottom sheets, and paper receipt preview with crisp #E2E8F0 borders and soft tactile bottom edge shadows
- Soft Ticket Tint `#EEF2F9` — Secondary pill trays, segmented control tracks, inactive chips, and input wells
- Electric Travel Cobalt `#2563EB` — Primary hero brand accent for active nav pills, hero trip banner trim, Transport category, and tactile primary action buttons (pressed edge #1D4ED8)
- Vibrant Mint Emerald `#10B981` — Secondary hero accent for positive net-owed balances, creditor nodes, transfer savings badge, and settled checkmark confirmations
- Warm Tangerine Pop `#F97316` — Playful energy accent for debtor balances, Dining category slices, quick split badges, and highlighted transfer arrows
- Berry Violet `#7C3AED` — Stays category accent and traveler avatar badge color
- Sunny Marigold `#EAB308` — Activities category accent and subtle perforated ticket highlight
- Rose Coral `#F43F5E` — Shopping category accent, overage validation alerts, and delete confirmation actions
- Deep Ink Slate `#0F172A` — Primary high-contrast headings, expense titles, and tabular monetary amounts (WCAG AAA on white)
- Passport Slate `#52607A` — Secondary labels, FX sub-amounts, chart axis labels, and quiet metadata (WCAG AA compliant)

### Typography
- Playful Geometric Display & View Titles: Outfit (OFL), weights 500/600/700
- Primary UI Copy, Labels & Cards: Plus Jakarta Sans (OFL), weights 400/500/600/700
- Tabular Currency Figures, FX Rates & Split Math: JetBrains Mono (OFL), weights 400/500/600

### Layout & motion
- Spacing: 4px base rhythm. Mobile layout uses 16px horizontal padding with 96px bottom padding above the fixed bottom navigation bar; desktop workspace uses 28px–32px padding inside a fluid max-w-[1440px] container with 20px–24px grid gaps and crisp 20px card padding.
- Radius: 24px (rounded-3xl) for the hero trip ticket card, settlement graph card, and mobile bottom sheets; 18px (rounded-2xl) for expense ledger rows, settlement cards, and chart panels; 9999px (rounded-full) for currency switchers, filter pills, traveler chips, and tactile buttons.
- Motion: Playful tactile button press detents (translateY(2px) with crisp 3D bottom lip compression, 140ms cubic-bezier(0.22, 1, 0.36, 1)) on primary CTAs, category chips, and Mark Settled toggles.
- Motion: Smooth spring scale-out highlight (scale 1.04 with drop shadow) on hovered or tapped SVG category donut slices and linked legend rows.
- Motion: Animated dashed flow pulse along the SVG minimum-transfer Bezier ribbons connecting debtors to creditors, pausing cleanly under prefers-reduced-motion: reduce.
- Motion: Crisp slide-up transitions (260ms) for the Add/Edit Expense bottom sheet and Crew/FX modal on mobile, fading smoothly into centered tactile dialogs on desktop.
- Imagery: 100% code-drawn tactile vector graphics: custom split-ticket [BRAND] SVG mark, color-coded geometric traveler badge avatars, interactive SVG minimum-transfer network flow diagram, interactive SVG category breakdown donut chart, zero-baseline SVG member spend bar chart, perforated boarding-pass receipt preview, and crisp Lucide iconography. Zero external raster photos or CDN assets.

## Pages & Sections
### [BRAND] — Trip Ledger & Responsive App Shell (`index.html`)
1. **Adaptive Responsive App Shell (Mobile Top Bar + Bottom Tab Bar / Desktop Left Rail)** — Full-viewport responsive shell with zero fake phone frames. On mobile (<768px): crisp 56px white sticky header showing the custom SVG split-ticket [BRAND] mark, active Base Currency dropdown pill ([BASE_CURRENCY] switching live across USD/EUR/JPY/GBP/CNY), tactile UI click sound mute/unmute button, and a compact cobalt '+ Add' pill button; plus a fixed 68px tactile bottom tab bar with 4 spacious touch targets (>=44x44px): Expenses (#/), Settle (#/settle), Insights (#/insights), and Export (#/export). On tablet (768px–1199px) and desktop (>=1200px): persistent crisp left navigation rail (84px icon rail on tablet, 256px full rail on desktop) featuring the [BRAND] emblem, active trip badge ('[TRIP_NAME] · 5 travelers'), Base Currency segmented selector (USD / EUR / JPY / GBP / CNY), prominent tactile cobalt '+ Add Expense' button with pressed 3D bottom lip, the 4 route links with active cobalt pill highlight, tactile sound toggle, and a docked 'Trip Pulse' card at the bottom showing live converted Total Spend, Per-Person Average, and Pending Transfers count.
   Layout: Full-viewport flex shell (min-h-dvh w-full bg-[#F6F7FB]). Mobile has single-column fluid main scrolling with pb-24 above the fixed bottom nav and zero horizontal overflow at 390px; desktop pairs the left rail with a clean fluid 12-column workspace up to 1440px.
   Motion: Tactile active pill glide on nav transitions and subtle press detent on the + Add Expense button.
2. **Hero Multi-Currency Trip Summary Ticket & Quick Currency Bar** — High-craft visual anchor right at the top of the first screen styled like a crisp modern travel boarding ticket with subtle cobalt (#2563EB) and mint-emerald (#10B981) dual-accent bands, playful subtle perforated edge notches, and dot-grid texture. Displays '[TRIP_NAME]', [TAGLINE], giant tabular JetBrains Mono Total Trip Spend converted into the active base currency (with live per-person fair share pill and '5 currencies · 8 bills' badge), interactive quick currency switcher pills (USD, EUR, JPY, GBP, CNY) that re-denominate every figure on screen instantaneously, a quick 'Edit FX Rates & Crew' button, and a tactile cobalt '+ Add Expense' button. On mobile, also places a compact one-line 'Settlement Status' strip directly beneath the hero ('4 transfers needed to settle all · View Settle →') so settlement status is visible right near the top.
   Layout: On desktop (>=1200px), sits atop the 7-column left ledger workspace inside a balanced 12-column split view (right 5 columns dock the live Crew Net Balances card and Instant Minimum-Transfer Preview card so the entire hero fold feels packed with immediate utility). Full-width compact layout on mobile.
   Motion: Switching base currency smoothly pulses the hero total badge with a brief mint highlight.
3. **Filterable Multi-Currency Expense Ledger & Add/Edit Expense Sheet** — Pre-populated with 8 realistic fictional expenses in src/content.ts spanning all 5 currencies (USD, EUR, JPY, GBP, CNY), all 5 categories (Stays, Dining, Transport, Activities, Shopping), and all 4 split modes (Even, Exact, Percent, Itemized), using Trip Day labels ('Day 1' through 'Day 5' — zero calendar years or dates): (1) Boutique Ryokan Courtyard Stay (96,000 JPY · Paid by Noah · Even Split · Stays · Day 1), (2) Izakaya Tasting & Sake Flight (28,500 JPY · Paid by Liam · Itemized Shares · Dining · Day 1), (3) Shinkansen Express Passes (67,500 JPY · Paid by Hana · Exact Amounts · Transport · Day 2), (4) Alpine Scenic Rail Upgrade (310 EUR · Paid by [CREW_LEAD] · Even Split · Transport · Day 3), (5) Lakeside Fondue & Cider Dinner (184 EUR · Paid by Chloe · Percentage Split · Dining · Day 3), (6) Cable Car Ridge Excursion (165 GBP · Paid by [CREW_LEAD] · Even Split 4/5 · Activities · Day 4), (7) Artisan Ceramic Tea Set Gift (480 CNY · Paid by Liam · Even Split 3/5 · Shopping · Day 4), and (8) Airport Express Lounge & Snacks (145 USD · Paid by Hana · Even Split · Dining · Day 5). Includes instant search input, clean wrapping or fade-masked category filter chips ('All', 'Stays', 'Dining', 'Transport', 'Activities', 'Shopping'), currency filter pill, and tap-to-expand expense detail showing original currency amount, converted base-currency amount, exact per-traveler share breakdown, Edit button, and Delete button. Clicking '+ Add Expense' or 'Edit' opens a tactile bottom sheet (mobile) / centered modal (desktop) with Title, Amount, Currency selector + live base-currency preview, Category chips, Payer pills, Trip Day selector (Day 1–Day 7), and a 4-mode Split Calculator tab bar: Even (toggle checkboxes), Exact (per-person inputs with live Remaining validation meter), Percent (per-person % inputs summing to 100% with live check), and Itemized (add/remove named receipt line items assigned to specific travelers with live per-person totals).
   Layout: Left 7 columns on desktop with crisp spaced white cards (#FFFFFF, 1px #E2E8F0 border); clean full-width stacked cards on mobile with generous >=44px tap targets and clear right-edge fade cue if chips overflow horizontally.
   Motion: Expanding an expense card glides open the share breakdown drawer smoothly; newly added expenses slide in at the top with a brief cobalt rim highlight.
4. **Crew Net Balances Sidebar, FX Rate Drawer & Mini Settlement Preview** — Docked in the right 5 columns on desktop (and accessible via compact cards & drawers on mobile): (1) Live Crew Balance Roster displaying all 5 fictional travelers ([CREW_LEAD], Liam, Hana, Noah, Chloe) with colorful geometric initial badges, total paid, personal share, and color-coded tabular net balance pill (Mint Emerald '+$...' for creditors owed money, Warm Tangerine '-$...' for debtors who owe, Slate '$0.00' when settled), plus a '+ Add Traveler' button opening the Crew & Editable FX Rates modal where users can add/remove members and customize USD/EUR/JPY/GBP/CNY exchange rates; (2) Instant Minimum-Transfer Preview card summarizing the exact top simplified transfers with a tactile button ('Open Full Settlement Graph →') navigating to #/settle.
   Layout: Two evenly balanced tactile cards stacked cleanly in the 5-column desktop companion panel, ensuring zero awkward empty right-column whitespace.
   Motion: Balance pills animate width on live horizontal zero-centered balance bars whenever an expense or FX rate changes.

### [BRAND] — Smart Minimum-Transfer Settlement Graph (`#/settle`)
1. **Debt Simplification Efficiency Banner & Progress Meter** — Header card showcasing the live output of the graph-based minimum-transfer algorithm in src/lib/settlement.ts. Displays an upbeat Mint Emerald pill badge comparing naive pairwise IOUs against the optimized graph (e.g., 'Optimized: 10 raw IOUs → 4 transfers'), a live Settlement Progress bar ('0 of 4 transfers settled · $X remaining'), a toggle to view settlement amounts in the active base currency or preview equivalent amounts in USD/EUR/JPY/GBP/CNY, and a quick 'Copy All Transfers' clipboard button.
   Layout: Full-width elevated card at the top of the Settlement workspace with crisp tabular KPIs and progress track.
   Motion: Progress bar fills smoothly in vibrant mint emerald as transfers are marked settled; displays a cheerful 'Trip All Settled!' celebration banner when 100% of transfers are checked off.
2. **Interactive SVG Minimum-Transfer Network Flow Diagram** — A custom code-drawn interactive SVG transfer graph visualizing the exact minimum-transfer solution: debtor travelers arranged cleanly on the left with Warm Tangerine accent rings and net negative labels, creditor travelers arranged cleanly on the right with Vibrant Mint Emerald rings and net positive labels, connected by smooth cubic Bezier directional flow ribbons whose stroke thickness scales proportionally to transfer size and whose midpoint pill displays the exact transfer amount in JetBrains Mono. Hovering or tapping any node or transfer ribbon highlights that exact payment route, dims unrelated edges, and syncs focus with the matching settlement card beside it.
   Layout: Balanced 12-column desktop split: left 7 columns house the interactive SVG flow graph card with responsive viewBox and legend; right 5 columns house the actionable Who-Pays-Whom Transfer Cards stack. Stacked vertically on mobile with crisp touch-friendly tap targets.
   Motion: Subtle animated directional dash flow along active unsettled Bezier ribbons (honoring prefers-reduced-motion), dimming smoothly to a dashed green checkmark line once marked settled.
3. **Actionable Who-Pays-Whom Settlement Cards** — Exact minimum-transfer instruction cards generated live from the algorithm. Each card displays From-Traveler badge → arrow → To-Traveler badge, exact base-currency payment amount (with small secondary equivalent if another currency is active), a tactile 'Mark Settled' / 'Settled ✓' toggle button persisted to localStorage (with undo support), and a one-tap 'Copy Note' button copying a friendly payment message (e.g., 'Hey Chloe, your [TRIP_NAME] settlement to Noah is $142.80 via [BRAND].').
   Layout: Right 5-column stack on desktop alongside the SVG flow diagram; clean single-column cards on mobile with >=44px button heights.
   Motion: Clicking 'Mark Settled' triggers a tactile press detent, optional soft Web Audio chime, and smoothly transitions the card border to mint emerald.

### [BRAND] — Category Donut & Member Spend Insights (`#/insights`)
1. **Trip Spend Overview KPI Strip** — Four crisp, high-contrast tactile metric cards recalculated dynamically in the active base currency: (1) Total Trip Spend (tabular JetBrains Mono figure + bill count), (2) Fair Share Per Traveler (total divided by active crew count), (3) Top Spending Category (icon, category name, percentage of trip), and (4) Currencies Used (compact colorful currency code pills for active currencies in the ledger).
   Layout: 4-column horizontal grid on desktop (grid-cols-2 xl:grid-cols-4 gap-4), balanced 2x2 grid on mobile.
   Motion: Cards display subtle lift on hover with crisp border emphasis.
2. **Interactive SVG Category Breakdown Donut Chart** — Custom code-drawn SVG donut chart breaking down total trip spend across the 5 categories: Stays (Berry Violet #7C3AED), Dining (Warm Tangerine #F97316), Transport (Electric Cobalt #2563EB), Activities (Sunny Marigold #EAB308), and Shopping (Rose Coral #F43F5E). Displays the total converted trip spend—or the selected category's exact amount and share—cleanly inside the center hole. Clicking or hovering any donut arc or interactive legend row expands that slice outward, highlights its percentage, and filters a compact 'Bills in Selected Category' preview list directly below the legend.
   Layout: Balanced 2-column desktop layout (grid-cols-1 lg:grid-cols-2 gap-5): left card contains the Interactive Donut Chart + interactive legend + filtered mini bill list; right card contains the Traveler Paid vs Fair Share Bar Chart.
   Motion: Active donut slice scales outward smoothly (transform transition 220ms) and center readout cross-updates immediately.
3. **Traveler Paid vs Fair Share Bar Chart & Currency Mix Breakdown** — Two crisp analytical cards: (1) Zero-Baseline SVG Traveler Contribution vs Fair Share Chart plotting every traveler on a clearly labeled 0-start axis ('Amount in [BASE_CURRENCY]' and 'Traveler' labels in readable 12px Passport Slate #52607A), pairing Cobalt bars ('Paid Out-of-Pocket') next to Slate-Mint bars ('Personal Fair Share') with exact tabular value readouts on hover/tap so every traveler can verify their balance visually; (2) Original Currency Spend Breakdown grid showing total spent in each original currency (JPY, EUR, GBP, CNY, USD), its active exchange rate to [BASE_CURRENCY], and its converted percentage bar.
   Layout: Paired alongside the Donut Chart in the desktop split grid and full-width Currency Breakdown strip below with equal-height cards (zero orphan slots).
   Motion: Bars animate smoothly from zero baseline on mount and currency switches.

### [BRAND] — Shareable Receipt & CSV / JSON Export Studio (`#/export`)
1. **Clean Shareable Settlement Receipt Preview Card** — Styled like a crisp tactile paper travel receipt with subtle scalloped/perforated top and bottom dividers and clean JetBrains Mono tabular alignment. Displays [BRAND] header, '[TRIP_NAME]', active display currency, total group spend, itemized per-traveler paid vs net balance table, exact minimum-transfer settlement instructions ('Who Pays Whom' with settled checkmarks), and optional [CREDIT] line—strictly zero hardcoded calendar years or calendar dates. Includes a 'Print / Save PDF Receipt' button invoking window.print() with a dedicated clean @media print stylesheet.
   Layout: Balanced 12-column desktop split: left 7 columns render the live tactile Receipt Preview card; right 5 columns house the Export, Copy & Backup Actions console. Stacked cleanly on mobile.
   Motion: Receipt card subtly highlights newly updated figures whenever the user switches export currency.
2. **Offline Export Console (Copy Chat Summary, CSV Ledger, JSON Backup & Import)** — Four genuinely functional offline browser utilities with tactile buttons (>=44px height) and live feedback toasts: (1) 'Copy Group Chat Summary' button with live preview box of a clean, paste-ready plain-text settlement breakdown for messaging apps (shows 'Copied to Clipboard ✓' confirmation); (2) 'Download CSV Ledger' button creating and downloading an RFC-4180 .csv file with every bill, original currency, converted base amount, payer, split mode, and member shares; (3) 'Download JSON Trip Backup' + 'Restore from JSON' file input allowing full offline backup and reload of any trip state; (4) 'Reset Sample Trip' safe secondary action restoring the original 8 multi-currency expenses and 5 travelers from src/content.ts.
   Layout: Right 5-column modular action stack on desktop, full-width card stack on mobile with comfortable spacing.
   Motion: Each export trigger shows a crisp tactile press detent and emerald check confirmation badge.

## Assets
- icon: Install lucide-react (ISC license) for all navigation, category, currency, transfer, chart, and export icons; draw the custom [BRAND] split-ticket geometric mark inline as clean SVG.
- font: Self-host @fontsource/outfit, @fontsource/plus-jakarta-sans, and @fontsource/jetbrains-mono via npm imports (OFL-1.1); zero external font CDNs.
- image: 100% code-drawn tactile vector graphics: interactive SVG minimum-transfer settlement network flow graph, interactive SVG category breakdown donut chart, zero-baseline SVG traveler contribution bar chart, color-coded geometric traveler badges, and crisp boarding-pass receipt dividers. Zero external images or CDN assets.

## Don'ts
- Never wrap the app inside a fake smartphone bezel, device mockup frame, notch, or outer phone presentation shell; the viewport itself must be the native responsive app across mobile, tablet, and desktop.
- Never include hardcoded calendar years (such as 2024, 2025, 2026, or 2027) or specific calendar dates anywhere in trips, expenses, receipts, CSV/JSON exports, or footers; use only relative trip labels such as Day 1 through Day 7.
- Never load fonts, icons, audio files, currency APIs, or scripts from any external CDN or third-party service; all exchange rates live locally in editable state and all optional UI click sounds synthesize locally via Web Audio API after a user gesture.
- Never use real bill-splitting, travel booking, banking, or payment brand names, trademarks, logos, or stock photographs.
- Never create unreadable tiny chart axis text, truncated non-zero bar chart axes, cramped mobile touch targets under 44px, clipped chip rows without scroll fade cues, or uneven orphan desktop grid slots.
- Never build with backend APIs, authentication walls, or source maps in dist/.
- Never cause horizontal overflow at 390x844 mobile or 1440x900 desktop, and never hide sections behind opacity-0 or clip-path IntersectionObserver traps.
- Never mention VibeFather inside the app UI except the optional [CREDIT] footer attribution.

---
— Prompt by VibeFather · https://vibefather.ai/t/split-group-travel-expense-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
