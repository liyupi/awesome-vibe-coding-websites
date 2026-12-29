# Monochrome Ink Zen Monograph

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A disciplined zero-hue achromatic photography and architectural monograph press website for [BRAND] at [PRESS_ADDRESS]. Built strictly on pure neutral luminance values (#FFFFFF, #F4F4F4, #EBEBEB, #E5E5E5, #737373, #525252, #262626, #0A0A0A) with ZERO color hues anywhere, the monograph relies entirely on Swiss-editorial grid discipline, 1px hairline rules, refined Cormorant Garamond / Inter / IBM Plex Mono typographic contrast, bespoke generative monochrome architectural light-and-shadow HTML5 Canvas plates, a centerpiece Interactive 10-Step Zone System Tonal Curve Explorer & Print-Edition Switcher (interactive Zones 0–X pixel luminance inspector overlay, live Exposure EV, Contrast Grade, Shadow/Highlight curve shaping, Silver-Gelatin Grain, live SVG transfer curve + 10-zone histogram, Fiber-Base vs. Rag Matte print-edition comparison persisted in localStorage, and offline PNG proof export), four monochrome architectural folio editions, a Monochrome design grammar guide with pure grayscale swatches, and an optional crisp mechanical shutter-click Web Audio toggle.

- Audience: Fine-art monochrome photographers, architectural monograph publishers, minimalist exhibition curators, Swiss-grid editorial designers, and frontend engineers mastering pure luminance hierarchy without color crutches.
- Goal: Prove that a website with strictly zero chromatic hue—100% pure grayscale luminance from #0A0A0A to #FFFFFF—can feel deeply sculptural, atmospheric, meditative, and unmistakably museum-grade through pure code, typography, and light-and-shadow craft.
- Tone: Austere, meditative, optically exact, and museum-calm—grounded in darkroom sensitometry, Zone 0–X luminance precision, architectural light geometry, and Swiss typographic stillness with strictly zero calendar years or dates.

## Stack
- Framework: Vite 6 + React 19 + TypeScript
- Styling: Tailwind CSS v4
- Libraries: @tailwindcss/vite (MIT), lucide-react (ISC), @fontsource/cormorant-garamond (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/ibm-plex-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './', build: { sourcemap: false }, and @tailwindcss/vite alongside @vitejs/plugin-react.
  - Import @fontsource/cormorant-garamond (400, 500, 600, 400-italic), @fontsource/inter (400, 500, 600, 700), and @fontsource/ibm-plex-mono (400, 500) directly in src/main.tsx so every font bundles locally into dist/ with zero external CDN requests.
  - Enforce strict zero-hue achromatic discipline across src/index.css: every CSS color token, border, shadow, focus outline, scrollbar, and slider accent must be strictly pure neutral grayscale (R === G === B; #FFFFFF, #F4F4F4, #EBEBEB, #E5E5E5, #737373, #525252, #262626, #0A0A0A) with zero blue browser default accent tints (set accent-color: #0A0A0A and custom monochrome range slider tracks/thumbs).
  - Implement src/components/MonochromePlateCanvas.tsx using HTML5 Canvas 2D to procedurally render 4 museum-grade pure-grayscale architectural light-and-shadow plates (Plate I · Cantilevered Concrete Light Well, Plate II · Monolithic Colonnade Rhythm, Plate III · Helical Stairwell Chiaroscuro, Plate IV · Zen Shoji Courtyard Lattice). Apply a real pixel-level tonal transfer pass driven by Exposure Stop (-2.0 to +2.0 EV), Paper Contrast Grade (1 to 5 S-curve gamma), Print Paper Base (Fiber-Base Silver Gelatin deep D-max vs. Cotton Rag Matte lifted Zone I vs. Archival Proof), and deterministic monochrome silver-gelatin film grain; compute an accurate 11-bin Zone 0–X luminance histogram from the rendered ImageData and support optional live Zone Band Highlighting (highlighting pixels belonging to the hovered/selected Zone in crisp monochrome hatch/invert contour) plus clean offline PNG proof export.
  - Implement src/lib/shutterAudio.ts using the Web Audio API to synthesize a crisp, hushed mechanical rangefinder focal-plane shutter click (brief filtered impulse + subtle metallic leaf-spring resonance, strictly understated and tactile), initialized only after a user gesture and controlled by a visible top-bar Shutter Audio On/Off switch.
  - Centralize monograph copy, 4 architectural plate geometries & darkroom exposure recipes, 11 Zone System definitions (Zone 0 through Zone X), 3 archival print-edition profiles, and Monochrome design grammar essays in src/content.ts, persisting active plate, tonal parameters, and print edition in localStorage.

## Variables
- [BRAND] — Fictional monochrome monograph press or gallery studio name (default: "Tonal Form Monograph Press"). Fictional architectural photography or monochrome monograph publisher name.
- [TAGLINE] — Hero editorial monograph thesis (default: "Zero-hue architectural light studies, ten-zone darkroom calibration, and Swiss-grid print monographs composed solely in light and shadow."). Disciplined one-sentence editorial statement below the headline.
- [PRESS_ADDRESS] — Fictional monograph press reading room address (default: "Room 4B · North Light Arcade · Zurich & Kyoto"). Invented architectural press or gallery reading room address.
- [PRIMARY_CTA] — Primary header and hero CTA button label (default: "Open Zone Explorer"). Smoothly scrolls to the Interactive 10-Step Zone System Tonal Curve Explorer.
- [CONTACT_EMAIL] — Fictional press editorial email (default: "press@tonal-form.example"). Use a fictional .example domain.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/monochrome-ink-zen-monograph in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/monochrome-ink-zen-monograph?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/monochrome-ink-zen-monograph · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
