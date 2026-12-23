# 3D Kinetic Sculpture Gallery Site

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build a luminous **3D Interactive Kinetic Sculpture Art Gallery** for '[GALLERY_NAME]' presenting solo exhibition '[EXHIBITION_TITLE]' by '[SCULPTOR_NAME]'. Full-screen sunlit gallery atrium in Three.js (warm travertine limestone floor with crisp real-time shadows, skylight beams, subtle museum wall plinth) suspending **4 switchable physics-simulated kinetic sculptures**: (1) **Cantilever Mobile No. 4** (hierarchical 4-tier articulated brushed brass rods & matte alabaster/terracotta discs rotating with coupled torque physics); (2) **Harmonic Wave Pendulum** (15 suspended obsidian & gold spheres sweeping hypnotic phase waves); (3) **Orbital Gyroscope Ring** (concentric counter-rotating satin bronze gimbal rings); (4) **Aeolian Wind Vane Arch** (balanced architectural blades responding dynamically to wind vector). Visitors can **click/poke any sculpture arm** via raycasting to impart physical impulse, drag **Airflow Velocity** and **Gallery Sun Angle** sliders, trigger **Soft Metallic Resonance** (Web Audio tuned bronze overtone chimes proportional to angular velocity), inspect an **Exhibition Monograph & Dimensions Sheet**, and open a **Collector Acquisition / Private Viewing Drawer**.

- Audience: Contemporary art galleries, industrial sculptors, museum curators, and luxury spatial web showcases.
- Goal: Deliver a serene, physically alive 3D museum exhibition combining coupled pendulum physics, gallery daylighting, and editorial curation.
- Tone: Quiet European contemporary art foundation: sunlit limestone, brushed bronze, refined editorial serif captions.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: three (MIT), @types/three (MIT), lucide-react (ISC), @fontsource/cormorant-garamond (OFL), @fontsource/inter (OFL), @fontsource/jetbrains-mono (OFL)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build: { sourcemap: false }.
  - Self-host all @fontsource font packages imported in src/main.tsx; zero external font or CDN requests.
  - Architect 18+ modular files across src/scene/ (GalleryCanvas.tsx Three.js sunlit atrium with soft PCF shadow maps, physics.ts damped coupled angular-momentum integrator, sculptures/ 4 procedural kinetic sculpture modules with raycast impulse response), src/audio/ (bronzeChimes.ts Web Audio harmonic overtone synthesizer), and src/components/ (ExhibitionHud.tsx, MonographDrawer.tsx, AcquisitionModal.tsx).
  - Ensure Sculpture 1 (Cantilever Mobile No. 4) is framed center-stage in warm gallery daylight casting crisp shadows across the travertine floor immediately on load.
  - In any copyable code snippet (HTML+GSAP / Remotion TSX / CSS), ALWAYS write clean ESM package imports (e.g. `import gsap from 'gsap'` or `import { useCurrentFrame, interpolate } from 'remotion'`) and NEVER write external CDN URLs (no jsdelivr, unpkg, cdnjs, or fonts.googleapis strings anywhere in source).
  - Zero console errors, zero calendar years, zero trademarked brand names, and zero <a href='./'> links. Ensure crisp responsive layout on both 1440x900 desktop and 390x844 mobile viewports.

## Variables
- [GALLERY_NAME] — Gallery / foundation name (default: "Galerie Pendule"). Contemporary art gallery name
- [EXHIBITION_TITLE] — Exhibition title (default: "Quiet Counterweights"). Main exhibition heading
- [SCULPTOR_NAME] — Artist name (default: "Clara Lindholm"). Invented kinetic sculptor name
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/3d-kinetic-sculpture-gallery-site in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/3d-kinetic-sculpture-gallery-site?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/3d-kinetic-sculpture-gallery-site · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
