# Mobile Live Sports Score Ticker Pill

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A pure zero-chrome standalone Mobile Live Sports Score Ticker Pill UI component centered on an obsidian studio stage (#090B10) tracking [HOME_TEAM] ([HOME_CODE]) vs [AWAY_TEAM] ([AWAY_CODE]) in [LEAGUE_LABEL] ([PERIOD_LABEL]). The floating island fluidly morphs with spring easing between a sleek compact live-clock score pill and an expanded match breakdown card featuring custom geometric SVG club emblems, rolling tabular monospace score digits, period/quarter telemetry badge, animated possession bar, play-by-play live ticker, and simulated Goal/Point electric volt celebration pulses with gesture-unlocked Web Audio chimes — paired with ONE compact floating Controls and Code pill strictly at fixed bottom-4 right-4.

- Audience: Mobile product engineers, design system architects, and creative frontend developers crafting tactile live-activity pills, spring-morphing surfaces, and high-contrast dark telemetry UI in React and TypeScript.
- Goal: Deliver a museum-grade, immediately interactive live match score floating island with butter-smooth compact-to-expanded spring morphing, rolling score digit transitions, luminous electric volt celebration shockwaves, live ticking match clock, possession analytics, play-by-play commentary feed, and copyable self-contained TSX source code.
- Tone: Precision dark SaaS meets electric volt fintech telemetry: razor-sharp 1px carbon bevels, luminous acid-volt accents, tabular broadcast clarity, and tactile spring physics.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build: { sourcemap: false } so static assets resolve reliably on any subpath without source maps.
  - Import @fontsource/space-grotesk (500, 600, 700) and @fontsource/jetbrains-mono (400, 500, 600, 700) in src/main.tsx and map sans/display and mono font families in tailwind.config.ts.
  - Centralize all default variables ([LEAGUE_LABEL], [HOME_TEAM], [HOME_CODE], [AWAY_TEAM], [AWAY_CODE], [PERIOD_LABEL]), initial score (2 - 1), live match clock start (74:18), possession stats (58% / 42%), shots on target, momentum metrics, realistic fictional play-by-play commentary rows (zero real clubs or dates), and 3 dark volt/fintech accent presets (Electric Volt #C8FF2E, Signal Cyan #38BDF8, Laser Amber #FBBF24) in src/content.ts.
  - Implement a pure Web Audio API tactile sound synthesizer in src/lib/tickerAudio.ts that unlocks strictly on first user gesture, honors a mute toggle, and synthesizes crisp spring-morph clicks, subtle ticker step blips, and an uplifting dual-tone Goal/Point harmonic pulse chime.
  - Implement smooth morphing geometry (width, border-radius, elevation, and staggered inner telemetry opacity/transform) between the Compact Live Score Pill and the Expanded Match Breakdown Card using calibrated CSS spring cubic-bezier transitions (cubic-bezier(0.22, 1, 0.36, 1) / cubic-bezier(0.34, 1.4, 0.64, 1)), with full keyboard accessibility (Enter/Space to morph, Tab focus rings).
  - Respect @media (prefers-reduced-motion: reduce) across the live pulse dot, celebration shockwaves, rolling digit slots, and morphing transitions.

## Variables
- [LEAGUE_LABEL] — Fictional competition header (default: "Apex Cup · Semi-Final"). Short invented tournament and stage label shown in the expanded match header (no real leagues or years).
- [HOME_TEAM] — Home fictional club name (default: "Northvale FC"). Invented home team full name displayed inside the expanded match card.
- [HOME_CODE] — Home team 3-letter code (default: "NVL"). Crisp uppercase 3-letter broadcast abbreviation shown in both compact pill and expanded card.
- [AWAY_TEAM] — Away fictional club name (default: "Solstice SC"). Invented away team full name displayed inside the expanded match card.
- [AWAY_CODE] — Away team 3-letter code (default: "SOL"). Crisp uppercase 3-letter broadcast abbreviation shown in both compact pill and expanded card.
- [PERIOD_LABEL] — Live period or quarter badge (default: "2ND HALF"). Short match phase indicator displayed alongside the ticking tabular clock (no calendar dates).
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/mobile-live-sports-score-ticker-pill in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/components/mobile-live-sports-score-ticker-pill?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/mobile-live-sports-score-ticker-pill · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
