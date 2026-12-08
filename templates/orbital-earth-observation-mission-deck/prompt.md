# Orbital Earth Observation Mission Deck

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A 10-slide 16:9 dark aerospace-editorial Earth observation & hyperspectral satellite mission presentation deck anchored by three orbital and cleanroom optics photographs, keyboard/touch/grid navigation, collapsible presenter speaker notes, an interactive SVG Orbital Swath & Revisit Cadence Explorer slide, a Hyperspectral Band Comparator slide, and landscape PDF Print export.

- Audience: Deep-tech venture partners, climate monitoring agencies, maritime & agricultural data buyers, and aerospace mission review boards.
- Goal: Deliver an authoritative, cinematic mission-briefing deck combining authentic aerospace photography with live orbital constellation telemetry.
- Tone: Mission-control precision—spare, deeply technical, luminous against deep space obsidian, and free of sci-fi cliches.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist`. No backend, no server code, no external APIs.
- Setup:
  - npm install

## Variables
- [BRAND] — Aerospace company name (default: "Vespera Orbital"). Invented Earth-observation satellite operator
- [MISSION_NAME] — Mission designation (default: "Heliosphere-04 Hyperspectral Mission"). Flagship satellite constellation mission title
- [CHIEF_ENGINEER] — Mission lead engineer (default: "Dr. Nadia Okafor, Mission Systems Lead"). Invented lead aerospace engineer name and title
- [ORBIT_ALTITUDE] — Target orbital shell (default: "540 km Sun-Synchronous LEO"). Nominal orbital altitude and inclination
- [MISSION_PHASE] — Readiness phase kicker (default: "Flight Unit 04 · Critical Design Review"). Timeless aerospace review milestone (no calendar year)
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/orbital-earth-observation-mission-deck in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/orbital-earth-observation-mission-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/orbital-earth-observation-mission-deck · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
