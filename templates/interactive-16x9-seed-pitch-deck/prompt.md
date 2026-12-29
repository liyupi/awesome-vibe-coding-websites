# Interactive 16x9 Seed Pitch Deck

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build [BRAND], a 12-slide 16:9 interactive startup Seed/Series-A fundraising pitch deck pitching '[TAGLINE]' ([ROUND_ASK], headline traction: [LEAD_METRIC], contact: [FOUNDER_CONTACT]). Styled in crisp Swiss International Typographic grids and frosted-daylight minimalism, the presentation delivers keyboard (ArrowLeft/ArrowRight/Space/Home/End), touch-swipe, and button navigation, a subtle bottom progress bar with slide counter (01 / 12), a 'G' thumbnail-grid overview modal, an 'N' speaker-notes drawer with live presentation timer, an 'F' fullscreen toggle, and a dedicated '@media print' stylesheet rendering exactly one clean 16:9 slide per PDF page with chrome hidden. Four slides are genuinely interactive — a clickable 4-layer product architecture diagram, an interactive TAM/SAM/SOM market segment explorer, a live ARR runway & unit-economics slider model, and a toggleable Seed allocation scenario chart — with strictly Stage 1–3 and Cycle Q1–Q6 timeline labels and zero calendar years or dates anywhere.

- Audience: Seed and Series-A startup founders, technical CEOs, developer-tools teams, and venture partners reviewing interactive investor presentations in the browser or exported PDF.
- Goal: Present a razor-sharp 12-slide investor narrative with museum-grade Swiss typography, live interactive financial and architecture diligence tools, effortless presenter controls, and instant print-to-PDF export.
- Tone: Swiss International Typographic authority and frosted-daylight clarity: crisp flush-left hierarchy, restrained slide density, unshakeable tabular precision, zero startup hype filler.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts so relative static asset paths resolve cleanly without source maps.
  - Import @fontsource/space-grotesk (500, 600, 700), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (500, 600, 700) in src/main.tsx and configure display, sans, and mono font families in tailwind.config.ts.
  - Centralize all brand variables ([BRAND], [TAGLINE], [ROUND_ASK], [LEAD_METRIC], [FOUNDER_CONTACT]), all 12 slide titles, kicker indices, concise visual copy, speaker notes, talking-point timers, clickable architecture nodes, TAM/SAM/SOM market segments, default financial model assumptions, fictional customer traction metrics, founding team profiles (invented names & crisp geometric typographic monogram avatars), and Seed allocation scenarios in src/content.ts.
  - Synchronize the active slide index (1–12) with URL hash (#/slide/1..#/slide/12, defaulting cleanly to Slide 1 with no hash) and persist financial slider inputs and selected Seed scenario in localStorage keyed by [BRAND].
  - Include a dedicated @media print stylesheet (@page { size: 16in 9in; margin: 0; }) in src/index.css that hides all interactive chrome (toolbar, bottom progress bar, speaker notes, thumbnail modal) and renders all 12 slides stacked at exact 16:9 proportions with page-break-after: always so 'Print / Save PDF' outputs a spotless 12-page deck.

## Variables
- [BRAND] — Startup company name (default: "StrataFlow Labs"). Fictional startup name shown on the cover slide, running slide header, and closing ask slide.
- [TAGLINE] — One-sentence category thesis (default: "Deterministic Real-Time Telemetry & Edge Stream Mesh for Autonomous Fleets"). Concise cover-slide thesis defining what the company builds.
- [ROUND_ASK] — Fundraising round and target raise (default: "$4.5M Seed Round"). Headline raise figure shown on the cover and Use of Funds slides.
- [LEAD_METRIC] — Signature traction proof badge (default: "$1.42M ARR · 134% NDR"). Single most compelling commercial metric highlighted on the cover and traction slides.
- [FOUNDER_CONTACT] — Founder email for closing slide (default: "founders@strataflow-labs.example"). Fictional contact address shown on the final ask slide (never a real email).
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/interactive-16x9-seed-pitch-deck in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

## Design
### Colors
- Daylight Glacier Mist `#F3F5F8` — Outer presentation studio stage backdrop and subtle frosted daylight chrome surround.
- Architectural White `#FFFFFF` — Primary 16:9 slide deck surface, elevated metric tiles, and clean print-to-PDF background.
- Frosted Slate Panel `#E9EEF4` — Translucent daylight bento cards, diagram containers, comparison matrix bands, and thumbnail tiles.
- Swiss Obsidian Ink `#0D1117` — Bold flush-left Space Grotesk display headlines, large KPI numerals, and primary body text.
- Slate Graphite `#4F5B6B` — Secondary slide annotations, axis labels, speaker notes copy, and subtle running footer.
- Swiss Signal Vermilion `#E13C2A` — Iconic Swiss typographic accent: slide numbers (01–12), key rule lines, bottleneck highlights, and primary ask callouts.
- Precision Cobalt `#1F56D8` — Interactive ARR runway curve, slider active tracks, clickable architecture data paths, and SAM/SOM active rings.
- Hairline Grid Rule `#D7DFE9` — 1px Swiss column grid dividers, slide sheet perimeter border, chart baselines, and keyboard shortcut badges.

### Typography
- Swiss Grotesque Display: Space Grotesk (OFL), weights 500/600/700
- Deck Body & Notes: Inter (OFL), weights 400/500/600
- KPI Numerals & Grid Indices: JetBrains Mono (OFL), weights 500/600/700

### Layout & motion
- Spacing: On desktop (>=768px), centered locked 16:9 slide viewport scaled cleanly inside the 1440x900 window with generous Daylight Glacier Mist margins, a 48px frosted top presenter bar, and a 44px bottom progress + keyboard-hint bar. Inside each slide, disciplined 12-column Swiss grid with 48px outer slide padding and restrained text density (never dense walls of copy). On mobile (<768px, e.g. 390x844), active slide adapts gracefully to full-width legible vertical card layout with touch swipe left/right, compact top controls, and zero horizontal overflow.
- Radius: Crisp Swiss architectural geometry: 12px outer 16:9 slide sheet frame, 8px frosted metric cards and diagram nodes, 6px keyboard hint caps (`G`, `N`, `F`, `←`, `→`), and 9999px interactive slider thumbs.
- Motion: Crisp 220ms cubic-bezier(0.22, 1, 0.36, 1) directional horizontal slide crossfade when stepping forward or backward (instant under prefers-reduced-motion).
- Motion: Smooth 180ms interactive SVG path highlight and metric card transition when clicking architecture layers on Slide 5 or toggling TAM/SAM/SOM segments on Slide 7.
- Motion: Real-time 60fps SVG polyline and metric recalculation as investors drag the ARR Runway & Unit-Economics sliders on Slide 9.
- Motion: 200ms frosted backdrop fade + subtle scale-in for the 'G' 12-Slide Thumbnail Overview Grid and 'N' Presenter Speaker Notes drawer.
- Imagery: 100% razor-sharp custom inline SVG graphics and Swiss typographic visual anchors: cover schematic data-mesh grid graphic, 4-layer clickable system architecture diagram, Cycle Q1–Q6 traction bar/line growth chart, nested concentric TAM/SAM/SOM market diagram, interactive 18-month ARR & Cash Runway SVG chart, competitive quadrant matrix, and Use-of-Funds allocation ring. Zero external photographs or bitmap charts.

## Pages & Sections
### 12-Slide Interactive 16:9 Seed Pitch Deck (`index.html`)
1. **Frosted Presenter Top Bar & Bottom Progress Chrome** — Minimal 48px frosted-daylight top bar featuring [BRAND] mark, current slide title pill, and one-click action buttons with keyboard badges: 'Grid (G)' thumbnail overview, 'Notes (N)' speaker-notes drawer + live presentation timer (Start/Pause/Reset elapsed MM:SS), 'Fullscreen (F)', and 'Print / PDF' (`window.print()`). Anchored along the bottom is a crisp 44px bar with Previous/Next arrow buttons, subtle 2px Cobalt progress line spanning 12 segments, tabular JetBrains Mono slide counter ('01 / 12'), and compact interactive slide quick-jump pills ('05 Arch', '07 Market', '09 Model', '11 Ask'). Hidden completely in `@media print`.
   Layout: Full-width sticky frosted bars framing the centered 16:9 slide stage on desktop; condensed cleanly to prev/next, slide counter, Grid, Notes, and PDF controls on 390px mobile.
   Motion: Smooth 180ms Cobalt progress bar width transition on every slide change.
2. **Slides 01–04: Cover, Problem, Solution & Why Now** — Slide 01 (Cover): Iconic Swiss asymmetrical title sheet with red index tag '01 · SEED BRIEF', oversized flush-left [BRAND] display title, [TAGLINE], frosted metric strip ([ROUND_ASK], [LEAD_METRIC], '12 Slides · Interactive Model'), and a crisp generative geometric telemetry-mesh SVG motif on the right. Slide 02 (The Problem): 3 quantified industrial pain pillars ('47% Packet Drop on Edge Cellular', '14-Minute Incident Blindspots', '$1.8M Annual Cloud Egress Waste') paired with a stark Swiss cost-leak SVG bar breakdown. Slide 03 (The Solution): 3 frosted architectural pillars introducing the StrataFlow Zero-Copy Edge Relay ('1.4 ms P99 Local Routing', '82% Bandwidth Compression', 'Single-Binary Rust Agent') alongside a side-by-side Before vs After pipeline latency comparison visual. Slide 04 (Why Now): 3 macro inflection drivers ('3.4x Autonomous Fleet Density', 'Sub-$40 Edge NPU Silicon', 'Deterministic Compliance Mandates') mapped cleanly across Stage 1–3 progression cards (zero calendar years).
   Layout: Strict 12-column Swiss 16:9 slide grids with 48px margins, bold tabular numerals, and balanced breathing room.
   Motion: Crisp 220ms directional slide transition.
3. **Slides 05–08: Interactive Architecture, Traction, Interactive TAM/SAM/SOM & GTM** — Slide 05 (Interactive Product Architecture): Clickable 4-layer inline SVG engineering schematic ('01 Field Sensors & CAN Bus' -> '02 StrataFlow Rust Edge Relay' -> '03 Zero-Copy Schema Mesh' -> '04 Live Fleet Ops Console'). Clicking any layer illuminates its Cobalt signal path and updates the adjacent frosted Technical Inspector card with exact protocol specs, throughput ('2.4M msg/sec'), latency ('1.4 ms'), and security boundary. Slide 06 (Traction & Velocity): Headline KPI triad ([LEAD_METRIC], '18 Enterprise Fleets Live', '99.98% Stream Uptime') above a clean inline SVG Cycle Q1–Q6 ARR growth curve (strictly Cycle Q1..Q6 labels, zero calendar years) and 3 fictional customer deployment badges (Vektor Robotics, Northstar Freight, Cinder Grid). Slide 07 (Interactive TAM / SAM / SOM Market Sizing): Nested Swiss concentric SVG market visual paired with interactive vertical filter pills ('All Markets', 'Autonomous Logistics', 'Precision Robotics', 'Smart Energy Grids') that highlight the exact TAM ($42.6B), SAM ($8.4B), and initial SOM ($680M) segments and average contract size live. Slide 08 (Go-To-Market & Land-Expand Motion): 3-stage commercial playbook ('Stage 1: Open Edge SDK', 'Stage 2: 30-Day Fleet Pilot', 'Stage 3: Multi-Site Enterprise Mesh') with exact conversion funnel metrics (42% Pilot-to-Paid, 3.1x Seat Expansion in 4 Cycles).
   Layout: Asymmetric 7/5 Swiss split grids balancing interactive SVG diagrams left and concise scannable metric panels right.
   Motion: 180ms SVG stroke glow and metric card crossfade on interactive clicks.
4. **Slides 09–12: Interactive ARR Runway Slider Model, Competition, Interactive Ask & Closing** — Slide 09 (Interactive ARR Runway & Unit Economics Studio): Genuine live investor financial workbench! Four tactile Cobalt sliders on the left ('New Enterprise Logos / Quarter: 2–12', 'Average ACV: $24K–$96K', 'Monthly Net Burn: $140K–$320K', 'Net Dollar Retention: 110%–145%') plus quick scenario presets ('Conservative', 'Base Case', 'Breakout') that dynamically recalculate a live 6-Cycle (Cycle Q1–Q6) ARR & Cash Runway inline SVG chart and 4 tabular unit-economics KPIs ('Projected Cycle Q6 ARR', 'Cash Runway Months', 'LTV : CAC Ratio', 'CAC Payback Months'). Slide 10 (Competitive Landscape): Clean Swiss 2x2 strategic positioning SVG quadrant ('Deterministic Edge Latency' vs 'Zero-Copy Schema Governance') placing [BRAND] clearly in the top-right frontier against generic anonymized categories ('Legacy Cloud Brokers', 'DIY Message Queues', 'Heavy Telemetry Suites' — zero real brand names). Slide 11 (The Ask, Use of Funds & Stage Milestones): Interactive round scenario toggle ('Base Seed: [ROUND_ASK]' vs 'Stretch Allocation: $6.0M') dynamically updating an inline SVG donut allocation chart ('52% Core Rust & Mesh Eng', '24% Enterprise GTM', '14% Field Hardware Lab', '10% Security & Ops') and Stage 1 / Stage 2 / Stage 3 milestone targets (zero calendar dates). Slide 12 (Founding Team & Closing Ask): Three invented founding leaders (Elena Lindholm — CEO & Distributed Systems, Marcus Chen — CTO & Real-Time Kernel Architect, Priya Nair — VP Engineering & Fleet Ops) with crisp Swiss geometric monogram badges and concise domain credentials, anchored beside a bold closing CTA panel with [ROUND_ASK], [FOUNDER_CONTACT], one-click 'Copy Contact Email' button, and optional subtle [CREDIT] link.
   Layout: Interactive two-column workbench on Slide 9, clean Swiss quadrant & donut splits on Slides 10–11, and balanced executive closing grid on Slide 12.
   Motion: Live 60fps SVG chart morphing during slider drags and 180ms scenario toggle transitions.
5. **Slide Overview Thumbnail Grid ('G'), Presenter Speaker Notes ('N') & Print-to-PDF Layout** — Pressing 'G' or clicking 'Grid' opens a clean frosted modal displaying all 12 numbered slide cards in a 4x3 desktop / 2x6 mobile grid with slide index, title, mini visual layout schematic, interactive badge on Slides 5/7/9/11, and one-click jump. Pressing 'N' or clicking 'Notes' slides open a non-obstructive Presenter View drawer at the bottom/side showing tailored concise talking points for the active slide, suggested pacing duration, a live Play/Pause/Reset presentation elapsed timer, and a preview of the next slide's title. Clicking 'Print / PDF' invokes `window.print()` backed by a clean hidden-on-screen / visible-in-print container rendering all 12 slides sequentially at crisp 16:9 ratio, one per page, with zero chrome.
   Layout: Centered 4x3 modal overlay for Thumbnail Grid; sleek bottom-docked 220px frosted presenter panel for Speaker Notes; dedicated `@media print` 16:9 full-bleed pages.
   Motion: 200ms frosted panel reveal and smooth keyboard focus outline.

## Assets
- image: Draw every presentation graphic purely in crisp inline SVG React components: cover geometric data-mesh visual, latency comparison graphic, clickable 4-layer architecture schematic, Cycle Q1–Q6 traction curve, nested concentric TAM/SAM/SOM chart, live interactive ARR & Cash Runway chart, 2x2 competitive quadrant, and Use-of-Funds donut chart. Zero external photographs or remote chart libraries. Document all local packages and code-drawn visuals in ASSETS.md.
- icon: Use lucide-react (ISC) icons for navigation chevrons, thumbnail grid, speaker notes, timer play/pause/reset, fullscreen, print/PDF, copy email, and architecture layer indicators.
- font: Self-host Space Grotesk (@fontsource/space-grotesk), Inter (@fontsource/inter), and JetBrains Mono (@fontsource/jetbrains-mono) via npm imports in src/main.tsx. Zero CDN font links.

## Don'ts
- Do not display any calendar years or dates (2024, 2025, 2026, 2027, 2028, or month-year stamps) anywhere on any slide, chart axis, roadmap, speaker note, or footer — strictly use Cycle Q1–Q6, Stage 1–3, Month 1–18, and Cohort A–D labels.
- Do not mention any real companies, startups, venture capital funds, cloud vendors, or competitor trademarks anywhere in the deck.
- Do not pack slides with walls of prose; preserve Swiss typographic breathing room, scannable metrics, and visual diagram anchors on every slide.
- Do not omit keyboard navigation (ArrowLeft/ArrowRight/Space/Home/End/G/N/F), touch swipe, thumbnail grid, speaker notes + live timer, or the 1-slide-per-page `@media print` PDF stylesheet.
- Do not load any external CDN fonts, scripts, images, or remote APIs (no fonts.googleapis.com, unpkg, or jsdelivr URLs anywhere in code or comments).
- Do not include any backend code or source maps in the production build (`build.sourcemap: false`, `base: './'`).
- Do not clip slides with `clip-path: inset(...)` or cause horizontal overflow at 1440x900 desktop or 390x844 mobile; keep console errors at zero.
- Do not mention VibeFather inside the deck slides except for the optional subtle [CREDIT] link on the closing slide.

---
— Prompt by VibeFather · https://vibefather.ai/t/interactive-16x9-seed-pitch-deck · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
