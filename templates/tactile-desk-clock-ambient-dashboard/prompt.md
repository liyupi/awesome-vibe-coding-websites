# Tactile Desk Clock Ambient Dashboard

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A German-Swiss industrial-design tactile desktop clock and ambient focus dashboard switching cleanly between Mechanical Split-Flap Flip Clock and Sweep-Second Analog Chronograph faces, with 3 anodized chassis themes, Zen Fullscreen mode, Pomodoro focus countdown with pure Web Audio tick & brass bell chime, World City strip, and 3-item Focus Queue persisted in localStorage.

- Audience: Designers, creative coders, writers, and remote professionals who love precision desk objects and calm secondary-screen focus timers.
- Goal: Deliver unmistakable physical hardware craft, smooth kinetic flip/sweep timekeeping, and calm daily-focus utility with zero visual clutter.
- Tone: Restrained industrial instrumentation—crisp silkscreen labels, exact tabular typography, and serene tactile calm.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist`. No backend, no server code, no external APIs.
- Setup:
  - npm install

## Variables
- [BRAND] — Instrument brand name (default: "Chrono 04"). Invented minimalist desk clock object name
- [MODEL_MARK] — Chassis silkscreen mark (default: "CH-04 AMBIENT TIMEPIECE"). Short industrial badge stamped on clock bezel
- [DEFAULT_FACE] — Startup clock face (default: "Mechanical Split-Flap"). Initial active timepiece mode
- [DEFAULT_CITY_GROUP] — World clock cities (default: "San Francisco · London · Zurich · Tokyo"). 4 world zones shown in lower telemetry rail
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/tactile-desk-clock-ambient-dashboard in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

## Design
### Colors
- ivory-chassis `#ECEAE4` — Default warm matte anodized studio housing
- flap-charcoal `#1B1D20` — Split-flap tile cards & high-contrast typography
- flap-numeral `#F6F5F0` — Crisp high-contrast split-flap digit ink
- signal-vermilion `#E54D2E` — Analog sweep second hand, active Pomodoro & indicator dot
- obsidian-theme `#111316` — Optional Matte Obsidian dark desk chassis
- studio-yellow `#E9B949` — Optional Signal Yellow industrial chassis accent

### Typography
- Split-flap digits, analog hour markers & brand wordmark: Space Grotesk (OFL), weights 500/600/700
- World clocks, Pomodoro seconds & silkscreen badges: JetBrains Mono (OFL), weights 400/500/600

### Layout & motion
- Spacing: Centered architectural desk instrument filling 1440x900 desktop cleanly with generous quiet framing and crisp responsive stack on 390x844 mobile.
- Radius: 18px milled outer clock enclosure, 10px split-flap digit tiles with center horizontal hinge seam.
- Motion: Realistic 3D perspective top-to-bottom split-flap card flip transition whenever seconds or minutes advance
- Motion: Continuous smooth 60fps requestAnimationFrame sweep-second hand on the SVG Swiss Analog Chronograph face
- Motion: Clean Zen Fullscreen toggle fading out peripheral controls for pure ambient clock display
- Imagery: Pure industrial hardware rendered with CSS machined bevels, recessed split-flap hinges, precision SVG analog chronograph dial with 60 minute ticks and red paddle second hand. Zero external images or audio files.

## Pages & Sections
### Chrono 04 — Tactile Desk Clock & Ambient Focus Dashboard (`index.html`)
1. **Top Instrument Control Bar** — [BRAND] & [MODEL_MARK] silkscreen header, Face Switcher (`Flip Clock` / `Analog Dial`), 12h/24h toggle, 3 tactile Chassis Finish dots (Warm Ivory / Matte Obsidian / Signal Yellow), Audio Tick/Chime Mute toggle, and Zen Focus Fullscreen button.
   Layout: Minimal 56px top chrome fading quietly out in Zen Mode (hover or Esc restores controls).
2. **Hero Mechanical Timepiece Stage (Split-Flap + Analog Chronograph)** — Monumental centerpiece clock switching smoothly between: (1) Mechanical Split-Flap Face displaying large hinged Hours, Minutes, and optional Seconds tiles with subtle metallic hinge line, weekday/month plaque (e.g. `MON · DEC 07`, NO hardcoded stale year), and live 3D flip animation; (2) Precision Swiss Analog Chronograph SVG dial with crisp baton markers, sweeping vermilion paddle second hand, and subtle sub-dial.
   Layout: Centered dominant desk-object housing occupying primary viewport focus cleanly on desktop and mobile.
3. **Tactile Pomodoro Focus Module & Web Audio Escapement** — Integrated compact hardware timer bay directly beneath or beside the clock offering 3 instant presets (`25m Focus`, `50m Deep Work`, `15m Rest`), Start/Pause/Reset mechanical buttons, circular progress arc, and optional pure Web Audio API synthesized mechanical tick (subtle 2ms filtered noise click) and warm harmonic brass bell chime upon timer completion (audio initializes strictly on user click, with always-visible Mute toggle).
   Layout: Recessed anodized instrument tray with tactile depressed button states.
4. **World City Time Strip & 3-Item Today Focus Queue** — Lower 2-column strip: Left displays 4 live World City Zones ([DEFAULT_CITY_GROUP] computed dynamically via `Intl.DateTimeFormat` with Day/Night sun-moon indicator and city switcher); Right holds a restrained 3-item Today's Focus Queue (add, check off with subtle strikethrough, clear completed, persisted in localStorage) keeping the desk calm and intentional.
   Layout: Balanced 2-column hairline-divided strip below the main clock chassis.

## Assets
- font: Self-host @fontsource/space-grotesk and @fontsource/jetbrains-mono via npm imports in src/main.tsx
- icon: Use lucide-react icons for Play, Pause, RotateCcw, Volume2, VolumeX, Maximize2, Minimize2, Globe, Sun, Moon, Plus, and Check

## Don'ts
- Do not reference trademarked clock or design brands (no Braun, Dieter Rams, Vitra, Mondaine, Rolex, Apple).
- Do not hardcode specific calendar years anywhere on the clock face, plaques, or footer (use live `Intl.DateTimeFormat` weekday/month/day or omit year completely).
- Do not load external .mp3/.wav audio files or autoplay audio on page load—synthesize tick and bell chimes locally via Web Audio API strictly inside user click handlers.
- Do not load external fonts or CDN dependencies.
- Do not let split-flap digits clip or overflow on 390x844 mobile—scale clock tiles gracefully with clamp() / responsive sizing.

---
— Prompt by VibeFather · https://vibefather.ai/t/tactile-desk-clock-ambient-dashboard · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
