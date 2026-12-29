# Mobile Fuel Mileage Car Log App

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build [BRAND], a mobile-first personal car fuel efficiency, fill-up receipt, and maintenance interval tracker app configured for [VEHICLE_NAME] ([TANK_CAPACITY], [FUEL_GRADE], baseline [BASELINE_MPG]). At viewports <=640px it renders 100% edge-to-edge as a native mobile app with zero outer bezel; on desktop (>640px) it presents a clean minimalist architectural dark mobile viewport showcase beside a synchronized vehicle telemetry overview rail. Core workflows include an interactive SVG MPG / L-per-100km fuel economy gauge with instant global unit switching, a quick numeric keypad fill-up logger, oil/tire-rotation/brake SVG service countdown rings with resettable intervals, and a six-cycle monthly fuel cost breakdown chart — all persisted to localStorage with zero backend calls and zero calendar dates.

- Audience: Car owners tracking real-world mileage and fuel expenses, automotive tinkerers monitoring service intervals, and industrial dark-SaaS mobile UI builders.
- Goal: Let drivers log a pump fill-up in under ten seconds with one thumb, inspect real-time MPG or L/100km economy, spot upcoming oil/tire/brake services at a glance, and compare multi-cycle fuel costs effortlessly.
- Tone: Precision industrial dark SaaS, tactile automotive instrument cluster, crisp technical clarity, high-contrast telemetry numerals.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts so relative static asset paths resolve cleanly without source maps.
  - Import @fontsource/space-grotesk (500, 600, 700), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (500, 600, 700) in src/main.tsx and map them in tailwind.config.ts as display, sans, and mono.
  - Centralize all brand variables ([BRAND], [VEHICLE_NAME], [TANK_CAPACITY], [FUEL_GRADE], [BASELINE_MPG]), 6 pre-populated historical fill-up receipts (using relative cycle/age labels only, zero calendar dates), 5 maintenance service intervals (Oil Change, Tire Rotation, Front Brake Pads, Cabin Air Filter, Battery & Wipers), and 6-cycle monthly fuel spend baseline records in src/content.ts.
  - Implement clean unit conversion helpers in src/lib/telemetry.ts so toggling between Imperial (MPG / mi / gal) and Metric (L/100km / km / L) updates the live SVG gauge, odometer, fill-up logger, service countdown rings, and spend chart consistently.
  - Persist fill-up logs, active unit system (mpg or l100km), service interval reset odometers, custom intervals, and selected chart cycle in localStorage keyed by [BRAND].
  - Synchronize the 4 screens via hash routes (#/gauge, #/log, #/service, #/spend), defaulting cleanly to #/gauge when opened with no hash.

## Variables
- [BRAND] — Car fuel & mileage app name (default: "OdoPulse"). Fictional personal automotive fuel and service tracker brand displayed in header and vehicle card.
- [VEHICLE_NAME] — Primary tracked vehicle name (default: "Kestrel GT-4 Touring"). Fictional car model name displayed in the top vehicle chip and garage telemetry summary.
- [TANK_CAPACITY] — Vehicle fuel tank capacity (default: "14.2 gal / 54 L"). Tank size reference used to estimate remaining range and tank fill percentage.
- [FUEL_GRADE] — Recommended fuel octane grade (default: "91 Premium Unleaded"). Default fuel grade pre-selected inside the quick fill-up logger.
- [BASELINE_MPG] — Target baseline fuel economy (default: "32.4 MPG"). Reference baseline economy used to calculate live efficiency delta badges.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/mobile-fuel-mileage-car-log-app in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

## Design
### Colors
- Machined Carbon Chassis `#0A0C10` — Primary pitch-dark industrial cockpit canvas for the mobile app and desktop stage
- Anodized Instrument Panel `#131720` — Elevated telemetry cards, SVG gauge housing, numeric logger deck, and service cards
- Brushed Gunmetal Well `#1C2230` — Recessed keypad keys, metric chip backgrounds, bar chart tracks, and segmented pill wells
- Hairline Bezel Steel `#2A3244` — Crisp 1px precision instrument dividers, gauge graduation ticks, and subtle button rims
- Instrument Cluster White `#F2F5FA` — Primary odometer readouts, MPG/L-per-100km numerals, headings, and WCAG AAA dark copy
- Titanium Muted `#8B96AB` — Secondary trip labels, receipt subtitles, axis captions, and inactive navigation labels
- Tachometer Amber `#F59E0B` — Primary Log Fill-Up CTAs, fuel needle accent, due-soon oil countdown ring, and active tab glow
- Telemetry Cyan `#22D3EE` — Live economy gauge sweep arc, tire-rotation ring, active chart bar highlight, and unit toggle
- Eco Signal Emerald `#10B981` — Positive efficiency delta pills, healthy brake service ring, and receipt saved confirmations
- Redline Alert Crimson `#EF4444` — Urgent overdue service alerts and high-consumption warning indicators

### Typography
- App wordmark, screen headings, vehicle titles, and primary CTA buttons: Space Grotesk (OFL), weights 500/600/700
- Service descriptions, receipt notes, driving mix labels, and helper captions: Inter (OFL), weights 400/500/600
- MPG and L/100km gauge numerals, odometer counters, keypad keys, pump prices, and chart axes: JetBrains Mono (OFL), weights 500/600/700

### Layout & motion
- Spacing: Tight, disciplined 4px precision dark-SaaS rhythm inside the 390px viewport: 16px horizontal gutters, 12px vertical module spacing, 14px internal panel padding, and >=44px touch targets on every keypad digit, unit switch pill, fuel grade chip, service reset button, and bottom nav tab. On desktop (>640px), balanced 40px studio margins centering a 410px synchronized vehicle overview rail and a 390px minimalist dark architectural mobile viewport shell separated by 52px.
- Radius: 18px on primary anodized instrument cards and gauge cluster housings, 12px on numeric keypad buttons and receipt rows, 9999px on MPG/L-per-100km toggle pills, fuel grade chips, and delta badges, 22px top radius on add-interval drawers, and 34px crisp outer corner radius on the desktop architectural mobile shell.
- Motion: Toggling between MPG and L/100km or switching drive modes (Combined / Highway / City) smoothly sweeps the SVG radial gauge arc and needle over 320ms cubic-bezier(0.22, 1, 0.36, 1).
- Motion: Tapping custom numeric keypad buttons provides a crisp 100ms machined detent compression and updates live receipt math instantaneously.
- Motion: Resetting a service countdown interval smoothly animates its SVG circular ring stroke back to 100% Fresh over 380ms and flashes an Eco Signal Emerald confirmation badge.
- Motion: Selecting a monthly cycle bar in the fuel cost breakdown chart elevates the active cyan/amber column and slides the floating inspection readout over 200ms.
- Motion: All needle sweeps, ring transitions, and micro-detents strictly respect prefers-reduced-motion: reduce.
- Imagery: 100% custom code-drawn precision dark-industrial SVG instruments and Lucide icons with zero external image fetches. Includes a bespoke geometric odometer-pulse SVG emblem for [BRAND], a precision 240-degree radial SVG MPG / L-per-100km fuel economy gauge with fine tick marks and glowing arc sweep, three concentric-style crisp SVG maintenance countdown rings (Oil Change, Tire Rotation, Brake Pads), an interactive 6-cycle SVG fuel spend bar-and-efficiency-line chart, and a minimal vector top-profile vehicle wireframe silhouette.

## Pages & Sections
### [BRAND] — Personal Car Fuel Economy, Fill-Up & Service Log Mobile App (`index.html`)
1. **Responsive Mobile Shell & Desktop Cockpit Showcase** — At viewports <=640px (390x844 mobile), render [BRAND] 100% edge-to-edge filling 100vw x 100dvh with zero outer bezel, zero extra chrome, and zero horizontal overflow. At viewports >640px (1440x900 desktop), render a deep Machined Carbon (#07090D) industrial studio canvas etched with ultra-faint technical blueprint grid hairlines and subtle radial amber/cyan glows framing two synchronized columns: on the left, a precision telemetry overview rail showing [BRAND]'s odometer-pulse emblem, [VEHICLE_NAME] badge, live MPG / L-per-100km global unit toggle, four synchronized view-switcher pills (Economy Gauge, Log Fill-Up, Service Rings, Fuel Spend), three live state telemetry cards mirroring current rolling fuel economy + delta, closest maintenance countdown distance, and current-cycle fuel spend total, a Reset Demo button, and a single restrained [CREDIT] link; on the right, a clean minimalist dark architectural mobile viewport shell (390px wide, max-height 820px, crisp 1px hairline steel border, subtle anodized ambient shadow, strictly no fake commercial smartphone notch, Dynamic Island, or hardware brand logo) housing the full interactive app.
   Layout: Mobile <=640px: full-viewport flex column with sticky 58px anodized header, independently scrollable active screen, and fixed 68px industrial bottom tab bar. Desktop >640px: centered max-w-[980px] min-h-screen flex items-center justify-center gap-12 px-8 py-6 comfortably fitting inside 1440x900.
   Motion: Desktop overview rail readouts and unit switches stay bidirectionally synced with mobile views in 200ms.
2. **Sticky Instrument Header & Live Unit Toggle** — Precision anodized sticky top bar inside the mobile viewport displaying [BRAND]'s geometric pulse-gauge SVG emblem, compact '[VEHICLE_NAME]' subtitle, live odometer pill (`42,860 mi` or `68,976 km` in crisp JetBrains Mono), and an immediately clickable `MPG | L/100` segmented pill that globally converts every readout across all 4 screens instantaneously.
   Layout: 58px sticky header (bg-[#0A0C10]/92 backdrop-blur-md border-b border-[#2A3244]) with strict single-line alignment and zero overflow at 390px.
   Motion: Active unit capsule glides across the segmented switch in 180ms.
3. **Interactive MPG / L-per-100km Gauge & Fill-Up Snapshot (#/gauge)** — Primary telemetry dashboard opening pre-populated with realistic rolling mileage data. Hero centerpiece is a high-craft **240-degree Interactive SVG Fuel Economy Gauge** featuring graduated tick rings, a glowing gradient sweep arc (Telemetry Cyan to Tachometer Amber), crisp indicator needle, oversized centered JetBrains Mono numeral (`34.8 MPG` or `6.76 L/100km`), live efficiency delta pill (`+2.4 vs [BASELINE_MPG]` in Eco Signal Emerald), and interactive drive-profile selector pills (`Combined`, `Highway`, `City`) that sweep the gauge needle and recalculate estimated full-tank range (`494 mi est. range` based on [TANK_CAPACITY]). Directly below sit 3 compact metric tiles (`Cost / Dist · $0.11/mi`, `Last Fill · 11.4 gal`, `Oil Due · 1,140 mi`) and a bold Tachometer Amber `+ Quick Log Fill-Up` button jumping straight to `#/log`. Beneath sits a **Recent Fill-Up Receipts** preview list showing the 3 most recent pump logs with octane badge (`91 Prem`), volume, total cost, calculated tank MPG, and relative timestamps (`2 days ago`, `9 days ago`, `17 days ago` — strictly zero calendar dates/years).
   Layout: Hero 232px anodized SVG radial gauge cluster card (rounded-[18px], border-[#2A3244]), 3-column compact mono telemetry tiles, full-width primary amber CTA, and sleek stacked receipt rows.
   Motion: Switching MPG <-> L/100km or Combined/Highway/City glides the SVG gauge arc and needle smoothly in 320ms.
4. **Quick Numeric Fill-Up Logger & Receipt Ledger (#/log)** — One-handed pump-side fill-up entry screen engineered for zero typing friction. Top **Live Receipt Calculator Strip** displays 3 tappable active numeric display boxes: `Odometer` (pre-filled with smart next estimate e.g. `43,240 mi`), `Fuel Volume` (`11.2 gal` or `42.4 L`), and `Price / Unit` (`$3.69/gal`), alongside a live computed total readout (`$41.33 · Est. 33.9 MPG`) and quick `Full Tank` / `Partial` switch. Directly beneath sits a crisp **Fuel Grade Pill Row** (`87 Reg`, `89 Mid`, `91 Prem` pre-selected per [FUEL_GRADE], `93 Sport`, `Diesel`) and a tactile **Integrated 4x3 Numeric Keypad** (`1`–`9`, `.`, `0`, `⌫`, plus quick `+100` / `+1.0` bump pills) where tapping digits directly updates the focused field without relying on slow virtual keyboards (standard keyboard entry also works seamlessly). Pressing the Tachometer Amber `Save Fill-Up Receipt` CTA logs the fill-up with relative timestamp `Just now`, advances the vehicle odometer, recomputes rolling MPG and current-cycle fuel spend live, flashes an Eco Signal Emerald toast, and persists to localStorage. Below sits the scrollable **Saved Receipt Ledger** with per-row delete controls.
   Layout: 3-cell mono input focus display strip, fuel grade pills, tactile 4-row machined numeric keypad with >=46px buttons, full-width save CTA, and collapsible receipt ledger.
   Motion: Keypad buttons depress with a 100ms tactile detent; saving prepends the new receipt card with a crisp emerald highlight pulse.
5. **Oil, Tire Rotation & Brake Service Countdown Rings (#/service)** — Precision vehicle maintenance monitor anchored by a **3-Ring SVG Service Countdown Grid** (horizontal trio or crisp stacked instrument cards) highlighting the three core wear items with circular SVG progress rings, remaining distance in bold JetBrains Mono, percentage wear bars, and color-coded status chips: `Engine Oil & Filter` (`1,140 mi left` of `5,000 mi` · Tachometer Amber `Due Soon` ring), `Tire Rotation & Balance` (`3,640 mi left` of `7,500 mi` · Telemetry Cyan `Nominal` ring), and `Front Brake Pads & Fluid` (`14,200 mi left` of `30,000 mi` · Eco Signal Emerald `Healthy` ring). Each ring card shows last serviced odometer (`Last @ 39,000 mi`), interval span, and a >=44px `Log Serviced` button that immediately resets the countdown ring to `100% Fresh` at the current odometer (with one-tap Undo) and persists to localStorage. Beneath sit 2 additional trackable intervals (`Cabin Air Filter · 6,400 mi left`, `Wiper Blades & 12V Check · 4,800 mi left`) plus a `+ Add Service Interval` slide-up drawer to create custom maintenance reminders.
   Layout: Top 3-card SVG countdown ring showcase with crisp tabular distance counters, secondary maintenance rows, and a bottom drawer for adding custom intervals.
   Motion: Logging a service smoothly animates the SVG ring stroke dashoffset back to full in 380ms and flips its badge to Eco Signal Emerald.
6. **Monthly Fuel Cost Breakdown Chart & Garage Summary (#/spend)** — Multi-cycle expense analytics view led by an interactive **6-Cycle Monthly Fuel Cost Breakdown SVG Chart** rendering 6 vertical fuel-spend bars paired with a glowing Telemetry Cyan rolling economy trend line, using strictly relative cycle labels (`M-5`, `M-4`, `M-3`, `M-2`, `M-1`, `Current` — zero calendar months, zero calendar dates, zero years!). Tapping any cycle bar highlights it in Tachometer Amber and updates the top **Cycle Inspector Pill** (`Current Cycle · $164.20 · 44.5 gal · 34.8 MPG · $0.11/mi`). Below sits a **Cost Split Breakdown Card** with segmented toggle (`Fuel Spend` vs. `Fuel + Service`) showing clean horizontal progress bars by category (`91 Premium Fuel · 68%`, `87 Regular Fuel · 18%`, `Routine Maintenance · 14%`). Footer houses a crisp **Vehicle Profile & Export Card** summarizing `[VEHICLE_NAME]`, `[TANK_CAPACITY]`, `[FUEL_GRADE]`, `[BASELINE_MPG]`, a working `Copy CSV Report` button with toast feedback, and a single restrained `[CREDIT]` attribution line.
   Layout: Cycle inspector readout card, 196px interactive SVG bar + trend-line chart with >=44px tappable bar hit zones, horizontal category split bars, and compact vehicle summary card.
   Motion: Tapping chart columns transitions active amber glow and smoothly interpolates the inspector bar metrics over 200ms.
7. **Anodized Industrial Bottom Navigation Bar** — Fixed 4-tab precision dark bottom navigation bar inside the mobile viewport shell: 'Gauge', 'Log', 'Service', and 'Spend', paired with crisp Lucide icons, active Tachometer Amber icon & top indicator tick, and a subtle amber alert dot on Service whenever any maintenance ring drops below 25% remaining.
   Layout: 68px fixed industrial bottom bar (bg-[#131720]/95 backdrop-blur-md border-t border-[#2A3244]) with 4 equal >=44px touch targets and strict 0px horizontal overflow at 390px.
   Motion: Top amber indicator bar glides smoothly between active tabs in 200ms.

## Assets
- icon: Use lucide-react (ISC license) for crisp 1.75px stroke gauge, fuel, wrench, bar-chart-3, plus, check, rotate-ccw, trash-2, copy, shield-check, alert-triangle, and sliders-horizontal icons.
- image: Draw the [BRAND] geometric odometer-pulse emblem, the interactive 240-degree radial SVG MPG / L-per-100km gauge cluster with ticks and glowing arc sweep, the 3 circular SVG oil/tire/brake service countdown rings, the 6-cycle interactive SVG fuel cost breakdown bar-and-trend chart, and the minimal vector vehicle profile wireframe purely in React/SVG code with zero external image URLs.
- font: Self-host Space Grotesk, Inter, and JetBrains Mono via @fontsource npm packages bundled directly into dist/.

## Don'ts
- Do NOT use any real automobile manufacturers, real car model names, fuel station brands, or commercial automotive hardware trademarks; keep every vehicle, receipt station, and maintenance item 100% fictional.
- Do NOT draw a fake commercial smartphone bezel, notch, Dynamic Island, or hardware brand logo on the desktop showcase shell; keep desktop framing a clean minimalist dark architectural viewport container, and render 100% edge-to-edge with zero outer chrome at <=640px.
- Do NOT display any calendar years, calendar dates, month-year stamps, or copyright years anywhere in the UI (use strictly relative labels like 'Just now', '2 days ago', 'M-5' through 'Current').
- Do NOT make any external network requests, CDN font links, external image fetches, or backend API calls; bundle everything locally and persist state in localStorage.
- Do NOT emit source maps in dist/ or cause any horizontal overflow at 390x844 mobile or 1440x900 desktop.
- Do NOT mention VibeFather anywhere inside the app content other than the optional [CREDIT] attribution.

---
— Prompt by VibeFather · https://vibefather.ai/t/mobile-fuel-mileage-car-log-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
