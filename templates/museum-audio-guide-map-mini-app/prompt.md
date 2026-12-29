# Museum Audio Guide Map Mini-App

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build [BRAND], an interactive mobile-first art museum audio guide, 3-digit exhibit keypad, and architectural gallery floorplan mini-app for the exhibition '[EXHIBITION_TITLE]' spanning four fictional wings ([WING_SUITE]) and eight fictional stops (101–108). On mobile viewports (<= 640px, verified at 390x844), render edge-to-edge as a serene cultural mini-program with zero horizontal overflow, clean mini-app top capsule bar, persistent mini audio dock, and 4-tab bottom navigation ('Map', 'Keypad', 'Guide', 'Route'). On desktop viewports (> 640px, verified at 1440x900), present a warm editorial limestone studio stage pairing a left-side Scenario & Wing Control Console with a centered-right architectural matte-stone framed interactive mobile viewport container (402x812px, strictly zero commercial phone hardware silhouette).

- Audience: Museum visitors, exhibition curators, cultural institutions, and mobile mini-program designers.
- Goal: Create a calm, tactile museum companion where tapping a floorplan pin, punching a 3-digit stop number (101–108) on the keypad, scrubbing an ambient Web Audio narration player with synced transcript lines, or tracking the 45-minute highlight route feels museum-grade and works 100% offline.
- Tone: Serene, scholarly, architectural neo-Chinese warm-paper restraint — unhurried museum placard clarity, refined serif hierarchy, crisp wayfinding pins, zero commercial clutter.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/cormorant-garamond (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts so bundled files load from any static path with zero source maps.
  - Import @fontsource/cormorant-garamond (500, 600, 700), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (400, 500) in src/main.tsx; never load external font CDNs.
  - Configure tailwind.config.js fontFamily tokens: serif ('Cormorant Garamond', Georgia, serif), sans ('Inter', sans-serif), and mono ('JetBrains Mono', monospace) with tabular-nums for stop codes and audio durations.
  - Centralize all museum identity strings, wing metadata, 8 fictional exhibits (101–108) with timed transcript cues, wayfinding coordinates, and curated 45-minute route steps in src/content.ts.
  - Build a zero-dependency Web Audio API ambient gallery narration & acoustic tone engine (distinct calm pentatonic harmonic soundscape + gentle spoken-cadence pulse envelope per stop, plus tactile woodblock keypad clicks) in src/lib/galleryAudio.ts, paired with localStorage visit/bookmark persistence in src/lib/guideStore.ts.

## Variables
- [BRAND] — Museum or pavilion name (default: "Pavilion of Forms"). Fictional museum name displayed in the mini-app header, floorplan legend, and desktop studio console.
- [EXHIBITION_TITLE] — Featured exhibition title (default: "Quiet Vessels & Carved Light"). Current fictional curatorial exhibition subtitle displayed beneath the museum name.
- [ROUTE_LABEL] — Curated route name (default: "45-Minute Curated Highlight Route"). Title of the guided highlight trail tracked across stops 101–108.
- [WING_SUITE] — Four museum gallery wings (default: "East Courtyard · Ceramic & Bronze Hall · Stone & Shadow Rotunda · Paper & Ink Pavilion"). Four fictional architectural wing names separated by middle dots shown on the floorplan and wing filter chips.
- [STAGE_SUBTITLE] — Desktop stage subtitle (default: "Interactive gallery wing floorplan, tactile 3-digit exhibit keypad, and ambient narration guide."). Concise line shown in the desktop showcase panel above the scenario jump buttons.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/museum-audio-guide-map-mini-app in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/museum-audio-guide-map-mini-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/museum-audio-guide-map-mini-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
