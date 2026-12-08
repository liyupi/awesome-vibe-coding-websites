# Camera Lens Optical Depth-of-Field Lab

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A tactile rangefinder & cinema optical lens simulator for [BRAND] ('[ENGRAVING]', starting at [DEFAULT_FOCAL]mm f/[DEFAULT_APERTURE]). Connects a live mechanical SVG aperture iris, thin-lens optical raytracing diagram, hyperfocal distance barrel scale, and real-time HTML5 Canvas polygonal bokeh preview.

- Audience: Photographers, directors of photography, focus pullers, optical designers, and camera-craft enthusiasts.
- Goal: Make optical physics immediately palpable — turn a machined aperture ring, watch real mechanical iris blades pivot, see exact centimeter depth-of-field zones expand/contract on the lens barrel, and inspect real-time specular bokeh geometry.
- Tone: Precision Wetzlar optical instrument — knurled matte anodized metal, crisp engraved white/yellow/red distance scales, subtle emerald/magenta lens-coating glints, and honest optical math.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Always set base: './' and build.sourcemap: false in vite.config.ts so dist/index.html loads relative ./assets/... scripts and stylesheets (never absolute /assets/...).
  - Import @fontsource/space-grotesk (500, 600, 700), @fontsource/inter (400, 500, 600, 700), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx.
  - Implement exact thin-lens optical equations in pure TypeScript: Hyperfocal Distance H = f^2 / (N * c) + f, Near Limit Dn = (H * s) / (H + (s - f)), Far Limit Df = (H * s) / (H - (s - f)) (or Infinity when s >= H), Background Blur Circle of Confusion diameter, and 35mm-equivalent FOV across 4 sensor formats.

## Variables
- [BRAND] — Optical instrument brand name (default: "OptikLab M-50"). Invented precision optical instrument name
- [ENGRAVING] — Lens barrel engraved spec line (default: "OPTICAL DEPTH-OF-FIELD & IRIS BENCH"). Technical subtitle engraved on faceplate
- [DEFAULT_FOCAL] — Initial focal length in mm (default: "50"). Prime focal length between 24 and 135
- [DEFAULT_APERTURE] — Initial f-stop aperture (default: "1.4"). Starting aperture value e.g. 1.2, 1.4, 2.0
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/camera-lens-optical-depth-of-field-lab in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/camera-lens-optical-depth-of-field-lab?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/camera-lens-optical-depth-of-field-lab · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
