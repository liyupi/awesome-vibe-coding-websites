# Mobile Intermittent Water Hydration App

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A mobile-first intermittent water hydration tracker featuring a real-time sloshing SVG/Canvas liquid wave tank, beverage-aware quick-pour logging (+150ml / +250ml / +500ml across Water, Tea, Coffee, and Electrolyte), a live caffeine offset gauge, Web Audio droplet splashes, and a 7-day circular streak for [BRAND]. Renders as an edge-to-edge native mobile shell at 640px and below, and inside an unbranded frosted architectural mobile showcase frame on desktop.

- Audience: Health-conscious daily users, wellness app founders, mobile UI designers, and indie hackers building tactile habit-tracking web apps.
- Goal: Make logging intermittent hydration effortless and tactile with instant liquid physics feedback, transparent caffeine offset math, and persistent 7-day progress stored locally.
- Tone: Frosted daylight optical clarity — refreshing, buoyant, tactile, and calm with crisp marine accents.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/outfit (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build.sourcemap: false in vite.config.ts so static hosting under any subpath works cleanly with zero source maps.
  - Import @fontsource/outfit (500, 600, 700), @fontsource/plus-jakarta-sans (400, 500, 600, 700), and @fontsource/jetbrains-mono (400, 500, 600) locally in src/main.tsx.
  - Centralize brand variables, beverage hydration coefficients (Water 1.0, Green Tea 0.95, Coffee 0.60 with caffeine mg tracking, Electrolyte 1.15), intermittent cadence checkpoints, pre-populated intake entries, and 7-day streak data in src/content.ts.
  - Implement a procedural Web Audio synthesizer in src/utils/audio.ts (lazy AudioContext unlocked on first user gesture: resonant pitch-swept water droplet plink on pour, gentle bubble sparkle on goal completion, soft tap for tab switching, plus a visible mute/unmute toggle).
  - Persist logged beverages, daily target ml, cadence interval, climate mode, caffeine-offset preference, and audio mute state to localStorage under a brand-namespaced key.

## Variables
- [BRAND] — App brand name (default: "HydroPulse"). Fictional hydration and wellness tracker brand name.
- [DAILY_GOAL_ML] — Default daily hydration target in ml (default: "2500"). Numeric daily target in milliliters displayed inside the liquid wave tank.
- [CADENCE_INTERVAL] — Intermittent sip reminder cadence (default: "Every 90 min"). Default pacing interval label for intermittent sipping windows.
- [PROFILE_NAME] — User display name (default: "Maya Lin"). Fictional user profile name shown in the preferences and desktop companion header.
- [VESSEL_UNIT] — Volume unit label (default: "ml"). Measurement unit label displayed on cup buttons and tank counters.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/mobile-intermittent-water-hydration-app in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

## Design
### Colors
- Daylight Mist `#ECF5F7` — Luminous sunlit studio canvas and ambient app base
- Frosted Glass `#FFFFFF` — Translucent glass cards (rgba(255,255,255,0.78)) and primary crisp highlights
- Glacier Rim `#CBE3EC` — Specular glass borders, inactive track rings, subtle dividers
- Abyssal Teal Ink `#08242E` — High-contrast primary typography and milliliter counters
- Lagoon Turquoise `#06B6D4` — Front animated liquid wave fill, active pour buttons, goal rings
- Cerulean Crest `#0EA5E9` — Secondary wave harmonic layer, active tab highlights, streak halos
- Roast Amber `#F97316` — Caffeine offset dial arc, espresso tag, hydration debit alert
- Seafoam Caption `#4E6E7A` — Secondary captions, cadence times, beverage coefficient labels

### Typography
- Tonal expressive display headlines and tank readout: Outfit (OFL), weights 500/600/700
- Soft airy UI body and preference controls: Plus Jakarta Sans (OFL), weights 400/500/600/700
- Milliliter metrics, caffeine mg, cadence clock: JetBrains Mono (OFL), weights 400/500/600

### Layout & motion
- Spacing: Airy frosted mobile layout inside a 402px desktop showcase viewport (full-bleed 100vw on <=640px): 16px outer padding, 14px glass card separation, >=44px touch targets on quick-pour buttons and bottom tab dock.
- Radius: 30px outer desktop showcase frame, 26px liquid wave vessel tank, 20px frosted glass cards, 14px quick-pour vessel buttons, 999px beverage chips and tab pills.
- Motion: Continuous 60fps requestAnimationFrame dual-harmonic sine wave liquid simulation inside the rounded vessel with gentle ambient slosh (freezes smoothly at clean curved wave under prefers-reduced-motion)
- Motion: Impulsive slosh amplitude spike + burst of 8–12 rising translucent micro-bubbles whenever a +150ml, +250ml, or +500ml pour button is tapped
- Motion: Spring-damped level rise (520ms cubic-bezier(0.22, 1, 0.36, 1)) accompanied by smooth animated milliliter counter increment and Web Audio droplet plink
- Motion: 240ms smooth frosted card transitions between Wave, Cadence, Streak, and Target tabs
- Imagery: 100% bespoke procedural Canvas and inline SVG visuals with zero external requests: a real-time multi-layer animated turquoise liquid wave tank with specular glass reflections and rising micro-bubbles, custom minimal vector vessel icons (espresso cup, tumbler glass, water carafe, tea leaf cup, electrolyte bolt), a semi-circular SVG caffeine offset dial, and seven circular mini-wave streak orbs.

## Pages & Sections
### [BRAND] — Mobile Intermittent Water Hydration App (`index.html`)
1. **Responsive Shell & Desktop Frosted Showcase** — At viewports <= 640px (390x844 mobile), renders pure edge-to-edge full-viewport native frosted mobile app chrome with zero outer bezel and 0px horizontal overflow. At viewports >= 641px (1440x900 desktop), centers a sleek unbranded architectural glass mobile viewport container (402px wide, max 820px tall, crisp frosted specular rim border, soft turquoise ambient shadow — never a commercial phone hardware silhouette, camera notch, dynamic island, or OS status bar) on a luminous Daylight Mist (#ECF5F7) studio backdrop with gentle diffused aurora gradients. Wide screens (>= 1024px) display balanced frosted glass companion cards flanking left and right: [BRAND] mark and [PROFILE_NAME] cadence status, synchronized 4-tab switcher (Wave, Cadence, Streak, Target), live hydration telemetry summary (net intake, caffeine offset debit, active 6-day streak), Web Audio droplet mute toggle, and a subtle [CREDIT] link.
   Layout: Mobile: fixed flex-col h-[100dvh] w-full overflow-x-hidden bg-gradient-to-b from-[#ECF5F7] to-[#E1F1F5]. Desktop (>=1024px): 3-column luminous studio showcase grid (1fr minmax(390px,402px) 1fr) centered inside min-h-screen px-10 py-6 with zero clipped elements at 1440x900.
   Motion: Subtle translucent ambient light pool behind the showcase frame shifts luminance subtly as hydration percentage crosses 50%, 75%, and 100%.
2. **Top Frosted Header** — Compact translucent header inside the mobile shell showing the [BRAND] water-drop vector emblem, active cadence badge ('[CADENCE_INTERVAL] · Next in 24m'), live streak flame/droplet counter ('6d'), and crisp Web Audio sound toggle.
   Layout: Sticky 54px frosted header (backdrop-blur-md bg-white/70) with 1px Glacier Rim (#CBE3EC) bottom hairline.
   Motion: Droplet emblem pulses softly when a new pour is logged.
3. **Live Sloshing Liquid Wave Tank & Quick-Pour Dock** — Default initial active tab ('Wave') anchored by a large sculptural rounded glass vessel (245px tall) rendered with a real-time dual-layer SVG/Canvas liquid wave in Lagoon Turquoise (#06B6D4) and Cerulean Crest (#0EA5E9), specular glass highlight streaks, horizontal volume ticks (25%, 50%, 75%, 100%), and floating micro-bubbles. Pre-populated on load at 1,650 ml net hydration (66% of [DAILY_GOAL_ML] ml) so the animated turquoise wave is immediately vibrant and interactive. Centered inside the tank are crisp Outfit numerals ('1,650 ml' / '66% Daily Goal' / '850 ml remaining'). Below the tank sits a 4-option beverage selector strip (Water 100%, Tea 95%, Coffee 60%, Electrolyte 115%) paired with three prominent frosted quick-pour cards (+150 ml Small Cup, +250 ml Glass, +500 ml Carafe) plus a compact Undo chip. Directly beneath sits the Caffeine Offset Gauge card with a semi-circular Roast Amber (#F97316) SVG arc tracking today's coffee load (140 mg · -90 ml offset) and showing a one-tap '+90 ml Rebalance Water' action.
   Layout: Vertical mobile flow inside the scrollable shell: hero glass wave tank, horizontal beverage chip bar, 3-column quick-pour vessel grid, and compact frosted caffeine offset gauge card.
   Motion: Tapping any pour card excites liquid wave crest amplitude, spawns rising bubbles, plays synthesized Web Audio droplet plink, and smoothly interpolates tank fill height.
4. **Intermittent Sip Cadence & Intake Timeline** — Dedicated 'Cadence' tab presenting the daily intermittent hydration rhythm across 6 structured sipping checkpoints ('08:00 Wake', '10:00 Mid-AM', '12:30 Midday', '15:00 Focus', '17:30 Reset', '20:00 Evening' — zero calendar dates or years) with completed turquoise droplet badges, active next-window countdown ring, interval selector chips (60m / 75m / 90m / 120m), and a quick 'Log Current Window' button. Below displays today's editable intake timeline showing each drink entry (beverage SVG icon, ml poured, net hydration contribution, caffeine mg if applicable, timestamp like '08:15' / '10:40', and delete icon).
   Layout: Frosted cadence stepper card on top followed by a clean vertical glass intake log list with monospace ml deltas.
   Motion: Completing a cadence checkpoint ripples a soft turquoise ring around the active slot.
5. **7-Day Hydration Streak & Beverage Mix** — Dedicated 'Streak' tab celebrating consistency with a frosted '6-Day Active Streak' hero banner and a 7-orb circular mini-wave chart labeled Mon through Sun (zero calendar dates or years), where each circular glass orb shows a tilted turquoise liquid fill corresponding to that day's goal completion (92%, 104%, 88%, 100%, 96%, 108%, and live today %). Below sits a segmented Beverage Mix bar (Water, Tea, Electrolyte, Coffee percentages) and a 2-column summary strip ('7-Day Avg: 2,340 ml' and 'Longest Streak: 11 Days').
   Layout: 7-column responsive mini-wave orb grid inside a translucent white card, stacked horizontal composition bar, and 2-up monospace metric tiles.
   Motion: Mini-wave orbs gently fill upward when entering the Streak tab.
6. **Daily Target & Hydration Calibration** — Dedicated 'Target' tab for [PROFILE_NAME] featuring an interactive daily target range slider (1,500 ml to 4,000 ml in 100 ml steps), 3 climate/activity mode cards ('Calm Desk +0 ml', 'Active Walk +350 ml', 'Warm Climate +500 ml') that dynamically adjust effective goal, toggles for 'Auto Caffeine Offset' and 'Droplet Web Audio SFX', and a safe 'Reset Today's Intake' button.
   Layout: Stacked frosted settings cards with clear tactile switches and monospace ml preview readouts.
   Motion: Adjusting target slider or climate mode updates the synced target across all tabs immediately.
7. **Mobile Bottom Tab Dock** — Fixed frosted glass 4-tab bottom navigation bar inside the mobile shell (Wave, Cadence, Streak, Target). Every destination meets >=44px touch height with crisp Lucide icons and luminous Cerulean Crest active pill highlight.
   Layout: Fixed 64px translucent bottom bar (backdrop-blur-lg bg-white/80) with top Glacier Rim hairline border.
   Motion: Active pill glides smoothly behind the selected tab icon.

## Assets
- icon: Lucide React (lucide-react, ISC license) for droplet badges, timer rings, streak emblems, sound toggle, settings sliders, and bottom tab navigation.
- image: 100% bespoke procedural Canvas and inline SVG visuals in src/components/HydroArtwork.tsx: real-time dual-layer sloshing liquid wave tank with rising bubbles and glass sheen, custom beverage vessel icons (+150ml cup, +250ml glass, +500ml carafe), semi-circular SVG caffeine offset dial, and seven circular mini-wave streak orbs. Zero external image requests.
- font: Self-hosted OFL fonts via @fontsource/outfit, @fontsource/plus-jakarta-sans, and @fontsource/jetbrains-mono bundled locally by Vite.

## Don'ts
- No real bottled water brands, coffee chains, smartwatch names, fitness platforms, or smartphone manufacturer names anywhere in code, copy, or labels.
- No calendar dates or years anywhere on the frontend UI — use weekday labels (Mon–Sun), relative labels (Today), and 24h clock times (08:15, 10:40).
- No recognizable commercial smartphone hardware silhouettes on desktop (no camera notches, no dynamic islands, no hardware side buttons, no OS carrier/battery bars); keep desktop presentation a clean unbranded frosted architectural viewport frame, and make <=640px pure edge-to-edge full-bleed with 0px horizontal overflow.
- No external network requests, CDN fonts, external images, external audio files, or backend API calls; keep everything self-hosted inside dist/.
- No source maps in production build (build.sourcemap: false) and use relative Vite paths (base: './').
- No empty initial states: open directly on the active Wave tank pre-filled to 66% (1,650 ml) with realistic pre-populated drinks and an active caffeine offset reading.
- No unmuted auto-playing audio: unlock Web Audio API only after a user gesture and keep a clear mute toggle visible in the top header.
- No mention of VibeFather or any competitors anywhere in the app copy except the optional discreet [CREDIT] link.

---
— Prompt by VibeFather · https://vibefather.ai/t/mobile-intermittent-water-hydration-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
