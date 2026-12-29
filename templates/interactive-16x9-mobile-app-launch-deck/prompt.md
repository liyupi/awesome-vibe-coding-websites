# Interactive 16x9 Mobile App Launch Deck

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A 12-slide 16:9 interactive consumer mobile app and mini-program go-to-market launch strategy deck for [BRAND] launching [APP_NAME]. Designed for live executive reviews and browser-native PDF exports, it pairs tonal-expressive frosted-daylight slide design with full keyboard/grid/notes/fullscreen presenter controls and four working interactive growth models (onboarding funnel toggles, viral-loop K-factor calculator, acquisition channel budget mixer, and checkable launch readiness checklist).

- Audience: Consumer app founders, mobile growth leads, marketing directors, and early-stage investors reviewing launch readiness, acquisition economics, and viral retention strategy.
- Goal: Present a crisp, board-ready 12-slide launch narrative where presenters can adjust live viral and budget assumptions during Q&A, jump via the thumbnail grid, read timed speaker notes, and print a spotless 16:9 PDF deck.
- Tone: Energetic, executive, clear, and data-grounded—expressive consumer-brand color blocking balanced with frosted daylight restraint and scannable slide typography.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/bricolage-grotesque (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build.sourcemap: false in vite.config.ts so static subpath hosting works cleanly with zero source maps.
  - Import @fontsource/bricolage-grotesque (600, 700, 800), @fontsource/plus-jakarta-sans (400, 500, 600, 700), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx.
  - Store all 12 slides' metadata, headlines, speaker notes, baseline viral/budget/funnel numbers, creator wave figures, and launch checklist items in src/content.ts.
  - Include a dedicated @media print stylesheet (@page { size: 13.333in 7.5in; margin: 0; }) that renders all 12 slides sequentially at exact 16:9 aspect ratio with one slide per printed page and all presenter UI chrome hidden.

## Variables
- [BRAND] — Launch studio or company name (default: "PulseLaunch"). Fictional studio or strategy brand shown on the cover slide and subtle deck footer.
- [APP_NAME] — Consumer mobile app name (default: "LoopNote"). Fictional consumer mobile app and mini-program being launched in this 12-slide GTM deck.
- [TEAM_NAME] — Presenting team label (default: "Consumer Growth & Mobile GTM"). Team attribution printed on the cover slide and speaker notes header.
- [LAUNCH_BUDGET] — Baseline launch budget label (default: "$100K"). Headline go-to-market budget showcased in the acquisition mixer and closing slide.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/interactive-16x9-mobile-app-launch-deck in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

## Design
### Colors
- Daylight Canvas `#EEF2F7` — Outer presentation stage surround behind the 16:9 frosted slide viewport.
- Frosted Slide `#FFFFFF` — Primary luminous 16:9 slide surface and elevated tonal cards.
- Indigo Obsidian `#121526` — Primary expressive slide headlines, key metrics, and high-contrast body text.
- Slate Violet `#4E5670` — Secondary slide subtitles, axis ticks, speaker notes copy, and subtle metadata.
- Electric Periwinkle `#4F3DF5` — Primary tonal-expressive accent for active slide highlights, progress bar, viral growth curve, and interactive sliders.
- Solar Tangerine `#FF5A36` — Second strong expressive accent for GTM callout blocks, creator channel metrics, and conversion lift deltas.
- Mint Teal `#0E9F7E` — Positive retention uplift, activation win badges, and launch readiness ring completion fill.
- Lavender Wash `#F1EFFF` — Soft tonal bento container fill for strategy callouts and formula strips.
- Coral Mist `#FFF1EC` — Warm expressive tonal fill for highlight badges and priority action blocks.
- Frosted Border `#D8E1EE` — Crisp 1px structural borders on the 16:9 slide frame, overview thumbnails, and inner tiles.

### Typography
- Expressive Slide Titles & Display Figures: Bricolage Grotesque (OFL), weights 600/700/800
- Slide Points, Labels & Speaker Notes: Plus Jakarta Sans (OFL), weights 400/500/600/700
- Slide Counters, K-Factor, CPI & Timers: JetBrains Mono (OFL), weights 400/500/600

### Layout & motion
- Spacing: True 16:9 presentation viewport (`aspect-[16/9] max-w-[1280px]`) centered on desktop with 40px–48px slide interior breathing room and restrained executive text density (max 3–4 concise points per block). On mobile (< 768px), adapts into a crisp zero-overflow scrollable slide card with full touch swipe and bottom presenter bar.
- Radius: Expressive frosted geometry: 24px on the main 16:9 slide stage frame, 16px on internal tonal bento modules, 999px pill radius on presenter controls, channel presets, and KPI chips.
- Motion: Crisp 240ms horizontal slide-and-fade transition between slides respecting directional navigation (forward/backward) and degrading cleanly to instant swap under prefers-reduced-motion.
- Motion: Smooth 200ms SVG curve and bar interpolation inside the Viral-Loop Calculator, Channel Budget Mixer, Onboarding Funnel, and Readiness Gauge.
- Motion: Smooth 220ms modal reveal for the G-key 12-Slide Overview Thumbnail Grid and slide-up drawer animation for the N-key Speaker Notes + Live Presentation Timer.
- Motion: Fluid 180ms progress bar fill across the bottom presenter rail.
- Imagery: 100% crisp bespoke inline SVG data visuals and geometric tonal washes inside each 16:9 slide: positioning quadrant, dual-surface architecture schematic, interactive multi-stage onboarding funnel, circular viral loop diagram, live compounding K-factor curve, acquisition channel allocation chart, phased milestone timeline, cohort retention decay graph, and circular readiness gauge. Zero external images.

## Pages & Sections
### [BRAND] — [APP_NAME] 16:9 Mobile App Launch Strategy Deck (`index.html`)
1. **Presentation Stage Shell, Presenter Chrome & Print Engine** — Full-viewport frosted-daylight presentation stage (`#EEF2F7` with subtle radial `#E0E7FF` and `#FFE4DC` edge glow) centering the crisp 16:9 active slide card (`max-w-[1260px] w-full aspect-[16/9]` on desktop; fluid vertical card with zero horizontal overflow on mobile 390px). Minimal floating bottom Presenter Bar (`bg-white/85 backdrop-blur-lg border border-[#D8E1EE] rounded-full shadow-lg`) includes: Previous/Next arrows, live slide counter (`01 / 12`), interactive thin progress track in Electric Periwinkle `#4F3DF5`, and one-click shortcut pills for `Grid (G)`, `Notes (N)`, `Fullscreen (F)`, and `Print PDF`. Full keyboard bindings (`ArrowRight`, `ArrowLeft`, `Space`, `Home`, `End`, `g`, `n`, `f`, `Escape`—safely ignored while interacting with inputs/sliders) plus touch-swipe support. Pressing `G` opens a clean 12-slide interactive thumbnail overview grid where clicking any slide jumps immediately. Pressing `N` opens the Speaker Notes drawer showing talking points tailored to the active slide plus a live Start/Pause/Reset presentation stopwatch timer (`00:00`). Includes a dedicated `@media print` view rendering all 12 slides cleanly one 16:9 slide per page with zero UI chrome.
   Layout: Centered 16:9 stage on desktop (`min-h-screen flex flex-col items-center justify-center p-4 lg:p-8`) with compact floating bottom control pill and unobtrusive top-right brand stamp.
   Motion: 240ms directional slide transition, 220ms overview grid & notes drawer animations, and smooth bottom progress bar.
2. **Slides 01–03: Executive Cover, Market Gap & Dual-Surface Strategy** — **Slide 01 — Cover**: Expressive tonal-split 16:9 title canvas for `[BRAND]` × `[APP_NAME]` (`Consumer Mobile App & Mini-Program Launch Strategy`), bold Bricolage Grotesque headline over soft frosted `#4F3DF5` + `#FF5A36` luminous radial washes, 3 hero goal pills (`120K Launch Users`, `1.28 Target K-Factor`, `38% Day-30 Retention`), `[TEAM_NAME]` metadata (no calendar dates/years), and `Start Deck →` button. **Slide 02 — Audience & Market Gap**: Three clean tonal bento cards (`Zero-Friction Discovery`, `Lightweight Habit Triggers`, `Social Proof Loops`) beside a crisp inline SVG 2x2 strategic quadrant plotting `[APP_NAME]` in the top-right (`Instant Open + High Daily Habit`). **Slide 03 — Dual-Surface Mobile App + Mini-Program Architecture**: Clean visual blueprint pairing a Lavender Wash `#F1EFFF` `Mini-Program Entry Layer` (`< 2s cold open`, `Zero install wall`, `4.2x social card click-to-open`) linked via directional SVG handoff arrows to a Coral Mist `#FFF1EC` `Native [APP_NAME] Core App` (`Rich offline workspace`, `Smart push streaks`, `3.1x higher Day-30 retention`).
   Layout: Each slide strictly obeys executive 16:9 composition with generous whitespace, clear slide index eyebrow (`01 / OVERVIEW`), bold title, and high-contrast visual anchor.
   Motion: Subtle hover emphasis on strategy nodes and clean directional slide transition.
3. **Slides 04–06: Interactive Onboarding Funnel, Viral Loop & Retention Calculator** — **Slide 04 — Interactive Onboarding Funnel Breakdown**: Left rail provides 4 clickable activation upgrade toggles (`1-Tap Passkey Sign-In (+9%)`, `Interactive First-Value Preview (+11%)`, `Deferred Notification Prompt (+6%)`, `Zero-Form Mini-Program Card (+5%)`); right visual renders a live horizontal 4-stage inline SVG conversion funnel (`Store / Card Tap 100%` -> `First Interactive Open` -> `Core Aha Moment` -> `Day-1 Activated`) that smoothly expands live from `31%` baseline up to `62%` optimized activation! **Slide 05 — Viral Share & Referral Loop Blueprint**: Crisp custom inline SVG circular 5-node growth flywheel (`Daily Core Action` -> `One-Tap Visual Card` -> `Mini-Program Friend Preview` -> `Co-Op Challenge Invite` -> `Dual Streak Unlock`) paired with 3 concise loop-velocity metrics (`18h median loop cycle`, `34% invite acceptance`, `0.00 paid CAC on referred seats`). **Slide 06 — Interactive Viral-Loop & Retention Calculator**: Working live executive calculator embedded directly inside the 16:9 slide! Four tactile sliders (`Seed Cohort: 5K–50K`, `Invites / User: 0.5–4.0`, `Invite Conversion: 10%–55%`, `Day-30 Retention: 15%–60%`) immediately update 4 tabular KPI pills (`Viral K-Factor`, `90-Day Cumulative Users`, `Active Retained Base`, `Organic Growth Multiplier`) and animate a **dual-series inline SVG compounding user growth curve** (`Paid Seed Baseline` in `#4E5670` dashed vs `Viral Loop Compounding` in `#4F3DF5` with `#0E9F7E` area fill).
   Layout: Balanced 5/7 split layouts inside the 16:9 frame so interactive controls never crowd the SVG charts and stack cleanly on mobile 390px.
   Motion: Smooth 200ms SVG funnel bar widths, live curve path interpolation, and tabular-nums readout updates.
4. **Slides 07–09: Acquisition Channel Budget Mixer, Creator Waves & Phased Roadmap** — **Slide 07 — Interactive Acquisition Channel Budget Mixer**: Interactive `[LAUNCH_BUDGET]` (`$100K` baseline) channel allocator with 3 quick strategy presets (`Viral-First`, `Balanced GTM`, `Performance Focus`) and 4 interactive channel sliders (`Short-Video Creator Seeding`, `Mini-Program Referral Rewards`, `Mobile Store Search`, `Community Challenges`) normalized cleanly to `100%` of budget. Updates a live inline SVG stacked proportional allocation bar, channel-by-channel CPI efficiency bars, and summary KPIs (`Blended CPI`, `Projected First-30-Day Installs`, `Projected Day-30 Active Users`). **Slide 08 — Creator Seeding & Content Playbook**: Three tonal expressive wave cards (`Wave 1 · 20 Anchor Storytellers`, `Wave 2 · 80 Micro-Niche Guides`, `Wave 3 · 250 Early Community Hosts`) detailing hook format, embedded mini-program entry cards, target CPM, and relative embargo cadence (`T-14d` to `Launch +7d`). **Slide 09 — Phased Go-To-Market Sprint Roadmap**: Crisp 4-column horizontal milestone track using strictly relative phase labels (zero calendar years or dates): `Phase 01 · T-4 to T-2 Weeks (Closed Beta & Funnel QA)`, `Phase 02 · T-2 to T-1 Weeks (Store Visuals & Creator Embargo)`, `Phase 03 · Launch Week (Coordinated Drop & Referral Boost)`, `Phase 04 · Week +2 to +4 (Cohort Tuning & Paid Scale)`.
   Layout: Clean 16:9 grid modules with expressive color-coded channel pills (`#4F3DF5`, `#FF5A36`, `#0E9F7E`, `#D97706`) and generous breathing room.
   Motion: 200ms stacked bar width shifts and instant KPI recalculations on budget slider or preset clicks.
5. **Slides 10–12: North-Star Cohorts, Interactive Readiness Checklist & Launch Go** — **Slide 10 — North-Star Telemetry & Retention Targets**: Top 4 bold KPI tiles (`Day-1 Activation >= 58%`, `Day-7 Retention >= 44%`, `Day-30 Retention >= 34%`, `Blended Payback < 60d`) above a crisp inline SVG cohort retention decay curve comparing `[APP_NAME] Target Curve` (`#0E9F7E`) against `Category Median` (`#4E5670` dashed) across `Day 1`, `Day 7`, `Day 14`, `Day 30`, and `Day 60`. **Slide 11 — Interactive Launch Readiness Checklist**: Hands-on pre-flight gate board with 4 domains (`Product QA`, `Store Assets`, `Growth Tracking`, `Creator Embargo`) containing 8 clickable checklist items (6 pre-checked, 2 unchecked ready for interactive review) synced to a **live inline SVG circular readiness gauge** that smoothly fills from `75%` to `100% GO FOR LAUNCH` in Mint Teal `#0E9F7E` when all gates are checked! **Slide 12 — Launch Decision & Next Steps**: Confident tonal-expressive closing slide highlighting the `[LAUNCH_BUDGET]` green-light summary, 3 numbered immediate owner decisions, direct action buttons (`Open Slide Grid`, `Print / Save 16:9 PDF`, `Replay Deck`), and the subtle `[CREDIT]` line tucked cleanly in the bottom slide footer (zero calendar years or dates).
   Layout: High-contrast 16:9 executive wrap-up compositions with live readiness ring on Slide 11 and centered expressive closing layout on Slide 12.
   Motion: Smooth 220ms SVG circular stroke-dashoffset animation on the Slide 11 readiness ring and crisp checkbox micro-feedback.

## Assets
- image: All presentation charts, positioning quadrant, dual-surface architecture schematic, interactive onboarding funnel, viral growth curve, channel mixer chart, cohort retention curve, and readiness ring are custom inline SVGs rendered in React with zero external image requests.
- icon: Presenter controls and slide icons imported from lucide-react (ISC license), documented in ASSETS.md.
- font: Self-hosted OFL fonts bundled via @fontsource/bricolage-grotesque, @fontsource/plus-jakarta-sans, and @fontsource/jetbrains-mono, documented in ASSETS.md.

## Don'ts
- Never mention or depict any real mobile OS, app store, social media, or tech company brand names or logos; use generic or fictional labels such as Mobile App Stores, Mini-Program Channels, and Short-Video Creators.
- Never display any calendar year, copyright year, or calendar date on any slide, roadmap milestone, speaker note, or footer; use only relative milestones such as T-4 Weeks, Launch Week, Day 1, Day 7, and Day 30.
- Never write walls of dense paragraph text inside slides; maintain crisp executive 16:9 slide hierarchy with scannable metrics and diagrams.
- Never omit the required presenter controls (arrow/Space/Home/End keyboard nav, touch swipe, bottom progress bar + counter, G thumbnail grid, N speaker notes + live timer, F fullscreen toggle, and @media print one-16:9-slide-per-page PDF export).
- Never make Slides 04, 06, 07, or 11 static; all four interactive models (onboarding funnel toggles, viral-loop calculator, budget mixer, and launch readiness checklist) must genuinely compute and update their SVG visuals live.
- Never fetch external fonts, CDN scripts, images, or backend APIs; run 100% locally with Vite base: './', build.sourcemap: false, and dist/ under 20 MB.
- Never allow horizontal overflow at 1440x900 desktop or 390x844 mobile.
- Never hide slide content behind opacity: 0 awaiting IntersectionObserver; keep content visible by default and respect prefers-reduced-motion.
- Never mention VibeFather anywhere in slide content except the optional [CREDIT] footer link, and never mention any competitor product names.

---
— Prompt by VibeFather · https://vibefather.ai/t/interactive-16x9-mobile-app-launch-deck · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
