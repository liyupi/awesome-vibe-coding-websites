# Karaoke Private Room Book Mini-App

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build [BRAND], a mobile-first neon-dark glass private karaoke and hi-fi listening lounge booking mini-app located at [DISTRICT], curated by sound host [SOUND_HOST], starting at [BASE_RATE] per suite hour with signature [SIGNATURE_PLATTER] bar service. At viewports <=640px it renders 100% edge-to-edge as a native mobile mini-program with zero outer bezel; on desktop (>640px) it presents a clean minimalist framed interactive mobile showcase beside a synchronized lounge overview rail. Core workflows include a room-capacity and live acoustic lighting theme selector, a phone song-queue controller with Key/Reverb sliders and a gesture-unlocked Web Audio API synth chord preview, a party snack platter cart, and a live group split-bill checkout pass — all persisted to localStorage with zero external network calls.

- Audience: Groups of friends reserving private singing suites, boutique karaoke and listening-bar operators, and hospitality or music-tech mobile UX teams.
- Goal: Let guests pick a room by group size, tune acoustic lighting moods, control their live song queue with real-time Web Audio key/reverb previews, order party platters, and split the check per guest in seconds.
- Tone: Sleek neon-dark nightlife hospitality, tactile smoked glass, hi-fi acoustic precision, energetic yet effortlessly legible in dim rooms.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts so relative static asset paths resolve cleanly without source maps.
  - Import @fontsource/space-grotesk (500, 600, 700), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (500, 600, 700) in src/main.tsx and map them in tailwind.config.ts as display, sans, and mono.
  - Centralize all brand variables ([BRAND], [DISTRICT], [SOUND_HOST], [BASE_RATE], [SIGNATURE_PLATTER]), 3 room capacity tiers, 4 acoustic lighting themes with hex tokens, 10 completely fictional songs and artists across 4 genres, and 6 lounge snack platters & zero-proof drinks in src/content.ts.
  - Isolate the Web Audio API polyphonic synth chord preview engine inside src/lib/synthAudio.ts: synthesize a warm detuned triangle/sine chord arpeggio routed through a lowpass filter and stereo feedback delay whose pitch transposes accurately by semitone keyShift (-4 to +4) and whose wet feedback tail responds directly to reverbPercent (0 to 100); strictly create/resume AudioContext only on user gesture and support instant Mute/Stop.
  - Persist selected suite, hours, time slot, lighting theme, active song queue, key/reverb/mic console values, snack platter cart quantities, split-bill guest count, and confirmed suite access pass in localStorage keyed by [BRAND].
  - Synchronize the 4 screens via hash routes (#/rooms, #/remote, #/snacks, #/split), defaulting smoothly to #/rooms when opened with no hash.

## Variables
- [BRAND] — Private karaoke lounge brand (default: "EchoBox Lounge"). Fictional modern private karaoke and listening lounge name displayed across headers and suite passes.
- [DISTRICT] — Venue district & floor tag (default: "Neon Arcade · Floor 4"). Short fictional nightlife neighborhood label shown in the top bar and suite pass.
- [SOUND_HOST] — Resident audio curator name (default: "Mina Park, Audio Host"). Fictional resident sound engineer or curator featured on the song remote screen.
- [BASE_RATE] — Starting hourly room rate (default: "$42/hr"). Base hourly price for the Duo Booth shown on room cards and pricing summary.
- [SIGNATURE_PLATTER] — Featured party snack platter (default: "Midnight Izakaya Platter"). Fictional hero share platter name highlighted at the top of the snack cart.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/karaoke-private-room-book-mini-app in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/karaoke-private-room-book-mini-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/karaoke-private-room-book-mini-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
