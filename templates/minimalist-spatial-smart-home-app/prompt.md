# Minimalist Spatial Smart Home App

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build a Swiss industrial minimalist **3D Spatial Smart Home Mobile App Showcase** for '[APP_BRAND]' managing residence '[HOME_NAME]' for resident '[RESIDENT_NAME]' (initial target climate '[TARGET_TEMP]°C'). Palette reflects Braun/Swiss architectural purity (`#ECEAE4` matte stone studio backdrop, `#FAF9F6` ceramic app surface, `#141517` crisp obsidian ink, `#E85D04` international safety orange dial & active heating, `#0EA5E9` cool airflow/daylight Kelvin accent, `#16A34A` live solar surplus green). Architect 22+ modular TypeScript files: (1) **Desktop Phone Showcase + Native Edge-to-Edge Mobile** — on 1440x900 desktop, display the sleek brushed-titanium interactive smartphone (`390x800`) proudly centered on a warm alabaster architectural plinth flanked by two clean companion control panels (`Quick Whole-Home Scenes` + `Live 3D Thermal/Light Telemetry` & `Light/Dark App Skin` toggle); on 390x844 mobile, render the app edge-to-edge natively with zero outer bezel waste; (2) **Live Embedded 3D Architectural Floorplan (Three.js + Canvas2D fallback)** — top half of the `Spaces` tab renders a crisp rotatable isometric 3D apartment model with 5 tappable rooms (`Living Loft`, `Work Studio`, `Bedroom`, `Kitchen`, `Terrace`); tapping a room toggles its real 3D warm point-light illumination & brightness slider, or toggles `Thermal View` coloring rooms by temperature; (3) **4 Complete Working Mobile App Tabs** — `Spaces` (3D floorplan + room light/blind pills), `Climate` (precision **Damped Rotary Thermostat Dial** with pointer drag, live `°C` readout, humidity & air quality AQI, plus **Circadian Kelvin Wheel `2200K–6500K`**), `Energy` (animated live Solar -> Battery -> Home kW flow schematic + hourly consumption bars), and `Scenes` (4 tactile 1-tap whole-home automations: `Morning Crisp`, `Focus Studio`, `Warm Cinema`, `Away Eco` — each simultaneously transforming the 3D floorplan lights, temperature, and Kelvin!); (4) **Tactile Web Audio Micro-Clicks** — authentic Swiss rotary tick detents as you spin the thermostat dial and crisp mechanical relay clicks when toggling room lights!

- Audience: Mobile product designers, smart-home hardware startups, IoT founders, and developers looking for ultra-clean tactile mobile UI craft.
- Goal: Showcase an unmistakable Swiss minimalist mobile app whose embedded 3D floorplan and rotary thermostat feel genuinely touchable and engineered.
- Tone: Swiss architectural precision: matte ceramic clarity, safety-orange rotary precision, tactile mechanical clicks, and zero generic app clutter.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: three (MIT), @types/three (MIT), lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build: { sourcemap: false }. Split three into a dedicated vendor chunk.
  - Bundle @fontsource/space-grotesk (500, 700), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (400, 500) locally in src/main.tsx.
  - Architect 22+ modular files across src/store/ (homeStore.ts 5 rooms with power/brightness/kelvin/temp, 4 whole-home scenes, energy telemetry & Light/Dark app skin), src/spatial/ (Floorplan3D.tsx rotatable Three.js 5-room minimalist apartment with dynamic per-room Kelvin lights, thermal heatmap shader mode & raycast room picking + Canvas2D fallback), src/audio/ (tactileHomeAudio.ts rotary detent ticks & light relay snaps), and src/components/ (PhoneFrameShowcase.tsx, SpacesTab.tsx, ClimateRotaryDial.tsx, KelvinWheel.tsx, EnergyFlowTab.tsx, ScenesTab.tsx, CompanionTelemetryPanels.tsx).
  - Open immediately on the `Spaces` tab showing the glowing rotatable 3D architectural floorplan inside the phone chassis with 3 rooms warmly illuminated, room cards below, and flanking live scene/telemetry panels on desktop.
  - Zero console errors, zero calendar years, zero real smart-home trademarks, and zero <a href='./'> links.

## Variables
- [APP_BRAND] — Smart home app brand (default: "Klang Home"). Invented Swiss minimalist home controller
- [HOME_NAME] — Residence title (default: "Zurich Loft 04"). Apartment name displayed in app header
- [RESIDENT_NAME] — Resident greeting name (default: "Lukas"). Fictional homeowner name
- [TARGET_TEMP] — Initial target temperature (default: "21.0"). Default Celsius setpoint on rotary dial
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/minimalist-spatial-smart-home-app in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/minimalist-spatial-smart-home-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/minimalist-spatial-smart-home-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
