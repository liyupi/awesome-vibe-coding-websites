# Dynamic Island Live Activity Pill

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A pure zero-chrome standalone interactive Live Activity Morphing Pill UI component centered on a crisp #F6F7F9 light studio canvas, using real spring physics to morph seamlessly across five live states (Compact Idle, Music Player, Live Upload Progress, Delivery Countdown, Voice Call) with procedural Web Audio haptic ticks and collapsible bottom-right Controls and Code drawers.

- Audience: Frontend engineers, interaction designers, and design-system builders looking for a drop-in spring-physics morphing status capsule component.
- Goal: Present one iconic, tactile, immediately interactive morphing capsule centered cleanly on a pure frosted daylight canvas with zero outer page chrome, opening directly in its signature Music Player active state.
- Tone: Ultra-refined frosted daylight tactile studio: crisp #F6F7F9 canvas, deep obsidian #0A0B0E capsule with hairline specular sheen, buoyant spring physics, zero visual clutter.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: react (MIT), react-dom (MIT), motion (MIT), lucide-react (ISC), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build.sourcemap: false in vite.config.ts so static builds resolve relative assets cleanly with zero source maps.
  - Import @fontsource/inter (400, 500, 600, 700) and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx for crisp self-hosted sans and tabular numeric telemetry with zero CDN links.
  - Use motion/react (from the MIT-licensed motion package) for spring-interpolated capsule dimensions, borderRadius, shared layoutId tab indicator, and AnimatePresence blur-scale inner content crossfades.
  - Centralize all default brand label, track catalog, upload filename, merchant delivery details, caller identity, and spring presets in src/content.ts so swapping variables updates both the live component and generated TSX code.
  - Implement procedural Web Audio API haptic tick, spring pop, and completion chime synthesis in src/engine/hapticAudio.ts with zero external audio files, unlocking only after user pointer or keyboard interaction and respecting the mute state.
  - Keep the outer bottom-right Controls and Code trigger wrapper and their collapsible drawers strictly annotated with data-vf-stage-chrome so clean stage captures isolate the centered component automatically.

## Variables
- [BRAND] — Idle status mark (default: "CADENCE"). Short fictional system or studio wordmark shown in the Compact Idle pill.
- [TRACK_TITLE] — Default track title (default: "Glass Meridian"). Fictional song title shown on initial load in the Music Player state.
- [ARTIST_NAME] — Default artist name (default: "Kora Vale"). Fictional musician name paired with the default track.
- [UPLOAD_FILE] — Upload filename (default: "studio-reel-master.mov"). Fictional asset filename shown in the Live Upload Progress state.
- [MERCHANT_NAME] — Delivery merchant (default: "Sora Roasters"). Fictional local merchant shown in the Delivery Countdown state.
- [CALLER_NAME] — Voice caller name (default: "Nadia Chen"). Fictional person name shown in the Voice Call waveform state.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/dynamic-island-live-activity-pill in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

## Design
### Colors
- Studio Alabaster Light `#F6F7F9` — Pure uniform zero-chrome studio canvas backdrop
- Obsidian Matte Pill `#0A0B0E` — Primary morphing capsule body with subtle 1px rgba(255,255,255,0.09) inner specular rim
- Frosted Daylight Glass `#FFFFFF` — Translucent 78% opacity mode switcher dock and corner controls with crisp backdrop blur and 1px rgba(15,23,42,0.08) border
- Ink Primary `#0F172A` — High-contrast icons and labels on frosted light glass surfaces
- Capsule White `#F8FAFC` — Primary typography, play icon, and active labels inside the dark capsule
- Capsule Muted `#94A3B8` — Secondary artist text, transfer speed, and elapsed time readouts inside the capsule
- Pulse Emerald `#34D399` — Stereo EQ highlights, idle ready pulse, completed upload ring, and live voice waveform accent
- Signal Sky `#38BDF8` — Active circular upload progress ring stroke and subtle secondary audio spectrum gradient
- Route Amber `#F59E0B` — Delivery ETA badge and live route progress bar glow
- Hangup Coral `#F43F5E` — Voice call end-call circular button and subtle muted-mic indicator

### Typography
- Primary UI labels, track titles, merchant & caller names: Inter (OFL), weights 400/500/600/700
- Tabular timestamps, upload percentages, transfer rates, ETA countdowns, and TSX code view: JetBrains Mono (OFL), weights 400/500/600

### Layout & motion
- Spacing: Full-viewport flex centering (min-h-dvh w-screen bg-[#F6F7F9] flex items-center justify-center p-4). The morphing capsule and its tight frosted glass mode switcher pill sit stacked vertically with a 20px gap inside one unified centered stage wrapper. Internal capsule padding scales naturally per state: 10px 18px in Idle, 18px 20px in Music, 16px 20px in Upload, 16px 20px in Delivery, and 16px 18px in Voice Call. Corner chrome sits strictly at fixed bottom-4 right-4 (16px inset).
- Radius: Continuous organic pill geometry dynamically interpolated per state: 22px in Compact Idle, 36px in Music Player, 30px in Live Upload, 34px in Delivery Countdown, 32px in Voice Call; 9999px pill radius on the frosted glass mode dock, circular media/call buttons, and corner Controls/Code pills.
- Motion: Primary capsule shell animates width, height, and borderRadius simultaneously with spring physics (default stiffness: 380, damping: 30, mass: 0.9), creating fluid organic expansion and contraction with zero abrupt reflow snaps.
- Motion: Inner state views transition via AnimatePresence mode='popLayout' with 170ms subtle blur-scale crossfade (opacity 0 -> 1, scale 0.96 -> 1, filter blur 6px -> 0px) so typography and icons dissolve cleanly as the pill resizes.
- Motion: Active Music Player state animates 6 stereo EQ bars smoothly via staggered vertical scale oscillations plus gentle continuous rotation on the procedural vinyl emblem; toggling Pause settles EQ bars to calm minimal dots immediately.
- Motion: Upload state drives a live SVG strokeDashoffset circular ring from 64% to 100% with crisp tabular percentage ticks, pulsing emerald checkmark completion pop and soft Web Audio chime at 100%.
- Motion: Delivery state animates a custom SVG courier marker gliding along a glowing route progress track with live ETA countdown ticks and interactive stage advancement.
- Motion: Voice Call state oscillates a 14-bar symmetric SVG vocal waveform driven by layered sine harmonics that smoothly flatten to a quiet horizontal line when Mute Mic is pressed.
- Motion: Frosted 5-state dock uses a shared motion layoutId dark pill highlight gliding between Idle, Music, Upload, Delivery, and Call with tactile 0.97 press detents.
- Motion: Respect prefers-reduced-motion: switch spring transitions to clean 120ms opacity fades and pause continuous decorative bar/waveform oscillations while keeping every interactive state fully usable.
- Imagery: 100% vector SVG and CSS craft — zero external photos, zero device bezels, zero phone notch outlines. Procedural geometric album covers (concentric vinyl rings, glass prisms, and duotone meshes) for 3 tracks, procedural SVG circular progress ring, custom SVG route courier marker, procedural geometric caller monogram badge, and crisp Lucide micro-icons.

## Pages & Sections
### [BRAND] — Dynamic Island Live Activity Pill (`index.html`)
1. **Pure Zero-Chrome Studio Stage & Morphing Live Activity Pill** — A clean, uninterrupted #F6F7F9 light studio viewport with ZERO page header, ZERO top bar, ZERO marketing title, ZERO description text, and ZERO footer. Dead-center in the viewport sits the standalone Live Activity Morphing Pill assembly at generous, realistic reusable UI dimensions (scaling cleanly inside 390px mobile without horizontal overflow). The assembly has two tightly paired elements: (A) The Deep Obsidian Matte Capsule (#0A0B0E with subtle inner top specular highlight and multi-layer ambient shadow on #F6F7F9, plus optional Graphite Frosted or Daylight Glass finish switchable in Controls) which opens directly in its signature active Music Player state (416px x 156px) featuring: procedural SVG geometric cover art for [TRACK_TITLE] by [ARTIST_NAME], 6-bar live emerald/sky stereo EQ spectrum, interactive Play/Pause button, Previous/Next buttons cycling 3 original fictional tracks (Glass Meridian by Kora Vale, Static Harbor by Lumen Drift, Velvet Signal by Sable Mono), and an interactive scrubbable progress bar with tabular JetBrains Mono elapsed/remaining duration (1:24 / 3:42). (B) Directly 20px below the capsule, a sleek Frosted Daylight Glass 5-state mode pill dock (Idle, Music, Upload, Delivery, Call) with shared spring layoutId active highlight and keyboard 1–5 support. Each of the 5 states is genuinely interactive inside the capsule: Idle (184px x 44px compact pill with pulsing emerald dot, [BRAND] mark, Ready status, click to expand back to active card); Music (416px x 156px full interactive mini-player with collapse-to-mini toggle); Upload (384px x 96px circular SVG progress ring ticking smoothly toward 100% for [UPLOAD_FILE] at 42.8 MB/s with Pause/Resume and Replay on completion); Delivery (404px x 124px [MERCHANT_NAME] order progress track with gliding SVG courier marker, live ticking ETA badge 4 min, and interactive Next Stage trigger cycling Preparing -> En Route -> Arriving -> Delivered); Voice Call (392px x 114px procedural geometric avatar for [CALLER_NAME], live elapsed call timer 00:42, 14-bar reactive symmetric SVG voice waveform, interactive Mute Mic button that flattens the wave, and crimson End/Redial button). Every state switch and control press emits a subtle, pleasant Web Audio haptic tick once audio is unlocked by the user's first gesture.
   Layout: Fixed full-viewport centered canvas (min-h-dvh w-screen bg-[#F6F7F9] flex flex-col items-center justify-center px-4 py-8 overflow-hidden). Reserve a fixed-height centered slot (min-h-[168px] flex items-center justify-center) for the morphing capsule so the frosted 5-state switcher pill directly underneath remains rock-steady while the capsule breathes vertically and horizontally.
   Motion: Real spring-physics interpolation (stiffness 380, damping 30) on capsule width, height, and borderRadius paired with smooth blur-dissolve content swaps, live EQ and voice waveform animation, and shared layoutId dock highlight.
2. **Corner Floating Controls & Code Chrome** — Tucked unobtrusively into the outer bottom-right corner strictly wrapped in a container with attribute data-vf-stage-chrome so automated thumbnail/video framing hides it automatically while keeping full live interactivity. Contains two compact frosted-glass pills: Controls and Code. Clicking Controls opens a sleek floating popover (closed by default, also marked data-vf-stage-chrome) with live sliders for Spring Stiffness (260–540) and Spring Damping (20–42), Surface Finish segmented toggle (Obsidian Matte, Frosted Graphite, Daylight Glass), Web Audio Haptics switch (On/Off), Auto-Cycle Showcase toggle (automatically cycles all 5 states every 3.2s when enabled), and Reset Defaults button. Clicking Code opens a clean floating modal/drawer (closed by default, marked data-vf-stage-chrome) showing syntax-highlighted React + Motion + Tailwind TSX code hydrated with the active spring stiffness, damping, and finish values, complete with one-click Copy TSX button and Copied feedback.
   Layout: Corner trigger bar at fixed bottom-4 right-4 z-30 flex items-center gap-1.5 with data-vf-stage-chrome. Popover drawer anchored cleanly above the bottom-right trigger (fixed bottom-16 right-4 w-[316px] max-w-[calc(100vw-2rem)] z-40 rounded-2xl bg-white/88 backdrop-blur-xl border border-slate-900/10 shadow-2xl p-4). Code modal centered or right-anchored with max-w-xl w-[calc(100vw-2rem)] max-h-[76dvh].
   Motion: Crisp 180ms spring-scale entrance from bottom-right origin for Controls popover and Code drawer; zero layout shift on the centered stage.

## Assets
- image: 100% inline procedural SVG artwork: 3 distinct geometric vinyl/prism album covers, animated circular upload progress ring, route progress bar with gliding courier pin, geometric caller monogram badge, and reactive 14-bar voice waveform. Zero bitmap files, zero external URLs.
- icon: lucide-react (ISC) for crisp 16px–20px micro-icons across media controls, upload, delivery, call, mode tabs, and corner triggers.
- font: Self-hosted via npm Fontsource packages: @fontsource/inter (OFL-1.1) and @fontsource/jetbrains-mono (OFL-1.1). Zero CDN font links.

## Don'ts
- No outer page header, navbar, hero headline, subtitle paragraph, feature cards, branding badges, or footer around the component — pure zero-chrome #F6F7F9 studio stage only.
- No fake smartphone bezels, device frames, screen notches, status bars, or commercial hardware silhouettes — render ONLY the pure floating UI capsule and its tight mode switcher.
- No real hardware, OS, streaming, delivery, or software brand names anywhere in titles, copy, tracks, presets, or code.
- No calendar dates, months, or years anywhere in the UI or activity data — only relative durations (1:24, 00:42, 4 min).
- Always place the Controls and Code corner pills and their floating drawers inside elements tagged with data-vf-stage-chrome at fixed bottom-4 right-4, and keep both drawers closed on initial load.
- Do not open in the tiny Compact Idle state on load — open directly in the rich, high-recognition Music Player state so the component immediately shines.
- No external network requests, CDN scripts or fonts, external audio files (.mp3/.wav), analytics, or backend calls.
- No source maps in production build (build.sourcemap: false) and always configure Vite base: './'.
- Never start Web Audio before a user interaction or throw AudioContext errors in headless browsers.
- Ensure crisp zero-overflow responsiveness at both 1440x900 desktop and 390x844 mobile with zero console errors.

---
— Prompt by VibeFather · https://vibefather.ai/t/dynamic-island-live-activity-pill · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
