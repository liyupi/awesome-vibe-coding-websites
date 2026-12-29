# Home Plant Balcony Sunlight Mini-App

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build [BRAND], a mobile-first urban balcony herb and indoor botanical light-meter, repotting guide, daily care tracker, and leaf-symptom diagnosis mini-app for [BALCONY_NAME] ([CLIMATE_ZONE], defaulting to [DEFAULT_EXPOSURE] — [CARE_MOTTO]). At viewports <=640px it runs completely edge-to-edge as a native mobile shell; on desktop (>640px) it presents a clean minimalist framed interactive mobile showcase beside a synchronized botanical overview rail. Core workflows include an interactive window-direction sunlight arc simulator (North / East / South / West) with a draggable time-of-day sun slider projecting real-time lux and balcony shelf light zones, daily mist/water/fertilize task pills with completion tracking, a visual botanical shelf gallery with soil-mix repotting guides, and an interactive leaf-symptom pest-diagnosis quick-guide whose recovery actions add straight into daily care — all persisted in localStorage with zero external network calls.

- Audience: Apartment herb growers and indoor houseplant enthusiasts matching plants to real window light, indie plant boutiques, and lifestyle mobile product designers.
- Goal: Help plant keepers instantly understand how sunlight travels across their North/East/South/West balcony, stay on top of misting and fertilizing rhythms, check repotting soil mixes, and diagnose leaf stress in seconds.
- Tone: Sun-warmed, tactile, calm, botanical-herbarium clarity with practical horticultural precision and zero visual clutter.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/fraunces (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts so relative static asset paths resolve reliably without source maps.
  - Import @fontsource/fraunces (500, 600, 700), @fontsource/plus-jakarta-sans (400, 500, 600, 700), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx and map them in tailwind.config.ts as serif, sans, and mono.
  - Centralize all brand variables, directional sunlight physics models (North/East/South/West hourly lux curves, direct-sun hours, and Outer Rail / Mid Sill / Shade Shelf zone ratings), 6 potted botanical shelf profiles (with soil-mix ratios, pot diameter, ideal lux range, watering cadence, and relative repotting readiness cue), seeded daily mist/water/fertilize/rotate tasks, and 6 illustrated leaf-symptom diagnosis cards with 3-step recovery actions in src/content.ts.
  - Persist selected window compass direction, simulated sun hour, daily care task check-offs, added recovery tasks, and custom balcony shelf plants in localStorage keyed by [BRAND].
  - Synchronize the 4 screens via hash routes (#/sunlight, #/care, #/shelf, #/diagnose), defaulting cleanly to #/sunlight when opened without a hash.

## Variables
- [BRAND] — Botanical plant care brand name (default: "SunLeaf Care"). Fictional urban balcony and houseplant care mini-app name shown in header and overview rail.
- [BALCONY_NAME] — User's balcony or window space label (default: "South Balcony · 6 Potted Plants"). Fictional home space caption displayed under the brand mark.
- [CLIMATE_ZONE] — Microclimate badge label (default: "Bright Urban Microclimate"). Short balcony microclimate description shown on the sunlight simulator and overview rail.
- [DEFAULT_EXPOSURE] — Initial compass exposure label (default: "South Window"). Default window orientation loaded on first visit (North, East, South, or West).
- [CARE_MOTTO] — Desktop showcase editorial subheading (default: "Sunlight Arc & Botanical Care Guide"). Concise caption displayed on the desktop overview rail.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/home-plant-balcony-sunlight-mini-app in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/home-plant-balcony-sunlight-mini-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/home-plant-balcony-sunlight-mini-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
