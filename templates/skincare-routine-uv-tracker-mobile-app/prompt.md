# Skincare Routine UV Tracker Mobile App

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A luminous, mobile-first skincare routine planner, active-ingredient conflict checker, PAO product shelf tracker, and live UV reapplication companion for the invented botanical skincare brand [BRAND]. On mobile viewports (<= 640px) the app fills the viewport edge to edge with a 4-tab frosted bottom bar and slide-up sheets; on desktop viewports (>= 641px) it presents a refined architectural frosted-glass mobile stage paired with a side scenario control deck.

- Audience: Daily skincare enthusiasts, dermatology-aware shoppers, and wellness app builders looking for an interactive mobile routine and UV companion.
- Goal: Help users layer morning and evening skincare steps safely without active-ingredient clashes, stay on top of Period-After-Opening shelf expiry, track barrier hydration trends, and time SPF reapplications accurately.
- Tone: Calm, apothecary-modern, reassuring, precise, and softly tactile — crisp clinical clarity wrapped in sunlit botanical warmth.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/cormorant-garamond (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure Vite with base: './' and build.sourcemap: false so all assets resolve relatively in static CDN hosting.
  - Import self-hosted @fontsource/cormorant-garamond (500, 600, 700), @fontsource/plus-jakarta-sans (400, 500, 600, 700), and @fontsource/jetbrains-mono (400, 500, 600) directly in src/main.tsx with zero external font links.
  - Keep all editable copy, brand labels, initial routines, shelf products, active compatibility matrix rules, and scenario presets in src/content.ts so changing variables updates the entire app consistently.
  - Persist routine completions, active toggles, shelf items, UV timer state, and skin check-in sessions in localStorage keyed by a sanitized [BRAND] slug, with a one-click reset to defaults.
  - Implement a lightweight Web Audio API synthesizer module (src/lib/sound.ts) that only unlocks after the first user pointer interaction, produces soft botanical droplet ticks and completion chimes, and respects an explicit top-bar mute toggle.
  - Support hash routes (#/, #/conflicts, #/shelf, #/uv) synchronized with the 4 bottom navigation tabs so both direct hash links and in-app tab taps switch views smoothly.

## Variables
- [BRAND] — Brand name (default: "DewLab Skin"). Fictional skincare or botanical companion brand name
- [TAGLINE] — Short subtitle (default: "Calm daily rituals, verified actives & live UV timing"). Concise one-line value statement shown in the desktop stage deck
- [USER_NAME] — Member first name (default: "Clara"). Displayed in the routine greeting header
- [SKIN_PROFILE] — Skin profile badge (default: "Combination · Barrier Focus"). Short skin type and goal summary shown in the app header
- [UV_LOCATION] — Ambient UV zone label (default: "Pacific Coast · Clear Daylight"). Fictional or regional climate label for the UV dial without any calendar dates
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/skincare-routine-uv-tracker-mobile-app in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/skincare-routine-uv-tracker-mobile-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/skincare-routine-uv-tracker-mobile-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
