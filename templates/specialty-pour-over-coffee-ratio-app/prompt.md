# Specialty Pour Over Coffee Ratio App

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A tactile, zero-bezel mobile-first specialty pour-over coffee PWA ([BRAND], default dose [DEFAULT_DOSE] g at 1:[DEFAULT_RATIO], featured coffee '[FEATURED_ORIGIN]' from [ROAST_STUDIO]). Pairs warm glazed ceramic and roasted-walnut materiality with an interactive dose-to-water ratio dial, live bloom and pulse-pour timer with Web Audio ceramic chimes, generic dripper profiles, a 2D extraction taste compass, and a localStorage tasting logbook.

- Audience: Home specialty coffee brewers, café quality trainers, micro-roaster customers, and fans of tactile mobile-first utility apps.
- Goal: Guide repeatable, balanced pour-over brews cleanly beside the kettle on a phone screen or across a desktop counter display without clutter or fake device bezels.
- Tone: Warm Nordic ceramics & roasted walnut craftsmanship — unbleached stoneware surfaces, rich walnut espresso accents, terracotta bloom motion, botanical sage sweet-spot guidance, and crisp tabular telemetry.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/fraunces (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts so dist/index.html loads relative ./assets/... bundles with zero source maps.
  - Import @fontsource/fraunces (500, 600, 700), @fontsource/plus-jakarta-sans (400, 500, 600, 700), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx and configure font-display, font-sans, and font-mono in tailwind.config.ts.
  - Apply font-variant-numeric: tabular-nums to every countdown clock, gram target, water ratio, temperature, and grind-click metric.
  - Implement true 3-breakpoint zero-bezel responsiveness (NEVER draw a phone bezel, notch, or device frame): below 768px render a sticky porcelain top bar + fixed 4-tab bottom navigation bar (>=44px touch targets) and bottom-sheet drawers; at 768px and above render a Roasted Walnut (#3B2316) adaptive left navigation rail alongside a spacious multi-column split workspace.
  - Create src/lib/audioChime.ts using the Web Audio API to synthesize soft, pleasant ceramic bell chimes on pour stage transitions, subtle wooden detent ticks on ratio adjustments, and a warm harmonic triad on brew finish — initialize AudioContext strictly on first user gesture, use zero external audio files, and wire an always-visible Mute/Unmute toggle in the top header and desktop rail.
  - Centralize all variable-driven copy, 4 generic dripper archetype profiles, initial brew schedules, Extraction Taste Compass prescriptions, and 5 pre-populated fictional tasting journal entries in src/content.ts, and persist custom recipes, active dial parameters, and tasting logs to localStorage.
  - Use semantic <button> elements or href="#" (preventDefault) for all tab switches, modals, and quick actions; never output bare href="./" links.

## Variables
- [BRAND] — Coffee companion app name (default: "KilnPour"). Displayed in the desktop navigation rail, mobile header, and document title
- [DEFAULT_DOSE] — Default coffee dose in grams (default: "16"). Numeric dry coffee weight between 10 and 40
- [DEFAULT_RATIO] — Default water ratio denominator (default: "16"). Numeric denominator between 14 and 18 rendered as 1:16
- [FEATURED_ORIGIN] — Featured fictional single-origin lot (default: "Kirinyaga Washed Peaberry · Lot 12"). Shown on the active brew card and pinned first tasting log entry
- [ROAST_STUDIO] — Fictional micro-roaster name (default: "Alder & Kiln Micro-Roasters"). Shown as the roaster credit on default tasting log entries
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/specialty-pour-over-coffee-ratio-app in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/specialty-pour-over-coffee-ratio-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/specialty-pour-over-coffee-ratio-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
