# Metro Rail Commuter Pass Mini-App

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build [BRAND], a mobile-first city metro and commuter rail live arrival, 6-car crowding meter, interactive interchange map, and digital NFC/QR commuter pass mini-app for [NETWORK_CITY], anchored at [HOME_STATION] with [PASS_TIER] fare-cap benefits and [BASE_FARE] standard trips. At viewports <=640px it renders 100% edge-to-edge as a native mobile mini-program with zero outer chrome; on desktop (>640px) it presents a clean minimalist architectural mobile viewport shell paired with a synchronized Swiss transit overview rail. Live countdown timers, pinned stations, transfer selections, Gate Brightness Boost, simulated gate taps, pass top-ups, and monthly fare-cap progress all persist in localStorage with zero backend calls.

- Audience: Daily city metro and rail commuters checking next-train crowding and gate QR passes, civic mobility teams prototyping transit mini-programs, and Swiss-grid UI designers.
- Goal: Let commuters check next-train arrivals and least-crowded train cars at a glance, plan an interchange route on a clean schematic map, and boost-scan their commuter pass at the turnstile in one thumb tap.
- Tone: Swiss transit precision, bright frosted daylight, calm architectural clarity, razor-sharp typographic hierarchy, effortless under motion.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts so static assets resolve via relative paths without source maps.
  - Import @fontsource/space-grotesk (500, 600, 700), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (500, 600, 700) in src/main.tsx and configure display, sans, and mono font stacks in tailwind.config.ts.
  - Centralize all brand variables ([BRAND], [NETWORK_CITY], [HOME_STATION], [PASS_TIER], [BASE_FARE]), the 3 fictional metro lines (M1 Signal Red, M2 Harbor Cobalt, M3 Ring Emerald), 10 schematic station nodes with coordinates and transfer metadata, initial next-train departures with 6-car crowding scores, and pre-populated commute trip logs in src/content.ts.
  - Persist selected station, travel direction, pinned lines, chosen map origin/destination, Gate Brightness Boost mode, commuter pass balance, simulated gate tap logs, and monthly fare-cap savings in localStorage keyed by [BRAND].
  - Synchronize the 4 views via hash routes (#/live, #/map, #/pass, #/savings), defaulting cleanly to #/live when opened with no hash.

## Variables
- [BRAND] — Metro & commuter rail app brand (default: "LinePulse"). Fictional transit mini-app brand displayed on the header, digital NFC/QR pass, and signage.
- [NETWORK_CITY] — Fictional metro network subtitle (default: "Harbor Metro · 3 Lines"). Short fictional urban transit network name shown in the top bar and map header.
- [HOME_STATION] — Default home commuter station (default: "Central Pier"). Default fictional hub station pre-selected in the live arrival board on first load.
- [PASS_TIER] — Commuter pass tier badge (default: "All-Zone Cap Pass"). Pass tier label displayed on the digital commuter card and savings tracker.
- [BASE_FARE] — Standard single-ride metro fare (default: "$2.40"). Standard ride fare deducted during simulated gate taps and route estimates.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/metro-rail-commuter-pass-mini-app in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

## Design
### Colors
- Alpine Rail Porcelain `#F3F5F7` — Primary frosted-daylight mobile canvas and Swiss architectural studio backdrop
- Frosted Ceramic White `#FFFFFF` — Translucent daylight frosted schedule cards, schematic frame, and ultra-bright QR gate pass surface
- Swiss Signal Ink `#11161D` — Primary headings, station names, tabular countdown numerals, and WCAG AAA body text
- Platform Slate `#586575` — Secondary platform numbers, headways, transfer walk hints, and inactive tab labels
- Signal Vermilion `#E5322D` — M1 Harbor Line identity, packed-car density indicator, live departure beacon, and Swiss graphic accent
- Harbor Cobalt `#175CD3` — M2 Commuter Rail Express line identity, primary interactive CTA buttons, and active station highlights
- Ring Emerald `#0E9F6E` — M3 Civic Loop line identity, open-seat train cars, on-time service indicator, and fare-cap savings bar
- Peak Amber `#D97706` — Moderate-crowding train car bars, transfer alert pills, and peak-hour headway tags

### Typography
- Swiss station signage, screen titles, line badges, and pass brand wordmark: Space Grotesk (OFL), weights 500/600/700
- Route instructions, transfer steps, pass settings, and trip summaries: Inter (OFL), weights 400/500/600
- Live next-train countdowns, platform numbers, car load percentages, pass balance, and fare-cap savings: JetBrains Mono (OFL), weights 500/600/700

### Layout & motion
- Spacing: Strict 4px Swiss typographic grid inside the 390px mobile viewport: 16px side gutters, 10px–12px card rhythm, 14px card inner padding, crisp 1px structural divider rules, and >=44px touch targets on every station pill, train card, map node, brightness toggle, and bottom nav tab. On desktop (>640px), generous 36px viewport padding centering a 410px synchronized transit overview rail and a 390px minimalist architectural mobile viewport shell separated by 52px.
- Radius: 16px on frosted arrival cards and transfer summary panels, 12px on 6-car crowding boxes and quick top-up chips, 9999px on line pills, countdown badges, and direction toggles, 20px on the digital NFC/QR commuter pass card, and 36px crisp outer corner radius on the desktop architectural mobile shell.
- Motion: Live next-train countdown pills tick smoothly every second in tabular-nums JetBrains Mono with a subtle Signal Vermilion pulse when a train is arriving under 60 seconds.
- Motion: Selecting an arrival card smoothly expands its 6-car crowding schematic over 200ms cubic-bezier(0.22, 1, 0.36, 1) and animates each car load meter cleanly.
- Motion: Tapping Origin and Destination stations on the interactive SVG metro map traces the active route highlight along the geometric rail segments over 260ms.
- Motion: Toggling Gate Brightness Boost smoothly transitions the commuter pass into high-luminance scan mode with a crisp white spotlight halo over 220ms, while simulated gate taps trigger an emerald check ripple.
- Motion: All live ticks, NFC wave pulses, and route transitions honor prefers-reduced-motion: reduce.
- Imagery: 100% custom code-drawn Swiss geometric vector SVG graphics and Lucide icons with zero external image fetches. Includes a crisp circular pulse-rail emblem for [BRAND], a 6-car schematic train crowding SVG diagram with color-coded cabin fill bars and escalator marker, an interactive 3-line octagonal SVG city metro interchange schematic with 10 clickable stations and double-ring transfer hubs, a deterministic high-contrast SVG gate QR matrix with animated NFC arcs, and a clean Swiss SVG weekday commute bar chart.

## Pages & Sections
### [BRAND] — Live City Metro Arrivals, Map & Commuter QR Pass Mini-App (`index.html`)
1. **Responsive Mobile Shell & Desktop Architectural Showcase** — At viewports <=640px (390x844 mobile), render [BRAND] 100% edge-to-edge filling 100vw x 100dvh with zero outer bezel, zero extra chrome, and zero horizontal overflow. At viewports >640px (1440x900 desktop), render a crisp Swiss frosted-daylight backdrop (#EBEEF2 with faint architectural millimeter gridlines and restrained vermilion/cobalt corner washes) holding two synchronized columns: on the left, a clean Swiss transit overview rail showing the [BRAND] rail-pulse SVG emblem, [NETWORK_CITY], system status chip ('All 3 Lines On Time'), four synchronized view-switcher pills (Live Arrivals, Line Map, Gate QR Pass, Cap Savings), three live state telemetry cards mirroring active station & next train ETA (e.g. '[HOME_STATION] · M1 Red in 01m 40s'), active commuter pass balance & brightness mode, and monthly fare-cap savings readout (e.g. '$18.40 Saved · 69% to Cap'), a Reset Demo button, and a single-line [CREDIT] link; on the right, a minimalist architectural mobile viewport shell (390px wide, max-height 820px, crisp 1px translucent hairline border, soft daylight shadow, strictly no fake smartphone notch, Dynamic Island, side buttons, or hardware logo) hosting the complete interactive mini-app.
   Layout: Mobile <=640px: full-viewport flex column with 58px sticky frosted top bar, independently scrollable view area, and 68px fixed frosted bottom tab bar. Desktop >640px: centered max-w-[980px] min-h-screen flex items-center justify-center gap-12 px-8 py-6 comfortably inside 1440x900.
   Motion: Desktop overview switcher pills remain bidirectionally synced with mobile bottom tabs over 200ms.
2. **Sticky Swiss Transit Top Bar & Service Pulse Pill** — Frosted sticky header inside the mobile viewport displaying [BRAND]'s minimal Swiss pulse-rail SVG badge, network subtitle '[NETWORK_CITY]', active station quick label, and a live network status pill ('Normal · 3 Lines' with Ring Emerald indicator dot) plus a compact Quick-QR shortcut icon button that jumps straight to #/pass.
   Layout: 58px sticky frosted header (bg-white/90 backdrop-blur-md border-b border-[#11161D]/10) with razor-sharp alignment and zero wrap at 390px.
   Motion: Subtle emerald service dot pulse; instant 140ms tap detent on Quick-QR button.
3. **Live Next-Train Arrivals & 6-Car Crowding Meter (#/live)** — Default landing screen opening pre-populated with live platform energy at [HOME_STATION]. Top bar houses horizontal station switcher capsules ('[HOME_STATION]', 'Midtown Cross', 'Tech Harbor', 'North Market') plus a crisp Direction segmented toggle ('Outbound ->' vs. '<- Inbound') and a live clock pill ('Live · Tick' with pause/resume toggle). Immediately below sits the featured Active Train Arrival Hero Card showing the next arriving train ('M1 · Harbor Red Line · To East Quay · Platform 2 · 01:38' ticking live in tabular JetBrains Mono) paired directly with an interactive **6-Car Crowding Meter** schematic SVG drawing 6 linked rail cars (`Car 1` to `Car 6`) filled by occupancy: Ring Emerald ('Low · Seats'), Peak Amber ('Mod · Standing'), and Signal Vermilion ('High · Packed'), calling out 'Best Board: Cars 2 & 5 · Exit Lift at Car 4'. Tapping any of the 4 upcoming departure rows beneath ('M2 · Rail Express · Plat 4 · 04:15', 'M3 · Civic Loop · Plat 1 · 06:50', 'M1 · Harbor Red · Plat 2 · 08:20', 'M2 · Rail Express · Plat 4 · 11:05') swaps that train into the 6-Car Crowding inspector immediately, with a tactile Pin/Star toggle to save favorite lines to localStorage.
   Layout: Horizontal station pills, direction segmented control, featured Swiss next-train card with 6-car SVG bar diagram, and 10px-spaced tabular departure list.
   Motion: Live seconds tick cleanly; switching selected trains updates the 6-car occupancy bars smoothly in 200ms.
4. **Interactive Interchange Metro Line Map & Transfer Planner (#/map)** — Iconic Swiss schematic transit screen anchored by a crisp 265px interactive SVG Metro Map drawing 3 color-coded geometric lines on clean horizontal, vertical, and 45-degree diagonals: M1 Signal Vermilion (`West Quay — [HOME_STATION] — Midtown Cross — Harbor Junction — East Bay`), M2 Harbor Cobalt (`North Market — Midtown Cross — Tech Harbor — South Terminal`), and M3 Ring Emerald (`Civic Square — [HOME_STATION] — Harbor Junction — Civic Loop`). Double-ring white nodes mark interchange hubs. Users tap any two stations directly on the SVG map (or tap quick route presets like '[HOME_STATION] -> Tech Harbor' or 'North Market -> East Bay') to highlight the active journey segment in bright animated stroke while dimming non-active lines. Below renders a compact Swiss Transfer Itinerary Card displaying total time ('14 min · 1 Transfer · [BASE_FARE]'), exact step-by-step boarding instructions ('1. Board M1 Red Car 3 at [HOME_STATION] (2 stops, 5 min)', '2. Cross-platform transfer at Midtown Cross (45 sec walk)', '3. Ride M2 Blue to Tech Harbor (2 stops, 7 min)'), plus a one-tap 'Open Gate Pass ->' shortcut.
   Layout: Compact From/To pill bar with Swap button, 265px interactive clickable SVG metro schematic with line legend, and structured Swiss transfer itinerary card.
   Motion: Active SVG route segments highlight over 260ms and pulsing rings mark Origin and Destination nodes.
5. **Digital NFC / QR Commuter Pass with Gate Brightness Boost (#/pass)** — Fast, unmistakable turnstile pass screen built for instant one-handed scanning. Centerpiece is a tactile Swiss-styled Digital Commuter Pass card showing [BRAND] emblem, '[PASS_TIER]' pill, card serial '#LP-9048-21', live stored balance ('$38.40' in bold JetBrains Mono), and a crisp deterministic SVG Gate QR Matrix surrounded by subtle concentric NFC signal arcs. Directly beneath sits a prominent >=48px **Gate Brightness Boost** toggle pill ('Boost Screen for Gate Scanner'): toggling it ON shifts the pass container into ultra-clean pure `#FFFFFF` glare-proof scan mode with heightened contrast border, crisp 100% luminosity halo, and an active 'BOOST ON · READY TO SCAN' badge. Below sit two practical interactive controls: a Harbor Cobalt 'Simulate Gate Tap-In (-[BASE_FARE])' button (which triggers an emerald turnstile-cleared animation, deducts fare or applies Free Cap Ride once capped, and records a timestamped relative trip in localStorage) and quick instant top-up pills ('+$10', '+$20', '+$40').
   Layout: High-contrast pass card with centered SVG QR + NFC rings, full-width Gate Brightness Boost toggle bar, simulate-tap CTA, and 3-column quick top-up strip.
   Motion: Brightness Boost transitions card elevation and crisp white scan halo in 220ms; simulated gate tap flashes a 300ms Ring Emerald cleared confirmation ring.
6. **Monthly Fare-Cap Savings & Commute Ledger (#/savings)** — Clean Swiss typographic overview of commuter value. Top hero card shows Monthly Fare-Cap Progress ('$46.80 / $68.00 cap · 69% unlocked · Free rides after $68') with a bold Ring Emerald segmented progress bar and two crisp stat tiles: 'Saved This Cycle: $18.40' and 'CO2 Avoided: 34.2 kg'. Directly below renders a clean SVG 7-bar Weekday Commute Frequency Chart ('Mon', 'Tue', 'Wed', 'Thu', 'Fri', 'Sat', 'Sun' — strictly zero calendar dates/years) highlighting tap counts per day. Bottom section lists the live Recent Turnstile Ledger (syncing automatically with every simulated tap from #/pass, pre-populated with relative timestamps like 'Today 08:42 · [HOME_STATION] -> Tech Harbor · -[BASE_FARE]', 'Yesterday 18:15 · Tech Harbor -> [HOME_STATION] · -[BASE_FARE]', '2 days ago · Civic Square -> North Market · -$0.00 Cap Free'), an Auto-Reload Below $10 toggle persisted to localStorage, and a restrained single-line [CREDIT] attribution.
   Layout: Fare-cap progress hero card, 2-column savings & CO2 stat row, compact 130px SVG weekday bar chart card, and crisp 1px-ruled commute ledger list.
   Motion: Simulated gate taps smoothly extend the fare-cap progress bar and increment savings counters over 220ms.
7. **Frosted Bottom Navigation Bar** — Fixed 4-tab frosted bottom navigation bar inside the mobile viewport shell: 'Live', 'Map', 'Pass', and 'Savings', styled with crisp Lucide icons, Swiss Signal Ink active text with a sharp vermilion/cobalt indicator pill, and a subtle live minute badge on 'Live' plus a green 'Boost' dot on 'Pass' when Gate Brightness Boost is active.
   Layout: 68px fixed frosted bar (bg-white/92 backdrop-blur-lg border-t border-[#11161D]/10) with 4 equal >=44px tap areas and strict 0px horizontal overflow at 390px.
   Motion: 200ms crisp Swiss indicator slide with subtle 140ms tap detent.

## Assets
- icon: Use lucide-react (ISC license) for crisp 1.75px stroke train-front, map, qr-code, sun, trending-down, arrow-left-right, star, plus, check-circle-2, clock, zap, and rotate-ccw icons.
- image: Draw the [BRAND] Swiss pulse-rail SVG emblem, the 6-car train crowding schematic SVG, the interactive 3-line 10-station octagonal metro interchange SVG map, the deterministic high-contrast SVG gate QR matrix with NFC arcs, and the weekday commute SVG bar chart purely in React/SVG code with zero external image URLs.
- font: Self-host Space Grotesk, Inter, and JetBrains Mono via @fontsource npm packages bundled directly into dist/.

## Don'ts
- Do NOT use any real city names, transit authorities, official subway line colors/maps, or real transit smart-card trademarks; keep all lines, stations, and networks 100% fictional.
- Do NOT make any external network requests, CDN font links, external image fetches, or backend API calls; bundle everything locally and persist state in localStorage.
- Do NOT draw a fake commercial smartphone bezel, notch, Dynamic Island, side buttons, or hardware brand logo on the desktop showcase shell; use a clean minimalist architectural viewport container on desktop and render 100% edge-to-edge with zero outer chrome at <=640px.
- Do NOT display any calendar years, calendar dates, or copyright years anywhere in the UI (use only relative time labels like '01m 40s', 'Today 08:42', 'Yesterday 18:15', 'Mon–Sun').
- Do NOT emit source maps in dist/ or cause any horizontal overflow at 390x844 mobile or 1440x900 desktop.
- Do NOT mention VibeFather anywhere inside the app content other than the optional [CREDIT] attribution.

---
— Prompt by VibeFather · https://vibefather.ai/t/metro-rail-commuter-pass-mini-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
