# Smart Cold Plunge Sauna Recovery Club

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build a serene Nordic Spa contrast-therapy recovery club and urban bathhouse website for [BRAND] in [CITY]. Anchor the experience with a procedural Canvas + architectural SVG thermal steam and plunge-water hero, an interactive Hot-Sauna / Cold-Plunge Protocol Timer with synchronized physiological guidance and optional Web Audio transition chime, a filterable daily session booking timetable with localStorage reservation persistence, crisp procedural chamber illustrations, and a clear membership tier comparison. Use zero external image URLs.

- Audience: Urban athletes, endurance runners, stressed founders, and wellness seekers looking for structured hot-sauna and cold-plunge contrast therapy with transparent session scheduling and calm architectural craft.
- Goal: Convey tranquil Nordic architectural warmth while letting visitors immediately explore a live contrast protocol timer, reserve an upcoming bathhouse session, and compare membership options.
- Tone: Calm, grounded, sensory, and restorative — written with architectural restraint and physiological clarity rather than wellness clichés.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/cormorant-garamond (OFL-1.1), @fontsource/dm-sans (OFL-1.1), @fontsource/ibm-plex-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build: { sourcemap: false } for clean subpath static hosting with zero source maps.
  - Import self-hosted weights from @fontsource/cormorant-garamond (400, 500, 600, 700), @fontsource/dm-sans (400, 500, 600, 700), and @fontsource/ibm-plex-mono (400, 500, 600) in src/main.tsx; never link external font CDNs.
  - Configure Tailwind fontFamily tokens: serif ('Cormorant Garamond', Georgia, serif), sans ('DM Sans', sans-serif), and mono ('IBM Plex Mono', monospace).
  - Centralize all club copy, thermal chamber specs, protocol presets, physiological stage notes, weekly sessions, guide bios, memberships, and FAQ entries in src/content.ts.
  - Implement an optional soft Web Audio API singing-bowl transition chime inside src/audio.ts that initializes strictly after user gesture and pairs with an immediately visible Sound On/Off toggle in the protocol timer.
  - Persist booked bathhouse reservations cleanly in localStorage via src/storage.ts so seat counts update live and visitors can review or cancel their booked passes.

## Variables
- [BRAND] — Bathhouse club name (default: "Kallbad House"). Fictional Nordic contrast-therapy club or bathhouse name.
- [CITY] — Neighborhood and city (default: "Portland, Waterfront District"). Location displayed in the hero eyebrow, schedule header, and footer.
- [THERMAL_SPEC] — Signature temperature pairing (default: "92°C Cedar Sauna · 4°C Glacial Plunge"). Concise hot-and-cold temperature signature shown in the hero telemetry strip.
- [PRIMARY_CTA] — Primary reservation button label (default: "Reserve a Session"). Action button label in the navigation bar and hero.
- [TAGLINE] — Hero editorial subheadline (default: "Architectural heat, glacial immersion, and measured nervous-system restoration."). One calm sentence beneath the main hero headline.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/smart-cold-plunge-sauna-recovery-club in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

## Design
### Colors
- Birch Mist `#F5F2EC` — Primary warm limestone editorial background canvas
- Mineral Linen `#EAE4D8` — Recessed schedule containers, chamber feature cards, and physiological guide surfaces
- Deep Slate `#1E292B` — Primary architectural ink, high-contrast headings, and dark sauna-atmosphere feature band
- Roasted Cedar `#9C5B34` — Warm aromatic timber accent representing dry sauna heat, active heat phase timer ring, and warm primary highlights
- Glacial Teal `#1C6E73` — Cool mineral plunge accent representing cold immersion, plunge phase timer ring, interactive booking states, and ripple artwork
- Eucalyptus Sage `#4E6E62` — Rest and breathwork phase accent, live seat availability indicators, and botanical linework
- Stone Hairline `#D4CCBE` — Refined 1px architectural borders and timetable dividers
- Weathered Ash `#525E5D` — Secondary body copy, session notes, and schedule captions (WCAG AA contrast on #F5F2EC)

### Typography
- Editorial display headlines and chamber titles: Cormorant Garamond (OFL), weights 400/500/600/700
- Body copy, protocol instructions, schedules, and controls: DM Sans (OFL), weights 400/500/600/700
- Chamber temperatures, live countdowns, and session time slots: IBM Plex Mono (OFL), weights 400/500/600

### Layout & motion
- Spacing: Generous architectural Nordic breathing room: 80px–112px vertical section rhythm on desktop (56px–72px on mobile), `max-w-[1200px] mx-auto px-5 sm:px-8` container, crisp 1px `#D4CCBE` framing lines, and balanced 24px–32px card padding.
- Radius: Soft organic architectural corners: `20px` (`rounded-2xl`) hero visual vessel and protocol workbench, `14px` (`rounded-xl`) chamber and membership cards, `9999px` (`rounded-full`) filter chips and primary pill CTAs.
- Motion: Gentle continuous 60fps HTML Canvas steam wisps and concentric glacial water ripples inside the hero architectural frame (pauses cleanly into a serene static frame under prefers-reduced-motion).
- Motion: Smooth SVG radial progress stroke interpolation and color shift (`#9C5B34` Cedar -> `#1C6E73` Glacial Teal -> `#4E6E62` Eucalyptus Sage) across contrast protocol phases.
- Motion: Calm rhythmic breathing pacer orb expanding on 4s inhale, holding 4s, and contracting on 6s exhale during active timer sessions.
- Motion: 220ms cubic-bezier(0.22, 1, 0.36, 1) slide-over booking drawer and smooth accordion disclosure transitions.
- Imagery: Zero external image URLs. Every visual anchor is crafted procedurally in code: a luminous hero HTML Canvas + layered architectural SVG bathhouse cross-section showing vertical cedar slats, warm basalt stone steam, and concentric glacial plunge ripples; bespoke procedural architectural and botanical SVG compositions for all four thermal chambers; and minimal geometric emblem marks.

## Pages & Sections
### [BRAND] — Contrast Therapy & Nordic Sauna Club (`index.html`)
1. **Sticky Minimal Navigation & Atmospheric Thermal Hero** — Refined sticky top header (`bg-[#F5F2EC]/90 backdrop-blur-md border-b border-[#D4CCBE]`) with geometric [BRAND] cedar-and-water emblem SVG, smooth anchor navigation (`#protocol`, `#chambers`, `#schedule`, `#membership`, `#faq`), live open-hours pill (`Open Daily 06:30–22:00`), and `[PRIMARY_CTA]` button (scrolls to `#schedule` or opens booking drawer) plus a clean mobile menu toggle on `<768px`. Hero presents a serene asymmetric 12-column composition: left 6 columns display `[CITY]` mono eyebrow, `Cormorant Garamond` headline `Contrast as a Daily Ritual`, `[TAGLINE]`, dual actions (`[PRIMARY_CTA]` + `Launch Protocol Timer`), and a 3-cell live thermal telemetry strip (`[THERMAL_SPEC]`, `Humidity 18%`, `Plunge Ozone Filtered`). Right 6 columns showcase a tall framed **Procedural Architectural Bathhouse Visual** combining an animated HTML Canvas (soft rising cedar steam particles above slow concentric glacial water ripples) overlaid with crisp architectural SVG slat geometry, elevation ticks (`92°C Upper Timber Deck` / `4°C Lower Basalt Basin`), and an interactive `Heat View / Cold View` atmosphere toggle.
   Layout: 12-column desktop split (`lg:grid-cols-12 gap-10 items-center`) transitioning cleanly to stacked editorial header above full-width `aspect-[4/3]` procedural visual frame on 390px mobile.
   Motion: Subtle ambient Canvas steam drift and ripple rings running smoothly at 60fps; toggling `Heat View` vs. `Cold View` shifts ambient lighting gradient smoothly over 400ms.
2. **Interactive Contrast-Therapy Protocol Timer & Physiological Guide** — Anchored at `#protocol` inside a high-craft dark slate (`#1E292B`) architectural workbench that provides dramatic visual contrast against the birch-mist page. Users select from 3 curated presets (`Foundation · 2 Rounds · 10m / 2m / 4m`, `Nordic Classic · 3 Rounds · 15m / 3m / 5m`, `Athletic Deep · 4 Rounds · 18m / 3m / 5m`) or fine-tune Sauna, Plunge, and Rest durations with crisp steppers. The left side renders a precision circular SVG phase ring (`tabular-nums` large countdown, current round `Round 1 of 3`, phase color shifting seamlessly from Roasted Cedar `#9C5B34` for Heat to Glacial Teal `#1C6E73` for Cold Plunge to Eucalyptus Sage `#4E6E62` for Integration Rest), tactile `Start / Pause`, `Next Phase`, `Reset`, a `10x Demo Speed` preview toggle so visitors can experience full phase transitions immediately, and a visible `Chime On/Off` Web Audio singing-bowl button. The right side displays a synchronized **Breathing Pacer (`4s In · 4s Hold · 6s Out`)** alongside a live **Physiological Response Guide** detailing exact cardiovascular and neurochemical shifts for the active phase (e.g., Heat: core +1.2°C, vasodilation, heat-shock protein activation; Cold: peripheral vasoconstriction, +200% norepinephrine surge, controlled parasympathetic exhale; Rest: heart-rate recovery and vagal rebound).
   Layout: Dark architectural card (`bg-[#1E292B] text-[#F5F2EC] rounded-2xl p-6 sm:p-10`) split into 6/6 columns on desktop and cleanly stacked on mobile with zero cramped text.
   Motion: Circular SVG ring drains smoothly every tick; phase change triggers subtle color crossfade and optional warm Web Audio harmonic bell tone.
3. **Thermal Chambers & Architectural Materials Showcase** — Anchored at `#chambers`. Four thoughtfully crafted chamber cards arranged in a balanced 2x2 architectural grid: `01 Finnish Cedar Dry Sauna (92°C · 18% RH · Western Red Cedar & Olivine Basalt)`, `02 Glacial Mineral Plunge (4°C · Continuous UV + Ozone · Honed Dark Slate)`, `03 Eucalyptus Steam Vault (48°C · 98% RH · Essential Oil Vapor & Travertine)`, and `04 Fireside Integration Lounge (21°C · Herbal Infusions & Quiet Reading)`. Each card opens with a bespoke procedural SVG architectural/botanical illustration framed in `#EAE4D8` (layered isometric bench perspective, concentric cold basin contours, delicate botanical eucalyptus stem, warm geometric hearth light) followed by mono temperature badge, seating capacity, and concise sensory notes.
   Layout: 2-column grid on tablet/desktop (`md:grid-cols-2 gap-6`), 1-column stack on mobile 390px.
   Motion: Subtle 200ms border darkening and SVG line accent highlight on card hover.
4. **Live Weekly Session Booking Timetable & Reservation Drawer** — Anchored at `#schedule`. Lets visitors browse and book daily contrast sessions without external embeds. Features a crisp weekday selector strip (`Mon`, `Tue`, `Wed`, `Thu`, `Fri`, `Sat`, `Sun` — no calendar dates!) and format filter pills (`All Formats`, `Open Contrast`, `Guided Aufguss`, `Breath & Plunge`, `Silent Dawn`). Each session row displays mono start time (`07:00`, `09:30`, `12:15`, `15:30`, `18:00`, `20:00`), duration (`75 min` or `90 min`), session title, fictional guide name (`Soren Halvorsen`, `Linnea Berg`, `Mateo Ruiz`, `Astrid Solberg`), intensity pill (`Gentle`, `Balanced`, `Intense`), live spot counter (`4 of 12 spots open`), and a `Reserve` button. Clicking `Reserve` opens a serene slide-over booking drawer where users select `1–3 Guests`, choose complimentary ritual add-ons (`Birch Whisk`, `Mineral Electrolytes`, `Linen Robe`), enter name and email, and confirm to save the reservation to `localStorage`, immediately decrementing available spots and surfacing a `My Booked Sessions` bar above the timetable with instant cancel/restore.
   Layout: Clean editorial schedule table (`divide-y divide-[#D4CCBE]`) transitioning into tidy stacked session cards on mobile 390px with large tappable Reserve pills.
   Motion: Smooth filter list transition and 220ms slide-over drawer with crisp Glacial Teal confirmation badge.
5. **Membership Tier Comparison & Club Etiquette FAQ** — Anchored at `#membership` and `#faq`. Top header includes a clean `Monthly` / `Annual (Save 15%)` billing switch that updates all membership rates cleanly. Three side-by-side Nordic tiers: `Single Ritual ($48 / visit)` for drop-in guests, `Steady Contrast ($165 / mo — highlighted in Deep Slate with Roasted Cedar badge)` for 8 sessions monthly plus 1 guest pass and priority Aufguss booking, and `Founding Unlimited ($260 / mo)` for unlimited daily contrast access, 3 monthly guest passes, dedicated cedar locker, and fresh linen robe service. Clicking any tier CTA opens the slide-over drawer pre-set to request that membership pass. Directly below, `#faq` offers a serene 2-column intro + 6-item interactive accordion covering first-time contrast pacing, what to bring, medical/hydration precautions, quiet-zone etiquette, water filtration standards, and guest pass policy.
   Layout: 3-column pricing grid (`lg:grid-cols-3 gap-6`) with middle recommended tier elevated slightly; 12-column editorial FAQ split (`lg:col-span-4` intro + `lg:col-span-8` accordion).
   Motion: Smooth numeric price update on billing toggle and crisp height/chevron transition on FAQ accordion items.
6. **Architectural Club Footer** — Quiet warm-linen footer (`bg-[#EAE4D8] border-t border-[#D4CCBE]`) featuring the [BRAND] cedar-and-water emblem SVG, invented club address (`418 Alder Quay, [CITY]`), daily thermal hours (`06:30 – 22:00`), fictional concierge email (`hello@kallbadhouse.com`), quick section anchor links (`#protocol`, `#chambers`, `#schedule`, `#membership`, `#faq` — never bare `href='./'`), and optional subtle [CREDIT] attribution link.
   Layout: 4-column responsive desktop footer collapsing gracefully into a clean stacked layout on mobile 390px.
   Motion: Subtle underline reveal on footer anchor links.

## Assets
- icon: Install lucide-react (ISC license) for minimal 1.5px stroke thermal, timer, volume, calendar, check, and navigation icons.
- font: Self-host Cormorant Garamond, DM Sans, and IBM Plex Mono via @fontsource/cormorant-garamond, @fontsource/dm-sans, and @fontsource/ibm-plex-mono (OFL-1.1). Zero CDN font requests.
- image: Create 100% procedural code-drawn visuals with zero external image URLs: the hero HTML Canvas + architectural SVG sauna-steam and plunge-ripple vessel, four bespoke procedural architectural/botanical SVG artworks for the thermal chambers, and the [BRAND] geometric emblem.

## Don'ts
- Never reference external image URLs, stock photography sites, hotlinked media, or third-party booking widgets.
- Never include real bathhouse, hotel, wellness, or wearable hardware brand names or trademarks anywhere in copy or code.
- Never include calendar years or specific calendar dates anywhere in schedules, headers, or footers; use recurring weekdays (Mon–Sun).
- Never autoplay Web Audio chimes before an explicit user gesture; keep sound optional with an immediately visible mute/unmute control.
- Never use bare relative links like href='./' or href='/'; use hash section anchors (#protocol, #schedule) or ./index.html.
- Never load external fonts or CDN scripts; self-host all Fontsource fonts and build with build.sourcemap: false.
- Never hide sections with opacity:0 or clip-path IntersectionObserver traps; ensure every section is visible by default at 1440x900 and 390x844 with zero horizontal overflow.
- Never mention VibeFather inside site copy except the optional subtle [CREDIT] footer link, and never mention any competing platform.

---
— Prompt by VibeFather · https://vibefather.ai/t/smart-cold-plunge-sauna-recovery-club · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
