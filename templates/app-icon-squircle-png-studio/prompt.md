# App Icon & Squircle PNG Studio

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
An offline 1024x1024 2x PNG and vector SVG app icon & squircle launcher studio ([BRAND], default preset '[DEFAULT_PRESET]', monogram '[DEFAULT_MONOGRAM]', '[EXPORT_SPEC]'). Lets builders pick sculptural material finishes, adjust directional specular lighting and inner bevels, compose geometric vector marks or crisp monograms, inspect live Dock/Homescreen/Favicon scale proofs, and download pixel-perfect 1024px PNG & standalone SVG files offline.

- Audience: Indie iOS/macOS app developers, SaaS founders launching new products, product designers, and browser extension builders.
- Goal: Create tactile, App-Store-ready 1024px launcher icons and 16px crisp favicons in under 60 seconds with live multi-scale proofing and guaranteed offline exports.
- Tone: Industrial Swiss graphic tool — clean neutral proofing surface so the sculpted icon shines at full color fidelity without UI interference.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/inter (OFL-1.1), @fontsource/fraunces (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Always set base: './' and build.sourcemap: false in vite.config.ts so dist/index.html loads relative ./assets/... scripts and stylesheets (never absolute /assets/...).
  - Import @fontsource/inter (400, 500, 600, 700), @fontsource/fraunces (600, 700), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx.
  - Build a shared deterministic SVG generator (`src/lib/iconRenderer.ts`) producing a self-contained `1024x1024` SVG string (using genuine continuous-curvature superellipse squircle `<path>`, directional linear/radial `<defs>` specular highlight & inner rim bevel, subtle noise/grain filter or crisp vector sheen, and centered geometric path or monogram) so both standalone `.svg` download and offscreen HTML5 Canvas rasterization at `1024x1024` / `512x512` `.png` are 100% identical.
  - Persist saved icon variations in localStorage and include 8 one-click curated starter presets.

## Variables
- [BRAND] — App icon studio name (default: "SquircleCraft"). Invented visual-asset icon studio
- [BRAND_SLUG] — Lowercase domain handle (default: "squirclecraft"). Used in exported icon filename
- [DEFAULT_MONOGRAM] — Initial 1–2 letter monogram text (default: "A4"). Editable monogram option
- [DEFAULT_PRESET] — Initial curated material preset (default: "Deep Cobalt Ceramic · Orbit Mark"). Loaded on startup
- [EXPORT_SPEC] — Export dimensions header badge (default: "1024px Master PNG · 512px · Vector SVG"). Top bar capability tag
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/app-icon-squircle-png-studio in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/app-icon-squircle-png-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/app-icon-squircle-png-studio · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
