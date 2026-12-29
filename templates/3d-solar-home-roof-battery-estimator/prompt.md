# 3D Solar Home Roof Battery Estimator

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build a high-conversion commercial residential rooftop solar panel and home battery savings configurator for [BRAND], serving homeowners across [REGION]. The centerpiece above the fold is a sunlit, interactive Three.js 3D architectural home model where visitors click roof planes to add or remove sleek matte-black [PANEL_MODEL] solar arrays, scrub a live sun-hour and season simulation that orbits the directional sun light and casts crisp real-time roof shadows, and stack modular [BATTERY_MODEL] wall-mounted storage packs while watching annual bill savings, utility offset percentage, backup autonomy hours, and estimated payback horizon recalculate live.

- Audience: Homeowners evaluating rooftop solar and home battery backup, residential clean-energy installers, and energy-tech founders launching direct-to-home configurators.
- Goal: Turn visitor curiosity into high-intent custom system quote reservations by letting homeowners physically configure arrays, sun exposure, storage packs, and utility rates before requesting a shade assessment.
- Tone: Architectural, industrial-grade, transparent, and calm—like a precision clean-tech engineering instrument rather than hype-heavy sales copy.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: three (MIT), @types/three (MIT), lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure Vite with base: './' and build.sourcemap: false so the static output runs cleanly from any nested path with zero source maps.
  - Import @fontsource/space-grotesk (500, 600, 700), @fontsource/plus-jakarta-sans (400, 500, 600, 700), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx; map them to font-display, font-sans, and font-mono in tailwind.config.js.
  - Centralize all brand strings, regional solar irradiance factors, roof presets, hardware specs, blackout appliance loads, installation steps, and FAQ entries in src/content.ts so swapping variables rewrites the entire experience cleanly.
  - Implement the Three.js house, clickable roof array planes, dynamic sun-arc directional lighting, and modular garage battery packs in dedicated modular components under src/scene/, with full WebGL resource cleanup on unmount and a synchronized interactive isometric SVG fallback if WebGL initialization fails.
  - Use tabular-nums on all live kW, kWh, dollar, percentage, and payback readouts; add overflow-x: clip on html/body and verify zero horizontal overflow at both 1440x900 desktop and 390x844 mobile.

## Variables
- [BRAND] — Clean-energy company name (default: "HelioRidge Energy"). Fictional residential solar and home storage brand name.
- [REGION] — Service region or climate zone (default: "Colorado Front Range"). Geographic service area reflected in utility rate defaults and copy.
- [PANEL_MODEL] — Solar module model name (default: "HR-440 Obsidian"). Fictional matte-black solar panel product designation.
- [BATTERY_MODEL] — Home battery storage model name (default: "VaultCore 14"). Fictional modular residential wall-mounted battery unit name.
- [CONTACT_EMAIL] — Quote desk email address (default: "design@helioridge.example"). Fictional placeholder contact email displayed in the footer and quote drawer.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/3d-solar-home-roof-battery-estimator in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/3d-solar-home-roof-battery-estimator?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/3d-solar-home-roof-battery-estimator · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
