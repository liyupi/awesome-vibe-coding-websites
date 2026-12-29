# Mobile Dual Photo Before/After Card

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A standalone, zero-chrome Mobile Touch Before/After Visual Grading Comparator card for [BRAND] centered on a bright frosted-daylight studio canvas (#F5F7FA). Inside a crisp editorial white mobile card with zero fake phone bezel and zero outer page chrome, it presents a high-craft, pixel-aligned layered SVG architectural pavilion sunset scene comparing a flat RAW ungraded profile against a luminous editorial cinema color grade, controlled via a buttery pointer-capture frosted-glass drag handle, Horizontal/Vertical split-axis toggle, and spring-interpolated 0% / 50% / 100% quick-snap pills.

- Audience: Mobile product designers, creative-tool engineers, architectural studios, and frontend developers building touch-first image comparators and color-grading previews.
- Goal: Present one singular, museum-grade standalone editorial frosted-daylight mobile before/after visual comparator card centered on a pure #F5F7FA stage, opening directly at a balanced 54% split with layered architectural sunset vector art, smooth pointer-drag glass puck, axis switcher, snap pills, and instant TSX/CSS code export.
- Tone: Editorial gallery daylight, architectural serenity, warm sunset craft, crisp minimal precision.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: motion (MIT), lucide-react (ISC), @fontsource/instrument-serif (OFL-1.1), @fontsource-variable/inter (OFL-1.1), @fontsource-variable/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build: { sourcemap: false, target: 'es2020' }.
  - Import @fontsource/instrument-serif, @fontsource-variable/inter, and @fontsource-variable/jetbrains-mono directly in src/main.tsx.
  - Centralize all configurable defaults ([BRAND], [SCENE_TITLE], [BEFORE_LABEL], [AFTER_LABEL], [ACCENT_HEX]), three curated architectural grading LUT presets (Golden Hour default, Twilight Indigo, Desert Terracotta) with exact SVG gradient stops and exposure/warmth/contrast delta readouts, quick-snap values (0, 50, 100), and copyable TSX/CSS snippets inside src/content.ts.
  - Isolate subtle procedural Web Audio API tactile detent tick sounds (soft snap tick when passing 50% center or tapping snap/axis buttons) inside src/lib/sound.ts, strictly initialized on user gesture and muted by default.
  - Organize modular components cleanly: src/components/BeforeAfterCompareCard.tsx (editorial mobile card container, header with brand/scene title and live split percentage badge, interactive pointer-capture clip-path viewport, frosted-glass drag handle puck, Horizontal/Vertical toggle, 0/50/100 quick-snap pills, and grading delta footer strip), src/components/ArchitecturalSceneSvg.tsx (high-craft, pixel-aligned layered vector architectural coastal pavilion sunset artwork rendered identically in 'raw' and 'graded' palette modes so zero geometry shifts across the split line), and src/components/StageControls.tsx (floating fixed bottom-4 right-4 Controls & Code pill with mandatory data-vf-stage-chrome).

## Variables
- [BRAND] — Fictional color studio brand name (default: "Solstice Lab"). Invented editorial photography or color-grading studio name in the card micro-header.
- [SCENE_TITLE] — Architectural frame title (default: "Terrace Pavilion · 35mm"). Short editorial caption naming the scene and focal length (no real camera brands or dates).
- [BEFORE_LABEL] — Before state pill label (default: "RAW Log"). Concise 1–2 word label pinned inside the ungraded Before corner of the frame.
- [AFTER_LABEL] — After state pill label (default: "Golden 400"). Concise 1–2 word label pinned inside the color-graded After corner of the frame.
- [ACCENT_HEX] — Primary editorial accent hex (default: "#D97706"). Warm amber-gold highlight for active snap pills, orientation switcher, and focus ring.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/mobile-dual-photo-before-after-card in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/components/mobile-dual-photo-before-after-card?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/mobile-dual-photo-before-after-card · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
