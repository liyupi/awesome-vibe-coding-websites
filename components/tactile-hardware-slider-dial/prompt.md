# Tactile Hardware Rotary Dial & Slider

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A pure-stage standalone industrial hardware UI component for [BRAND] ([CHANNEL_LABEL]) centered on a uniform deep obsidian canvas (#080A0D) with zero permanent headers, sidebars, marketing copy, or footers. Combines a machined anodized aluminum rotary encoder knob ([ROTARY_LABEL], mouse drag + Shift fine-tune + scroll wheel + keyboard arrows, 29 calibrated radial LED ticks, angle-reactive conical specular highlight) with a paired precision linear detent fader ([FADER_LABEL], calibrated frequency scale, 5 magnetic snap detents, 12-segment peak telemetry LED ladder), an integrated recessed OLED live dB/Hz readout, and user-gesture-gated Web Audio API mechanical clicks with mute toggle. Opens immediately active at [DEFAULT_LEVEL]% (~68%) with luminous amber and emerald telemetry, while minimal floating Controls | Code pills sit pinned 16px from the bottom-right corner inside a wrapper marked with data-vf-stage-chrome.

- Audience: Audio UI developers, design engineers, creative coders, and hardware-inspired SaaS builders needing a self-contained, accessible React + Tailwind tactile rotary dial and linear detent fader.
- Goal: Spotlight one museum-grade anodized hardware parameter control unit on a pure obsidian studio stage at realistic reusable UI proportions, opening alive at ~68% with amber/emerald telemetry and offering tactile drag/wheel/keyboard interaction, synthesized mechanical clicks, finish controls, and instant copyable React TSX.
- Tone: Machined, dark, tactile, precision-calibrated — like a finely milled boutique studio reference module resting on matte black slate.

## Stack
- Framework: Vite 6 + React 19 + TypeScript
- Styling: Tailwind CSS 4
- Libraries: react (MIT), react-dom (MIT), lucide-react (ISC), tailwindcss (MIT), @tailwindcss/vite (MIT), @fontsource/space-grotesk (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './', plugins: [react(), tailwindcss()], and build: { sourcemap: false, minify: 'esbuild' }.
  - Import self-hosted @fontsource/space-grotesk (500, 600, 700), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx with zero external CDN links.
  - Organize cleanly into modular files: src/content.ts, src/types/hardware.ts, src/lib/scales.ts, src/lib/tactileAudio.ts, src/lib/finishes.ts, src/lib/codeExport.ts, src/lib/syntaxHighlight.ts, src/hooks/useReducedMotion.ts, src/components/HardwareUnit.tsx, src/components/RotaryEncoderKnob.tsx, src/components/LinearDetentFader.tsx, src/components/OledTelemetryDisplay.tsx, src/components/PeakMeterStrip.tsx, src/components/StageCornerChrome.tsx, src/components/ControlsPopover.tsx, src/components/CodeDrawer.tsx, src/App.tsx, src/main.tsx, and src/index.css.
  - Pin the outer bottom-right floating corner chrome container (holding the collapsed Controls | Code pill, its Controls popover, and the Code slide-over drawer trigger) at fixed bottom-4 right-4 (16px inset) and ALWAYS put the exact HTML attribute data-vf-stage-chrome on that corner chrome wrapper so automated card thumbnails and hover videos cleanly hide it while keeping it 100% interactive in the live demo.
  - Implement calibrated audio math in src/lib/scales.ts: map rotary normalized value (0..100, default [DEFAULT_LEVEL]) to a smooth dB curve from -60.0 dB to +12.0 dB (with 68% landing cleanly around +4.2 dB and 0% showing '-inf dB'), and map linear fader normalized value (0..100, default [DEFAULT_LEVEL]) to a logarithmic frequency curve from 20 Hz to 20,000 Hz (formatting as '2,840 Hz' or '12.4 kHz', landing cleanly around 2,840 Hz at 68%).
  - Implement pure procedural Web Audio API synthesis in src/lib/tactileAudio.ts with zero external audio files: AudioContext is created/resumed strictly inside direct user gesture handlers, generating a whisper-crisp 14ms bandpassed metallic encoder tick (1.8 kHz + damped 920 Hz transient) on rotary step changes, a slightly deeper 20ms damped mechanical thock (420 Hz) when crossing linear magnetic detent stops (0%, 25%, 50%, 68%, 100%), and a soft relay click on mute/reset.
  - Support full multi-modal precision input on both the RotaryEncoderKnob and LinearDetentFader: Pointer Capture dragging (smooth vertical delta with 4x Shift fine-tune precision), non-passive hovered wheel increments, double-click snap-to-nominal ([DEFAULT_LEVEL]%), and accessible role='slider' keyboard navigation (ArrowUp/ArrowRight, ArrowDown/ArrowLeft, PageUp/PageDown, Home, End).
  - Bind the three studio finishes (obsidian #080A0D default, graphite-titanium #101318, and raw-anodized-silver #ECEFF3) to CSS custom properties via a single root [data-finish] attribute in src/index.css, alongside tabular-nums utility rules, @media (hover: none), (pointer: coarse) rules hiding desktop keyboard hint micro-tags (.kbd-hint), and @media (prefers-reduced-motion: reduce) fallbacks.
  - Keep src/components/HardwareUnit.tsx (plus RotaryEncoderKnob, LinearDetentFader, OledTelemetryDisplay, PeakMeterStrip, scales, tactileAudio) 100% decoupled from StageCornerChrome so the Code drawer exports a clean drop-in standalone React 19 + Tailwind CSS 4 TSX module.

## Variables
- [BRAND] — Invented audio hardware studio name (default: "Kestrel DSP"). Short invented hardware maker name engraved subtly inside the unit header and TSX export.
- [CHANNEL_LABEL] — Unit channel or bus identifier (default: "CH-01 MASTER"). Compact uppercase technical channel tag next to the status LED.
- [ROTARY_LABEL] — Rotary encoder parameter caption (default: "ANALOG DRIVE"). Engraved uppercase label beneath the anodized rotary dial.
- [FADER_LABEL] — Linear fader parameter caption (default: "LOW-PASS CUTOFF"). Engraved uppercase label beneath the precision detent slider.
- [DEFAULT_LEVEL] — Initial active percentage (0-100) (default: "68"). Numeric starter value (around 65-75) so radial LEDs and linear meter open visibly alive.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/tactile-hardware-slider-dial in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/components/tactile-hardware-slider-dial?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/tactile-hardware-slider-dial · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
