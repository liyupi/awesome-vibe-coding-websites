# Quantum Error-Correction Pitch Deck

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A 10-slide 16:9 austere scientific-monograph fault-tolerant quantum processor pitch deck for [BRAND] ('[HARDWARE_SPEC]', '[ROUND_BADGE]', '[TARGET_METRIC]'). Features an interactive HTML5 Canvas Surface-Code Logical Qubit Error-Threshold Simulator, an orthographic 15mK dilution cryostat schematic SVG, a live Molecular Catalyst Compute ROI Modeler, and full keyboard/grid presentation controls.

- Audience: Deep-tech venture funds, sovereign research labs, pharmaceutical/materials chemistry R&D leaders, and cryogenic hardware partners.
- Goal: Explain why below-threshold quantum error correction unlocks real commercial chemistry advantage with unmistakable scientific clarity and zero sci-fi clichés.
- Tone: CERN / ETH Zurich physics monograph — crisp precision schematics, restrained gold-copper cryostat warmth against obsidian/parchment slides, and real threshold mathematics.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/inter (OFL-1.1), @fontsource/fraunces (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Always set base: './' and build.sourcemap: false in vite.config.ts so dist/index.html loads relative ./assets/... scripts and stylesheets (never absolute /assets/...).
  - Import @fontsource/inter (400, 500, 600, 700), @fontsource/fraunces (500, 600, 700), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx.
  - Lock desktop 1440x900 viewport cleanly into a strict zero-overflow 16:9 stage supporting Left/Right/Space/Home/End keys, Slide Overview Grid ('G'), Presenter Notes ('N'), and clean vertical slide stack on 390x844 mobile.
  - Implement genuine surface-code logical error scaling (`p_L ≈ 0.1 * (p / p_th)^((d + 1) / 2)` with `p_th = 0.01`) on Slide 04 paired with a live interactive 2D Canvas stabilizer lattice where users can click 'Inject Physical Error' or run live syndrome decoding cycles.

## Variables
- [BRAND] — Quantum processor company name (default: "KryoLattice"). Invented fault-tolerant quantum hardware firm
- [BRAND_SLUG] — Lowercase domain handle (default: "kryolattice"). Used in investor contact email
- [HARDWARE_SPEC] — Key cryostat & fidelity telemetry (default: "15 mK Gold-Copper Stage · 99.82% 2Q Gate Fidelity"). Cover telemetry subtitle
- [ROUND_BADGE] — Investment round header pill (default: "Series B Institutional Brief · $58M"). Deck cover badge
- [TARGET_METRIC] — Core logical qubit milestone (default: "64 Logical Qubits · 10⁻⁷ Suppressed Error"). Hero target readout
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/quantum-error-correction-pitch-deck in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/quantum-error-correction-pitch-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/quantum-error-correction-pitch-deck · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
