---
name: "Redacted Classified Dossier Reveal FX"
rounded: "none"
colors:
  archive_slate_desk: "#111214"
  manila_archival_paper: "#EFE9DB"
  carbon_typewriter_ink: "#141413"
  acid_highlighter_yellow: "#F4FF3B"
  rubber_stamp_vermilion: "#C8231D"
  midnight_terminal_ink: "#0B0D10"
  archival_graphite: "#5A5852"
  chroma_broadcast_green: "#00B140"
typography:
  typewriter_body_case_metadata: { family: "IBM Plex Mono", weights: [400, 500, 600, 700] }
  masthead_rubber_impact_stamp: { family: "Oswald", weights: [600, 700] }
  studio_controls_drawer_ui: { family: "Inter", weights: [400, 500, 600] }
spacing: "Full-viewport 100vw x 100vh lock with zero scrollbars; the 16:9 logical motion stage (1920x1080) fills 85%+ of viewport centered cleanly, framing a bold 1320x780 archival dossier card with generous brutalist margin rules, while the compact corner studio dock sits 16px inset from the bottom-right edge."
radius: "Strict brutalist print geometry: 2px razor-sharp archival paper corners, 0px rectangular redaction bars and rule lines, organic freeform chisel highlighter strokes, and 12px corner radius on the translucent studio control dock."
---

# Redacted Classified Dossier Reveal FX — Design System

## Overview
A pure studio-stage 60fps declassified document reveal studio featuring angled shear-peel redaction bars, organic textured chisel-tip highlighter brush strokes, heavy distressed rubber stamp slam with micro-recoil physics, Web Audio typewriter/marker/stamp foley, live bracketed redaction text editing, offline 60fps WebM and 2x PNG export, and copyable Web, HyperFrames, and Remotion code.

- Audience: Investigative documentary filmmakers, video essayists, editorial journalists, and motion designers creating crisp declassified document callouts without desktop compositing suites.
- Tone: Brutalist archival editorial tension: tactile manila dossier paper, harsh carbon-black censor bars, sharp monochrome typography, fluorescent marker pigment, and authoritative rubber-stamp impact.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Archive Slate Desk** `#111214` — Default matte studio desk backdrop framing the elevated Manila Archival Dossier sheet
- **Manila Archival Paper** `#EFE9DB` — Primary tactile paper surface of the default archival dossier sheet with cached procedural fiber grain
- **Carbon Typewriter Ink** `#141413` — Brutalist header dividers, crisp monospaced body typography, and solid black redaction censor bars
- **Acid Highlighter Yellow** `#F4FF3B` — Default organic chisel-tip highlighter ink rendered with multiply pigment saturation over revealed spans
- **Rubber Stamp Vermilion** `#C8231D` — Distressed brutalist rubber stamp border, heavy uppercase impact lettering, and radial dry-ink splatter flecks
- **Midnight Terminal Ink** `#0B0D10` — Alternate Midnight Intelligence Terminal document mode background with #1E232B tactical grid rules
- **Archival Graphite** `#5A5852` — Subordinate filing index annotations, margin line numbers, and micro-barcode details
- **Chroma Broadcast Green** `#00B140` — Broadcast chroma-key backdrop mode for compositing the floating dossier over documentary footage

## Typography
- **Typewriter Body & Case Metadata** — IBM Plex Mono (OFL), weights 400/500/600/700. Self-host the font files.
- **Masthead & Rubber Impact Stamp** — Oswald (OFL), weights 600/700. Self-host the font files.
- **Studio Controls & Drawer UI** — Inter (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Full-viewport 100vw x 100vh lock with zero scrollbars; the 16:9 logical motion stage (1920x1080) fills 85%+ of viewport centered cleanly, framing a bold 1320x780 archival dossier card with generous brutalist margin rules, while the compact corner studio dock sits 16px inset from the bottom-right edge.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% pure Canvas 2D procedural archival art: cached fibrous manila paper texture tile, twin binder hole-punch rings, angled corner metallic staple mark, brutalist monochrome filing barcode, angled shear-peel censor bars, deterministic bristle-edged chisel highlighter strokes, and distressed rubber stamp with procedural ink-void stippling and splatter droplets. Zero stock photos, zero real agency seals, zero calendar dates.

## Shapes
- Border radius: Strict brutalist print geometry: 2px razor-sharp archival paper corners, 0px rectangular redaction bars and rule lines, organic freeform chisel highlighter strokes, and 12px corner radius on the translucent studio control dock. (token: `none`)

## Components
- Full-Viewport 60fps Dossier Reveal Stage (Occupies 100vw x 100vh with zero top header, zero permanent sidebar, zero marketing copy, and zero footer. Scales cleanly across 1440x900 desktop and 390x844 mobile viewports while occupying 85%+ of available space with zero horizontal overflow.)
- Corner Transport & Beat Scrubber Dock (Pinned 16px inset from the bottom-right corner on desktop and gracefully docked at the bottom edge on 390px mobile without overlapping the dossier sheet.)
- Collapsible Dossier & Ink Customization Drawer (356px floating dark brutalist glass drawer docked above the bottom-right toolbar (responsive bottom sheet on mobile) with live zero-latency Canvas updates.)
- Offline 60fps WebM & 2x PNG Export Panel (Compact floating action popover anchored above the bottom-right dock displaying format badges and live recording progress bar.)
- Copyable Web / HyperFrames / Remotion Code Drawer (460px floating dark monospace code card anchored above the bottom-right dock (responsive sheet on mobile) with tab switcher and internal scroll.)

## Do's and Don'ts
- Don't: Do NOT include any calendar dates, four-digit years, or copyright stamps anywhere on the dossier masthead, file reference, stamp, UI chrome, or exported artwork.
- Don't: Do NOT use real government agency names, seals, classified leaks, media outlets, video platforms, or proprietary editing software brand names anywhere in copy, code, or comments.
- Don't: Do NOT add a top navigation bar, permanent side panel, marketing paragraphs, feature cards, or footer — keep the pure studio stage presentation with controls folded into a bottom-right data-vf-stage-chrome container.
- Don't: Do NOT render an empty or blank stage on frame 0 (t = 0.00s); the full dossier sheet with crisp solid redaction bars must appear immediately on load.
- Don't: Do NOT load external CDN fonts, scanned paper JPEGs, remote audio files, or external scripts — bundle all fonts via Fontsource and synthesize all textures, brush strokes, and Web Audio foley locally with zero network requests.
- Don't: Do NOT enable source maps in production (build.sourcemap must be false) and always set Vite base: './'.
- Don't: Do NOT use non-deterministic Math.random() inside renderAt(t); all paper grain tiles, bristle jitter, stamp stippling, and ink splatters must use seeded deterministic PRNG for frame-exact scrubbing and WebM export.
- Don't: Do NOT mention VibeFather or any third-party template marketplace anywhere inside the generated app.

## Motion
- 8.00-second seamless deterministic timeline (480 frames at 60fps) driven strictly by pure renderAt(t) math with seeded procedural brush bristle and splatter offsets.
- Frame 0 (t = 0.00s) displays the complete Manila Archival Dossier sheet centered and crystal-clear with masthead, brutalist rules, paragraph lines, and solid black censor bars covering all four target phrases — never blank on load.
- 0.00s-0.75s: Subtle documentary inspection beat with blinking monospace cursor beside the case index and gentle micro-zoom drift onset.
- 0.75s-3.45s: Staggered shear-peel redaction reveals across all four bracketed phrases (~0.62s cadence); each black censor bar retracts cleanly left-to-right along a 12-degree angled shear edge with a crisp bevel glint, triggering a Web Audio mechanical typewriter clack while subtle macro camera zoom drifts smoothly from 1.00x to 1.045x.
- 3.55s-5.35s: Organic chisel-tip highlighter ink sweeps smoothly across the revealed keywords with deterministic irregular bristle edges, 18-degree slanted felt tip ends, multiply pigment bleed over the carbon text, and synchronized Web Audio felt-marker paper-scrape swish.
- 5.45s-6.15s: The distressed vermilion rubber stamp ([STAMP_TEXT]) slams downward from 2.4x overhead scale at t = 5.65s, firing a punchy Web Audio stamp thump, triggering a 0.28s damped micro-recoil camera shake (+/-4px), and scattering 18 seeded dry-ink splatter flecks around its double-rule frame.
- 6.15s-7.45s: Clean dramatic hold showing the fully declassified, neon-highlighted, and stamped dossier for effortless reading and 2x PNG capture.
- 7.45s-8.00s: Brisk monochrome shutter reset slides fresh censor bars back into place so looping playback and exported WebM clips repeat seamlessly.
- Respect prefers-reduced-motion by pausing autoplay on load at the iconic peak showcase keyframe (t = 6.50s showing all four phrases revealed, highlighted with organic fluorescent brush strokes, and stamped with DECLASSIFIED) while keeping manual scrubbing and export fully functional.

## Imagery
100% pure Canvas 2D procedural archival art: cached fibrous manila paper texture tile, twin binder hole-punch rings, angled corner metallic staple mark, brutalist monochrome filing barcode, angled shear-peel censor bars, deterministic bristle-edged chisel highlighter strokes, and distressed rubber stamp with procedural ink-void stippling and splatter droplets. Zero stock photos, zero real agency seals, zero calendar dates.

## Tone
Brutalist archival editorial tension: tactile manila dossier paper, harsh carbon-black censor bars, sharp monochrome typography, fluorescent marker pigment, and authoritative rubber-stamp impact.

---
— Prompt by VibeFather · https://vibefather.ai/t/redacted-classified-dossier-reveal-fx · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
