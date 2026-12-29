# Holographic Iridescent Foil Studio

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A museum-grade holographic optical foil and diffraction packaging studio website for [BRAND] in [ATELIER_CITY]. Built around stark contrast between luminous pearl-alabaster studio surfaces (#F8F9FC) and deep obsidian diffraction specimen plates (#0C0E16), the site showcases live pointer-reactive iridescent rainbow caustic foil sheen, precision geometric SVG diffraction gratings, an interactive holographic collector-seal and foil-packaging customizer (switching Prism, Oil Slick, Opal, and Chromatic hologram patterns with live light-angle tilt, embossed copy editing, persistent proof tray, and offline 2x PNG export), a four-substrate optical foil library, and a clickable spectral token rail.

- Audience: Brand packaging directors, specialty print finishers, digital product designers, and creative front-end engineers seeking an authentic, luminous holographic foil design system rather than generic dark neon gradients.
- Goal: Demonstrate physically believable optical foil refraction, micro-grating geometric precision, and practical offline collector-seal design and PNG export directly in the browser.
- Tone: Optical, precise, gallery-clean, and tactile—measured in nanometers, foil micron gauges, grating pitch, and incident reflection angles, with zero hype filler and zero calendar years.

## Stack
- Framework: Vite 6 + React 19 + TypeScript
- Styling: Tailwind CSS v4
- Libraries: @tailwindcss/vite (MIT), lucide-react (ISC), @fontsource/syne (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './', build: { sourcemap: false }, and both @tailwindcss/vite and @vitejs/plugin-react.
  - Import @fontsource/syne (600, 700, 800), @fontsource/plus-jakarta-sans (400, 500, 600, 700), and @fontsource/jetbrains-mono (400, 500, 700) directly in src/main.tsx so every font is self-hosted in dist/ with zero external CDN requests.
  - Define optical holographic utility classes in src/index.css for obsidian diffraction cards (.foil-obsidian-plate), multi-stop conic and linear iridescent caustic sheen layers driven by CSS custom properties (--foil-x, --foil-y, --foil-angle), hairline prismatic borders, and crisp reduced-motion fallbacks.
  - Implement a dedicated HTML5 Canvas diffraction renderer in src/lib/foilRenderer.ts shared by both the live interactive collector-seal preview and the offline 2x PNG exporter so downloaded PNGs match the on-screen holographic sheen, grating mesh, and embossed lettering pixel-for-pixel without tainted cross-origin assets.
  - Centralize all brand strings, hologram pattern optical formulas (Prism, Oil Slick, Opal, Chromatic), packaging formats, foil substrates, proof defaults, and spectral color tokens in src/content.ts, persisting saved customizer proofs in localStorage.

## Variables
- [BRAND] — Fictional holographic print and optical foil atelier name (default: "Prismatica Foil Atelier"). Fictional optical foil and packaging design studio name.
- [TAGLINE] — Hero optical craft manifesto sentence (default: "Micro-embossed diffraction foils, luminous obsidian packaging plates, and live spectral optics crafted for tactile print."). Concise single sentence placed beneath the Syne hero display headline.
- [ATELIER_CITY] — Fictional studio location and press room identifier (default: "Antwerp Optics Row · Press Lab 03"). Fictional street and lab number for eyebrow and colophon.
- [PRIMARY_CTA] — Primary header and hero action button text (default: "Customize Foil Seal"). Smoothly scrolls to the interactive holographic seal and packaging customizer.
- [STUDIO_EMAIL] — Fictional press studio email address (default: "atelier@prismatica-foil.example"). Use a fictional .example domain.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/holographic-iridescent-foil-studio in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/holographic-iridescent-foil-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/holographic-iridescent-foil-studio · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
