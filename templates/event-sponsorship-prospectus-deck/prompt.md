# Event Sponsorship Prospectus Deck

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
High-contrast stage-brutalist 11-slide 16:9 developer summit sponsorship and exhibitor prospectus for [EVENT_NAME] held in [HOST_CITY] welcoming [ATTENDEE_COUNT] engineering leaders and builders. Styled in mainstage obsidian (#0B0C0E), elevated carbon (#14161A), electric acid-volt lime (#C8F93C), pure stage white (#F8FAFC), and crisp 1px borders (#272B33) with bold Space Grotesk + DM Sans + JetBrains Mono stage typography. Flows cleanly across 11 electrifying 16:9 slides: (01) Mainstage Poster Cover ([EVENT_NAME], [HOST_CITY], [ATTENDEE_COUNT], Edition IV, zero calendar years); (02) Summit Scale & Builder Momentum Scorecard (4,800 In-Person Builders, 28,000 Livestream Viewers, 64% Staff/VP/Founder Seniority, 4.9/5 Past NPS); (03) Audience Seniority & Buying-Authority Breakdown SVG; (04) Engineering Roles & Industry Stack Distribution; (05) Four Mainstage Tracks & Hands-On Workshop Labs; (06) Signature Interactive Slide — Sponsorship Tier & SVG Expo Hall Floorplan ROI Calculator (pick Tier: Title Partner $65K / Keynote Sponsor $38K / Prime Expo Booth $22K / Startup Pod $9.5K OR click directly on interactive SVG Expo Hall zones — Mainstage Entrance, Coffee Bar Anchor, Workshop Corridor, Startup Alley — to highlight booth placement and live-calculate Expected Qualified Badge Scans, Projected Pipeline Opportunities, and Estimated Cost-Per-Lead); (07) Turnkey Booth Builds & Branded Lounge Activations; (08) Digital, Livestream & Post-Event Content Reach; (09) Past Sponsor Outcomes & Partner Quotes (3 fictional DevTools CMOs); (10) Complete Sponsorship Deliverables Comparison Matrix; (11) Reserve Your Booth & Sponsorship Desk ([SPONSOR_EMAIL]) with Print-to-PDF button. Complete presenter ergonomics: Arrow/Space/Home/End keys, touch swipe, acid-volt bottom progress rail, G overview grid, N speaker notes + live timer, F fullscreen, and clean @media print 16:9 landscape PDF export.

- Audience: Conference organizers, DevRel leaders, event agencies, and community summit founders selling sponsor packages.
- Goal: Give conference teams a bold, unforgettable sponsorship prospectus whose interactive SVG expo floorplan and ROI estimator help sponsors pick a tier on the first call.
- Tone: Electric, bold, concrete, high-signal — flagship engineering keynote stage meets hard B2B pipeline math.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/dm-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts.
  - Import @fontsource/space-grotesk (500, 600, 700), @fontsource/dm-sans (400, 500, 600), and @fontsource/jetbrains-mono (400, 500) in src/main.tsx.
  - Centralize all 11 slides, sponsor tier packages, interactive floorplan zone telemetry, and speaker notes in src/content.ts.
  - Include a dedicated @media print stylesheet rendering all 11 16:9 slides cleanly one per landscape page with UI chrome hidden.

## Variables
- [EVENT_NAME] — Conference or summit name (default: "SYNTAX // SUMMIT"). Fictional developer or tech conference name
- [HOST_CITY] — Event host city & venue (default: "Berlin · Kraftwerk Hall"). Fictional event location displayed on cover
- [ATTENDEE_COUNT] — Attendance headline (default: "4,800 Senior Builders"). Headline attendance count
- [TITLE_PRICE] — Top sponsorship tier price (default: "$65,000 Title Tier"). Top sponsorship package price
- [SPONSOR_EMAIL] — Sponsorship desk email (default: "partners@syntaxsummit.example"). Fictional partnerships email
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/event-sponsorship-prospectus-deck in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

## Design
### Colors
- Mainstage Pitch Obsidian `#0B0C0E` — Primary bold dark 16:9 stage canvas
- Elevated Stage Carbon `#14161A` — Sponsor tier cards, floorplan frame, and comparison matrix
- Electric Acid-Volt Lime `#C8F93C` — Primary poster highlight, active expo zone, and progress bar
- Pure Stage White `#F8FAFC` — Oversized headline typography and high-contrast numbers
- Brutalist Grid Border `#272B33` — Crisp 1px structural framing lines and matrix dividers
- Muted Stage Steel `#94A3B8` — Secondary descriptors, venue details, and captions

### Typography
- Oversized brutalist conference poster headings and stats: Space Grotesk (OFL), weights 500/600/700
- Concise sponsor deliverables, testimonials, and speaker notes: DM Sans (OFL), weights 400/500/600
- Booth dimensions, tier pricing $, badge scan CPL, and slide counter: JetBrains Mono (OFL), weights 400/500

### Layout & motion
- Spacing: Centered 16:9 bold poster stage at 1440x900 with razor-sharp grid divisions; clean responsive layout at 390x844.
- Radius: Sharp 2px-4px brutalist architectural corners.
- Motion: Instant high-contrast SVG booth-zone highlight and live ROI recalculation on Slide 06 respecting prefers-reduced-motion.
- Imagery: Pure code-drawn SVG interactive expo hall floorplan schematic, audience seniority bar graphics, and bold kinetic typographic poster framing — zero external photos.

## Pages & Sections
### [EVENT_NAME] — Sponsorship Prospectus (`index.html`)
1. **Minimal Stage Presenter Chrome & Shortcuts** — Top-right controls (Grid 'G', Notes 'N', Fullscreen 'F', Print PDF) + acid-volt bottom progress rail with Prev/Next and '01 / 11' counter. Full keyboard (Arrows/Space/Home/End/G/N/F) and mobile swipe support.
   Layout: Sharp dark perimeter bar framing the 16:9 poster canvas.
   Motion: Crisp instant response.
2. **11 High-Contrast 16:9 Sponsorship Slides** — Eleven electric slides: 01 Poster Cover ([EVENT_NAME], [HOST_CITY], [ATTENDEE_COUNT], Edition IV), 02 Scale & Momentum Scorecard, 03 Audience Seniority & Budget Authority SVG, 04 Role & Stack Breakdown, 05 Four Keynote Tracks & Workshop Labs, 06 Signature Interactive Sponsorship Tier & SVG Expo Floorplan ROI Calculator (click tier pills or SVG floorplan zones to live-model badge scans, pipeline opps, and CPL starting up to [TITLE_PRICE]), 07 Turnkey Booths & Branded Lounges, 08 Livestream & Digital Content Reach, 09 Past Sponsor Outcomes & Quotes, 10 Deliverables Comparison Matrix, 11 Partner Booking Desk ([SPONSOR_EMAIL]) + Print PDF action.
   Layout: Strict 16:9 stage fitting cleanly at 1440x900; clean responsive layout at 390x844.
   Motion: Interactive booth zone selection and ROI counter update.
3. **Overview Grid (G), Speaker Notes (N) & Print CSS** — Miniature slide selector grid, partnerships notes console with live call timer, and dedicated @media print 16:9 landscape stylesheet printing all 11 slides cleanly one per page.
   Layout: Clean overlays with Esc close.
   Motion: Subtle fade.

## Assets
- image: Drawn in code (SVG): Interactive conference expo hall floorplan with clickable booth zones, audience seniority bars, and kinetic poster grid geometry.
- icon: lucide-react (ISC) for zap, map-pin, users, award, radio, chevron-left, chevron-right, layout-grid, sticky-note, maximize, printer, and x icons.
- font: Self-hosted via @fontsource/space-grotesk, @fontsource/dm-sans, and @fontsource/jetbrains-mono (all OFL-1.1).

## Don'ts
- Do not reference real conferences or tech brands (e.g. KubeCon, AWS re:Invent, GitHub Universe, Vercel Ship, Web Summit, Stripe Sessions, OpenAI, NVIDIA).
- Do not display specific calendar years anywhere on slides or footers — use Edition IV / Annual Summit.
- Do not render 'Template by VibeFather' or any VibeFather watermark anywhere.
- Do not use bare directory links like href='./' — every internal link must be '#section' or './index.html'.

---
— Prompt by VibeFather · https://vibefather.ai/t/event-sponsorship-prospectus-deck · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
