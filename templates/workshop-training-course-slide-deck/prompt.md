# Workshop Training Course Slide Deck

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A hands-on 12-slide 16:9 interactive engineering workshop deck for [BRAND] teaching '[COURSE_TITLE]' led by [INSTRUCTOR_NAME]. Crisp blueprint-instructional palette: bright drafting paper (#F8F9FC), crisp white diagram cards (#FFFFFF), blueprint indigo (#2A45D4), slate carbon ink (#131722), diagnostic emerald (#059669), and breakout amber (#D97706). All 12 slides stay clean and scannable (zero dense paragraphs): (01) Workshop Title & Learning Objectives Cover ([COURSE_TITLE], [BRAND], [INSTRUCTOR_NAME], 3-hour agenda badge); (02) Session Agenda & Live Lab Rules (4 timed modules: Foundations / Failure Modes / Hands-On Breakout / Production Checklist); (03) Anatomy of a Resilient API Request (crisp SVG request lifecycle diagram: Edge -> Rate Limiter -> Idempotency Key -> Worker -> Store); (04) Interactive Knowledge Check #1 (GENUINELY INTERACTIVE: clickable 4-option multiple-choice poll on Retry Storms & Exponential Backoff showing simulated room vote bars + instant 'Reveal Rationale' callout); (05) Idempotency & Exactly-Once Semantics (clean side-by-side SVG sequence diagram comparing Naive Retry vs Idempotent Ledger); (06) Interactive Architecture Trade-Off Simulator (GENUINELY INTERACTIVE: toggle between Synchronous Direct, Async Queue Buffer, and Adaptive Circuit Breaker while adjusting Traffic Spike Multiplier 1x-10x to watch live SVG P99 Latency, Error Rate %, and Queue Depth gauges transform in real time); (07) Timed Breakout Exercise Countdown Slide (GENUINELY INTERACTIVE: real in-slide workshop countdown clock with 5m / 10m / 15m presets, Start/Pause/Reset controls, and a crisp 3-step partner design prompt); (08) Group Debrief: Common Pitfalls & Anti-Patterns (4 high-signal card pairs: Unbounded Retries, Missing Timeouts, Shared Pools, Blind Caches); (09) Interactive Knowledge Check #2 (clickable poll on Circuit Breaker Half-Open probing with instant technical explanation); (10) Observability Golden Signals Matrix (Latency, Traffic, Errors, Saturation with clean SLO error-budget SVG bar); (11) Production Readiness Cheat-Sheet (compact 8-point printable checklist grid); (12) Closing Q&A, Lab Repo & Takeaway Handout ([CONTACT_EMAIL] + prominent 'Print Takeaway Handout PDF' button). Complete keyboard (Left/Right/Space/Home/End), touch swipe, subtle indigo bottom progress rail + 01/12 counter, G slide overview grid, N instructor facilitation notes + live session clock, F fullscreen, and crisp @media print 1-slide-per-page handout export.

- Audience: Staff engineers, corporate engineering trainers, developer advocates, university lecturers, and technical bootcamps running live interactive workshops.
- Goal: Deliver an immediately usable, classroom-ready 16:9 workshop deck with real interactive knowledge checks, a live breakout timer, architecture simulator, and clean PDF handout printing.
- Tone: Clear, structured, collegial, deeply practical — top-tier engineering workshop manual.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts.
  - Import @fontsource/space-grotesk (500, 600, 700), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx.
  - Author @media print CSS in src/index.css with @page { size: 16in 9in; margin: 0; } printing 1 clean 16:9 handout slide per page with controls hidden.
  - Centralize all 12 slides, quiz options & explanations, reliability simulator physics, breakout prompts, and instructor facilitation notes in src/content.ts.

## Variables
- [BRAND] — Training academy or guild name (default: "SystemsGuild"). Fictional engineering workshop collective
- [COURSE_TITLE] — Workshop title (default: "Resilient APIs & Distributed Reliability"). Technical workshop course title
- [INSTRUCTOR_NAME] — Lead instructor name (default: "Priya Nair · Principal Engineer"). Fictional instructor name and role
- [CONTACT_EMAIL] — Workshop organizer email (default: "workshops@systemsguild.example"). Fictional training contact email
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/workshop-training-course-slide-deck in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

## Design
### Colors
- Blueprint Paper `#F8F9FC` — Primary crisp light 16:9 workshop slide canvas
- Diagram Card White `#FFFFFF` — Architecture diagrams, quiz cards, and breakout prompt boxes
- Blueprint Indigo `#2A45D4` — Signature instructional accent, active progress bar, and selected trade-off pills
- Slate Carbon Ink `#131722` — Primary headlines, body copy, and crisp diagram strokes
- Diagnostic Emerald `#059669` — Correct quiz reveal highlights and healthy SLO gauges
- Breakout Amber `#D97706` — Live exercise countdown badge and traffic-spike warnings

### Typography
- Clear geometric slide headings and module numerals: Space Grotesk (OFL), weights 500/600/700
- Workshop bullets, quiz explanations, and instructor notes: Inter (OFL), weights 400/500/600
- Breakout countdown timer, P99 ms readouts, SLO %, and slide counter (01/12): JetBrains Mono (OFL), weights 400/500/600

### Layout & motion
- Spacing: Crisp centered 16:9 classroom projection stage at 1440x900; clean swipeable slide card on 390x844 mobile.
- Radius: Crisp 6px-8px instructional cards with sharp 1px blueprint rules.
- Motion: Fast 200ms slide transitions, smooth quiz bar reveals, live countdown ticking, honoring prefers-reduced-motion.
- Imagery: Pure code-drawn SVG request-lifecycle architecture diagrams, idempotency sequence charts, live reliability gauges, and printable checklist grids.

## Pages & Sections
### [BRAND] — [COURSE_TITLE] Workshop Deck (`index.html`)
1. **16:9 Classroom Presentation Stage & Instructor Bar** — Navigates all 12 slides cleanly via keyboard (Left/Right/Space/Home/End), touch swipe, indigo bottom progress rail, 01/12 counter, Overview Grid (G), Instructor Notes & Timer (N), Fullscreen (F), and Print PDF Handout button.
   Layout: Centered 16:9 stage at 1440x900; swipeable single-slide deck on 390x844.
   Motion: Crisp 200ms transition.
2. **Interactive Quizzes (04, 09), Trade-Off Lab (06) & Breakout Timer (07)** — Live clickable quiz answers with instant explanation reveal, live Sync/Queue/Circuit-Breaker simulator with traffic spike slider, and real in-slide 5m/10m/15m breakout countdown timer.
   Layout: Clean structured 2-column classroom modules inside the 16:9 frame.
   Motion: Instant reactive feedback.
3. **Slide Grid (G) & Instructor Facilitation Drawer (N)** — 4x3 visual slide navigator (G) and instructor facilitation prompts + live session timer (N), hidden in @media print.
   Layout: Clean light/slate overlays.
   Motion: Fast fade.

## Assets
- image: Drawn in code (SVG/CSS): API lifecycle flow diagram, idempotency sequence diagram, live latency/error reliability gauges, and SLO error-budget chart.
- icon: lucide-react (ISC) for chevron-left, chevron-right, grid, file-text, maximize-2, printer, check-circle, timer, play, pause, rotate-ccw, and sliders.
- font: Self-hosted via @fontsource/space-grotesk, @fontsource/inter, and @fontsource/jetbrains-mono (all OFL-1.1).

## Don'ts
- Do not reference real cloud vendors or tech companies (e.g. AWS, Google Cloud, Cloudflare, Netflix, Stripe, Datadog, Kubernetes, Kafka).
- Do not display specific calendar years anywhere on slides, handouts, or footers.
- Do not render 'Template by VibeFather' or any VibeFather watermark anywhere.
- Do not use bare directory links like href='./' — every internal link must be '#section' or './index.html'.

---
— Prompt by VibeFather · https://vibefather.ai/t/workshop-training-course-slide-deck · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
