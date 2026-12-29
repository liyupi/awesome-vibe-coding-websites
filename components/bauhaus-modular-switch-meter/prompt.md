# Bauhaus Modular Switch & Meter

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A Pure Studio Stage standalone UI component for [BRAND] centered on a uniform warm drafting ivory solid canvas (#F5F2EA) with zero permanent headers, navbars, hero marketing copy, sidebars, or footers. Presents ONE sharp 0px-radius Bauhaus functionalist modular audio/signal switchboard card divided by bold 2px pitch-black (#111111) rules and grounded by a hard 6px offset black print shadow. Features three primary-color mechanical lever switch channels — Crimson (#D62828) with a Circle cap ([CH_A_LABEL], ON by default), Cobalt (#1D4ED8) with a Square cap ([CH_B_LABEL], ON by default), and Ochre (#EAB308) with an Equilateral Triangle cap ([CH_C_LABEL], OFF by default) — wired to a live 60fps 16-segment geometric output meter with peak-hold indicator, live dBFS readout, Master Trim selector (-6 dB / 0 dB / +3 dB), and crisp gesture-gated Web Audio mechanical snap ticks. Mute toggle, Controls popover (signal waveform mode, meter ballistics, reset), and a copyable shadcn/Tailwind + React TypeScript Code drawer sit neatly inside ONE collapsed bottom-right floating corner capsule carrying data-vf-stage-chrome on its outer fixed wrapper.

- Audience: Design engineers, audio web developers, and creative technologists building tactile Bauhaus-inspired controls, modular panels, and expressive interactive UI components.
- Goal: Deliver one unmistakable Bauhaus geometric switchboard & signal meter centered on a pure #F5F2EA drafting canvas where engaging the primary red/blue/yellow circle/square/triangle levers visibly drives the live segmented geometric output meter with crisp mechanical audio feedback.
- Tone: Bauhaus geometric functionalism, sharp 0px print precision, bold primary-color discipline, and crisp analog relay tactility.

## Stack
- Framework: Vite 6 + React 19 + TypeScript
- Styling: Tailwind CSS 4
- Libraries: react (MIT), react-dom (MIT), lucide-react (ISC), tailwindcss (MIT), @tailwindcss/vite (MIT), @fontsource/space-grotesk (OFL-1.1), @fontsource/ibm-plex-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './', plugins: [react(), tailwindcss()], and build: { sourcemap: false }.
  - Import self-hosted @fontsource/space-grotesk (500, 600, 700) and @fontsource/ibm-plex-mono (400, 500, 600) in src/main.tsx; zero external CDN requests.
  - Structure into clean modular files: src/content.ts, src/types/switchboard.ts, src/lib/mechanicalAudio.ts, src/lib/exportTsx.ts, src/hooks/useReducedMotion.ts, src/components/GeometricLever.tsx, src/components/SegmentedMeter.tsx, src/components/BauhausModularSwitchMeter.tsx, src/components/StageCornerChrome.tsx, src/components/ControlsPopover.tsx, src/components/CodeDrawer.tsx, src/App.tsx, src/main.tsx, and src/index.css.
  - CRITICAL: Pin the outer bottom-right floating corner chrome container (holding the Mute toggle, Controls trigger/popover, and Code drawer trigger/slide-over) at fixed bottom-4 right-4 (16px inset) and ALWAYS put the exact HTML attribute data-vf-stage-chrome on that outer fixed wrapper so thumbnails and hover videos hide corner chrome automatically while staying 100% interactive in the live demo.
  - Keep the outer 100dvh studio canvas strictly pure uniform solid #F5F2EA with zero viewport-wide radial gradients, paper noise touching edges, or dark vignettes.
  - Build the Bauhaus switchboard card strictly with 0px border radius on all card frames, channel slots, meter segments, and action keys, crisp 2px solid #111111 borders and interior grid dividers, and a hard offset geometric shadow (6px 6px 0 #111111) with zero soft drop-shadow blur.
  - Build src/components/GeometricLever.tsx for the 3 modular vertical lever channels: CH-01 Crimson (#D62828) with a pure Circle geometric cap, CH-02 Cobalt (#1D4ED8) with a sharp Square geometric cap, and CH-03 Ochre (#EAB308) with an SVG Equilateral Triangle cap. Open with CH-01 and CH-02 engaged (ON) and CH-03 disengaged (OFF) so the live meter animates cleanly on load while leaving an inviting primary ochre switch to flip.
  - Each GeometricLever must use a genuine <button type='button' role='switch' aria-checked={...}> with >=44px hit area, crisp 180ms cubic-bezier(0.22, 1, 0.36, 1) travel along a 2px-bordered vertical guide slot, a bold primary-color status block, calibrated dB gain contribution readout, and full keyboard Space/Enter accessibility.
  - Build src/components/SegmentedMeter.tsx with 16 sharp 0px vertical/horizontal geometric bars driven by a smooth 60fps requestAnimationFrame harmonic signal generator whose instantaneous energy, harmonic modulation, and peak-hold block dynamically reflect the exact combination of engaged channels (CH-01 low pulse weight 0.38, CH-02 mid sweep weight 0.34, CH-03 impulse transient weight 0.28) multiplied by the Master Trim (-6 dB / 0 dB / +3 dB) and Mute Bypass state. When all channels are OFF or muted, the meter drops cleanly to 0 segments (-inf dBFS).
  - Include interactive Master Trim buttons (-6 dB, 0 dB, +3 dB) and quick 'ALL' / 'MUTE' sharp geometric square triggers inside the bottom meter footer band so users can test full-scale crimson peak hits in one click.
  - Build src/lib/mechanicalAudio.ts using pure Web Audio API (zero external audio files, strictly gesture-gated on first user interaction): synthesize a crisp mechanical toggle snap (short 14ms high-pass filtered transient click + pitch-distinct damped relay thump: 420Hz on engage, 290Hz on disengage, plus delicate 680Hz tick for trim steps).
  - Keep BauhausModularSwitchMeter.tsx cleanly decoupled from StageCornerChrome so the Code drawer exports a copy-ready standalone shadcn/Tailwind + React TypeScript snippet with 1-click Copy TSX.

## Variables
- [BRAND] — Fictional Audio Lab Name (default: "Formwerk Audio"). Invented Bauhaus audio workshop name used in the document title and exported TSX comment header.
- [UNIT_TITLE] — Switchboard Module Code (default: "SIGNAL MATRIX 04"). Uppercase geometric module title displayed in the top-left Bauhaus header cell.
- [UNIT_SUBTITLE] — Module Subtitle (default: "MODULAR BUS ROUTER"). Concise monospace sub-label beneath the module title.
- [CH_A_LABEL] — Crimson Circle Channel Label (default: "SUB OSC"). Short 1-2 word signal label for Channel 01 (crimson circle lever).
- [CH_B_LABEL] — Cobalt Square Channel Label (default: "FORMANT"). Short 1-2 word signal label for Channel 02 (cobalt square lever).
- [CH_C_LABEL] — Ochre Triangle Channel Label (default: "IMPULSE"). Short 1-2 word signal label for Channel 03 (ochre triangle lever).
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/bauhaus-modular-switch-meter in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/components/bauhaus-modular-switch-meter?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/bauhaus-modular-switch-meter · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
