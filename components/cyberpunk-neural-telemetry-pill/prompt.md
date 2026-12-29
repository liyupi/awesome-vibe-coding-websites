# Cyberpunk Neural Telemetry Pill

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A Pure Studio Stage standalone UI component for [BRAND] centered on a uniform pure deep carbon solid canvas (#07080D) with zero permanent headers, navbars, hero marketing copy, sidebars, or footers. Presents ONE sleek 45-degree chamfered Cyberpunk tactical HUD status & neural telemetry pill framed with electric cyan (#00F0FF) and signal magenta (#FF2A85) vector bevel borders and corner targeting ticks. Features a live 60fps high-DPI HTML5 Canvas dual-trace waveform oscilloscope, interactive cluster node selector buttons ('CORE-01', 'EDGE-04', 'VAULT') with unique waveform signatures and telemetry profiles (latency, neural flux in [PRIMARY_UNIT], thermal index), a tactile 'OVERCLOCK' toggle shifting telemetry intensity, harmonic frequency, and cyan-to-magenta alert spectrum, and subtle gesture-gated Web Audio tactical HUD tones. Mute toggle, Controls popover (oscilloscope trace style, gain scale, reset), and a copyable shadcn/Tailwind + React TypeScript Code drawer sit neatly inside ONE collapsed bottom-right floating corner capsule carrying data-vf-stage-chrome on its outer fixed wrapper.

- Audience: Frontend engineers, AI tooling teams, and dark-mode UI designers crafting futuristic status pills, live telemetry widgets, and cyberpunk tactical controls.
- Goal: Deliver one razor-sharp 45° chamfered Cyberpunk neural telemetry HUD centered on a pure #07080D deep carbon stage where live 60fps dual-trace Canvas waveforms, node switching, and Overclock mode feel instantaneous and alive.
- Tone: High-contrast nocturnal cyberpunk, tactical military-grade HUD precision, crisp monospace telemetry, and controlled electric cyan/magenta energy.

## Stack
- Framework: Vite 6 + React 19 + TypeScript
- Styling: Tailwind CSS 4
- Libraries: react (MIT), react-dom (MIT), lucide-react (ISC), tailwindcss (MIT), @tailwindcss/vite (MIT), @fontsource/chakra-petch (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './', plugins: [react(), tailwindcss()], and build: { sourcemap: false }.
  - Import self-hosted @fontsource/chakra-petch (500, 600, 700) and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx; zero external CDN requests.
  - Structure into clean modular files: src/content.ts, src/types/telemetry.ts, src/lib/hudAudio.ts, src/lib/exportTsx.ts, src/hooks/useReducedMotion.ts, src/components/DualTraceScope.tsx, src/components/CyberpunkNeuralTelemetryPill.tsx, src/components/StageCornerChrome.tsx, src/components/ControlsPopover.tsx, src/components/CodeDrawer.tsx, src/App.tsx, src/main.tsx, and src/index.css.
  - CRITICAL: Pin the outer bottom-right floating corner chrome container (holding the Mute toggle, Controls trigger/popover, and Code drawer trigger/slide-over) at fixed bottom-4 right-4 (16px inset) and ALWAYS put the exact HTML attribute data-vf-stage-chrome on that outer fixed wrapper so thumbnails and hover videos cleanly hide corner chrome while keeping it 100% interactive in the live demo.
  - Keep the outer 100dvh studio backdrop strictly pure uniform solid #07080D with zero viewport-wide background grids, radial glow blobs, scanline overlays touching viewport edges, or vignettes! All neon glow must remain tightly bounded inside or immediately hugging the centered HUD pill.
  - Sculpt the main telemetry pill shell using crisp 45-degree chamfered corners (CSS clip-path polygon cutting 18px diagonal bevels on top-left and bottom-right corners, plus subtle 10px bevels on top-right and bottom-left) paired with a crisp absolute SVG vector perimeter stroke so the 1px cyan/magenta border follows every 45° chamfer cleanly.
  - Build src/components/DualTraceScope.tsx on a responsive ResizeObserver-backed high-DPI HTML5 <canvas> (scaled by window.devicePixelRatio) running a butter-smooth 60fps requestAnimationFrame loop. Render subtle internal scope graticule hairlines, faint vertical sweep ticks, and TWO synchronized waveforms: Primary Carrier Trace (electric cyan #00F0FF shifting to hot magenta #FF2A85 in Overclock) with delicate additive glow halo, and Secondary Phase Trace (signal magenta #FF2A85 shifting to cyber amber #FACC15 in Overclock). Each node ('CORE-01', 'EDGE-04', 'VAULT') drives a distinct mathematical harmonic signature.
  - Populate src/content.ts with 3 rich fictional telemetry node profiles: 'CORE-01' (Primary Compute, nominal 1.8 ms / 86.4 [PRIMARY_UNIT] / 41°C, Overclock 0.9 ms / 148.2 [PRIMARY_UNIT] / 69°C), 'EDGE-04' (Ingress Mesh, nominal 4.2 ms / 62.1 [PRIMARY_UNIT] / 37°C, Overclock 2.1 ms / 114.6 [PRIMARY_UNIT] / 61°C), and 'VAULT' (Cipher Node, nominal 2.7 ms / 44.8 [PRIMARY_UNIT] / 34°C, Overclock 1.4 ms / 89.5 [PRIMARY_UNIT] / 56°C). Open with 'CORE-01' active and Overclock OFF by default.
  - Wire the prominent beveled 'OVERCLOCK' switch in the HUD header so toggling it immediately shifts border highlights, reticle glow, thermal bar warning state, oscilloscope speed/amplitude, and live readouts with smooth numeric interpolation.
  - Build src/lib/hudAudio.ts using pure Web Audio API (zero external audio files, strictly gesture-gated on first user interaction): synthesize crisp tactical HUD feedback — clean dual-frequency digital blip (880Hz -> 1320Hz, 45ms) on node select, ascending harmonic power-up surge (320Hz -> 960Hz filtered saw/sine, 120ms) on Overclock engage, and descending cool-down pulse (740Hz -> 280Hz, 95ms) on Overclock disengage.
  - Keep CyberpunkNeuralTelemetryPill.tsx cleanly decoupled from StageCornerChrome so the Code drawer exports a copy-ready standalone shadcn/Tailwind + React TypeScript snippet with full keyboard accessibility and 1-click Copy TSX.

## Variables
- [BRAND] — Fictional Cyber Systems Brand (default: "Vexis Relay"). Invented infrastructure brand used in the document title and exported TSX comment header.
- [HUD_TITLE] — Telemetry Pill Title (default: "NEURAL TELEMETRY"). Uppercase geometric HUD label shown in the top-left header of the chamfered pill.
- [SYSTEM_CODE] — Cluster Status Code (default: "NODE-BUS // SYNC"). Compact monospace telemetry status tag next to the title.
- [PRIMARY_UNIT] — Throughput Telemetry Unit (default: "GT/s"). Unit displayed beside the neural flux telemetry readout.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/cyberpunk-neural-telemetry-pill in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/components/cyberpunk-neural-telemetry-pill?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/cyberpunk-neural-telemetry-pill · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
