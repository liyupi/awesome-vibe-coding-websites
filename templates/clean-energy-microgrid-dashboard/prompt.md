# Clean Energy Microgrid Dashboard

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
An industrial clean-energy SCADA monitoring and simulation console called [BRAND] overseeing [SITE_NAME] ([SOLAR_CAPACITY] + [BESS_CAPACITY]). Anchored by an animated live SVG power-flow topology where operators switch scenarios (Solar Peak, Tariff Arbitrage, Storm Island Mode), trip/restore sub-feeder circuit breakers, adjust solar irradiance & load sliders, and watch battery state-of-charge, net grid export, and real-time $/hr savings respond instantaneously.

- Audience: Energy operations engineers, sustainability facility managers, and cleantech SaaS product teams.
- Goal: Deliver real-time situational clarity across distributed generation, storage, and critical loads with authentic SCADA interactivity.
- Tone: Control-room precision — high-contrast dark obsidian instruments, crisp monospace kW/MWh telemetry, unmistakable color semantics.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build.sourcemap: false in vite.config.ts so dist/index.html always emits relative ./assets/... paths
  - Import @fontsource/space-grotesk (500, 600, 700), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx
  - Centralize realistic microgrid site parameters, 3 operating scenario presets, 6 sub-feeder breaker loads, 24-hour generation/load profiles, and cell rack health telemetry in src/content.ts keyed off [BRAND], [SITE_NAME], [SOLAR_CAPACITY], [BESS_CAPACITY], and [TARIFF_RATE], persisting breaker states and active mode in localStorage

## Variables
- [BRAND] — SCADA platform name (default: "HelioGrid"). Invented microgrid operations brand
- [SITE_NAME] — Monitored campus site (default: "Solstice Research Campus"). Displayed in control room header
- [SOLAR_CAPACITY] — Installed solar rating (default: "1.8 MWp Solar PV"). Displayed on PV topology node
- [BESS_CAPACITY] — Installed battery rating (default: "4.5 MWh LFP Storage"). Displayed on BESS topology node
- [TARIFF_RATE] — Utility peak tariff badge (default: "$0.29 / kWh Peak"). Used in arbitrage savings HUD
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/clean-energy-microgrid-dashboard in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/clean-energy-microgrid-dashboard?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/clean-energy-microgrid-dashboard · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
