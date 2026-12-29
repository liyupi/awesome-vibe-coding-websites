# 3D Modular Podcast Desk Mic Studio

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A dark industrial Three.js 3D broadcast desk configurator and acoustic studio storefront for [BRAND], a maker of modular creator desks, articulated boom arms, oak acoustic wall slats, and studio lighting rigs. Users orbit the 3D studio above the fold, toggle single/dual broadcast boom mics, oak acoustic slat panels, key-light Kelvin temperature, and rear RGB bias lighting in real time, audition a genuine Web Audio API Dry vs Acoustic-Treated room reverb A/B toggle, and configure an itemized broadcast kit.

- Audience: Podcasters, livestream hosts, video essayists, audio engineers, and independent media studios designing compact home or commercial broadcast rooms.
- Goal: Let creators visualize desk ergonomics, lighting mood, and acoustic treatment in 3D while hearing simulated room reverb damping before locking in an itemized modular studio kit.
- Tone: Precise, tactical, studio-grade industrial engineering — grounded in acoustic RT60/NRC figures, machined tolerances, and direct utility.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: three (MIT), @types/three (MIT), lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build.sourcemap: false in vite.config.ts so the static bundle runs cleanly at any subpath.
  - Import @fontsource/space-grotesk (500, 600, 700), @fontsource/inter (400, 500, 600, 700), and @fontsource/jetbrains-mono (400, 500, 600) locally in src/main.tsx.
  - Implement the Three.js studio scene with WebGLRenderer (PCFSoftShadowMap, ACESFilmicToneMapping), OrbitControls, procedural CanvasTextures for smoked walnut/oak wood grain, perforated charcoal acoustic felt, and matte powder-coated steel, with clean ResizeObserver and WebGL dispose cleanup.
  - Implement a zero-asset Web Audio API Dry vs Treated Room Reverb A/B engine using procedural stereo impulse responses in ConvolverNode plus a live canvas spectrum/decay meter; audio must start only on explicit user interaction and include a visible mute/stop toggle.
  - Keep all copy, hardware module prices, room presets, acoustic band metrics, and FAQs centralized in src/content.ts.

## Variables
- [BRAND] — Broadcast desk hardware brand name (default: "EchoCraft Desk"). Fictional modular creator studio desk and acoustic kit brand displayed across header, configurator, kit checkout modal, and footer.
- [TAGLINE] — Short industrial studio tagline (default: "Modular Broadcast Desks & Acoustic Rooms"). Displayed in the hero kicker and printable rig specification sheet.
- [WORKSHOP_CITY] — Fabrication workshop cities (default: "Detroit & Portland"). Shown in the top status line, hardware build specs, and footer.
- [PRIMARY_CTA] — Primary checkout / kit summary CTA label (default: "Review Kit & Checkout"). Main action button in the top navigation bar and configurator total bar.
- [SUPPORT_EMAIL] — Studio engineering support email (default: "studio@echocraftdesk.example"). Displayed in the kit checkout modal and footer contact block.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/3d-modular-podcast-desk-mic-studio in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/3d-modular-podcast-desk-mic-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/3d-modular-podcast-desk-mic-studio · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
