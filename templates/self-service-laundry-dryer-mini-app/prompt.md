# Self-Service Laundry Dryer Mini App

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
An interactive mobile-first smart laundromat washer and dryer booking and cycle-monitoring mini-program for [BRAND] ([STATION_NAME]). Delivers an edge-to-edge native mobile shell on <=640px viewports and a sleek neutral framed interactive mobile showcase with scenario controls on desktop (1440x900). Features an 8-bay live animated SVG spinning-drum map (Free / Running with live remaining minutes / Done), wash temperature and detergent cycle configurator, ticking SVG countdown timer ring with phase tracker, finish-alert toggles, and prepaid wallet state persisted in localStorage.

- Audience: Smart laundromat operators, apartment and campus wash hubs, appliance-IoT teams, and indie builders launching local utility mini-programs.
- Goal: Create a crisp, calm, soapy-white and sky-aqua frosted-daylight mini-app where checking live machine drums, configuring a wash or dry cycle, starting a countdown timer, and toggling finish alerts work effortlessly with zero external assets.
- Tone: Fresh, airy, calm-workspace clarity with playful tactile motion — spotless frosted glass, sunlit water hues, and unmistakable live machine feedback.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/outfit (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build.sourcemap: false in vite.config.ts.
  - Import @fontsource/outfit (500, 600, 700), @fontsource/plus-jakarta-sans (400, 500, 600, 700), and @fontsource/jetbrains-mono (500, 600, 700) locally in src/main.tsx.
  - Centralize brand variables ([BRAND], [BRAND_SLUG], [STATION_NAME], [MEMBER_NAME], [WALLET_CREDIT]), 8 smart bays (5 washers W-01..W-05 and 3 dryers D-01..D-03 with realistic mixed Free/Running/Done states), wash/dry programs, temperature & detergent options, pre-populated active cycle on W-03, and recent dateless load receipts in src/content.ts.
  - Create src/components/DrumArt.tsx containing bespoke code-drawn animated SVG visualizations: the brand bubble-swirl drum emblem, interactive front-loading Washer & Dryer porthole drums with smoothly rotating inner baffles, translucent sloshing soapy water waves and rising bubbles tinted by selected water temperature (Cold Ice Blue, Warm Sky Aqua, Sanitize Amber) or warm swirling dryer airflow, subtle specular glass rim reflections, and a high-precision SVG countdown timer ring.
  - Create src/utils/audio.ts using the Web Audio API to synthesize soft bubbly water-pop taps, crisp cycle-start whoosh clicks, and a gentle crystalline finish-alert bell chime after the first user gesture, controlled by an always-visible Mute/Unmute toggle.
  - Persist bay machine states, active cycle timer & phase, finish-alert switches, dryer holds, prepaid wallet balance, and load receipts in localStorage under [BRAND_SLUG]_laundry_v1 with a one-click Reset Demo action.

## Variables
- [BRAND] — Laundromat name (default: "SpinClean Hub"). Fictional smart self-service laundromat brand displayed in the header and receipts.
- [BRAND_SLUG] — Storage & app slug (default: "spinclean-hub"). Lowercase identifier used for localStorage keys.
- [STATION_NAME] — Branch or bay station (default: "Canal Street Bay 04"). Fictional neighborhood branch or building station label.
- [MEMBER_NAME] — Member name (default: "Hannah Lin"). Fictional member name displayed on the prepaid wash wallet card.
- [WALLET_CREDIT] — Starting wallet balance (default: "$28.50"). Initial prepaid wash balance shown on load and restored on demo reset.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/self-service-laundry-dryer-mini-app in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/self-service-laundry-dryer-mini-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/self-service-laundry-dryer-mini-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
