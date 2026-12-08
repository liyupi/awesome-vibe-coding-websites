# Optical Prism Ray Optics Lab

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
An interactive darkroom ray-optics and prism chromatic dispersion playground ([BRAND], default substrate '[DEFAULT_GLASS]', initial scene '[DEFAULT_PRESET]'). Computes real multi-bounce geometric ray-polygon and ray-arc intersections with Cauchy wavelength-dependent refractive indices directly on a tactile M6 optical breadboard Canvas.

- Audience: Physics enthusiasts, educators, creative technologists, industrial designers, and engineering students who love tactile interactive simulations.
- Goal: Deliver an instantly mesmerizing, scientifically authentic light-refraction workbench that invites visitors to grab a glass prism and sweep rainbows across the screen within 1 second.
- Tone: Anodized darkroom precision laboratory — matte obsidian optical breadboard, milled brass/aluminum component rings, glowing additive spectral rays, and crisp monospace angle telemetry.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Always set base: './' and build.sourcemap: false in vite.config.ts so dist/index.html loads relative ./assets/... scripts and stylesheets (never absolute /assets/...).
  - Import @fontsource/space-grotesk (500, 600, 700), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx.
  - Build a clean deterministic 2D geometric ray-tracing engine (`src/lib/opticsEngine.ts`) supporting ray-segment intersection, Snell's law refraction with Cauchy dispersion `n(λ) = A + B/λ²` across 7–15 spectral bands (`400nm–700nm`), Total Internal Reflection, Fresnel reflected secondary rays, equilateral/right-angle prisms, plane mirrors, 50/50 beam splitters, and convex lenses (approximated via smooth multi-facet refractive arcs or exact circular-arc intersection).
  - Render the optical bench on a crisp HiDPI (`devicePixelRatio`) HTML5 Canvas with subtle M6 tapped-hole breadboard grid, luminous `globalCompositeOperation = 'lighter'` spectral bloom, interactive drag-to-move body handles, drag-to-rotate ring handles, live normal-vector & angle arcs (`θi`, `θr`), and instant Save PNG capture.

## Variables
- [BRAND] — Optical laboratory workbench name (default: "SpectraBench"). Invented physics & optics playground name
- [DEFAULT_GLASS] — Default glass dispersion material (default: "SF11 Dense Flint"). Initial prism substrate material
- [DEFAULT_PRESET] — Default optical experiment preset (default: "Newton Rainbow Dispersion"). Scene loaded on first paint
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/optical-prism-ray-optics-lab in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/optical-prism-ray-optics-lab?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/optical-prism-ray-optics-lab · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
