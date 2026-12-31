# Smart Sleep Soundscape Alarm App

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build [BRAND], a tactile dark-glass responsive mobile web application for procedural sleep soundscape mixing, circular 24-hour sleep-cycle alarm scheduling, gradual dawn sunrise light simulation, dream journaling, and 7-night sleep-stage insights. The viewport itself is the live application across mobile, tablet, and desktop breakpoints—never wrapped in a fake smartphone bezel. All soundscapes and alarm chimes are synthesized 100% locally via the Web Audio API with zero external audio files, and all presets, alarm settings, dream entries, and check-ins persist in localStorage.

- Audience: Light sleepers, remote workers, frequent travelers, and wellness-minded individuals seeking a calm, distraction-free nocturnal audio and dawn-wake companion that works offline in any modern mobile or desktop browser.
- Goal: Deliver an immediately alive, richly pre-populated sleep sanctuary where visitors can mix real procedural ambient audio on first click, drag a precision circular bedtime/wake arc, preview an immersive full-screen sunrise wake gradient, log dreams, and inspect interactive 7-night sleep hypnograms.
- Tone: Serene, tactile, nocturnal, unhurried, and softly luminous—like a finely machined bedside acoustic instrument glowing gently in a dark room.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: react (MIT), react-dom (MIT), lucide-react (ISC), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/instrument-serif (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build.sourcemap: false so the static bundle serves cleanly from any subdirectory without source maps.
  - Import @fontsource/plus-jakarta-sans (400, 500, 600, 700), @fontsource/instrument-serif (400, italic), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx; never link external font CDNs.
  - Centralize all brand variables, soundscape channel definitions, curated presets, 5 fictional dream log seed entries, and 7-night sleep stage datasets inside a single src/content.ts file so swapping variables updates the entire app cleanly.
  - Implement the complete zero-CDN 6-channel procedural audio synthesizer, sleep fade-out scheduler, chime previewer, and optional soft tactile UI click generator in src/audio/soundEngine.ts using native Web Audio API nodes.
  - Persist user-saved presets, active channel volumes, alarm schedule, dawn light preferences, dream log entries, and latest sleep check-in to localStorage inside a dedicated src/storage/sleepStore.ts helper with safe schema fallback.
  - Use hash-based client routing (#/, #/alarm, #/journal, #/insights) synced with window.location.hash so direct navigation and browser back/forward work cleanly on static hosting, defaulting cleanly to the Soundscapes view when no hash is present.
  - Provide custom CSS glass utilities, range slider track styling, subtle ambient aura keyframes, and @media (prefers-reduced-motion: reduce) overrides in src/index.css.

## Variables
- [BRAND] — App name (default: "Lullaby Drift"). Fictional sleep or focus studio name shown in the header, rail, and browser title
- [TAGLINE] — Evening subtitle (default: "Acoustic sanctuary for deeper rest and gentle mornings"). Short serene phrase displayed on the primary soundscape stage
- [USER_NAME] — Sleeper first name (default: "Elena"). First name used in the evening greeting and personal sleep summary
- [DEFAULT_MIX] — Default active preset (default: "Midnight Cabin"). Name of the pre-selected soundscape preset loaded on first visit
- [WAKE_WINDOW] — Dawn transition label (default: "20 min golden dawn"). Short label describing the gradual sunrise wake transition
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/smart-sleep-soundscape-alarm-app in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/smart-sleep-soundscape-alarm-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/smart-sleep-soundscape-alarm-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
