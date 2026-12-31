# Scuba & Freedive Logbook Mini-App

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
[BRAND] is an instrument-grade, dark-cinematic scuba and freediving logbook, depth-profile telemetry studio, and reef species tracker built as a true responsive mobile-first web app. It runs full-bleed across mobile, tablet, and desktop viewports with zero fake phone frames, pairing an interactive multi-axis SVG dive profile scrubber (depth, water temperature, and tank pressure) with SAC/RMV and ballast engineering calculators, an interactive bathymetric reef map, illustrated SVG marine wildlife sighting badges, tactile buddy certification stamps, and local JSON/CSV logbook export backed by localStorage.

- Audience: Recreational scuba divers, apnea freedivers, dive guides, marine naturalists, and product builders looking for a tactile, dark-mode mobile telemetry web application.
- Goal: Provide an immediately usable, pre-populated dive logbook where users scrub real-time depth-temperature-pressure profiles, log new scuba or freedive sessions, calculate safe air consumption and ballast weighting, explore reef sites on a bathymetric chart, collect wildlife sighting badges, stamp buddy endorsements, and export structured logbooks offline.
- Tone: Instrument-grade nautical precision meets serene abyssal calm — crisp tabular telemetry, evocative marine field notes, understated tactile feedback, zero marketing hype, and zero calendar years or dates.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build: { sourcemap: false } so static assets load cleanly from any subpath with zero source maps in dist/.
  - Import @fontsource/space-grotesk (500, 600, 700), @fontsource/plus-jakarta-sans (400, 500, 600, 700), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx and bind them to Tailwind font-display, font-sans, and font-mono utilities.
  - Centralize all seed dive logs (with full time-series telemetry arrays), reef dive sites, illustrated species metadata, buddy roster, default diver profile, gear presets, and UI labels in a single clean src/content.ts module so every value adapts cleanly when variables change.
  - Persist logged dives, buddy endorsement stamps, bookmarked reef sites, cataloged species sightings, unit system (Metric m/C/bar vs Imperial ft/F/psi), and audio mute preference in localStorage under the key `[BRAND_SLUG]-logbook-v1` with safe JSON parsing and a one-click reset to seed defaults.
  - Implement an optional, subtle Web Audio API synthesizer module (src/lib/hydroAudio.ts) that produces soft underwater click detents, scrubber ticks, and stamp thuds strictly after the first user gesture, controlled by a visible Mute/Sound toggle in the navigation header and muted cleanly when toggled off.
  - Use hash routing (#/, #/sites, #/calculators, #/species, #/profile) with graceful fallback to the Logbook home view so deep links and page refreshes never 404 on static hosting.
  - Respect prefers-reduced-motion: reduce across all CSS transitions, SVG caustic ambient drift, scrubber animations, and buddy stamp spring transforms.

## Variables
- [BRAND] — App brand name (default: "Pelagic Log"). Fictional ocean-inspired logbook name shown in the header, crest, and export files.
- [BRAND_SLUG] — Lowercase identifier slug (default: "pelagic-log"). Used for localStorage key and exported JSON/CSV filenames.
- [DIVER_NAME] — Primary diver display name (default: "Nadia Solis"). Fictional diver name displayed on the diver credential card and logbook header.
- [HOME_SEA] — Home diving region (default: "Coral Sea Atolls"). Region name shown on the bathymetric reef explorer map and diver profile.
- [CERT_LEVEL] — Diver specialty title (default: "Deep & Nitrox Specialty"). Generic diving specialty badge label (never use real certification agency trademarks).
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/scuba-freedive-logbook-mini-app in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/scuba-freedive-logbook-mini-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/scuba-freedive-logbook-mini-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
