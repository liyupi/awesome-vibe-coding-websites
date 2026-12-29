# Restaurant Live Queue Waitlist Mini-App

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
An interactive mobile-first restaurant live queue ticketing, table waitlist countdown, starter pre-order, and dining room floor preference mini-app powered by [BRAND] for [RESTAURANT_NAME] ([CUISINE_LINE] in [NEIGHBORHOOD]). Runs edge-to-edge on mobile phones and inside a warm framed studio showcase stage with scenario controls on desktop.

- Audience: Walk-in diners checking wait times and grabbing digital queue tickets on their phones, plus hospitality teams and developers building lightweight restaurant mini-programs.
- Goal: Let diners view live wait times across Small, Medium, and Large tables, tear off an animated digital queue ticket, track parties ahead with an optional host chime, pre-order starters while waiting, and extend or cancel their hold — completely locally in the browser with zero external requests.
- Tone: Warm humanist hospitality, sunlit editorial clarity, energetic persimmon accents; crisp tabular numbers, friendly concise microcopy, zero filler.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/dm-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts so static hosting works cleanly from any relative subpath.
  - Import @fontsource/plus-jakarta-sans (600, 700, 800), @fontsource/dm-sans (400, 500, 600, 700), and @fontsource/jetbrains-mono (500, 600, 700) in src/main.tsx.
  - Centralize all restaurant copy, table tier wait configs, menu starters, floor room zones, and default queue state in src/content.ts so swapping the five variables updates every screen consistently.
  - Persist active digital ticket, parties-ahead state, grace-hold extensions, seating zone preference, pre-order starter basket, and chime mute state to localStorage via src/lib/storage.ts.
  - Synthesize gentle paper-tear ticks, warm two-tone hospitality chimes, and subtle pill tap clicks via src/lib/sound.ts using the Web Audio API strictly after the first user gesture, defaulting to muted with a clear mute/unmute toggle.
  - Define ticket tear-in keyframes and @media (prefers-reduced-motion: reduce) fallbacks in src/index.css so all animations degrade cleanly to crisp static states.

## Variables
- [BRAND] — Queue mini-app brand (default: "TableLine Host"). Fictional waitlist mini-program name
- [RESTAURANT_NAME] — Restaurant name (default: "Ochre Hearth Kitchen"). Fictional neighborhood restaurant or bistro name
- [NEIGHBORHOOD] — Neighborhood and street (default: "Linden Market, West Quay"). Fictional neighborhood or market district
- [CUISINE_LINE] — Short culinary subtitle (default: "Wood-Fired Plates & Natural Ferments"). Concise 4–6 word kitchen specialty description
- [CURRENCY] — Menu currency code (default: "USD"). Three-letter currency code such as USD, EUR, or JPY
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/restaurant-live-queue-waitlist-mini-app in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

## Design
### Colors
- Linen Studio `#F3ECE1` — Warm sunlit desktop showcase backdrop
- Warm Cream `#FBF7F0` — Primary mobile mini-app canvas surface
- Crisp Napkin `#FFFFFF` — Elevated queue cards, starter tiles, and slide-up sheets
- Ceramic Hairline `#E5D9C8` — 1px dividers, perforated ticket creases, and desktop frame border
- Persimmon Ticket `#EA580C` — Signature perforated queue stub, primary CTAs, and active tab pill
- Sunlit Tangerine `#F97316` — Warm gradient accent on queue stub and pre-order badges
- Apricot Tint `#FFEDD5` — Tonal pill fills, active party-size chip, and warm callout surfaces
- Sage Ready `#15803D` — Table-ready alert banner, open service indicator, and chime active badge
- Espresso Ink `#1C1917` — Bold tabular queue numbers, display headings, and primary text
- Roasted Stone `#78716C` — Secondary metadata, wait estimates, and dietary labels

### Typography
- display: Plus Jakarta Sans (OFL), weights 600/700/800
- body: DM Sans (OFL), weights 400/500/600/700
- mono: JetBrains Mono (OFL), weights 500/600/700

### Layout & motion
- Spacing: Airy warm-humanist mobile layout (16px horizontal padding, 14px card gaps, >=44px touch targets on every stepper, filter pill, and bottom tab); comfortable 32px desktop studio spacing between the framed mobile viewport and companion scenario rail.
- Radius: 36px minimalist warm ceramic desktop frame corners (0px edge-to-edge full-bleed on mobile <=640px), 24px for the hero persimmon queue stub and bottom sheets, 16px for queue tier and starter cards, 9999px for tonal expressive filter pills.
- Motion: Tactile paper ticket tear-in entrance (360ms spring translateY + subtle micro-tilt settle) whenever a guest issues a fresh digital queue number.
- Motion: Smooth tabular counter pulse and progress dot illumination as parties-ahead decreases toward Table Ready.
- Motion: Warm celebratory state transition from Persimmon Ticket (#EA580C) to Sage Ready (#15803D) with soft breathing halo when the guest's table is called.
- Motion: 260ms spring-eased slide-up bottom sheets for Extend Hold, Cancel Queue confirmation, and Pre-Order Kitchen Queue summary.
- Motion: All motion settles cleanly into instant crisp states under prefers-reduced-motion: reduce.
- Imagery: 100% original code-drawn minimalist vector SVG graphics: custom ceramic hearth emblem, perforated scalloped digital ticket stub geometry, bespoke geometric botanical/culinary starter badges for menu items, and an interactive warm-toned SVG dining room floor plan. Zero external photographs or network requests.

## Pages & Sections
### [RESTAURANT_NAME] — [BRAND] (`index.html`)
1. **Responsive Dual-Stage Hospitality Shell** — Wraps the complete [BRAND] dining waitlist mini-app for [RESTAURANT_NAME]. On mobile viewports (<=640px, tested at 390x844), renders edge-to-edge full-bleed across 100% width and height with zero outer margins, zero bezel frame, and zero horizontal scroll. On desktop viewports (>640px, tested at 1440x900), renders a warm sunlit linen showcase stage (#F3ECE1 with soft apricot and honey ambient warmth) framing two balanced elements: (1) the live interactive mobile mini-app shell at 402px wide by 820px tall inside a refined minimalist hairline ceramic border (no trademarked commercial smartphone silhouettes, camera islands, side buttons, or fake OS carrier icons), and (2) a warm 340px Desktop Showcase Companion Panel displaying the [BRAND] badge, four one-click Scenario Presets ('Peak Dinner Queue', 'Tear New Ticket', '1 Party Ahead', 'Table Ready Chime!'), live mirrored queue telemetry (Active Number, Parties Ahead, Est. Wait, Queued Starters), a Web Audio Host Chime Toggle (muted by default), and a Reset Queue Demo button. Inside the mobile shell, the sticky top bar displays the custom SVG hearth emblem, '[RESTAURANT_NAME]', '[NEIGHBORHOOD] · Dinner Service Open' sage pill (never a calendar date or year), and a mobile chime mute toggle. Fixed 68px bottom navigation bar holds four >=44px tonal pill tabs with Lucide icons: 'Queue', 'My Ticket' (with active persimmon ticket pill badge 'M-042'), 'Starters' (with item count badge), and 'Floor'.
   Layout: Mobile <=640px: flex column h-[100dvh] w-full overflow-x-hidden bg-[#FBF7F0] with sticky 62px header, scrollable content viewport, and fixed 68px bottom tab bar. Desktop >640px: centered flex showcase min-h-screen items-center justify-center gap-10 px-8 py-6.
   Motion: Smooth 180ms tonal pill crossfade and active bottom-tab apricot fill slide.
2. **Live Table Queue Board & Ticket Issuer (Queue Tab — Default)** — Default landing view pre-populated with lively dinner-hour wait telemetry AND a compact top active-ticket banner ('Your Active Ticket M-042 · 3 ahead · Tap to View') so returning guests see their spot instantly while still interacting with the live queue board. Features: (1) Three crisp tonal Table-Tier Status Cards displaying live status in bold tabular mono: 'Small Table (1–2)' (Now Calling S-018 · 4 waiting · ~8 min), 'Medium Table (3–4)' (Now Calling M-039 · 7 waiting · ~15 min), and 'Large Table (5–8)' (Now Calling L-006 · 3 waiting · ~24 min) — tapping any tier card selects that tier for joining. (2) Interactive 'Join the Waitlist' Card with a large >=44px Party Size Stepper (1–8 guests, auto-selecting the matching Small/Medium/Large tier), expressive tonal Seating Preference Pills ('Any Table', 'Hearth Counter', 'Window Booth', 'Courtyard'), Guest Name field pre-filled with 'Samira Patel', optional 'High Chair Needed' pill toggle, and a vibrant Persimmon Orange (#EA580C) primary button 'Issue Digital Queue Ticket'. Tapping it mints the next sequential ticket (e.g. M-043), persists to localStorage, plays a crisp paper-tear tick if unmuted, and jumps into 'My Ticket' with the animated paper tear-in effect.
   Layout: Vertical warm card flow inside the mobile shell: compact active ticket ribbon, 3 stacked live table-tier queue cards with color-coded wait pills, and the rounded-2xl Join Waitlist form card with full-width persimmon CTA.
   Motion: Tactile active ring transition between table tiers and gentle press detent on the party stepper and ticket CTA.
3. **Perforated Digital Queue Ticket & Countdown (My Ticket Tab)** — Pre-populated with active ticket M-042 (Party of 4 · Window Booth · 3 parties ahead · ~12 min wait) so the ticket view is immediately rich on first visit. Centerpiece is a bold, unmistakable Persimmon Orange (#EA580C to #F97316) Perforated Queue Ticket Stub featuring crisp semicircular side punch-outs, subtle dashed tear perforation line, and massive tabular queue digits ('M-042'). Inside the stub: live 'Now Calling M-039' ticker, '3 Parties Ahead' countdown badge, 4-dot visual queue progression bar, estimated wait ('~12 min'), seating zone pill ('Window Booth'), and a handy 'Advance Queue (-1 Party)' interactive simulation button so anyone can step the queue down to 'Table Ready!' right inside the ticket. When parties ahead hits 0, the ticket smoothly transforms into a celebratory Sage Ready (#15803D) card ('Table 14 Is Ready · Check In at Host Stand · 05:00 Hold') and plays a warm two-tone hospitality chime if unmuted. Below the ticket stub sit: (1) 'Chime Alert When 1 Party Ahead' tactile toggle switch. (2) Twin Hold Management Buttons: 'Extend +10 Min' (opens slide-up Extend Hold sheet that bumps the ticket cleanly by 2 spots and adds a 'Grace Hold +10m' pill) and 'Cancel Wait' (opens safe slide-up confirmation sheet with accidental-tap protection and one-tap 'Rejoin Queue' recovery). (3) Linked Pre-Order Card showing queued starters ('2 Starters Ready to Fire · $26') with direct jump to the Starters tab.
   Layout: Hero perforated persimmon ticket card (~320px tall) at top with side punch-out notches, chime switch row, 2-column Extend/Cancel action buttons (>=48px tall), linked starter summary strip, and spring slide-up Extend/Cancel sheets anchored inside the mobile viewport.
   Motion: 360ms spring paper tear-in animation on new ticket issuance, smooth color morph to Sage Ready at 0 parties ahead, and 260ms bottom-sheet spring reveals.
4. **Pre-Order Starters & Drinks While Waiting (Starters Tab)** — Lets waiting diners browse [CUISINE_LINE] small plates and queue an order straight to their ticket number so the kitchen fires them the moment they are seated. Features horizontal tonal category filter pills ('All', 'Wood-Fired', 'Small Plates', 'House Drinks') and 8 realistic original menu items (e.g. 'Charred Rosemary Flatbread · $11', 'Whipped Ricotta & Persimmon · $14', 'Smoked Olives & Citrus Peel · $9', 'Crispy Maitake Skewers · $15', 'Heirloom Tomato Crudo · $13', 'Blistered Shishito Peppers · $10', 'Blood Orange Shrub Soda · $7', 'Roasted Barley Iced Tea · $6'). Each dish card includes a bespoke geometric minimalist SVG culinary icon badge (zero external photos), short ingredient note, prep time tag ('6 min'), dietary chips ('V', 'GF'), price in [CURRENCY], and >=44px minus/plus quantity steppers. Pre-populated with 2 items queued ($18–$26 range) and a docked sticky tonal bar above the bottom navigation ('2 Starters · $18 · Review Queue Order') that opens a slide-up Kitchen Queue Sheet where guests confirm 'Hold & Fire When Seated for M-042' (persisted to localStorage with confirmed green kitchen-sync badge).
   Layout: Sticky category pill strip, scrollable single-column menu cards with 52px square SVG culinary medallions and right-aligned +/- steppers, docked bottom pre-order review bar, and slide-up Kitchen Queue Drawer.
   Motion: Quantity badge pop detent on item increment and 260ms spring slide-up pre-order summary drawer.
5. **Interactive Dining Room Floor & Service Guide (Floor Tab)** — Features an original warm-toned SVG Dining Room Floor Plan of [RESTAURANT_NAME] showing four clickable seating zones: 'Hearth Counter' (6/8 seats · ~8 min turn), 'Window Booths' (5/6 tables · ~15 min), 'Main Timber Hall' (7/9 tables · ~14 min), and 'Lantern Courtyard' (4/6 tables · ~18 min). Tapping any zone highlights its architectural outline in Persimmon Orange (#EA580C), displays live ambiance and noise-level pills, and offers a one-tap 'Request This Zone on My Ticket' action that updates the active ticket's seating preference immediately. Underneath sits a concise Hospitality Details Card with [NEIGHBORHOOD] address ('48 Linden Market Row'), timeless service hours ('Lunch 11:30–14:30 · Dinner 17:30–22:00', never calendar dates), transit/courtyard notes, and a quiet footer line carrying optional [CREDIT].
   Layout: 230px tall interactive SVG floor plan card at top, selected zone inspector card with 'Request Zone' button, compact hospitality info tiles, and subtle footer credit.
   Motion: Smooth persimmon outline highlight and subtle seating-dot glow when switching dining room zones.

## Assets
- image: 100% original code-drawn SVG artwork inside React components: geometric hearth brand emblem, perforated thermal-ticket stub curves, 8 minimalist vector culinary medallions for starter menu cards, and an interactive warm architectural dining room floor plan. Zero external photos or network requests.
- icon: lucide-react (ISC license) installed via npm for queue tickets, bell chimes, utensils, map pins, timers, plus/minus steppers, and bottom tab icons.
- font: Self-hosted Fontsource packages (@fontsource/plus-jakarta-sans, @fontsource/dm-sans, @fontsource/jetbrains-mono — OFL-1.1) imported directly in src/main.tsx.

## Don'ts
- No real restaurant chains, dining review platforms, reservation apps, or messaging super-app names anywhere in code, copy, or comments.
- No trademarked commercial smartphone hardware silhouettes, dynamic-island cutouts, physical side buttons, or fake OS status bar clones on desktop — keep the desktop viewport frame a clean minimalist warm ceramic studio enclosure.
- No outer frame, bezel, or padding on mobile viewports (<=640px): mobile must render edge-to-edge native full-bleed with zero horizontal overflow at 390x844.
- No calendar dates or years anywhere in visible UI copy (use timeless service labels such as 'Dinner Service · 17:30–22:00' and relative waits such as '~12 min').
- No backend, no external API calls, no external food photography URLs, and no CDN fonts.
- No source maps in production build (build.sourcemap: false) and keep dist/ well under 20 MB.
- No empty initial states: pre-populate live Small/Medium/Large wait counts, an active M-042 digital ticket with 3 parties ahead, and 2 queued starters on first load.
- Never hide visible sections with clip-path or opacity:0 waiting on IntersectionObserver; all content renders immediately visible and respects prefers-reduced-motion.
- No mention of VibeFather or any competitor product inside the site copy except the optional [CREDIT] footer link.

---
— Prompt by VibeFather · https://vibefather.ai/t/restaurant-live-queue-waitlist-mini-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
