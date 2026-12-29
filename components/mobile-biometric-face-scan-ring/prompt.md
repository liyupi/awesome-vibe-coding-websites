# Mobile Biometric Face Scan Ring

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A standalone, zero-chrome Mobile Biometric Face-Scan Verification Ring UI component for [BRAND] centered on an obsidian studio canvas (#090B10). Inside a crisp frosted dark glass card with zero fake phone bezel and zero outer page chrome, it features fluid SVG concentric scan brackets, a 60-tick calibrated optical ring, an abstract geometric face-contour landmark mesh, and a smooth rotating conic light beam transitioning cleanly across Ready, Scanning, Verified (elastic emerald spring checkmark burst), and Retry (damped horizontal shake) states via interactive state pills and direct reticle tap, with optional gesture-unlocked Web Audio chimes.

- Audience: Mobile product designers, fintech frontend engineers, and design-system architects crafting biometric authentication sheets, transfer approvals, and security verification rings.
- Goal: Present one singular, museum-grade standalone obsidian glass mobile biometric face-scan verification ring component centered on a pure #090B10 studio canvas, opening directly in its signature active Scanning state with rotating conic light beam, crisp state transitions, and instant TSX/CSS code export.
- Tone: Precision dark SaaS craft, optical obsidian glass, calm cryptographic assurance, tactile and restrained.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: motion (MIT), lucide-react (ISC), @fontsource-variable/plus-jakarta-sans (OFL-1.1), @fontsource-variable/inter (OFL-1.1), @fontsource-variable/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build: { sourcemap: false, target: 'es2020' }.
  - Import @fontsource-variable/plus-jakarta-sans, @fontsource-variable/inter, and @fontsource-variable/jetbrains-mono directly in src/main.tsx.
  - Define clean CSS @keyframes for the smooth GPU-composited rotating conic beam sweep, subtle optical scanline traverse, and reduced-motion fallbacks in src/index.css.
  - Centralize all configurable defaults ([BRAND], [ACTION_TITLE], [ACTION_DETAIL], [SECURITY_BADGE], [ACCENT_HEX]), state copy and monospace telemetry per phase (ready, scanning, verified, retry), optical spectrum presets, beam speed presets, and copyable TSX/CSS snippets inside src/content.ts.
  - Isolate procedural Web Audio API sound synthesis (subtle harmonic scan shimmer, crisp dual-note emerald confirmation chime, soft damped double-thud retry cue, and soft pill tap tick) inside src/lib/sound.ts, strictly initialized on user gesture and muted by default.
  - Organize modular components cleanly: src/components/BiometricScanCard.tsx (frosted dark card container, micro-header, transfer context strip, state readout, segmented state trigger pills, and primary action button), src/components/FaceScanReticle.tsx (multi-layer 216px SVG concentric brackets, 60-tick calibrated perimeter ring, rotating conic light beam mask, original abstract geometric face-contour landmark mesh, elastic SVG checkmark burst, and retry shake physics), and src/components/StageControls.tsx (floating fixed bottom-4 right-4 Controls & Code pill with mandatory data-vf-stage-chrome).

## Variables
- [BRAND] — Fictional security app brand name (default: "Kestrel Vault"). Invented fintech or vault application name displayed in the card micro-header.
- [ACTION_TITLE] — Verification action heading (default: "Approve Vault Transfer"). Concise 2–4 word real-world action being authorized by the biometric scan.
- [ACTION_DETAIL] — Transaction or record context line (default: "$2,480.00 · Meridian Clearing"). Short monospace detail line showing amount, recipient, or record reference (no dates).
- [SECURITY_BADGE] — Hardware-free security pill label (default: "Passkey Enclave"). Short 2-word invented trust indicator in the top-right micro-header (never a real trademark).
- [ACCENT_HEX] — Primary optical scan beam accent hex (default: "#38BDF8"). Luminous primary accent color for the rotating conic scan beam and active pill highlight.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/mobile-biometric-face-scan-ring in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/components/mobile-biometric-face-scan-ring?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/mobile-biometric-face-scan-ring · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
