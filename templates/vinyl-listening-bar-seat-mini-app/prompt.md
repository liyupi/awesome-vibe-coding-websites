# Vinyl Listening Bar Seat Mini-App

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A Tokyo-inspired Japanese hi-fi audiophile vinyl listening bar seat reservation, interactive acoustic sweet-spot map, and live turntable request queue mini-app for [BRAND] in [DISTRICT]. Delivers a true three-breakpoint responsive shell (mobile bottom tab bar and slide-up sheets under 768px; tablet/desktop left navigation rail and persistent live session rail at 768px and above — never wrapped in a fake smartphone bezel). Features a live animated spinning vinyl 'Now Playing' turntable deck with procedural Web Audio warm lo-fi jazz/ambient preview synthesis, an interactive horn-speaker stereo triangle seating map, a crate-digging LP catalog with procedural geometric sleeve art and request tokens, a Japanese highball & small-plates menu on warm washi-paper cards, and a printable QR door pass persisted in localStorage.

- Audience: Audiophiles and vinyl collectors booking sweet-spot seats at listening bars, couples seeking intimate late-night Tokyo-style kissaten experiences, and hospitality founders or developers building music-venue booking web apps.
- Goal: Let listeners inspect real-time horn-speaker acoustic zones to reserve their ideal seat, preview warm lo-fi vinyl records via Web Audio, spend request tokens to queue LPs on the turntable, add craft highballs, and receive a tactile warm-paper QR door pass.
- Tone: Quiet, reverent, tactile Japanese kissaten craft — warm analog clarity, unhurried liner-note typography, crisp acoustic specs without pretension or loud club hype.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/newsreader (OFL-1.1), @fontsource/dm-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build.sourcemap: false so all static assets resolve cleanly on any subpath.
  - Import @fontsource/newsreader (500, 600, 700), @fontsource/dm-sans (400, 500, 600, 700), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx.
  - Configure Tailwind theme colors and font families (serif: Newsreader, sans: DM Sans, mono: JetBrains Mono) in tailwind.config.ts, uniting Sumi Ink dark surfaces with Warm Washi Paper sleeve/ticket surfaces.
  - Centralize all brand variables, 14 acoustic room seats (coordinates, zone, stereo angle, imaging score, dB level, cover charge), 10 original fictional LPs (artist, title, catalog code, RPM, pressing spec, chord voicing seed, procedural geometric sleeve config), 10 highball/tea/plate items, relative listening sessions, and initial seeded queue/booking data in a single src/content.ts file.
  - Implement browser persistence in src/lib/storage.ts using versioned localStorage keys (kissa_analog_state_v1) storing active seat reservation, session window, guest name, remaining LP request tokens, selector request queue, highball bar order items, and vinyl crackle preference with safe JSON hydration so first load immediately displays a complete, lively listening room.
  - Implement a procedural Web Audio API warm lo-fi jazz/ambient vinyl synthesizer in src/lib/vinylAudio.ts (zero external audio files): generates soft Rhodes-style warm electric-piano 7th/9th chord progressions through a gentle low-pass filter and subtle delay, warm upright bass pulses, soft brushed-air percussion, optional faint vinyl crackle noise, and real-time AnalyserNode levels to drive the animated dual VU meters. Strictly starts/resumes only after a user click gesture.
  - Use hash-based client routing (#/room, #/crates, #/bar, #/pass) defaulting cleanly to #/room so index.html works identically when opened directly or refreshed on any view.
  - Include clean @media print CSS styling for the Warm Washi Paper QR Door Pass so clicking 'Print / Save Door Pass' outputs a crisp standalone entry ticket.

## Variables
- [BRAND] — Vinyl listening bar name (default: "Kissa Analog"). Fictional Tokyo-style kissaten name shown in the navigation crest, turntable plinth plaque, and QR door pass.
- [DISTRICT] — Neighborhood & city (default: "Shimokitazawa, Tokyo"). Shown in the location pill, venue acoustic header, and door pass ticket.
- [TAGLINE] — Listening room tagline (default: "Custom cedar horn acoustics, sweet-spot seating & deep-cut vinyl requests"). One-line positioning statement displayed in the Listening Room header.
- [ADDRESS] — Listening bar street address (default: "2-14-8 Kitazawa Alley, B1F"). Fictional street address shown at the foot of the desktop navigation rail and on the QR door pass.
- [LISTENING_HOURS] — Relative evening session hours (default: "Tonight · 6:00 PM – 1:00 AM"). Relative service hours without calendar dates or years, displayed in the shell header and door pass.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/vinyl-listening-bar-seat-mini-app in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/vinyl-listening-bar-seat-mini-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/vinyl-listening-bar-seat-mini-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
