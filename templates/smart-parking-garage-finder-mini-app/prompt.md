# Smart Parking Garage Finder Mini-App

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A mobile-first mall garage spot finder, reverse car locator, merchant coupon validator, and barrier-free license-plate exit pay mini-program for [BRAND] at [VENUE]. On mobile viewports (<=640px) the interface renders edge-to-edge as a calm native daylight mini-app with zero horizontal overflow; on desktop (>640px) it presents a clean unbranded architectural mobile viewport showcase alongside quick scenario controls.

- Audience: Mall shoppers, EV drivers, urban commuters, and smart-garage operators who want stress-free indoor parking discovery, clear walking directions back to their parked car, instant validation discounts, and drive-out license-plate payment.
- Goal: Help drivers locate open or EV charging bays across Floors B1 and B2 on interactive vector maps, trace an animated walking route from any elevator to their parked pillar, deduct merchant validation coupons in real time, and trigger 1-tap barrier-free exit payment persisted in localStorage.
- Tone: Calm workspace, frosted daylight clarity, reassuring, architectural, and effortless—turning underground garage wayfinding into a clean, stress-free visual flow.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build.sourcemap: false in vite.config.ts so all bundled assets load over relative static paths with zero source maps.
  - Import @fontsource/plus-jakarta-sans (500, 600, 700), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx.
  - Store all garage metadata, Floor B1 and B2 bay coordinates, elevator anchor nodes, walking-path waypoints, rate schedule, merchant validation coupons, saved plates, and exit receipts inside src/content.ts.
  - Persist parked bay coordinates, active stay timer offset, applied coupons, paid exit grace-period state, saved plates, and receipt history in localStorage under a namespace derived from [BRAND] slug, with one-click reset in the desktop scenario panel.
  - Use crisp CSS transitions and prefers-reduced-motion media queries that stop walking-path dash flow and beacon pulse gracefully.

## Variables
- [BRAND] — Smart parking app brand name (default: "ParkPulse"). Fictional smart parking mini-program name.
- [VENUE] — Mall or campus garage name (default: "North Atrium Plaza Garage"). Fictional shopping center or plaza name.
- [DEFAULT_PLATE] — Primary license plate (default: "EV-8492"). Fictional license plate pre-loaded as currently parked.
- [PARKED_BAY] — Default parked floor & bay (default: "B2 · Pillar C14"). Initial parked pillar highlighted on the reverse finder map.
- [HOURLY_RATE] — Standard hourly parking rate (default: "$4.00 / hr"). Short rate summary badge displayed in the header.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/smart-parking-garage-finder-mini-app in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

## Design
### Colors
- Daylight Mist `#F1F5F9` — Primary mobile app canvas and serene frosted daylight backdrop
- Frosted Glass White `#FFFFFF` — Elevated garage map surface, fee cards, and slide-up exit sheets
- Cool Cloud Track `#E8EFF7` — Map drive aisles, segmented switch tracks, and recessed pillar chips
- Nordic Signal Blue `#1D63ED` — Primary wayfinding accent for walking route path, active floor pills, and 1-tap pay CTA
- EV Charger Emerald `#10B981` — Open parking bays, EV fast-charge stalls, and barrier-free gate ready status
- Validation Amber `#D97706` — Parked vehicle highlight ring, coupon discount chips, and grace countdown alert
- Architectural Slate `#0F172A` — High-contrast headings, license plate typography, and fee totals
- Muted Wayfinding Steel `#475569` — Secondary distance metrics, bay coordinates, and receipt captions
- Ice Hairline `#D8E2EE` — Crisp 1px frosted borders, stall outlines, and unbranded desktop frame edge

### Typography
- Wayfinding Headings & Floor Titles: Plus Jakarta Sans (OFL), weights 500/600/700
- Body Labels, Coupons & Sheet Controls: Inter (OFL), weights 400/500/600
- License Plates, Bay IDs, Timers & Fees: JetBrains Mono (OFL), weights 400/500/600

### Layout & motion
- Spacing: Airy calm-workspace mobile spacing on <=640px with 16px horizontal padding, 12px vertical card spacing, >=44px touch targets on every floor toggle, bay button, and coupon switch, and a 68px sticky frosted bottom navigation bar. On desktop (>640px), centered two-column architectural showcase (max-w-1160px, 48px gap) framing the 396px x 812px unbranded mobile viewport beside a 420px Quick Scenario Deck inside 1440x900.
- Radius: Crisp daylight geometry: 18px for vector garage map cards and bottom sheets, 12px for coupon rows and elevator chips, 9999px for floor switch pills and status badges, and 36px for the unbranded desktop viewport shell.
- Motion: Continuous animated SVG stroke-dashoffset walking route gliding from the selected elevator node to the parked vehicle pillar (pausing cleanly under prefers-reduced-motion)
- Motion: 180ms cubic-bezier(0.22, 1, 0.36, 1) sliding indicator across Floor B1 / B2 tabs, elevator selectors, and bottom navigation items
- Motion: 240ms frosted bottom-sheet slide-up with translucent slate backdrop when triggering 1-Tap Exit Pay or Add License Plate
- Motion: Soft expanding concentric radar pulse ring on the parked car marker when tapping 'Flash Spot Beacon'
- Imagery: 100% crisp code-drawn visuals with zero external image requests: bespoke architectural SVG vector floor plans for Garage B1 and B2 with aisles, color-coded Zone A/B/C/D pillars, elevator/escalator cores, open/occupied/EV bays, animated dashed walking navigation path, custom geometric signal-P brand emblem SVG, deterministic backup gate QR matrix, and Lucide vector iconography.

## Pages & Sections
### [BRAND] — Smart Parking & Car Locator Mini-App (`index.html`)
1. **Dual-Mode Responsive App Shell & Garage Scenario Showcase** — At <=640px (tested at 390x844), renders ONLY the edge-to-edge frosted daylight native mini-app filling 100vw and 100dvh with zero outer bezel, zero marketing chrome, and zero horizontal overflow. At >640px (tested at 1440x900), renders a serene frosted daylight studio backdrop (#E6EEF7 soft atmospheric gradient with faint 24px architectural grid lines) holding two columns: left holds an unbranded minimal architectural rounded mobile viewport (396px x 812px, 1px #CBD8E8 frosted edge, clean status bar displaying 'B2 · 52 BAYS OPEN' with zero commercial smartphone hardware notch or bezel silhouette) running the full interactive parking app; right holds the Garage Quick Scenario Deck for [BRAND] with wayfinding headline, live facility badge ('[VENUE] · [HOURLY_RATE]'), 4 one-click scenario buttons ('Locate Car at [PARKED_BAY]', 'Explore Floor B1 EV Bays', 'Apply Coupons & 1-Tap Pay', 'Manage Saved Plates'), 3 starting-elevator quick toggles ('North Atrium Lift', 'Cinema Escalator', 'West Lobby Lift') that immediately reroute the SVG walking path inside the phone, a 'Simulate +30m Stay' fee tester, and 'Reset Parking State' button, plus a discreet [CREDIT] line.
   Layout: Responsive switch at 640px (`sm:`). Mobile uses edge-to-edge flex-col native shell; desktop uses centered `min-h-screen flex items-center justify-center px-8 py-6` two-column showcase (`gap-12`) cleanly framed inside 1440x900.
   Motion: Scenario triggers briefly illuminate the frosted mobile viewport border in #1D63ED for 180ms while smoothly switching the inner screen.
2. **Frosted Daylight Top Bar & Live Stay Ticker** — Pinned inside the top of the mobile shell: left displays a custom geometric rounded-P sonar SVG emblem beside '[BRAND]' and '[VENUE]' subtitle; right shows a compact live availability badge ('52 Open' with #10B981 indicator) and active license plate pill ('[DEFAULT_PLATE]').
   Layout: 56px translucent frosted header (`bg-white/85 backdrop-blur-md`) with crisp 1px #D8E2EE bottom border.
   Motion: Subtle opacity fade on plate badge switch.
3. **Find Car Tab — Parked Pillar Summary & Interactive SVG Walking-Route Map** — Pre-populated default active tab. Top compact Frosted Status Card shows the currently parked vehicle plate ('[DEFAULT_PLATE]'), pillar coordinate ('[PARKED_BAY]'), live ticking stay duration ('02:18:44' incrementing each second — pure elapsed duration, zero calendar dates or years), and current fee due ('Due $9.00' updating dynamically with active coupons). Directly below sits the centerpiece 260px interactive Architectural SVG Garage Floor Plan showing Floor B2 drive lanes, labeled Zone A/B/C/D pillars, 3 elevator/escalator cores ('North Lift', 'Cinema Escalator', 'West Lift'), EV bays, occupied/open stalls, a pulsing #1D63ED parked-vehicle beacon at Pillar C14, and an animated dashed cobalt walking path from the currently selected elevator right to the parked car! Underneath sit 3 tappable Starting Elevator Pills that dynamically recompute the walking route polyline, walking distance ('45 m · ~1 min walk'), and turn-by-turn hint ('Exit North Lift -> Straight along Row C -> Left at Pillar C14'), plus action buttons 'Flash Beacon', 'Pin New Spot' (tapping any open stall on the map re-pins your car there), and '1-Tap Exit Pay'.
   Layout: Full-width frosted telemetry card, bordered 18px rounded SVG map viewport with overlaid compact floor/legend chips, 3-pill elevator switcher, and dual quick-action buttons.
   Motion: Smooth animated dashed walking path along SVG polyline and concentric beacon ripple on 'Flash Beacon'.
4. **Garage Map Tab — Floor B1 / B2 Live Availability & EV Bay Explorer** — Dedicated multi-floor spot finder featuring a 2-way Floor Switcher ('Floor B1 · 18 Open · 4 EV' and 'Floor B2 · 34 Open · 6 EV') with live occupancy percentage bar and filter pills ('All Stalls', 'Open Only', 'EV Charge', 'Accessible'). Renders the interactive tappable SVG Architectural Garage Map for the active floor where every numbered bay (`B1-A01` through `B1-D08` and `B2-A01` through `B2-D08`) is clickable and color-coded (#10B981 Open, #1D63ED EV Fast Charge, #CBD5E1 Occupied, #D97706 Parked Car). Tapping any open or EV bay displays a sleek inline Bay Detail Card ('Bay B1-A06 · 22kW EV Fast Charge · 18 m to North Lift · Free') with buttons 'Hold Bay 15m' and 'Park Here (Pin Spot)' that immediately updates the active parked car location in localStorage.
   Layout: Segmented floor tabs with occupancy meter, horizontal filter pill strip, crisp tappable SVG floor map, and live bay detail action card below.
   Motion: 180ms floor cross-fade and crisp bay selection highlight ring.
5. **Exit Pay Tab — Live Fee Ledger, Merchant Coupons & Barrier-Free 1-Tap Pay** — Frictionless barrier-free checkout pre-populated for '[DEFAULT_PLATE]' ('Entry: North Ramp Gate 02 · Duration: 02:18 · Rate: [HOURLY_RATE] · First 30 min Free'). Shows a clean itemized fee ledger (`Gross Parking $9.00`, `Applied Deductions`, `Net Payable`) above 3 interactive toggleable Mall Merchant Validation Coupons: 'Starlight Cinema Stub (-$4.00 · 1h Validation)', 'Atrium Bistro Receipt (-$3.00 · 45m Free)', and 'Plaza Member 200 pts (-$2.00)' — toggling any coupon recalculates the exact net payable instantly (down to $0.00 Free Exit when all three are toggled!). Includes an 'Auto-Lift Barrier via Plate Camera' switch and primary CTA button 'Pay $X.XX & Arm Exit Gate' (or 'Activate Free Exit Pass'). Tapping it opens a tactile frosted slide-up Exit Pass Sheet showing 'Gate Armed · Barrier-Free Exit Active', a live ticking 15:00 Grace Exit Countdown timer, deterministic backup SVG Gate QR ('PP-GATE-8492'), and receipt saved automatically to localStorage.
   Layout: Structured white receipt card with tabular-nums mono ledger, toggleable coupon cards with dashed validation edge badges, and docked primary CTA opening an in-frame bottom sheet.
   Motion: 240ms slide-up Exit Pass drawer with instant fee counter transition and pulsing green gate-ready badge.
6. **Plates Tab — Saved License Plates, Reverse Lookup & Recent Exit Receipts** — Account and vehicle hub with a quick Reverse Plate / Pillar Finder search input ('Enter plate or pillar e.g. EV-8492 or C14' that highlights and jumps straight to the matched car on the Find Car map), Saved License Plates list pre-populated with two fictional vehicles ('[DEFAULT_PLATE] · Compact EV · Parked at [PARKED_BAY] · Active' and 'KP-3107 · Touring Hatch · Away') allowing instant active-plate switching, '+ Add License Plate' slide-up drawer, and Recent Garage Exit Receipts formatted strictly by receipt code, gate, stay duration, and total paid ('#PP-9041 · North Gate · Stay 1h 42m · $3.50 Paid', '#PP-8824 · West Gate · Stay 0h 55m · $0.00 Validated')—strictly zero calendar dates or years. Anchored by a persistent 4-tab frosted bottom navigation bar ('Find Car', 'Garage Map', 'Exit Pay', 'Plates') with >=44px tap targets.
   Layout: Compact search field, embossed license-plate cards, clean mono receipt rows, and fixed 68px frosted bottom tab bar pinned cleanly to the mobile shell.
   Motion: 150ms tactile scale feedback on plate cards and bottom navigation tabs.

## Assets
- icon: Install lucide-react (ISC) for crisp calm wayfinding icons (navigation, car, map-pin, zap, ticket, credit-card, clock, search, check-circle, shield-check).
- image: Zero external images. Draw custom architectural SVG garage floor plans for Floors B1 and B2 with labeled Zone A/B/C/D pillars, elevator/escalator cores, tappable open/EV/occupied stalls, animated dashed walking-route polylines, geometric sonar-P emblem SVG, and deterministic backup gate QR code SVG.
- font: Self-host Plus Jakarta Sans, Inter, and JetBrains Mono via @fontsource/plus-jakarta-sans, @fontsource/inter, and @fontsource/jetbrains-mono.

## Don'ts
- No backend, API calls, external network requests, external image URLs, stock photo hotlinks, or CDN font links; every visual and font must be 100% local and code-drawn.
- No calendar dates, month names, or years anywhere in the UI, stay timers, coupons, receipts, or footer.
- No real shopping malls, real parking networks, real payment brand marks, real car brands, or recognizable commercial smartphone hardware silhouettes/notches on the desktop showcase frame.
- Never show a desktop phone frame or outer showcase sidebar on mobile viewports (<=640px); at 390x844 the app must be 100% edge-to-edge native mobile with zero horizontal overflow.
- No source maps in production build (build.sourcemap: false) and keep dist/ well under 20 MB.
- No empty states on initial load; pre-populate the parked vehicle on Floor B2 Pillar C14, live stay duration timer, interactive walking route, B1/B2 bays, merchant coupons, and saved plates immediately.
- Never hide visible sections with opacity: 0 or clip-path waiting for IntersectionObserver; content must render immediately and respect prefers-reduced-motion.
- No mention of VibeFather anywhere inside the app UI except an optional discreet [CREDIT] link on the desktop showcase footer.

---
— Prompt by VibeFather · https://vibefather.ai/t/smart-parking-garage-finder-mini-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
