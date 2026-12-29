# Mobile Metronome & Practice Log App

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build [BRAND], a mobile-first musician precision tap-tempo metronome, polyrhythm subdivision trainer, BPM speed-ramp drill console, and daily instrument practice log for [INSTRUMENT] in [SESSION_STUDIO] (defaulting to [DEFAULT_BPM] BPM and a [DAILY_GOAL_MIN] daily goal). At viewports <=640px it runs edge-to-edge as a native dark mobile shell with zero outer chrome; at desktop viewports (>640px) it presents a clean minimalist architectural mobile showcase shell paired with a synchronized industrial telemetry overview rail. Core workflows include a real Web Audio API lookahead accented beat sequencer (3/4, 4/4, 5/8, 7/8) with a glowing SVG beat-pulse ring and tap-tempo pad, a dual-orbit polyrhythm trainer, an auto-incrementing BPM speed-ramp trainer, and an interactive weekly practice streak & session log persisted to localStorage with zero external network requests.

- Audience: Instrumentalists, session guitarists, drummers, music students, and indie developers crafting tactile audio-driven mobile web apps.
- Goal: Give musicians a rock-steady offline Web Audio rhythm engine, customizable odd-meter beat accents, visual polyrhythm geometry, automated tempo-ramp ladders, and motivating daily practice streak tracking in one tactile dark mobile interface.
- Tone: Precise, machined, industrial, studio-grade, and focused like a matte-anodized pocket hardware rhythm unit.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts so relative static asset paths resolve cleanly without source maps.
  - Import @fontsource/space-grotesk (500, 600, 700), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (400, 500, 600, 700) in src/main.tsx and map display, sans, and mono families in tailwind.config.ts.
  - Centralize all brand variables, meter definitions (3/4, 4/4, 5/8, 7/8), polyrhythm ratio presets (3:2, 4:3, 5:4, 7:4), speed-ramp drill presets, pre-populated 7-day weekday practice telemetry (Mon–Sun with zero calendar years or full dates), and initial drill log sessions in src/content.ts.
  - Implement a dedicated lookahead Web Audio API scheduler in src/lib/metronomeEngine.ts using AudioContext.currentTime (25ms tick interval, 100ms lookahead) that activates strictly after a user gesture, supports 3 synthesized click timbres (Machined Click, Studio Woodblock, Analog Cowbell), distinct accented beat-1 tone, subdivision ghost tick, secondary polyrhythm tone, and a visible mute toggle.
  - Persist BPM, active time signature, custom beat accent arrays, selected timbre, speed-ramp configuration, mute toggle, and logged practice sessions in localStorage keyed by [BRAND].
  - Synchronize the 4 screens via hash routes (#/pulse, #/poly, #/ramp, #/log), defaulting cleanly to #/pulse when opened with no hash.

## Variables
- [BRAND] — Metronome app brand name (default: "PulseBeat Lab"). Fictional hardware-inspired music studio app name displayed in the top bar and desktop overview rail.
- [INSTRUMENT] — Primary practice instrument focus (default: "Acoustic & Electric Guitar"). Instrument label used for drill presets and practice log subtitles.
- [DEFAULT_BPM] — Initial metronome tempo in BPM (default: "108"). Starting numeric BPM (between 40 and 240) loaded on first launch.
- [DAILY_GOAL_MIN] — Daily practice target duration (default: "45 min"). Daily practice benchmark displayed on the weekly streak chart.
- [SESSION_STUDIO] — Practice room or session label (default: "Studio Booth B"). Short fictional room or rehearsal rig subtitle shown in the app header.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/mobile-metronome-practice-log-app in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

## Design
### Colors
- Anodized Obsidian Chassis `#0B0D11` — Primary industrial dark canvas for the mobile shell and desktop studio backdrop
- Machined Graphite Panel `#141820` — Elevated hardware module cards, sequencer pads, and bottom tab bar surface
- Knurled Steel Bevel `#252D3D` — Precision 1px hardware seams, dial tick hairlines, recessed button rims, and architectural showcase frame
- Matte Chalk Ink `#F3F5F8` — High-contrast tabular BPM numerals, primary headings, and active control icons
- Brushed Titanium Muted `#8B95A8` — Secondary labels, tempo markings, bar counters, and inactive tab icons
- Signal Amber Pulse `#FF9F1C` — Primary luminous accent for the glowing beat-pulse ring, accented beat LEDs, active CTA switches, and speed-ramp curve
- Oscilloscope Cyan `#22D3EE` — Secondary instrument accent for polyrhythm counter-layer orbit, subdivision LEDs, and completed practice streak bars
- Downbeat Crimson Flash `#F43F5E` — Peak downbeat-1 flash indicator, active recording/stop accent, and high-accent beat pads

### Typography
- App headings, drill titles, and section labels: Space Grotesk (OFL), weights 500/600/700
- Body copy, helper captions, and filter pills: Inter (OFL), weights 400/500/600
- Large BPM readout, time signatures, step counters, ramp telemetry, and chart numbers: JetBrains Mono (OFL), weights 400/500/600/700

### Layout & motion
- Spacing: Tight, disciplined 4px industrial grid inside the 390px mobile viewport: 16px screen horizontal gutters, 12px module gaps, 14px internal card padding, machined 2px recessed bottom shadows on pressable keys, and >=44px touch targets on every BPM button, beat pad, tap-tempo pad, and bottom tab. On desktop (>640px), balanced 40px viewport padding separating a 410px dark telemetry rail and a 390px minimalist architectural mobile shell by 52px.
- Radius: 20px on hardware module cards, 12px on sequencer step pads and meter pills, 9999px on transport buttons and subdivision chips, 16px on practice chart bars and quick-log drawers, and 36px clean outer radius on the desktop mobile showcase shell.
- Motion: Every beat click triggers a crisp 160ms radial glow expansion on the SVG beat-pulse ring (Crimson/Amber peak on Beat 1, Amber on regular beats, Cyan micro-blip on subdivisions).
- Motion: Pressing machined sequencer pads, Tap Tempo, or BPM steppers delivers a tactile 1.5px translateY detent with recessed shadow compression in 110ms.
- Motion: On the Polyrhythm tab, dual concentric SVG phase playheads sweep smoothly at 60fps in sync with the Web Audio engine, flashing geometric polygon vertices on every primary and secondary hit.
- Motion: Switching tabs cross-fades panels cleanly in 180ms cubic-bezier(0.22, 1, 0.36, 1) with zero layout shift.
- Motion: All visual pulse animations and continuous sweeps honor prefers-reduced-motion: reduce with clean instant state highlighting.
- Imagery: 100% pure code-drawn industrial vector instruments and Lucide iconography with zero external image requests. Includes a bespoke circular machined SVG beat-pulse dial with 60 precision radial ticks, a dual-orbit SVG polyrhythm geometry wheel connecting hit nodes into amber/cyan polygons, an SVG step-ladder BPM speed-ramp progression chart, and a crisp 7-day SVG practice minutes bar chart with target dashed line.

## Pages & Sections
### [BRAND] — Mobile Metronome, Polyrhythm & Practice Log (`index.html`)
1. **Responsive Mobile Shell & Desktop Hardware Showcase** — At viewports <=640px (390x844 mobile), render the entire metronome & practice app completely edge-to-edge filling 100vw x 100dvh with zero outer wrapper, zero bezel, and zero horizontal overflow. At viewports >640px (1440x900 desktop), render a matte anodized obsidian workbench backdrop (#080A0E with subtle precision 24px technical dot-grid and restrained amber/cyan ambient glow) presenting two aligned columns: on the left, an industrial overview rail displaying [BRAND]'s geometric pulse-ring SVG emblem, [INSTRUMENT], [SESSION_STUDIO], four synchronized view-jump pills (Metronome, Polyrhythm, Speed Ramp, Practice Log), three live telemetry readout tiles (Live Tempo BPM & Meter, Active Audio Engine State, Current Streak & Weekly Minutes), an audio mute switch, a Reset Demo button, and a single-line subtle [CREDIT] attribution; on the right, a minimalist architectural mobile viewport shell (390px wide, max-height 820px, crisp 1px #252D3D machined border, soft dark elevation shadow, strictly NO commercial smartphone notch, Dynamic Island, or hardware brand logo) housing the live interactive app.
   Layout: Mobile <=640px: full-viewport flex column with 56px sticky top instrument bar, scrollable main workspace, and fixed 66px 4-tab bottom hardware navigation bar. Desktop >640px: centered max-w-[980px] min-h-screen flex items-center justify-center gap-12 px-8 py-6 comfortably inside 1440x900.
   Motion: Desktop telemetry tiles and view-jump pills reflect live BPM, running state, and active tab in real time.
2. **Instrument Status Top Bar** — Compact 56px sticky matte-graphite bar featuring [BRAND]'s minimal radial-pulse SVG mark, subtitle '[SESSION_STUDIO] · [INSTRUMENT]', an active live beat LED dot (pulsing amber when running, idle slate when stopped), a timbre cycle chip ('Click' / 'Wood' / 'Bell'), and a tactile Audio Mute toggle button.
   Layout: Sticky header (bg-[#0B0D11]/92 backdrop-blur-md border-b border-[#252D3D]) with 16px horizontal padding and >=44px icon tap target.
   Motion: Status LED flashes sharply on each scheduled beat.
3. **Precision Tap-Tempo Metronome & Accented Sequencer (#/pulse)** — Default landing view centered around a glowing circular SVG Beat-Pulse Ring (210px diameter, 60 machined tick marks, luminous amber progress arc, crimson Beat-1 flash halo) framing a bold 52px tabular JetBrains Mono BPM readout (default [DEFAULT_BPM]), classical tempo label ('Moderato' / 'Allegro' / 'Presto'), and active beat indicator ('Beat 1 / 4'). Directly below sit fine/coarse tactile controls (`-5`, `-1`, interactive horizontal BPM slider from 40–240, `+1`, `+5`) and a machined two-button transport row: large Signal Amber 'Start Pulse' / Crimson 'Stop' toggle alongside a tactile 'Tap Tempo' key that computes rolling average BPM across taps and shows tap count feedback. Beneath transport lies the interactive Time Signature & Beat Accent Sequencer module: instant meter selector pills (`3/4`, `4/4`, `5/8`, `7/8`), clickable machined beat pads (1 through N) where tapping each pad cycles Accent (Crimson/Amber tall bar) -> Normal (Cyan mid bar) -> Mute (Dark dim), plus a Subdivision selector strip (`1/4`, `1/8`, `Triplet`, `1/16`) that immediately updates the live Web Audio scheduler.
   Layout: Single-column stacked hardware modules inside the 390px shell with 12px vertical rhythm, zero horizontal overflow, and crisp tactile 2px recessed bottom shadows on keys.
   Motion: Beat-pulse ring radiates a soft amber/crimson concentric wave on every hit and highlights the active sequencer step pad in lockstep.
4. **Dual-Orbit Polyrhythm Subdivision Trainer (#/poly)** — Dedicated polyrhythm visualizer and trainer featuring a 220px interactive dual-orbit SVG Polyrhythm Wheel: outer ring plots Primary beats (Signal Amber polygon & hit nodes) while inner ring plots Counter-Rhythm beats (Oscilloscope Cyan polygon & hit nodes), with a live sweeping radial phase needle synchronized to the Web Audio engine. Below the wheel are instant ratio preset pills (`3:2 Cross`, `4:3 Jazz`, `5:4 Prog`, `7:4 Odd`), dual tactile steppers to customize Primary (2–9) and Counter (2–7) divisions independently, individual mute switches for Primary Voice and Counter Voice, a shared Play/Stop trigger, and a compact horizontal step-collision grid highlighting shared Beat-1 alignment.
   Layout: Centered dark machined wheel module above a clean 2-column Primary/Counter voice control deck and horizontal preset strip.
   Motion: Radial phase needle sweeps smoothly per cycle while vertex nodes illuminate cleanly on every rhythmic strike.
5. **Automated BPM Speed-Ramp Drill Trainer (#/ramp)** — Progressive technique builder engineered for [INSTRUMENT] speed ladders. Opens with a live SVG Speed-Ramp Staircase Curve showing Start BPM (e.g. 88), Current Plateau, and Target BPM (e.g. 128), paired with a live readout ('Bar 1 / 4 · Next jump +4 BPM'). Below sits a 3-preset drill selector ('Alternate Picking Ladder · 88->128', 'Syncopated Groove Tightener · 76->112', 'Odd-Meter 5/8 Endurance · 96->136'), compact tactile steppers for Start BPM, Target BPM, Step Size (+2 / +4 / +6 / +8 BPM), and Bars per Step (2 / 4 / 8 bars), a dedicated 'Start Ramp Drill' / 'Stop' button that automatically steps the live Web Audio metronome up on bar boundaries until Target BPM is reached (playing a subtle completion flourish), and a one-tap 'Log Drill to Streak' CTA that saves the completed run into localStorage.
   Layout: Top oscilloscope-style ramp staircase card, followed by preset pills, 2x2 parameter stepper grid, and full-width amber action bar.
   Motion: Active staircase plateau pulses gently in amber and steps right smoothly whenever the bar counter completes a plateau.
6. **Daily Practice Streak & Session Log Chart (#/log)** — Motivating offline practice tracker pre-populated with realistic musician history (strictly zero calendar years or full dates!). Top KPI row presents 3 machined telemetry tiles: '12 Days' (Active Streak), '275 min' (Weekly Total), and '132 BPM' (Peak Drill Speed). Below sits a 7-day SVG Practice Bar Chart labeled cleanly 'Mon', 'Tue', 'Wed', 'Thu', 'Fri', 'Sat', 'Sun' with Oscilloscope Cyan bars (highlighting goal-met days in luminous cyan and partial days in amber) crossed by a dashed '[DAILY_GOAL_MIN] goal' reference rule. Below the chart sits a collapsible '+ Log Practice' drawer (drill title, duration minutes, peak BPM, meter 3/4–7/8) and a list of 4 pre-loaded recent sessions (e.g. 'Alternate Picking Ladder · 35m · 124 BPM · 4/4 · Today', 'Polyrhythm 4:3 Comping · 25m · 98 BPM · 4/4 · Yesterday', 'Odd-Meter 7/8 Riff Loop · 40m · 116 BPM · 7/8 · 2 days ago', 'Triplet Groove Calibration · 30m · 104 BPM · 3/4 · 3 days ago'), each with a one-tap 'Load BPM' shortcut that configures the Metronome tab and jumps right to #/pulse. Include a subtle single-line [CREDIT] link at the bottom of the Log scroll view (and on the desktop rail).
   Layout: 3-column KPI strip, compact SVG bar chart card (160px tall), quick-log trigger button, and stacked session log rows with monospace BPM/meter pills.
   Motion: Logging a new session animates the Today bar smoothly upward and flashes a brief cyan 'Session Saved' badge.
7. **Tactile 4-Tab Hardware Bottom Bar** — Fixed 66px matte-graphite bottom navigation bar inside the mobile shell with four equal >=44px destinations: 'Pulse' (metronome/activity icon), 'Poly' (hexagon/orbit icon), 'Ramp' (trending-up icon), and 'Log' (bar-chart icon). Active tab illuminates with a crisp Signal Amber top indicator bar and bright chalk label.
   Layout: Fixed bottom bar (bg-[#141820]/95 backdrop-blur-md border-t border-[#252D3D]) spanning 100% of the mobile shell width with 0px horizontal overflow.
   Motion: Active indicator bar glides cleanly across tabs in 180ms with subtle press detent.

## Assets
- icon: Use lucide-react (ISC license) for crisp 1.75px stroke audio, play, square, activity, hexagon, trending-up, bar-chart, volume, plus, minus, rotate-ccw, and check icons.
- image: Draw the [BRAND] radial pulse emblem, 60-tick glowing SVG beat-pulse ring, dual-orbit SVG polyrhythm wheel, SVG BPM speed-ramp staircase curve, and 7-day SVG practice minutes bar chart purely in React/SVG code with zero external image fetches.
- font: Self-host Space Grotesk, Inter, and JetBrains Mono via @fontsource npm packages bundled directly into dist/.

## Don'ts
- Do NOT include any real musical instrument brand names, DAW names, commercial metronome app trademarks, or recognizable patented hardware synthesizer silhouettes; keep [BRAND] and every drill preset 100% fictional.
- Do NOT make any external network requests, external audio file downloads (.mp3/.wav), CDN font loads, remote image URLs, or backend API calls; synthesize all metronome and polyrhythm clicks locally via Web Audio API and persist state in localStorage.
- Do NOT draw a commercial smartphone bezel, notch, Dynamic Island, or hardware brand mark on the desktop showcase container; use a clean minimalist architectural viewport shell on desktop (>640px) and render 100% edge-to-edge with zero outer frame at <=640px.
- Do NOT display any calendar years (no 2024/2025/2026/2027), full calendar dates, or copyright years anywhere in the app or practice log (use only Mon–Sun and relative labels like 'Today', 'Yesterday', '2 days ago', '12-day streak').
- Do NOT auto-play Web Audio on page load before a user gesture; always wait for user interaction and keep a visible mute/unmute button in the header.
- Do NOT emit source maps in dist/ or cause horizontal page overflow at 390x844 mobile or 1440x900 desktop.
- Do NOT mention VibeFather anywhere inside the app other than the optional [CREDIT] attribution.

---
— Prompt by VibeFather · https://vibefather.ai/t/mobile-metronome-practice-log-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
