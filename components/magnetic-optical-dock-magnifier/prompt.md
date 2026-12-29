# Magnetic Optical Dock Magnifier

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A Pure Studio Stage standalone UI component for [BRAND] centered on a uniform pure crisp porcelain solid canvas (#F6F8FB) with zero permanent headers, navbars, wallpaper photos, fake OS menu bars, marketing paragraphs, sidebars, or footers. Features a centered translucent optical-glass floating dock housing 8 bespoke 100% original multi-layered SVG vector studio icons ([APP_ONE], [APP_TWO], [APP_THREE], [APP_FOUR], Synth, Metrics, Vault, and Command — strictly zero third-party brand marks or trademarked app icons), with three pre-activated on load (Canvas, Shader, Console) displaying subtle glowing active dots beneath them. Sweeping the pointer across the dock drives continuous 60fps Gaussian proximity magnification (up to [MAX_SCALE]x) + vertical lift + elastic neighbor spacing, glides a frosted optical-glass tooltip pill cleanly above the hovered icon, and clicking any item plays a lively spring launch bounce that toggles its active status dot with crisp user-gesture Web Audio tactile clicks. A minimal bottom-right floating pill tagged with data-vf-stage-chrome holds a Light/Dark stage switcher (#F6F8FB porcelain vs #0B0E14 obsidian), Mute toggle, Controls popover, and copyable shadcn/Tailwind React TypeScript Code drawer.

- Audience: Design engineers, frontend developers, and creative technologists building refined spatial docks, floating toolbars, and studio web workspaces.
- Goal: Present one museum-grade translucent optical-glass magnetic dock at realistic reusable UI proportions on a uniform crisp porcelain studio stage, showcasing silky continuous Gaussian magnification, original vector studio iconography, spring click bounce, and copyable TSX code.
- Tone: Luminous optical glass precision — crisp, airy, tactile, and subtly iridescent without visual clutter.

## Stack
- Framework: Vite 6 + React 19 + TypeScript
- Styling: Tailwind CSS 4
- Libraries: react (MIT), react-dom (MIT), lucide-react (ISC), tailwindcss (MIT), @tailwindcss/vite (MIT), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './', plugins: [react(), tailwindcss()], and build: { sourcemap: false, minify: 'esbuild' }.
  - Import self-hosted @fontsource/plus-jakarta-sans (500, 600, 700), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx with zero external CDN links.
  - Structure code cleanly across modular files: src/content.ts, src/types/dock.ts, src/lib/dockAudio.ts, src/lib/codeExport.ts, src/hooks/useReducedMotion.ts, src/components/DockIcons.tsx, src/components/MagneticOpticalDock.tsx, src/components/StageCornerChrome.tsx, src/components/ControlsPopover.tsx, src/components/CodeDrawer.tsx, src/App.tsx, src/main.tsx, and src/index.css.
  - Pin the outer bottom-right floating corner chrome container (holding Light/Dark stage switcher, Sound mute toggle, Controls button/popover, and Code drawer trigger/slide-over) at fixed bottom-4 right-4 (16px inset) and ALWAYS add the exact HTML attribute data-vf-stage-chrome on that outer fixed wrapper so automated card thumbnails and hover videos cleanly hide corner chrome while keeping it 100% interactive in the live demo.
  - Craft all 8 studio app icons in src/components/DockIcons.tsx as 100% original bespoke multi-layered inline SVG squircle tiles (Canvas, Shader, Console, Notes, Synth, Metrics, Vault, Command) featuring luminous aurora gradients, subtle specular top glass bevels, and crisp geometric emblems — NEVER depict Apple, macOS, Finder, Safari, Chrome, VS Code, Figma, GitHub, or any real brand trademark.
  - Implement true continuous 60fps Gaussian pointer-proximity physics in src/components/MagneticOpticalDock.tsx using a requestAnimationFrame spring loop: track horizontal pointer X relative to each tile's resting center, compute target scale = 1 + (maxScale - 1) * exp(-(dx * dx) / (2 * sigma * sigma)) (default maxScale = [MAX_SCALE], sigma = 86px), smoothly interpolate each tile's width, scale, and vertical lift (up to -15px at peak) with critically-damped velocity smoothing so neighboring tiles glide apart organically without overlapping and settle silkily to 1.0x on pointer leave; support keyboard Left/Right arrow focus magnification and disable heavy scaling cleanly under prefers-reduced-motion.
  - Position a sleek frosted optical-glass tooltip pill cleanly above the currently hovered or keyboard-focused icon (unclipped by the dock tray), displaying the icon title and a tiny subtle status indicator dot when that app is active.
  - Implement a lively elastic spring launch bounce on clicking any dock icon (two-beat upward arc 0 -> -16px -> 0 -> -6px -> 0 over ~460ms) that toggles that item's glowing active status dot beneath the icon, pre-activating Canvas, Shader, and Console on initial load so the resting dock shows vivid realistic state.
  - Synthesize subtle, crisp optical Web Audio clicks in src/lib/dockAudio.ts (zero external audio files, initialized strictly inside direct user pointer/keyboard gestures): delicate glassy click with gentle upward pitch on activating an icon, softer muted glass tap on deactivating, and whisper-soft ascending crystalline proximity micro-ticks when gliding between icons after audio is unlocked, honoring the mute toggle inside data-vf-stage-chrome.
  - Keep src/components/MagneticOpticalDock.tsx, DockIcons.tsx, and dockAudio.ts cleanly decoupled from StageCornerChrome so the Code drawer exports a clean, self-contained, zero-CDN shadcn/Tailwind + React TypeScript snippet (MagneticOpticalDock.tsx) with 1-click Copy TSX.

## Variables
- [BRAND] — Fictional studio suite name for document title and exported TSX comments (default: "Prisma Suite"). Short invented creative tools suite name (not rendered as a navbar).
- [APP_ONE] — Label for the first original dock studio icon (default: "Canvas"). Single crisp word for the vector artboard tool.
- [APP_TWO] — Label for the second original dock studio icon (default: "Shader"). Single crisp word for the aurora/shader studio tool.
- [APP_THREE] — Label for the third original dock studio icon (default: "Console"). Single crisp word for the developer terminal tool.
- [APP_FOUR] — Label for the fourth original dock studio icon (default: "Notes"). Single crisp word for the editorial notebook tool.
- [MAX_SCALE] — Peak Gaussian magnification scale multiplier on hover (default: "1.52"). Decimal scale multiplier between 1.35 and 1.70.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/magnetic-optical-dock-magnifier in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/components/magnetic-optical-dock-magnifier?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/magnetic-optical-dock-magnifier · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
