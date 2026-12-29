# Magnifying Lens Macro Callout FX

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A pure-stage 60fps optical magnifying glass zoom and technical callout motion studio for [BRAND]. A circular glass-refraction loupe glides smoothly over a crisp procedural document titled [DOC_TITLE], locks onto [TARGET_FIGURE] with authentic 2x offscreen optical magnification, chromatic rim dispersion, and specular highlights, and extends an animated technical leader line revealing [CALLOUT_TITLE] and [ANNOTATION_COPY] — complete with Archival Paper and Dark Terminal themes, transparent alpha compositing, synthesized Web Audio optical aperture clicks, real 60fps WebM & 2x PNG export, and copyable Web / HyperFrames / Remotion code.

- Audience: Financial video essayists, investigative journalists, tech teardown creators, and motion designers looking for clean macro document callouts locally in the browser.
- Goal: Deliver a museum-grade, unobstructed 60fps optical lens callout animation filling the viewport on load, while neatly folding live editing, export, and code integration into a subtle floating bottom pill bar.
- Tone: Precision optical instrument craft, quiet editorial minimalism, razor-sharp tabular typography, and authoritative analytical clarity.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/newsreader (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build.sourcemap: false in vite.config.ts so the static bundle runs from any subpath with zero source maps.
  - Import @fontsource/newsreader/400.css, @fontsource/newsreader/600.css, @fontsource/newsreader/700.css, @fontsource/inter/400.css, @fontsource/inter/500.css, @fontsource/inter/600.css, @fontsource/jetbrains-mono/400.css, @fontsource/jetbrains-mono/500.css, and @fontsource/jetbrains-mono/600.css in src/main.tsx and map them to Tailwind font-serif, font-sans, and font-mono.
  - Store all default variables, document presets (Archival Financial Audit, Hardware Thermal Spec, Maritime Tariff Schedule), ledger table rows, and callout defaults in src/content.ts so swapping variables updates the offscreen filing, loupe target, and generated code snippets simultaneously.
  - Implement the deterministic 60fps Canvas 2D optics engine in src/engine/loupeRenderer.ts with an offscreen 2x crisp document renderer (src/engine/documentSheet.ts) and pure function renderLoupeFrame(ctx, width, height, dpr, timeSec, config) so live playback, timeline scrubbing, 2x PNG export, and 60fps WebM capture produce identical frame-accurate output.
  - Expose window.__vfRenderAt = (t: number) => void for deterministic frame verification and honor prefers-reduced-motion by pausing auto-playback at the signature 4.60s locked-loupe + extended-callout showcase frame while keeping full manual scrub and export working.

## Variables
- [BRAND] — Entity or audit desk name (default: "Veridian Holdings"). Fictional corporate entity or engineering lab printed in the archival filing masthead.
- [DOC_TITLE] — Document header title (default: "CONSOLIDATED MARGIN STATEMENT — PERIOD IV"). Primary filing or specification heading printed across the top of the document sheet (no calendar years).
- [TARGET_FIGURE] — Magnified key figure (default: "41.8%"). Primary numeric figure isolated inside the magnifying loupe and echoed in the callout card.
- [CALLOUT_TITLE] — Insight callout heading (default: "RECORD OPERATING MARGIN"). Short uppercase headline displayed inside the leader-line insight badge.
- [ANNOTATION_COPY] — Insight callout detail (default: "Expanded +640 bps across automated coastal terminals with flat overhead."). Concise single-sentence editorial insight explaining why the magnified metric matters.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/magnifying-lens-macro-callout-fx in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/magnifying-lens-macro-callout-fx?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/magnifying-lens-macro-callout-fx · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
