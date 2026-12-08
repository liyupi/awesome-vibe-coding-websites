# Dexterous Tactile Robot Hand Deck

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A 10-slide 16:9 anodized hardware-monograph dexterous 20-DOF tactile robot hand pitch deck for [BRAND] ('[HARDWARE_SPEC]', '[RAISE_BADGE]', '[PAYBACK_METRIC]'). Features an interactive 20-DOF Tendon Grip & Fingertip Tactile Pressure Heatmap SVG, a forearm cable-drive blueprint cutaway, and a live Multi-Shift Factory Automation Payback Modeler.

- Audience: Deep-tech robotics funds, automotive & electronics assembly VPs, logistics automation leads, and embodied-AI researchers.
- Goal: Prove why human-scale tactile force feedback unlocks the 70% of factory tasks that rigid parallel grippers cannot touch, backed by clear shift-level payback math.
- Tone: Swiss precision medical/robotics hardware — crisp ceramic white surfaces, exact Newton/ms telemetry, surgical vermilion force callouts, and zero sci-fi clichés.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Always set base: './' and build.sourcemap: false in vite.config.ts so dist/index.html loads relative ./assets/... scripts and stylesheets (never absolute /assets/...).
  - Import @fontsource/inter (400, 500, 600, 700) and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx.
  - Lock desktop 1440x900 viewport strictly into a zero-overflow 16:9 stage supporting Left/Right/Space/Home/End keys, Slide Overview Grid ('G'), Presenter Notes ('N'), and responsive vertical slide stack on 390x844 mobile.

## Variables
- [BRAND] — Robotics hand company name (default: "KinetiGrip"). Invented tactile robotics startup
- [BRAND_SLUG] — Lowercase domain handle (default: "kinetigrip"). Used in investor contact email
- [HARDWARE_SPEC] — Core DOF & tactile sensor telemetry (default: "20 Active DOF · 0.05 N Taxel Sensitivity · 1 kHz"). Cover hardware telemetry
- [RAISE_BADGE] — Capital raise badge (default: "Series A Industrial Brief · $28M"). Header pill without years
- [PAYBACK_METRIC] — Commercial deployment proof (default: "9.4-Month Two-Shift Payback · 420g Hand Mass"). Key unit-economics readout
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/dexterous-tactile-robot-hand-deck in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/dexterous-tactile-robot-hand-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/dexterous-tactile-robot-hand-deck · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
