# Silicon Photonics Optical Pitch Deck

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A viewport-locked 16:9 interactive silicon photonics investor pitch deck ([BRAND], chiplet bandwidth '[LINK_SPEED]', energy efficiency '[ENERGY_EFF]', optical reach '[REACH_M]', target round '[ROUND_SIZE]'). Alternates crisp cleanroom wafer daylight and optical darkroom navy slides with an interactive SVG die cutaway and live cluster Megawatt savings calculator.

- Audience: Deep-tech venture funds, sovereign semiconductor funds, hyperscale datacenter architects, and AI infrastructure CTOs.
- Goal: Communicate why co-packaged silicon photonics shatters the copper interconnect power wall inside mega-scale AI training clusters through unmistakable engineering schematics and interactive math.
- Tone: Cleanroom Swiss semiconductor monograph — crisp wafer-paper daylight, optical darkroom obsidian chapters, 1310nm laser cyan waveguides, and photonic gold contact pads.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Always set base: './' and build.sourcemap: false in vite.config.ts so dist/index.html loads relative ./assets/... scripts and stylesheets (never absolute /assets/...).
  - Import @fontsource/space-grotesk (500, 600, 700), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx.
  - Build a viewport-locked 16:9 presentation engine at 1440x900 desktop (zero clipping or inner scrollbars) with responsive vertical card stack on 390x844 mobile, supporting ArrowLeft/ArrowRight, Space, G (9-slide overview grid), N (speaker notes drawer), F (fullscreen), and clickable progress pips.
  - Draw all technical diagrams in precision SVG: clickable co-packaged silicon photonics die cutaway, copper-vs-optics reach/power envelope chart, interactive AI cluster Megawatt & OPEX calculator, 300mm wafer die-yield reticle map, and PAM4 eye-diagram waveform.

## Variables
- [BRAND] — Silicon photonics company name (default: "LumenDie"). Invented semiconductor optical interconnect brand
- [LINK_SPEED] — Headline chiplet aggregate bandwidth (default: "1.6 Tbps / Chiplet"). Optical transceiver throughput metric
- [ENERGY_EFF] — Optical link energy efficiency (default: "2.1 pJ / bit"). Headline energy-per-bit metric
- [REACH_M] — Single-mode optical reach (default: "300 m Single-Mode"). Datacenter rack-to-rack span
- [ROUND_SIZE] — Funding round label (default: "$75M Series B"). Displayed on syndicate closing slide
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/silicon-photonics-optical-pitch-deck in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/silicon-photonics-optical-pitch-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/silicon-photonics-optical-pitch-deck · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
