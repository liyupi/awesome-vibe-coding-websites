# Redacted Classified Dossier Reveal FX

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A pure studio-stage 60fps declassified document reveal studio featuring angled shear-peel redaction bars, organic textured chisel-tip highlighter brush strokes, heavy distressed rubber stamp slam with micro-recoil physics, Web Audio typewriter/marker/stamp foley, live bracketed redaction text editing, offline 60fps WebM and 2x PNG export, and copyable Web, HyperFrames, and Remotion code.

- Audience: Investigative documentary filmmakers, video essayists, editorial journalists, and motion designers creating crisp declassified document callouts without desktop compositing suites.
- Goal: Enable creators to author, scrub, audition, and export transparent or paper-textured 60fps document redaction reveals offline in the browser, or copy deterministic composition code straight into their pipeline.
- Tone: Brutalist archival editorial tension: tactile manila dossier paper, harsh carbon-black censor bars, sharp monochrome typography, fluorescent marker pigment, and authoritative rubber-stamp impact.

## Stack
- Framework: Vite 5 + React 18 + TypeScript + Canvas 2D
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/ibm-plex-mono (OFL-1.1), @fontsource/oswald (OFL-1.1), @fontsource/inter (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build.sourcemap: false in vite.config.ts so dist/ works cleanly from any static subpath with zero source maps.
  - Import @fontsource/ibm-plex-mono (400, 500, 600, 700), @fontsource/oswald (600, 700), and @fontsource/inter (400, 500, 600) locally in src/main.tsx and await document.fonts.ready before painting or exporting the Canvas.
  - Keep default variables, bracketed [[redacted]] paragraph text parser, highlight ink swatches, Manila Archival and Midnight Terminal theme palettes, stamp presets, and code-export templates centralized in src/content.ts.
  - Implement the complete 60fps animation as a pure deterministic function renderAt(ctx, timeSec, config, width, height) in src/engine/renderDossier.ts covering an 8.00-second cycle (480 frames at 60fps), including cached procedural paper-fiber texture tiles, deterministic word-wrapped span layout for [[redacted]] tokens, angled shear-peel censor bar geometry, seeded organic chisel-tip brush stroke paths, distressed rubber stamp rendering with damped recoil shake and radial ink splatter dots.
  - Implement pure Web Audio API foley synthesis in src/audio/dossierFoley.ts producing mechanical typewriter shear clacks, bandpass-filtered felt-marker paper swishes, and punchy low-frequency rubber-stamp impact thumps with zero external audio files; unlock AudioContext strictly on user gesture.
  - Implement offline 3840x2160 2x PNG export (honoring transparent alpha outside the dossier sheet when Alpha backdrop is active) and deterministic 1920x1080 60fps WebM export via canvas.captureStream(60) + MediaRecorder (preferring VP9 with safe fallback and live frame progress counter) in src/engine/exporter.ts.

## Variables
- [BRAND] — Archive or bureau name (default: "NORTHERN MARITIME ARCHIVE"). Fictional issuing archive printed in bold condensed uppercase across the dossier masthead.
- [CASE_REF] — Case file index code (default: "FILE REF: K-409-B // CLEARANCE IV // SET 07"). Alphanumeric archive reference strip — use filing codes only, never calendar dates or years.
- [SUBJECT] — Dossier subject heading (default: "DEEP-WATER ACOUSTIC RELAY AUDIT"). Investigative subject line rendered beneath the brutalist classification rule.
- [STAMP_TEXT] — Rubber stamp label (default: "DECLASSIFIED"). Uppercase impact stamp slammed onto the dossier margin during the climax beat.
- [HIGHLIGHT_HEX] — Highlighter marker ink hex (default: "#F4FF3B"). Fluorescent chisel-tip marker color sweeping across the revealed redacted spans.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/redacted-classified-dossier-reveal-fx in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/redacted-classified-dossier-reveal-fx?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/redacted-classified-dossier-reveal-fx · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
