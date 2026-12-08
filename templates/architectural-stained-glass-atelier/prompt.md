# Architectural Stained Glass Atelier

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Luminous modernist architectural glass monograph for [BRAND], a fictional mouth-blown antique stained-glass and lead-came light-wall studio in [STUDIO_CITY]. Opens into a sun-drenched white limestone gallery hero anchored by a monumental geometric amber, seeded-clear, and cobalt lead-came glass light-wall casting crisp colored prisms across pale stone (./images/hero-architectural-stained-glass.webp) with calm gallery plaster negative space on the left framing Instrument Serif display typography, daylight transmission specs, and primary actions to the Interactive Daylight Facade Studio and Commission Dossier Drawer. Flows through a Signature Interactive Architectural Daylight & Lead-Came Facade Studio (select Panel Geometry Vertical Fluted Clerestory / Asymmetric Mullion Grid / Concentric Ocular Medallion, Mouth-Blown Glass Palette Smoked Amber & Seeded Clear / Nordic Cobalt & Frosted Alabaster / Verdigris & Warm Ochre, and drag a Solar Azimuth Hour slider from 08:00 Morning East to 17:00 Golden West while live-rendering an SVG Architectural Lead-Came Elevation plus Dynamic Interior Floor Light-Cast Projection, visible light transmission %, came profile mm, and per-sqm fabrication estimate saved into a slide-over Commission Dossier Drawer persisted in localStorage), a Three-Plate Architectural Light & Cylinder Glass Archive (Board-Formed Concrete Clerestory Stairwell, Edge-Lit Mouth-Blown Antique Glass Rack, Cast Alabaster & Honey-Amber Prisms), a Lead-Came Glazing & Solder Craft Protocol (./images/lead-came-solder-macro.webp and ./images/glazier-bench-tools.webp), and an Architectural Commission & Sample Crate Desk.

- Audience: Museum architects, contemplative residential designers, gallery curators, and architectural daylight consultants.
- Goal: Demonstrate how mouth-blown optical glass ripples and razor-thin lead-came mullions sculpt natural daylight across architectural interiors while converting architects into facade studies and sample crates.
- Tone: Luminous, austere, geometric, poetic — modern gallery limestone meets jewel-like optical refraction.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/instrument-serif (OFL-1.1), @fontsource/dm-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts.
  - Import @fontsource/instrument-serif (400), @fontsource/dm-sans (400, 500, 600), and @fontsource/jetbrains-mono (400, 500) in src/main.tsx.
  - Keep all brand variables, 3 panel geometries with SVG mullion elevations and dynamic 08:00-17:00 solar azimuth floor light-cast projections, 3 glass palettes, 3 installation archive plates, and 4 glazing stages in src/content.ts.
  - Download all 6 generated photographs into public/images/ and reference via ./images/<file>.

## Variables
- [BRAND] — Glass studio name (default: "Came & Prism"). Fictional architectural stained glass studio name
- [STUDIO_CITY] — Glass workshop city (default: "Antwerp & Basel"). Fictional European architectural glass workshop locations
- [HERO_HEADLINE] — Hero headline (default: "Mouth-blown cylinder glass tuned to moving architectural daylight."). 8-10 word architectural stained glass headline
- [PANEL_BASE] — Starting per-sqm rate (default: "€4,200/m²"). Starting architectural stained glass rate per square meter
- [STUDIO_EMAIL] — Architectural commission email (default: "daylight@cameprism.example"). Fictional architectural glass studio email
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/architectural-stained-glass-atelier in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/architectural-stained-glass-atelier?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/architectural-stained-glass-atelier · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
