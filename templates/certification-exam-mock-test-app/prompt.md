# Certification Exam Mock Test App

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A sharp, distraction-free zero-bezel mobile-first Certification Exam Mock Test PWA featuring 20 original 4-domain systems architecture questions, switchable Study vs Timed Exam modes, live countdown timer, Flag-for-Review Question Navigator Grid, Diagnostic Score Report with inline SVG Domain Mastery bars, Missed-Only Drill mode, and localStorage Attempt History.

- Audience: Software engineers, cloud architects, bootcamp learners, and edtech founders building focused exam-readiness mobile apps.
- Goal: Deliver an authentic, calm exam-day test-taking flow paired with actionable domain weakness diagnostics.
- Tone: Crisp Swiss academic precision—high legibility, zero clutter during questions, and clear evidence-backed rationales.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist`. No backend, no server code, no external APIs.
- Setup:
  - npm install

## Variables
- [BRAND] — Exam prep app name (default: "CertPulse"). Invented certification mock exam PWA name
- [EXAM_TRACK] — Certification exam track (default: "Cloud Systems Architect · Track v4"). Invented technical certification track title
- [PASS_THRESHOLD] — Passing score target (default: "72%"). Minimum passing score threshold shown on scorecards
- [TIMED_DURATION] — Timed mock duration (default: "20 min"). Countdown duration for Timed Exam simulation
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/certification-exam-mock-test-app in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

## Design
### Colors
- exam-canvas `#F6F7F9` — Low-fatigue crisp daylight study canvas
- sheet-white `#FFFFFF` — Question cards, answer options & bottom navigation
- slate-ink `#0F172A` — High-contrast question stems & technical explanations
- muted-slate `#64748B` — Domain tags, question counters & timer metadata
- focus-cobalt `#2563EB` — Selected option border, primary CTA & active tab
- pass-emerald `#059669` — Correct answer reveal & Passing Readiness badges
- flag-amber `#D97706` — Flagged-for-review indicator & caution domains
- miss-crimson `#DC2626` — Incorrect choice indicator & weak-domain callouts

### Typography
- App header, score headlines & section titles: Space Grotesk (OFL), weights 600/700
- Question scenarios, answer choices & rationales: Inter (OFL), weights 400/500/600
- Countdown clock (19:42), Q 04/20, score % & domain weights: JetBrains Mono (OFL), weights 400/500/600

### Layout & motion
- Spacing: Zero-bezel mobile-first PWA filling 390x844 edge-to-edge and centered cleanly at max-w-[440px] on 1440x900 desktop (NO fake iPhone border/notch), with comfortable >= 48px option rows and fixed 64px bottom nav.
- Radius: 10px crisp answer cards and navigator grid cells, 14px exam launch & diagnostic cards.
- Motion: Crisp progress bar step & subtle slide transitions between questions
- Motion: Smooth slide-up Question Navigator sheet and animated SVG score readiness ring upon submission
- Imagery: Pure crisp academic UI: animated SVG Exam Readiness Ring, inline SVG 4-Domain Mastery horizontal bar breakdown, and crisp 4x5 Question Navigator Grid. Zero external photos.

## Pages & Sections
### CertPulse — Cloud Systems Architect Mock Exam PWA (`index.html`)
1. **Zero-Bezel App Shell & 4-Tab Bottom Navigation** — Clean top header displaying [BRAND], current mode badge, and live countdown clock during active Timed Exam. Fixed bottom 4-tab bar: `Home`, `Exam`, `Review`, and `Readiness`.
   Layout: Edge-to-edge mobile layout on 390x844 and centered max-w-[440px] shell on desktop (zero fake phone frame).
2. **Home Tab — Track Overview & Launch Mode Picker** — Track Hero Card presenting [EXAM_TRACK], Readiness Score Ring computed from saved attempts, Pass Threshold ([PASS_THRESHOLD]), and 3 instant launch modes: (1) `Timed Exam Simulation` (20 questions, [TIMED_DURATION], score revealed on submit), (2) `Interactive Study Mode` (instant explanation per question + Domain Filter: All / Security & IAM / Networking / Storage / Observability), and (3) `Retry Missed Questions` (dynamically unlocked whenever missed items exist in localStorage).
   Layout: Clean mobile action stack with clear question-count and duration badges.
3. **Active Exam & Study Runner + Slide-Up Question Navigator Grid** — Focused single-question stage displaying Domain pill, Progress bar (`Q 04 / 20`), Flag-for-Review button, realistic multi-sentence architecture scenario stem, 4 tappable A/B/C/D answer option cards (keyboard shortcuts 1-4 supported on desktop!), and Prev / Navigator Grid / Next (or Submit Exam) footer. In Study Mode, selecting an answer immediately reveals emerald/crimson states plus a concise technical Rationale Box explaining why the right option wins and why key distractors fail. The slide-up Navigator Grid shows all 20 questions color-coded by Answered / Flagged / Unseen with tap-to-jump.
   Layout: Zero-distraction reading surface comfortably fitting 390x844 mobile.
4. **Diagnostic Score Report, Review Bank & Readiness History** — Submitting an exam opens a rich Diagnostic Report: Pass/Fail verdict vs [PASS_THRESHOLD], Total Score %, Time Taken, inline SVG 4-Domain Mastery Bars highlighting weakest domain, and 'Review All Answers' filter (`All` / `Incorrect` / `Flagged`) showing full stems, user choice vs correct choice, and rationale. Readiness Tab plots recent Attempt History persisted in localStorage (`Attempt #3 · 2h ago` — zero calendar years) with overall accuracy trend.
   Layout: Crisp mobile diagnostic cards with clear tabular metrics.

## Assets
- font: Self-host @fontsource/space-grotesk, @fontsource/inter, and @fontsource/jetbrains-mono via npm imports in src/main.tsx
- icon: Use lucide-react icons for GraduationCap, Timer, Flag, Grid, CheckCircle2, XCircle, BookOpen, BarChart3, RotateCcw, and ChevronRight

## Don'ts
- Always set base: './' in vite.config.ts so dist/index.html loads relative ./assets/... scripts and stylesheets (never absolute /assets/...).
- Do not draw a fake iPhone bezel, notch, or status bar mockup—build a true zero-bezel mobile-first PWA.
- Do not reference real certification vendors or exam codes (no AWS SAA-C03, Google Cloud PCA, Azure AZ-104, CompTIA, Cisco, Quizlet, Anki).
- Do not display specific calendar years in attempt logs or track titles (use 'Track v4', 'Attempt #3 · 2h ago').
- Do not skimp on question quality—author all 20 unique, non-repeating technical scenarios with accurate 4-option choices and genuine engineering explanations.

---
— Prompt by VibeFather · https://vibefather.ai/t/certification-exam-mock-test-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
