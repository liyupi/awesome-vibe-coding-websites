# 3D Holo Foil Parallax Card FX

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A pure full-viewport studio motion stage presenting one precision-engineered 3D holographic diffraction foil membership card for [BRAND] ([CARD_TIER]), combining procedural CNC micro-guilloche engraving, rainbow spectral sheen, extruded metallic edge depth, deterministic 60fps figure-eight auto-orbit via window.__vfRenderAt(t), spring-damped cursor parallax, offline 60fps WebM and 2x PNG export, and copyable Web, HyperFrames, and Remotion code.

- Audience: Product designers, frontend engineers, fintech teams, and motion creators who need a razor-sharp 3D holographic card centerpiece for web hero sections or 60fps launch videos.
- Goal: Deliver an immediately recognizable, ultra-crisp 3D holographic foil card vivid at t=0 that works interactively with mouse or touch and exports cleanly as a watermark-free 60fps WebM loop, 2x PNG still, or drop-in code.
- Tone: Razor-sharp volt-fintech industrial precision—obsidian titanium surfaces, electric acid-volt accents, optical clarity, zero visual clutter.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1), @fontsource/inter (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts so static assets resolve under any relative subpath.
  - Import @fontsource/space-grotesk (500, 600, 700), @fontsource/jetbrains-mono (400, 500, 600), and @fontsource/inter (400, 500, 600) in src/main.tsx and map them in tailwind.config.js.
  - Centralize all default card copy, palette presets, and motion constants in src/content.ts so swapping variables updates both the live stage and generated code snippets.
  - Implement a shared deterministic motion function evaluateOrbit(t, speed) in src/motion/orbit.ts and expose window.__vfRenderAt = (tSeconds: number) => void on mount for deterministic frame-accurate rendering.

## Variables
- [BRAND] — Card Issuer Name (default: "KALYON"). Short uppercase fictional fintech or studio wordmark engraved on the card face.
- [CARD_TIER] — Tier Designation (default: "VOLT BLACK // TIER 01"). Short membership tier or hardware edition badge in monospace.
- [HOLDER_NAME] — Cardholder Name (default: "N. CHEN-ALVAREZ"). Fictional member name displayed in tracked uppercase.
- [SERIAL_CODE] — Serial Telemetry (default: "KL-8840 · 0419 · 9920"). Grouped alphanumeric card identifier (no real card number format or expiration year).
- [NODE_TAG] — Clearing Node Label (default: "NODE // ZRH-04"). Compact technical routing label shown in the lower-right card corner.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/3d-holo-foil-parallax-card-fx in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/3d-holo-foil-parallax-card-fx?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/3d-holo-foil-parallax-card-fx · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
