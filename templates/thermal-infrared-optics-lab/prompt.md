# Thermal Infrared Optics Lab

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A cutting-edge infrared thermal-imaging optics and materials laboratory showcase for [BRAND] in [LAB_LOCATION]. Anchored on a deep ultraviolet obsidian ground (#07061A) with an authentic false-color thermal ramp (#2E1065 to #C026D3 to #F97316 to #FEF08A), elevated deep-lab panels (#110E2E), and crisp spectral ice text (#F4F3FF), the site centers on a real-time interactive HTML5 Canvas thermal heat-map surface with a calibrated Kelvin scale sidebar where pointer movement and clicks radiate smooth diffusing thermal plumes across architectural silhouettes, switchable Ironbow/Inferno/Arctic palettes persisted in localStorage, a live Material Emissivity & Planck Blackbody Calibration Bench, four infrared optics module blueprints, a Thermal design grammar specimen, and a subtle gesture-gated Web Audio sonar-beep toggle.

- Audience: Infrared imaging labs, photonics engineers, materials science teams, hardware startups, and frontend developers exploring authentic scientific thermal-vision interfaces.
- Goal: Deliver an unmistakably authentic scientific thermography aesthetic—real-time heat diffusion, calibrated Kelvin instrumentation, false-color palette accuracy, and razor-sharp dark telemetry—built 100% in code with zero external assets.
- Tone: Scientific, instrument-grade, luminous, and precise—grounded in Kelvin temperature calibration, LWIR micron bands, emissivity coefficients, and thermal optics engineering with strictly zero calendar years or dates.

## Stack
- Framework: Vite 6 + React 19 + TypeScript
- Styling: Tailwind CSS v4
- Libraries: @tailwindcss/vite (MIT), lucide-react (ISC), @fontsource/chakra-petch (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './', build: { sourcemap: false }, and @tailwindcss/vite alongside @vitejs/plugin-react.
  - Import @fontsource/chakra-petch (500, 600, 700), @fontsource/inter (400, 500, 600, 700), and @fontsource/jetbrains-mono (400, 500, 600) directly in src/main.tsx so every font bundles locally into dist/ with zero external CDN requests.
  - Define deep ultraviolet obsidian backgrounds (#07061A), calibrated optical reticle hairlines, subtle thermal-gradient border accents, and false-color ramp CSS variables synchronized to the active thermal palette (Ironbow, Inferno, Arctic) in src/index.css.
  - Implement src/components/ThermalCanvasChamber.tsx using a fast 2D scalar thermal-diffusion simulation grid rendered via ImageData on an HTML5 Canvas at smooth frame rates: pre-seed warm architectural silhouettes (Architectural Vault, Solar Micro-Grid, or Ceramic Kiln Core) immediately on mount so frame 1 is visually dramatic; pointer movement smoothly injects diffusing heat plumes, clicks emit concentrated thermal bursts, a live crosshair reports calibrated Kelvin and Celsius spot temperature, and a side-mounted Kelvin scale bar reflects the exact active false-color lookup table (Ironbow, Inferno, Arctic). Respect prefers-reduced-motion by rendering a crisp static calibrated thermogram with interactive click-to-sample spot temperature.
  - Implement src/lib/sonarAudio.ts using the Web Audio API to synthesize subtle high-precision optical sonar pings and soft telemetry lock beeps (short sine/triangle pulses around 1320 Hz and 880 Hz with crisp exponential decay), initialized strictly after a user gesture and controlled by a visible top-bar Sonar Audio On/Off switch.
  - Centralize lab metadata, 3 scientific false-color LUT definitions (Ironbow, Inferno, Arctic), 3 architectural thermal target silhouettes, 6 material emissivity profiles, 4 infrared optics module blueprints, and Thermal design grammar notes in src/content.ts, persisting active palette and material settings in localStorage.

## Variables
- [BRAND] — Fictional infrared optics and thermography lab name (default: "PyroLens Spectral Optics"). Fictional photonics or thermal-imaging research laboratory name.
- [TAGLINE] — Hero scientific thermography statement (default: "Calibrated long-wave infrared imaging, sub-20mK microbolometer optics, and real-time thermal plume telemetry."). Crisp one-sentence engineering statement displayed under the display headline.
- [LAB_LOCATION] — Fictional photonics lab campus location (default: "Optics Pavilion B · Eindhoven"). Invented laboratory building and city.
- [PRIMARY_CTA] — Primary header and hero CTA button label (default: "Run Calibration Bench"). Smoothly scrolls to the Material Emissivity & Spectral Calibration Bench.
- [CONTACT_EMAIL] — Fictional laboratory inquiry email (default: "lab@pyrolens-optics.example"). Use a fictional .example domain.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/thermal-infrared-optics-lab in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/thermal-infrared-optics-lab?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/thermal-infrared-optics-lab · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
