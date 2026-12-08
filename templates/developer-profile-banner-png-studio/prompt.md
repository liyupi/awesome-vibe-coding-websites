# Developer Profile Banner PNG Studio

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A pure client-side offline 2x PNG and vector SVG developer profile header generator ([BRAND], preloaded with '[SAMPLE_NAME]', '[SAMPLE_ROLE]', '[SAMPLE_HANDLE]'). Lets builders switch between GitHub README (1280x320), X Header (1500x500), and LinkedIn Cover (1584x396) canvases, tune Swiss/Terminal/Blueprint themes and geometric motifs, curate stack pills, and export crisp 2x PNG and standalone `.svg` files offline.

- Audience: Software engineers, indie hackers, open-source maintainers, DevRel creators, and technical founders polishing their GitHub and social profiles.
- Goal: Produce agency-grade developer profile banners in under 30 seconds with live aspect-ratio safe zones (showing exact avatar overlap circle on X/LinkedIn!) and guaranteed crisp 2x PNG + SVG downloads.
- Tone: Razor-sharp Swiss graphic tool — distraction-free live canvas hero, crisp monospace telemetry, and instant tactile export.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1), @fontsource/fraunces (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Always set base: './' and build.sourcemap: false in vite.config.ts so dist/index.html loads relative ./assets/... scripts and stylesheets (never absolute /assets/...).
  - Import @fontsource/inter (400, 500, 600, 700), @fontsource/jetbrains-mono (400, 500, 600), and @fontsource/fraunces (500, 600, 700) in src/main.tsx.
  - Build a shared deterministic SVG/Canvas renderer (`src/lib/renderBanner.ts`) so the live preview, downloaded standalone `.svg` file, and exported 2x Retina `.png` (rasterized cleanly via offscreen HTML5 Canvas at `2 * width x 2 * height`) are 100% pixel-faithful and never rely on fragile third-party screenshot libraries.
  - Include an optional toggleable **Profile Avatar Safe-Zone Overlay** (showing where X/LinkedIn circular avatar overlaps bottom-left, never baked into exported PNG/SVG) and persist saved banner presets in localStorage.

## Variables
- [BRAND] — Profile banner studio name (default: "HeaderForge"). Invented visual-asset generator brand
- [BRAND_SLUG] — Lowercase domain handle (default: "headerforge"). Used in exported PNG/SVG filename
- [SAMPLE_NAME] — Default developer name on banner (default: "Daniel Sato"). Editable sample creator name
- [SAMPLE_ROLE] — Default headline on banner (default: "Staff Frontend Architect & Motion Tools"). Editable subtitle
- [SAMPLE_HANDLE] — Default handle / URL line (default: "github.com/dsato · danielsato.dev"). Editable footer metadata on banner
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/developer-profile-banner-png-studio in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/developer-profile-banner-png-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/developer-profile-banner-png-studio · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
