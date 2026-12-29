# Badminton Tennis Court Booking Mini-App

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A mobile-first badminton, padel, and tennis court booking, split-cost calculator, and open doubles match-finder mini-program for [BRAND] in [ARENA_DISTRICT]. On mobile viewports (<=640px) the interface renders edge-to-edge as a native mini-app with zero horizontal overflow; on desktop (>640px) it presents a stark dark architectural framed mobile viewport alongside an interactive quick-scenario showcase deck.

- Audience: Badminton, padel, and tennis players, doubles leagues, and racquet club operators seeking fast hourly court-grid booking, instant per-player cost splitting, open-match discovery, and automated QR turnstile check-in.
- Goal: Let players switch sports, pick open hourly court slots on a high-contrast availability grid, compute real-time split-court pricing per player, toggle into open doubles lobbies, and unlock turnstile entry with a deterministic SVG QR pass stored in localStorage.
- Tone: Electric, crisp, athletic, data-forward, and razor-sharp—like a high-frequency dark sports telemetry terminal designed for rapid one-handed mobile court reservations.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build.sourcemap: false in vite.config.ts so static assets resolve cleanly over relative paths with zero source maps.
  - Import @fontsource/space-grotesk (500, 600, 700), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (400, 500, 600) directly inside src/main.tsx.
  - Centralize all club copy, arena details, sport court layouts, hourly rate matrices, equipment add-ons, open doubles lobbies, partners, and pass metadata in src/content.ts so swapping variables updates the whole app.
  - Persist selected court slots, booked reservations, joined open lobbies, hosted lobbies, turnstile unlock state, and split preferences in localStorage under a namespace derived from [BRAND], with a one-click reset inside the desktop showcase panel.
  - Use crisp 1px stark-grid borders, high-contrast #07090B text on #C8FF00 volt fills, and full prefers-reduced-motion support that halts continuous canvas animations gracefully.

## Variables
- [BRAND] — Racquet club brand name (default: "RallyCourt Club"). Fictional badminton, padel, or tennis club name.
- [ARENA_DISTRICT] — Club district & city (default: "Riverfront Arena, Chicago"). Fictional arena neighborhood and city shown in the top bar.
- [SIGNATURE_SURFACE] — Featured court surface specification (default: "Pro Matte Cushion"). Court surface highlight label displayed on the court blueprint card.
- [PASS_TIER] — Turnstile membership pass tier (default: "Volt Prime Access"). Title printed on the digital turnstile QR entry pass.
- [COURT_CAPACITY] — Active club courts count (default: "12 Indoor Courts"). Facility capacity indicator shown in live availability headers.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/badminton-tennis-court-booking-mini-app in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

## Design
### Colors
- Carbon Pitch `#07090B` — Primary mobile app canvas and stark dark desktop arena backdrop
- Monolith Surface `#101419` — Stark grid cards, lobby panels, bottom sheets, and desktop control deck
- Court Well `#171D24` — Recessed availability grid cells, sport segmented bar, and split calculator tray
- Electric Volt `#C8FF00` — Signature primary accent for open/selected court cells, join toggles, and primary CTAs
- Telemetry Cyan `#22D3EE` — Secondary accent for vector court lines, skill badges, and arena climate telemetry
- Signal Coral `#F43F5E` — Peak-hour tags, full-lobby alerts, and booked slot lock accents
- Chalk White `#F4F7FA` — High-contrast headings, court numbers, and primary readable labels
- Slate Metric `#94A3B8` — Secondary player metadata, skill tags, and hourly unit labels
- Stark Gridline `#232B35` — Crisp 1px monolith borders, court-by-hour dividers, and frame seams

### Typography
- Display & Arena Headers: Space Grotesk (OFL), weights 500/600/700
- Body & Interactive Controls: Inter (OFL), weights 400/500/600
- Court Codes, Split Math & Gate IDs: JetBrains Mono (OFL), weights 400/500/600

### Layout & motion
- Spacing: Crisp tight mobile rhythm on <=640px with 16px screen gutters, 12px stacked card spacing, >=44px tap targets, and a 68px fixed stark bottom navigation bar. On desktop (>640px), centered two-column dark monolith showcase (max-w-1160px, 48px column gap) pairing the 396px x 812px framed mobile viewport beside a 420px scenario control deck.
- Radius: Sharp architectural minimalism: 14px for primary cards and bottom sheets, 10px for court matrix cells and sport buttons, 9999px for live arena pills, and 36px for the unbranded desktop viewport frame.
- Motion: 160ms cubic-bezier(0.22, 1, 0.36, 1) crisp sliding indicator across the Badminton / Padel / Tennis sport bar and bottom tabs
- Motion: 220ms damped slide-up bottom sheet with carbon backdrop dim for Court Checkout, Split Pass, and Host Open Lobby drawers
- Motion: Instant SVG court-line stroke morph and highlight sweep when switching between Badminton, Padel, and Tennis court blueprints
- Motion: Subtle 60fps HTML5 Canvas geometric shuttle/ball rally arc pulse inside the Open Lobbies arena banner, halting cleanly under prefers-reduced-motion
- Imagery: 100% crisp code-drawn graphics with zero external requests: top-down technical SVG court diagrams for Badminton, Padel, and Tennis with glowing volt and cyan court markings, geometric shuttle-prism brand emblem SVG, minimal HTML5 Canvas rally trajectory visualizer, deterministic high-contrast SVG QR turnstile code, and Lucide vector iconography.

## Pages & Sections
### [BRAND] — Racquet Court Booking Mini-App (`index.html`)
1. **Dual-Mode Stark App Shell & Desktop Scenario Showcase** — At <=640px (verified at 390x844), renders ONLY the edge-to-edge native mobile mini-app filling 100% viewport width and 100dvh height with zero outer phone bezel, zero sidebars, and zero horizontal overflow. At >640px (verified at 1440x900), renders a stark pitch-dark studio backdrop (#050709 crisp 28px hairline monolith grid with restrained #C8FF00 and #22D3EE corner radial glows) holding two centered columns: left features an unbranded minimal dark architectural mobile viewport shell (396px x 812px, 1px #2A3441 hairline border, clean top arena strip reading 'COURT B2 · LED READY' with signal bars and zero commercial smartphone hardware notch/silhouette) running the live interactive mini-app; right features the Quick Scenario Showcase Deck for [BRAND] with arena headline, live capacity telemetry pill ('[COURT_CAPACITY] · 7 Open Now'), 4 one-click scenario presets ('Book Court Matrix', 'Join Open Doubles', 'Scan Turnstile QR', 'Switch to Padel'), quick sport toggle pills ('Badminton', 'Padel', 'Tennis'), 'Simulate Gate Unlock' trigger, and 'Reset Demo State' button, plus a discreet bottom [CREDIT] line.
   Layout: CSS responsive switch at 640px (`sm:`). Mobile uses single full-bleed flex-col shell with scrollable main container and fixed bottom tab bar. Desktop uses centered `min-h-screen flex items-center justify-center px-8 py-6` two-column showcase (`gap-12`) keeping the entire framed viewport and scenario panel cleanly inside 1440x900.
   Motion: Desktop scenario presets flash a crisp 160ms #C8FF00 perimeter outline pulse on the mobile viewport frame and jump directly to the chosen tab and interactive state.
2. **Stark Arena Top Bar & Sport Mode Switcher** — Sticky inside the top of the mobile shell: left shows a custom geometric court-net SVG emblem + '[BRAND]' wordmark and '[ARENA_DISTRICT]' sublabel; right displays a live volt-accented court availability pill ('7/12 Open' with pulsing #C8FF00 indicator). Directly underneath sits a sharp 3-way segmented Sport Switcher ('Badminton', 'Padel', 'Tennis') that dynamically updates court IDs, hourly prices, court blueprint geometry, and open lobby filters.
   Layout: 56px compact sticky header (`bg-[#07090B]/92 backdrop-blur-md`) with 1px #232B35 bottom hairline and a full-width 3-column stark segmented sport bar immediately below.
   Motion: Crisp 160ms active pill glide with high-contrast #07090B label over #C8FF00 volt fill.
3. **Courts Tab — SVG Court Blueprint & Court-by-Hour Availability Matrix** — Pre-populated default active view. Starts with a compact top-down Technical SVG Court Blueprint card (136px tall) rendering exact court geometry for the active sport (Badminton doubles service lines, Padel glass-walled enclosure, or Tennis tramlines) in crisp #22D3EE and #C8FF00 vector strokes alongside live telemetry pills ('[SIGNATURE_SURFACE]', '750 LUX LED', '68°F AC'). Below sits relative day pills ('Today', 'Tomorrow', 'Sat', 'Sun' — strictly relative labels, zero calendar dates or years) and the signature interactive Court-by-Hour Availability Grid: 4 court rows ('B1 · Indoor', 'B2 · Center', 'B3 · Corner', 'B4 · Match' — switching to P1–P4 or T1–T4 by sport) across 5 hourly columns ('17:00', '18:00', '19:00', '20:00', '21:00'). Available cells show volt-outlined dark tiles with hourly price ('$24', '$32'), booked cells show muted cross-hatched 'Full' tiles, and tapped selected cells glow solid #C8FF00 with bold #07090B price. Pre-selected on load with 'B2 · 19:00 ($32)' so the booking summary and split calculator are live on first paint; tapping additional slots toggles multi-hour bookings cleanly.
   Layout: Full-width stark-bordered cards inside 16px horizontal padding; compact 6-column CSS grid (`court label + 5 hour columns`) fitting cleanly inside 390px with zero horizontal overflow (`min-h-[44px]` cells).
   Motion: SVG court-line stroke draw transition on sport switch and crisp 120ms tactile detent when toggling grid cells.
4. **Courts Tab — Split-Court Cost Calculator & Checkout Drawer** — Directly beneath the availability grid sits an interactive Split-Court Cost per Player module: player count selector pills ('2 Players', '4 Players', '6 Players' — defaulting to 4 Players for doubles), optional gear rental chips ('Feather Shuttles +$6', '2 Pro Racquets +$10', 'Grip & Towel +$4'), and a crisp tabular readout bar ('Court $32 + Gear $6 = $38 · $9.50 / player'). A sticky docked summary bar above the bottom tabs shows total selected hours, per-player split, and bold #C8FF00 CTA 'Reserve Court'. Tapping opens a damped slide-up Booking Confirmation Sheet summarizing selected courts, auto-floodlight activation toggle, club hour credit toggle ('Use 1h Volt Credit'), and 'Confirm Booking' action saving ticket '#RC-7104' to localStorage with a one-tap jump to the Gate QR pass.
   Layout: Stark monolith card with 1px #232B35 inner dividers, tabular-nums mono readouts, docked floating summary strip, and modal bottom sheet strictly bounded inside the mobile shell.
   Motion: 220ms spring slide-up confirmation sheet with crisp check badge and live confirmation toast.
5. **Lobbies Tab — Open Doubles Finder & One-Tap Join Toggles** — Open-match discovery hub opening with a sleek 118px interactive HTML5 Canvas 'Live Arena Pulse' court visualizer plotting subtle geometric rally trajectories across active lanes with a live stat badge ('6 Active Courts · 4 Open Lobbies'). Below sit filter pills ('All', 'Badminton', 'Padel', 'Tennis', 'Open Spot') and 4 pre-populated Open Doubles Lobby Cards: 'Fast Doubles · Court B3 · Today 19:00 · Club 3.5+ · 3/4 Joined · $8.50/ea', 'Glass-Wall Mix · Padel P2 · Today 20:00 · Club 3.8+ · 2/4 Joined · $12.00/ea', 'Baseline Rally · Tennis T1 · Tomorrow 18:00 · NTRP 4.0 · 3/4 Joined · $11.00/ea', and 'Social Shuttles · Court B1 · Tomorrow 20:00 · All Levels · 3/4 Joined · $7.50/ea'. Every card renders geometric SVG player slot dots and a high-contrast interactive 'Join Match' button that toggles to 'Joined ✓' (volt outline), adds 'Alex Mercer' to the roster, updates seat count live, and persists to localStorage. Includes a '+ Host Open Lobby' action opening a slide-up sheet to publish a custom doubles lobby immediately.
   Layout: Full-width canvas hero strip, wrap-safe filter chip row, stacked stark-grid lobby cards with right-aligned mono per-player split and >=44px join toggle buttons.
   Motion: 60fps subtle rally-arc motion on Canvas (disabled cleanly under prefers-reduced-motion) and 150ms button state morph on lobby join.
6. **Gate QR Tab — Turnstile Entry Pass & Floodlight Sync** — Digital club access center anchored by a brushed dark carbon pass card for '[PASS_TIER]' accented with a vertical #C8FF00 electric stripe, showing member name ('Alex Mercer'), rating ('Club 3.8'), active booking ('Court B2 · Today 19:00'), floodlight sync status ('Lights Arm 10m Prior'), and remaining court credit bar ('4.5 hrs Credit Left'). Below sits a sharp deterministic geometric SVG QR code inside a high-contrast #F8FAFC optical turnstile scan frame labeled 'RC-GATE-7104', an interactive 'Simulate Turnstile Scan' button that sweeps a vivid #C8FF00 laser beam across the QR and unlocks the gate ('Turnstile Open · Court B2 LED 100%'), plus a 'Copy Split Invite' button showing a live share toast.
   Layout: 16:9 stark carbon pass card with geometric court grid watermark, centered optical QR frame with 20px quiet zone, and full-width volt primary trigger below.
   Motion: Smooth horizontal #C8FF00 laser scan sweep across the QR frame during simulated turnstile check-in, transitioning status badge to unlocked.
7. **Profile Tab — Club Rating, Doubles Squad & Session Log** — Player hub pre-populated with member profile ('Alex Mercer · Club 3.8 · 14-Match Streak') and a 3-column stark KPI grid ('28 Wins', '64% Doubles', '4.5h Credit'). Below sits a Saved Doubles Partners list ('Maya Chen · 3.9', 'Devon Brooks · 3.7', 'Samir Patel · 4.1') with interactive 'Invite' toggle pills persisted in localStorage, followed by a clean Recent Match Log showing completed sessions by ticket ID, sport, court, score, and duration ('21-18, 21-16 · #RC-6980 · Badminton Doubles · Court B1 · 60 min', '6-4, 6-3 · #RC-6842 · Padel Doubles · Court P2 · 90 min' — strictly without calendar dates or years). Anchoring all four views is a 68px fixed stark bottom tab bar ('Courts', 'Lobbies', 'Gate QR', 'Profile') with >=44px touch targets and volt active indicator bar.
   Layout: 3-column stark KPI monolith bar, compact partner invite rows with geometric initial badges, mono session history list, and fixed 68px bottom tab bar.
   Motion: Crisp 140ms tactile press scale (`active:scale-[0.98]`) on cards, grid tiles, and bottom tab items.

## Assets
- icon: Install lucide-react (ISC) for razor-sharp athletic UI icons (grid, users, qr-code, user, zap, clock, check-circle, plus, sliders, trophy, rotate-ccw).
- image: Zero external images. Draw top-down technical SVG court diagrams for Badminton, Padel, and Tennis, a geometric court-net brand emblem SVG, a minimal HTML5 Canvas arena rally trajectory visualizer, and a deterministic geometric SVG QR turnstile matrix.
- font: Self-host Space Grotesk, Inter, and JetBrains Mono via @fontsource/space-grotesk, @fontsource/inter, and @fontsource/jetbrains-mono.

## Don'ts
- No backend, API calls, external network requests, stock photos, remote image URLs, or CDN font links; every graphic and font must be 100% local and code-drawn.
- No calendar dates, month names, or years anywhere in the UI, availability tabs, match history, QR pass, or footer.
- No real racquet equipment brands, real tournaments, real club franchises, or recognizable commercial smartphone hardware silhouettes/notches on the desktop showcase frame.
- Never render a desktop phone frame or side showcase panel on mobile viewports (<=640px); at 390x844 the interface must be 100% edge-to-edge native mobile with zero horizontal overflow.
- No source maps in production build (build.sourcemap: false) and keep dist/ well under 20 MB.
- No empty states on initial load; pre-populate the court-by-hour grid with an active selection, split-court pricing, 4 open doubles lobbies, turnstile QR pass, and match history immediately.
- Never hide visible sections with opacity: 0 or clip-path waiting for IntersectionObserver; content renders immediately and respects prefers-reduced-motion.
- No mention of VibeFather anywhere inside the mobile app UI except an optional discreet [CREDIT] link on the desktop showcase footer.

---
— Prompt by VibeFather · https://vibefather.ai/t/badminton-tennis-court-booking-mini-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
