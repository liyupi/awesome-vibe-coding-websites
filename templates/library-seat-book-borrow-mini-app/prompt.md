# Library Seat & Book Borrow Mini-App

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build [BRAND], a mobile-first city library study-seat reservation, quiet-zone occupancy monitor, self-checkout book scanner, and borrowed-book tracker mini-app for [BRANCH_NAME]. On viewports <=640px it runs as a full-bleed edge-to-edge native mobile shell; on desktop (>640px) it presents a refined framed interactive mobile showcase beside a synchronized study-room overview rail. Core features include an interactive SVG reading-room desk map with power-outlet and window-seat filters, a working focus check-in timer with temporary break hold, a simulated ISBN self-checkout scanner, borrowed book due-countdown cards with one-tap renewal, and a digital library card barcode persisted in localStorage.

- Audience: Students, remote researchers, avid readers, and public or campus library teams designing serene mobile-first visitor services.
- Goal: Let readers inspect quiet-zone occupancy, reserve a sunlit desk with a power outlet, run a checked-in focus timer, self-checkout books via a simulated scanner, renew loans, and scan their digital library card barcode.
- Tone: Serene, scholarly, unhurried, archival warmth with crystal-clear utility and zero visual noise.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/newsreader (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts so relative static asset paths resolve everywhere.
  - Import @fontsource/newsreader (500, 600, 700), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx with zero external font links.
  - Centralize all library variables, 2 reading-room floorplans with 14 interactive desks, initial borrowed books, scannable shelf catalog titles, and focus timer presets in src/content.ts.
  - Persist reserved seat ID, away-hold toggle, focus minutes completed, borrowed book list, and loan renewals in localStorage under a key derived from [BRAND].
  - Synchronize the 4 app tabs via hash routes (#/seats, #/focus, #/scan, #/books), defaulting to #/seats when opened with no hash.

## Variables
- [BRAND] — Library mini-app brand (default: "CivicRead"). Fictional library app name displayed in the top bar, showcase rail, and membership card.
- [BRANCH_NAME] — Library branch name (default: "Maple Arch Central Library"). Fictional civic library branch shown in the location pill and membership header.
- [READER_NAME] — Library cardholder name (default: "Nora Bennett"). Fictional patron name printed on the digital library membership barcode card.
- [CARD_NUMBER] — Digital library card ID (default: "CR-2094-8810"). Fictional patron card number rendered beneath the deterministic SVG barcode.
- [QUIET_FLOOR] — Default quiet reading hall (default: "Floor 3 · North Reading Hall"). Default quiet-zone floor label shown on the desk floorplan and active seat banner.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/library-seat-book-borrow-mini-app in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

## Design
### Colors
- Archival Linen Paper `#F6F2E9` — Primary warm-paper background inside the mobile shell and quiet workspace canvas
- Ivory Index Card `#FDFBF7` — Elevated desk inspector cards, borrowed book tiles, and crisp archival panels
- Bookcloth Indigo `#1C2A39` — Primary literary serif headings, digital library card backdrop, and crisp body ink
- Quiet Folio Slate `#5E676E` — Call numbers, secondary floor captions, inactive tabs, and quiet acoustic readouts
- Reading Room Sage `#2D6A5B` — Primary CTA buttons, available desk fills, healthy loan countdown bars, and active tab highlights
- Brass Lamp Ochre `#C98A2C` — Power-outlet badges, active checked-in seat ring, circular focus timer arc, and scanner beam
- Sunlit Window Sky `#4B7F9E` — Window-view amenity filter pills and soft north-glass daylight accents on the floorplan
- Archive Terracotta `#B8533C` — Occupied desk indicators and urgent 2-day book return countdown badges

### Typography
- Literary display headings, room names, and book titles: Newsreader (OFL), weights 500/600/700
- Navigation tabs, amenity filters, and clean UI copy: Inter (OFL), weights 400/500/600
- Desk codes, focus countdown, call numbers, ISBNs, and barcode IDs: JetBrains Mono (OFL), weights 400/500/600

### Layout & motion
- Spacing: Tranquil 4px grid inside the 390px mobile shell: 16px horizontal screen gutters, 12px vertical card rhythm, 16px card padding, and >=44px tap targets across floor tabs, amenity filters, interactive floorplan desks, timer buttons, and bottom navigation. On desktop (>640px), spacious 48px stage margin framing a 420px calm study overview rail and 390px architectural mobile viewport shell separated by 56px.
- Radius: 16px on archival ivory cards and library membership card, 12px on desk floorplan tiles and miniature book covers, 9999px on amenity filter chips and due-countdown pills, and 34px clean architectural outer radius on the desktop mobile viewport shell.
- Motion: Selecting an available desk on the SVG floorplan smoothly expands a warm Brass Lamp Ochre focus ring in 220ms and updates the seat card below.
- Motion: Running the Focus Check-In Timer smoothly interpolates the SVG circular brass countdown arc every second with zero layout shift.
- Motion: The Self-Checkout Book Scanner viewfinder sweeps a soft horizontal brass beam across the reticle (pauses cleanly under prefers-reduced-motion) and flashes a sage check badge on scan.
- Motion: Tapping 'Renew +14 Days' on a borrowed book smoothly widens the due-countdown progress bar and transitions its badge from ochre/terracotta to Reading Room Sage in 260ms.
- Motion: Bottom tab active pill slides gracefully across the 4 destinations in 200ms cubic-bezier(0.22, 1, 0.36, 1).
- Imagery: 100% bespoke code-drawn archival vector visuals with zero external image requests. The Reading Room Desk Map is an architectural SVG floorplan illustrating the north sunlit glass wall, oak communal tables, individual carrels, acoustic quiet-zone perimeter, power-outlet lightning pips, and 14 selectable desks. The Self-Checkout Scanner renders a crisp minimalist vector reticle viewfinder. Each fictional borrowed and scannable book displays a distinct minimalist typographic SVG miniature book cover in bookcloth tones, and the Digital Library Card includes a crisp deterministic SVG Code-128 style barcode.

## Pages & Sections
### [BRAND] — Library Study Seat & Book Borrow Mini-App (`index.html`)
1. **Responsive Shell & Desktop Reading-Room Showcase** — At viewports <=640px (390x844 mobile), render the mini-app completely edge-to-edge filling 100vw x 100dvh with zero outer chrome, zero bezel, and zero horizontal overflow. At viewports >640px (1440x900 desktop), render a tranquil archival warm-paper studio canvas (#EFEAE0 with subtle pale architectural folio lines) holding two synchronized columns: on the left, a calm overview rail displaying [BRAND], branch [BRANCH_NAME], four interactive tab-jump pills synchronized with the mini-app (Seat Map, Focus Timer, Self-Checkout, My Books & Card), three live mirrored state readouts reflecting active Reserved Desk, Focus Minutes Today, and Books Borrowed count, plus a Reset Demo button; on the right, a minimalist architectural mobile viewport container (390px wide, max-height 820px, crisp 1px bookcloth hairline border and gentle archival paper shadow, strictly no commercial smartphone notch or logo) running the full interactive mini-app.
   Layout: Mobile <=640px: full-viewport flex column with sticky 58px header, scrollable content area, and fixed 68px warm-ivory bottom tab bar. Desktop >640px: centered max-w-[1040px] min-h-screen two-column showcase fitting 1440x900 cleanly.
   Motion: Desktop overview pills stay bidirectionally synchronized with bottom tabs in 200ms.
2. **Library Top Bar & Quiet-Zone Occupancy Meter** — Compact sticky top header displaying [BRAND] geometric open-book SVG emblem, '[BRANCH_NAME]' branch selector caption, a live quiet-zone occupancy indicator pill ('62% Quiet · 14 free'), and a quick barcode button that jumps straight to the Digital Library Card. On the Seat Map tab, a compact horizontal Quiet-Zone Occupancy Strip immediately below displays live decibel serenity ('32 dB Silent'), open seats count, and a clean Reading Room Sage occupancy fill bar.
   Layout: Sticky warm-ivory bar (bg-[#FDFBF7]/94 backdrop-blur-md border-b border-[#E2D9C8]) at 58px height; occupancy strip fits cleanly inside a 16px-inset ivory card.
   Motion: Soft breathing sage indicator beside current quiet-zone occupancy percentage.
3. **Interactive Reading Room Desk Map & Amenity Filters (#/seats)** — Floor switcher tabs ('[QUIET_FLOOR]' vs 'Floor 2 · Atrium Study') paired with multi-select amenity filter chips: 'Power Outlet', 'Window View', 'Reading Lamp', and 'Open Only'. Beneath the chips sits a 256px interactive architectural SVG Reading Room Floorplan depicting the sunlit north window gallery, two long oak study tables, private perimeter carrels, acoustic quiet-zone border, and 14 individually clickable study desks (6 window desks W-01 to W-06 + 8 table/carrel desks T-01 to T-08). Each desk visibly encodes Available (Reading Room Sage), Occupied (muted terracotta/stone), or Reserved by You (Brass Lamp Ochre highlight) plus subtle power-bolt and lamp micro-marks. Tapping any available desk updates the Selected Desk Card right below showing desk code, zone acoustic label, amenity tags ('AC + USB-C Power', 'North Daylight', 'Warm Brass Lamp'), relative stay slot selector ('1 hr', '2 hrs', '4 hrs' — no calendar dates or years), and a primary 'Reserve & Check In' CTA that saves the desk to localStorage.
   Layout: Full-width rounded-2xl framed architectural SVG floorplan with crisp legend ('Open · Occupied · Mine') and responsive viewBox; Selected Desk Card sits directly underneath with 44px touch buttons.
   Motion: Toggling Power Outlet or Window View dims non-matching desks to 28% opacity while smoothly spotlighting matching desks in 200ms.
4. **Focus Check-In Timer & Active Seat Hold (#/focus)** — Dedicated study session view anchored by an Active Seat Status Card displaying the patron's reserved desk (default 'W-03 · [QUIET_FLOOR]', updating dynamically when another desk is reserved) alongside a '15-Min Break Hold' toggle switch that lets patrons pause their desk occupancy briefly without forfeiting the seat. Centerpiece SVG Circular Focus Study Timer features preset duration chips ('25m Pomodoro', '45m Deep Read', '60m Exam Block'), bold tabular JetBrains Mono countdown ('25:00'), smooth brass-ochre SVG radial ring progress, and tactile 'Start Focus' / 'Pause', 'Reset', and '+ Complete Session' controls. Finishing a session increments the 'Focused Today' minutes counter and session streak saved in localStorage (relative stats only, e.g. '95 min today · 3 sessions', zero calendar dates).
   Layout: Centered circular 210px SVG timer card flanked by duration preset pills, full-width primary Start/Pause control, and 3-column calm session metrics bar.
   Motion: Smooth radial SVG stroke-dashoffset transition during countdown; Break Hold toggle gently shifts seat badge from Reading Sage to Brass Ochre.
5. **Self-Checkout Book Scanner View (#/scan)** — Instant kiosk-free book borrowing flow topped by a stylized pure-CSS/SVG Book Barcode Scanner Viewfinder (deep Bookcloth Indigo frame, crisp Brass Lamp Ochre corner reticles, animated horizontal scanning beam, and ISBN alignment guide). Directly below sits a primary 'Simulate Barcode Scan' button and a curated 'Ready on Cart — Tap to Scan' shelf of 4 original fictional books with custom SVG miniature cover art, fictional authors, Dewey-style call numbers, and fictional ISBNs: 'The Quiet Geometry of Civic Space' (M. Halvorsen · NA 2542), 'Field Notes on Urban Botany' (S. Takahashi · QK 98), 'Letters from a Northern Binder' (E. Lindqvist · Z 266), and 'Acoustics of Public Rooms' (D. Okafor · TH 1725). Scanning any book plays a crisp checkout confirmation state ('Checked Out · Due in 14 days') and adds it straight into the patron's Borrowed Books tab persisted in localStorage.
   Layout: Compact 184px scanner viewfinder card at top, primary scan CTA, and clean stacked shelf-book cards with custom 44x60px SVG book cover thumbnails.
   Motion: Scanning flashes a 320ms emerald confirmation sweep across the viewfinder and displays an inline 'View in My Books' link.
6. **Borrowed Books Due-Countdown Cards & Digital Library Barcode (#/books)** — Personal borrowing hub led by a refined Bookcloth Indigo (#1C2A39) Digital Library Membership Card displaying [BRAND] serif masthead, [BRANCH_NAME], cardholder [READER_NAME], active loan quota ('3 / 10 books out', dynamic), and a crisp white recessed panel containing a deterministic high-contrast SVG Code-128 Library Barcode above '[CARD_NUMBER]'. Beneath the card sits the Borrowed Books list (3 pre-populated fictional titles plus any newly scanned books) with custom SVG miniature bookcloth covers, fictional author names, call numbers, color-coded relative due-countdown badges ('Due in 2 days' in Archive Terracotta, 'Due in 8 days' in Brass Ochre, 'Due in 14 days' in Reading Sage — zero calendar dates or years), horizontal return-window bar, one-tap 'Renew +14d' button (extends countdown to 14 days and sets 'Renewed ✓'), and subtle 'Return' action, all persisted in localStorage.
   Layout: Prominent digital library card at top followed by ivory index-card book rows with left miniature SVG cover, middle metadata & due bar, and right Renew button.
   Motion: Renewing a loan animates the due bar back to 100% width in 260ms and transitions the badge to Reading Room Sage.
7. **Calm Bottom Navigation Bar & Subtle Colophon** — Fixed 4-tab archival ivory bottom bar inside the mobile shell: 'Seats', 'Focus', 'Scan', and 'Books', with clean Lucide icons, Reading Room Sage active pill fill, and subtle count badge on Books plus active indicator dot on Focus when a timer or seat hold is running. A quiet single-line colophon at the bottom of the desktop showcase rail and Books footer carries [CREDIT].
   Layout: 4 equal columns inside a 68px bar (bg-[#FDFBF7]/95 backdrop-blur-md border-t border-[#E2D9C8]) with >=44px tap areas.
   Motion: 200ms graceful pill slide between active tabs.

## Assets
- icon: Use lucide-react (ISC license) for crisp 1.75px stroke armchair/desk, plug/zap, sun, lamp, timer, scan-barcode, book-open, and check icons.
- image: Draw the interactive SVG reading-room desk floorplan (2 floors, 14 clickable seats, north daylight window wall, oak tables, acoustic zones), the circular SVG focus timer gauge, the vector barcode scanner viewfinder, minimalist typographic SVG miniature book covers, and the deterministic high-contrast SVG library card barcode entirely in React/SVG code with zero external network assets.
- font: Self-host Newsreader, Inter, and JetBrains Mono via @fontsource npm packages bundled directly into dist/.

## Don'ts
- Do not include any backend, remote API calls, camera permission requests, analytics, CDN scripts, Google Fonts links, or external image URLs — every font, icon, and graphic must be bundled locally.
- Do not reference any real city libraries, universities, real book titles, real authors, real ISBNs, or third-party super-app chrome; keep every library branch, book, author, and reader 100% fictional.
- Do not render a commercial smartphone hardware bezel, notch, Dynamic Island, or hardware brand mark on the desktop showcase frame; keep the desktop container a calm minimalist architectural viewport shell, and render completely edge-to-edge with zero outer frame at viewports <=640px.
- Do not display any calendar years, full calendar dates, or copyright years anywhere in the UI (use relative labels like Due in 2 days, 2 hrs slot, 25:00 timer, 95 min today).
- Do not cause horizontal page overflow at 390x844 mobile or 1440x900 desktop.
- Do not ship source maps or leave any unbundled external asset in dist/.
- Do not mention VibeFather inside the app content other than the optional [CREDIT] variable.

---
— Prompt by VibeFather · https://vibefather.ai/t/library-seat-book-borrow-mini-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
