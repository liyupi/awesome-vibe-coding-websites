# Bike-Scooter Dock Rental Mini-App

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build [BRAND], a mobile-first shared city e-bike and dockless commuter scooter unlock mini-app operating across [DISTRICT] at [UNLOCK_RATE] with docked eco-return zones centered around [PRIMARY_HUB]. At viewports <=640px it fills the screen edge-to-edge as a native mobile shell; on desktop (>640px) it presents a clean minimalist framed mobile showcase beside a synchronized architectural control rail. Key workflows include a custom vector neighborhood street map with clickable battery-range pins, tap-to-ring vehicle finder with radar pulse and Web Audio bell chime, a simulated QR unlock progress ring, a live ride speedometer and CO2-saved HUD with interactive return-zone geofence verification, commuter passes, and persistent trip receipts — all stored locally in localStorage with zero external network calls.

- Audience: Urban daily commuters, micromobility startups, city transit designers, and product teams prototyping high-craft mobile fleet unlock experiences.
- Goal: Let riders locate a high-battery e-bike or scooter on a vector map, ring it to spot it on the street, unlock it via a tactile QR progress ring, track live speed and CO2 savings, verify geofenced return parking, and end the trip in seconds.
- Tone: Energetic, crisp, precision-engineered, high-contrast outdoor utility with calm frosted surfaces.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts so relative static asset paths work cleanly on any subpath without emitting source maps.
  - Import @fontsource/space-grotesk (500, 600, 700), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx and map them in tailwind.config.ts as display, sans, and mono.
  - Centralize all brand variables, fleet vehicle seeds (e-bikes and scooters with map coordinates, battery %, range km, model tier, and dock coordinates), return-zone geofence polygons, commuter passes, and initial trip history in src/content.ts.
  - Implement a lightweight Web Audio API utility in src/lib/sound.ts that lazily activates on first user gesture, respects a visible mute toggle, and synthesizes a twin-tone bicycle bell ring, QR unlock ascending clicks, and a crisp mechanical lock latch tone.
  - Persist wallet balance, active pass, reserved vehicle, live ride state, completed trips, and mute preference in localStorage keyed by [BRAND].
  - Synchronize active screens via hash routes (#/map, #/ride, #/passes, #/trips), defaulting smoothly to #/map when opened with no hash.

## Variables
- [BRAND] — Mobility mini-app brand name (default: "VeloHop City"). Fictional urban e-bike and scooter network name; never use real fleet brands.
- [DISTRICT] — Operating city district (default: "Canal Quarter & Midtown"). Fictional neighborhood shown on the top map bar and desktop showcase panel.
- [UNLOCK_RATE] — Standard per-ride pricing (default: "$1.00 + $0.28/min"). Short pricing string shown in vehicle sheets and unlock confirmation.
- [PRIMARY_HUB] — Flagship return dock hub (default: "Cedar Promenade Dock P1"). Fictional return-zone station name displayed on the map and geofence HUD.
- [PASS_NAME] — Featured commuter pass (default: "Volt Weekday Pass"). Name of the primary featured subscription tier inside the Passes tab.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/bike-scooter-dock-rental-mini-app in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

## Design
### Colors
- Frosted Daylight Canvas `#ECF2F5` — Primary daylight backdrop for the map stage and desktop showcase canvas
- Porcelain Frost Surface `#FFFFFF` — Translucent elevated frosted cards, vehicle sheets, and bottom navigation bar (84-94% opacity with blur)
- Asphalt Obsidian Ink `#0F1722` — Primary headings, tabular telemetry numbers, dark action cards, and high-contrast ink on electric volt buttons
- Steel Slate Ink `#4B5B6E` — Secondary labels, street captions, inactive tab icons, and pricing footnotes
- Electric Volt Lime `#B8F52E` — Signature volt-fintech primary CTA fill, active battery highlights, QR unlock ring accent, and ride throttle highlight (always paired with #0F1722 ink)
- Geofence Emerald `#059669` — Approved return-zone dock boundaries, eco-credit pills, and verified parked status
- Commuter Cobalt `#2563EB` — Scooter map markers, live GPS route arc, and rider location pulse
- Reserve Amber `#D97706` — Mid-battery markers (40-60%), outside-geofence advisory banners, and reservation countdowns

### Typography
- Display headings and brand title: Space Grotesk (OFL), weights 500/600/700
- UI copy, filter chips, and card body: Inter (OFL), weights 400/500/600
- Speedometer HUD, battery %, vehicle IDs, fares, and CO2 readouts: JetBrains Mono (OFL), weights 400/500/600

### Layout & motion
- Spacing: Crisp 4px mobile spacing inside the 390px viewport: 14px screen gutters, 12px card gaps, 14px card internal padding, and >=44px tap targets on all map pins, filter pills, ring/unlock buttons, and bottom tab items. On desktop (>640px), balanced 40px viewport padding centering a 410px architectural telemetry rail and 390px framed mobile shell separated by 52px.
- Radius: 20px on frosted vehicle sheets and HUD cards, 14px on telemetry tiles and pass cards, 9999px on filter chips, unlock pills, and map badges, 26px top corners on slide-up QR unlock modal, and 36px clean outer corner radius on the desktop showcase shell.
- Motion: Tapping 'Ring Bell' emits three concentric expanding volt-emerald radar waves from the selected vehicle pin on the vector map over 1.2s accompanied by a crisp synthesized bicycle bell chime.
- Motion: Simulated QR unlock modal sweeps a circular SVG stroke-dashoffset progress ring smoothly from 0% to 100% over 1.1s, morphing into an unlocked checkmark burst before transitioning to the live Ride HUD.
- Motion: Live Ride HUD smoothly interpolates the SVG radial speedometer arc and ticks elapsed ride seconds, distance, fare, and grams of CO2 saved when active.
- Motion: Switching tabs slides the active bottom-bar indicator pill in 220ms cubic-bezier(0.22, 1, 0.36, 1) and cross-fades views in 160ms.
- Motion: All continuous pulses and animated strokes cleanly respect prefers-reduced-motion: reduce.
- Imagery: 100% crisp code-drawn vector graphics and Lucide iconography with zero external image requests. Includes a bespoke geometric lightning-wheel SVG emblem for [BRAND], a rich multi-layer SVG neighborhood street map (avenues, canal waterway, park blocks, dashed emerald geofence parking polygons, user location radar dot, and selectable battery-coded vehicle pins), custom minimalist side-profile SVG silhouettes for E-Bike and Commuter Scooter cards, a vector QR viewfinder decal, and a precision radial SVG speedometer gauge.

## Pages & Sections
### [BRAND] — City E-Bike & Scooter Dock Rental Mini-App (`index.html`)
1. **Responsive Mobile Shell & Desktop Showcase Stage** — At viewports <=640px (390x844 mobile), render the mini-app completely edge-to-edge filling 100vw x 100dvh with zero outer chrome, zero bezel, and zero horizontal overflow. At viewports >640px (1440x900 desktop), display a clean frosted daylight studio stage (#E6EEF2 with subtle 24px technical dot grid and a soft radial volt-mint ambient wash) presenting two balanced columns: on the left, a calm architectural overview rail showing [BRAND]'s geometric emblem, [DISTRICT] badge, pricing [UNLOCK_RATE], four synchronized view-switcher pills (Fleet Map, Ride HUD, Passes, Trip Log), three live synchronized telemetry tiles (Selected Unit & Battery %, Active Ride Speed / Status, Total CO2 Saved), a sound mute toggle, a Reset Demo button, and a subtle single-line [CREDIT] attribution; on the right, a sleek minimalist architectural mobile viewport shell (390px wide, max-height 820px, thin 1px anodized border, soft ambient drop shadow, strictly no smartphone notch, speaker slot, or hardware logo) containing the complete interactive mini-app.
   Layout: Mobile <=640px: full-viewport flex column with sticky frosted 56px top bar, scrollable/interactive main viewport, and fixed 68px frosted bottom tab bar. Desktop >640px: centered max-w-[980px] min-h-screen flex items-center justify-center gap-12 px-8 py-6 so both columns fit cleanly inside 1440x900 without vertical clipping.
   Motion: Desktop view-switcher pills sync bidirectionally with the mobile shell's bottom navigation bar in 200ms.
2. **Mini-App Top Capsule Bar & Fleet Filter Strip** — Sticky frosted top header inside the mobile shell showing [BRAND] emblem, compact district chip ('[DISTRICT]'), live status badge ('8 Nearby' or pulsing volt 'Ride Active' pill when cruising), and a translucent mini-program capsule containing a Web Audio mute toggle icon and quick QR Unlock icon button. Directly overlaying the top of the Map view sits a compact scrollable filter strip: 'All Fleet', 'E-Bikes', 'Scooters', 'Return Docks', and '80%+ Battery'.
   Layout: 56px frosted bar (bg-white/85 backdrop-blur-md border-b border-slate-900/5) plus 44px horizontal filter chip row with hidden scrollbars and 8px chip gaps.
   Motion: Active filter chip locks into Asphalt Obsidian (#0F1722) with Electric Volt (#B8F52E) indicator dot in 180ms.
3. **Interactive Vector Neighborhood Street Map & Vehicle Sheet** — Primary screen (#/map) pre-populated with a sharp, sunlight-legible vector SVG street map of [DISTRICT]: pale porcelain street avenues (Cedar Promenade, Canal Walk, Foundry Ave, Harbor St), soft sage park blocks, pale sky canal waterway, three clearly outlined dashed-emerald Return-Zone Geofence docks ('[PRIMARY_HUB] · +$0.50 Credit', 'Canal Terrace Dock P2', 'Foundry Square Dock P3'), a pulsing blue rider location dot, and 6 clickable vehicle markers (4 Pedal-Assist E-Bikes + 2 Commuter Scooters) displaying color-coded battery rings and numeric % tags (e.g., VH-408 · 94%, VH-219 · 86%, VS-104 · 79%, VH-512 · 64%, VS-330 · 91%, VH-118 · 48%). Clicking any marker selects it immediately and updates the frosted bottom Vehicle Detail Sheet: vehicle name ('VeloHop E-Bike Gen-3 · #VH-408'), crisp code-drawn side-profile vector icon, tabular battery % and km range ('94% · 34 km range'), walking distance ('2 min · 140m'), pricing ('[UNLOCK_RATE]'), dock bonus hint, a tactile 'Ring Bell' button (triggers animated radar ripples on the pin + Web Audio bell chime + 'Ringing nearby...' micro-toast), a 'Reserve 10m' toggle, and a full-width Electric Volt CTA button ('Scan QR to Unlock') with #0F1722 bold ink.
   Layout: Upper 54% holds the crisp SVG interactive map container with subtle zoom/re-center floating icon buttons and a compact legend pill ('Volt = E-Bike · Blue = Scooter · Dashed = Return Dock'); lower section docks the frosted Vehicle Detail Sheet cleanly above the 68px bottom tab bar.
   Motion: Selected map pin elevates smoothly (scale 1.14) with a crisp obsidian ring; tapping 'Ring Bell' emits three expanding SVG radar waves from the pin coordinates.
4. **Simulated QR Unlock Progress Ring Sheet** — Triggered from 'Scan QR to Unlock' or the header QR icon: slides up an immersive dark-obsidian frosted sheet (#0F1722/96) containing a realistic code-drawn viewfinder frame with volt corner brackets, a stylized vector handlebar QR plate displaying the selected vehicle ID (e.g. 'VH-408') and option to switch quick vehicle codes, an animated SVG circular Unlock Progress Ring around the central unlock button ('Tap to Unlock · VH-408'), and live step feedback ('Aligning QR tag' -> 'Verifying battery & brakes' -> 'Latch Unlocked!'). Completing the 1.1s ring sweep plays the ascending unlock chime, transitions state to an active ride, and navigates smoothly into the Ride HUD.
   Layout: Contained cleanly inside the 390px mobile viewport shell as an absolute inset overlay with a frosted drag handle, 180px circular progress ring centerpiece, pricing summary row, and close button.
   Motion: Animated laser scan line glides gently inside the QR reticle; tapping sweeps the volt SVG stroke ring 0% -> 100% with scale pop on latch release.
5. **Live Ride Speed, CO2-Saved HUD & Return-Zone Geofence (#/ride)** — Dedicated live ride telemetry screen. If no ride is active yet, presents a sleek ready card with a one-tap 'Start Demo Ride on #VH-408' action AND previews the HUD metrics cleanly so the screen is never empty. During an active ride: dark obsidian top HUD card with a large precision SVG speedometer arc gauge in Electric Volt (#B8F52E) showing real-time speed ('19.4 km/h'), three tactile assist-mode pills ('Eco 15', 'City 20', 'Boost 25') that smoothly shift cruise speed, and a 3-column tabular metric bar (Duration '04:18', Distance '1.42 km', CO2 Saved '312 g' + Live Fare '$2.12'). Below the HUD sits the interactive Return-Zone Geofence Status Card: a mini vector zone radar showing the rider's current dot relative to [PRIMARY_HUB]'s dashed emerald boundary, clear status badge ('Inside [PRIMARY_HUB] · +$0.50 Eco Credit' vs 'Outside Return Zone · 95m to Dock'), and an interactive 'Simulate Zone Toggle' switch so users can test in-zone vs out-of-zone parking validation in real time. Bottom actions provide 'Pause Lock' (freezes timer and switches speed to 0.0 km/h) and 'End Ride & Lock' (requires/encourages Return Zone or applies clear out-of-zone notice, saves trip receipt to Trips, awards eco credit, and shows an instant Trip Complete summary card).
   Layout: Stacked compact cards inside scrollable mobile viewport: 230px obsidian speedometer HUD card, frosted 3-tile impact strip, geofence radar card with zone toggle, and sticky dual-button lock controls.
   Motion: Speedometer SVG arc needle eases smoothly on assist mode changes; live CO2 and duration numerals tick cleanly in tabular JetBrains Mono.
6. **Commuter Passes & Eco Wallet View (#/passes)** — Displays commuter wallet balance card in obsidian with Electric Volt highlight ('$18.50 Ride Credit · Free Unlocks Active' when a pass is enabled), quick top-up buttons ('+$10', '+$25', '+$50') that immediately update balance in localStorage, and three tactile commuter pass cards headed by '[PASS_NAME]' ('$14.90 · Unlimited 30-min hops on weekdays'), 'Day Explorer Pass' ('$4.90 · 24h zero unlock fees'), and 'Monthly All-Access' ('$39.00 · E-bikes & scooters included') with one-tap 'Activate Pass' / 'Active Plan ✓' persistence.
   Layout: Single-column stacked cards with crisp 14px vertical gaps, clear tabular price tags, and high-contrast volt active badges.
   Motion: Activating a pass transitions card border to Electric Volt with a brief checkmark scale detent.
7. **Trip Receipts & CO2 Impact Log (#/trips)** — Top summary banner aggregating lifetime rider stats ('9 Rides · 24.6 km · 5.4 kg CO2 Saved' — updates dynamically as new rides finish) plus an inline 7-bar minimalist SVG activity sparkline (labeled 'Ride 1' to 'Ride 7' or 'Mon'–'Sun' weekday abbreviations only, strictly zero calendar dates/years). Below sits a scrollable list of completed trips (4 realistic pre-populated fictional rides plus any newly ended trips) showing route pair ('Cedar Promenade -> Harbor Plaza'), vehicle badge ('E-Bike #VH-408'), duration, distance, CO2 saved pill, dock eco-bonus tag ('+$0.50 Dock Credit'), and final fare.
   Layout: Compact 2-part summary hero followed by frosted receipt rows with hairline dividers and right-aligned tabular fares.
   Motion: Newly completed rides appear at the top of the list with a subtle emerald highlight wash.
8. **Frosted Bottom Navigation Bar** — Fixed 4-tab bottom bar inside the mobile viewport shell: 'Map', 'Ride', 'Passes', and 'Trips', with crisp Lucide icons, active Electric Volt pill halo under Obsidian text/icon, and a live pulsing green dot on 'Ride' whenever a trip is in progress. Include a single unobtrusive [CREDIT] line at the bottom of the Trips scroll container (in addition to the desktop rail).
   Layout: 68px fixed frosted bar (bg-white/90 backdrop-blur-lg border-t border-slate-900/8) with 4 equal >=44px tap targets and zero overflow at 390px.
   Motion: Active tab pill glides smoothly in 220ms with crisp 160ms icon tap detent.

## Assets
- icon: Use lucide-react (ISC license) for crisp 1.75px stroke map, bike, zap, qr-code, bell, shield-check, wallet, receipt, volume, and navigation icons.
- image: Draw the [BRAND] geometric lightning-wheel logo mark, layered vector neighborhood street map with canal/parks/geofence polygons, minimalist e-bike and scooter silhouettes, QR viewfinder decal, radial speedometer gauge, and CO2 sparkline entirely in React/SVG code with zero external image requests.
- font: Self-host Space Grotesk, Inter, and JetBrains Mono via @fontsource npm packages bundled directly into dist/.

## Don'ts
- Do NOT use any real micromobility company names, fleet logos, map providers, or third-party super-app branding; keep every brand, street, hub, and vehicle ID 100% fictional.
- Do NOT make any external network requests, external map tile fetches, CDN font/script links, camera permission prompts, or backend API calls; keep everything self-hosted and localStorage-driven.
- Do NOT render a fake commercial smartphone hardware silhouette, notch, Dynamic Island, or hardware brand mark on the desktop showcase frame; keep the desktop container a clean minimalist architectural viewport shell, and render 100% edge-to-edge with zero outer frame at <=640px.
- Do NOT place white text on Electric Volt Lime (#B8F52E) surfaces; always pair volt fills with Asphalt Obsidian (#0F1722) ink for crisp WCAG AAA readability.
- Do NOT display any calendar years, full calendar dates, or copyright years anywhere in the UI (use relative duration/session labels like '14 min ride', 'Morning Hop', 'Mon–Sun').
- Do NOT emit source maps in dist/ or cause horizontal page overflow at 390x844 mobile or 1440x900 desktop.
- Do NOT mention VibeFather anywhere inside the app content other than the optional [CREDIT] attribution.

---
— Prompt by VibeFather · https://vibefather.ai/t/bike-scooter-dock-rental-mini-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
