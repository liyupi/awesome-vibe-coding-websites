# Mobile Battery Charging Status Pill

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A standalone, zero-chrome mobile magnetic wireless charging status pill and luminous aura ring HUD component for [BRAND], centered on a pitch-obsidian (#08090C) studio canvas. Features a 60fps fluid-particle orbital charging aura ring with realistic energy flow across 15W / 45W / 100W power tiers, a spring-animated rolling percentage odometer, real-time wattage/voltage/thermal telemetry, interactive tap-to-dock magnetic snap animation with shockwave halo and optional gesture-unlocked Web Audio harmonic hum, and a compact bottom-right Controls & Code pill.

- Audience: Mobile interaction designers, hardware companion engineers, and design-system teams building dark-mode telemetry pills and physics-driven charging overlays.
- Goal: Present one singular, museum-grade standalone dark-obsidian wireless charging status pill and aura ring HUD at generous studio proportions, opening in its active docked 45W Rapid charging state with crisp 60fps fluid energy flow and instant code export.
- Tone: Precision dark SaaS, electric volt-fintech telemetry, machined hardware craft, luminous, and razor-sharp.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: motion (MIT), lucide-react (ISC), @fontsource-variable/space-grotesk (OFL-1.1), @fontsource-variable/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build: { sourcemap: false, target: 'es2020' }.
  - Import @fontsource-variable/space-grotesk and @fontsource-variable/jetbrains-mono directly in src/main.tsx.
  - Centralize all configurable defaults ([BRAND], [DOCK_MODEL], [INITIAL_PERCENT], [DEFAULT_MODE], [THERMAL_UNIT]), the 3 power profiles (15W Eco, 45W Rapid, 100W Turbo with voltage/amperage/thermal curves), aura palettes, and clean copyable TSX/CSS snippets inside src/content.ts.
  - Isolate procedural Web Audio API magnetic snap detent, charging chime, and soft toggleable harmonic induction hum inside src/lib/sound.ts, strictly initialized on the user's first gesture and cleanly ramped down when muted or undocked.
  - Build the 60fps Canvas 2D fluid-particle charging aura ring in src/components/ChargingAuraCanvas.tsx (seeded deterministic particle orbit, shockwave pulse wave on snap-to-dock, progress energy arc, and high-DPI DPR scaling), the rolling digit odometer in src/components/RollingOdometer.tsx, the unified status pill + aura HUD in src/components/ChargingStatusHud.tsx, and the floating bottom-right Controls/Code pill in src/components/StageControls.tsx.

## Variables
- [BRAND] — Invented wireless power brand (default: "FluxDock"). Fictional power hardware brand displayed subtly inside the top charging status pill.
- [DOCK_MODEL] — Coil architecture designation (default: "Coil Halo S2"). Concise invented wireless pad/coil label paired with live wattage status.
- [INITIAL_PERCENT] — Starting battery percentage (default: "78"). Initial integer battery level (5–99) shown in the rolling percentage odometer on load.
- [DEFAULT_MODE] — Starting wattage tier (default: "45W"). Active wireless charging mode on load: 15W, 45W, or 100W.
- [THERMAL_UNIT] — Thermal readout unit (default: "C"). Temperature display unit ('C' for Celsius or 'F' for Fahrenheit) for the coil thermal sensor chip.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/mobile-battery-charging-status-pill in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/components/mobile-battery-charging-status-pill?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/mobile-battery-charging-status-pill · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
