# Music Rehearsal Room Book Mini-App

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build [BRAND], a mobile-first soundproof band and solo music rehearsal studio booking mini-program located at [STUDIO_LOCATION], supported by house engineer [STUDIO_TECH], starting at [SOLO_RATE] for solo practice booths with signature [SIGNATURE_RENTAL] rack add-ons. At viewports <=640px it renders 100% edge-to-edge as a native mobile mini-program with zero outer bezel; on desktop (>640px) it presents a clean minimalist dark architectural mobile viewport showcase beside a synchronized studio console overview rail. Core workflows include soundproof room tier cards listing fictional drum kits, tube amps, and PA specs with an interactive SVG acoustic diagram, an hourly time-slot matrix, tactile pedalboard and microphone rental add-ons with optional Web Audio switch feedback, and an instant smart-door keypad PIN reveal with a working keypad tester — all persisted to localStorage with zero backend calls and zero calendar dates.

- Audience: Bands and solo musicians booking late-night or weekend rehearsal suites, independent soundproof studio operators automating smart-lock access, and tactile industrial mobile UI designers.
- Goal: Let musicians compare real backline room specs, lock contiguous hourly rehearsal slots, toggle pedalboard and microphone rentals, and unlock an instant 6-digit smart-door keypad PIN in under thirty seconds.
- Tone: Tactile dark industrial audio rack, warm glowing vacuum-tube amber accents, brushed studio hardware precision, effortless late-night legibility.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts so relative static asset paths resolve cleanly without source maps.
  - Import @fontsource/space-grotesk (500, 600, 700), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (500, 600, 700) in src/main.tsx and map them in tailwind.config.ts as display, sans, and mono.
  - Centralize all brand variables ([BRAND], [STUDIO_LOCATION], [STUDIO_TECH], [SOLO_RATE], [SIGNATURE_RENTAL]), 4 soundproof rehearsal room tiers with completely fictional drum kit, tube amp, and PA backline specs, relative Today/Tomorrow/Next Evening hourly slot availability matrix, and 6 studio gear rental add-ons in src/content.ts.
  - Isolate optional tactile sound synthesis in src/lib/rackAudio.ts using the Web Audio API: synthesize soft mechanical rocker-switch clicks on room/gear toggles, crisp DTMF tones on the smart-door keypad tester, and a subtle warm two-tone chime when the test latch opens; strictly initialize AudioContext only inside explicit user clicks and respect the top-bar Mute toggle.
  - Persist selected room tier, relative day tab, selected contiguous hourly slots, toggled gear rental add-on IDs, issued 6-digit smart-door PIN, and audio mute state in localStorage keyed by [BRAND].
  - Synchronize the 4 screens via hash routes (#/rooms, #/slots, #/gear, #/pin), defaulting cleanly to #/rooms when opened with no hash.

## Variables
- [BRAND] — Rehearsal studio mini-app brand (default: "AmpRoom"). Fictional soundproof band and solo rehearsal studio brand shown in header and door pass.
- [STUDIO_LOCATION] — Studio building & corridor tag (default: "Ironworks Lofts · Suite B2"). Short fictional studio warehouse address shown in the top bar and check-in PIN card.
- [STUDIO_TECH] — On-duty studio backline engineer (default: "Tomas Vega, House Tech"). Fictional studio sound tech shown on the desktop overview rail and load-in info strip.
- [SOLO_RATE] — Starting solo booth hourly rate (default: "$22/hr"). Entry hourly price shown on the Solo Shed booth card and studio summary.
- [SIGNATURE_RENTAL] — Featured rental gear add-on (default: "Dual-Drive + Tape Echo Board"). Hero fictional pedalboard rental highlighted at the top of the studio gear add-on rack.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/music-rehearsal-room-book-mini-app in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/music-rehearsal-room-book-mini-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/music-rehearsal-room-book-mini-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
