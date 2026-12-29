# Kinetic Text Scramble Reveal FX

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A zero-chrome deep obsidian precision studio stage showcasing a frontier-SaaS character matrix cipher decode headline animation with a luminous emerald cursor sweep, monospace-to-display-sans glyph lock-in, hover rescramble ripples, deterministic 60fps window.__vfRenderAt(t) playback, offline 60fps WebM and 2x PNG export, and copyable Web, HyperFrames, and Remotion code.

- Audience: Developer-tool founders, front-end engineers, product designers, and motion editors who want a crisp, immediately reusable cipher-decode headline effect for landing pages or product videos.
- Goal: Deliver an ultra-clean, razor-sharp kinetic decode headline block that reads with instant authority and active scan motion at t=0, reacts crisply to hover and click, and exports effortlessly to code or video.
- Tone: Technical, crisp, high-precision, modern dark-mode frontier SaaS.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/space-grotesk (OFL), @fontsource/inter (OFL), @fontsource/jetbrains-mono (OFL)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build: { sourcemap: false } so static assets resolve cleanly from any relative subpath without source maps.
  - Import self-hosted @fontsource/space-grotesk (600, 700), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx and await document.fonts.ready before initial canvas metrics measurement.
  - Centralize default brand label, pipe-separated headline sequence, eyebrow tag, cipher charsets, color palettes, and timing defaults in src/content.ts so every live change reflects across the stage and code tabs.
  - Render the complete kinetic stage directly on a full-viewport HiDPI HTML5 Canvas 2D (devicePixelRatio capped at 2) so live rendering, deterministic window.__vfRenderAt(t) stepping, 2x PNG snapshots, and 60fps MediaRecorder WebM recordings are 100% pixel-identical with zero font or DOM drift.
  - Use a pure deterministic hash function hashGlyph(phraseIdx, charIdx, tick) for scramble character selection so seeking to any timestamp t via window.__vfRenderAt(t) produces exact frame-reproducible glyphs every time.
  - Expose window.__vfRenderAt = (t: number) => void on mount to step the seamless 7.5-second 3-headline loop to any exact second t and synchronously draw the frame.
  - Provide local browser export inside the corner chrome drawer: crisp 2x PNG via canvas.toBlob('image/png') and watermark-free 60fps WebM via canvas.captureStream(60) + MediaRecorder stepping cleanly through one full deterministic loop.

## Variables
- [BRAND] — Fictional product or studio identifier in the micro-telemetry line (default: "SYNTHWAVE CORE"). Short uppercase technical brand mark (avoid real brand names).
- [HEADLINES] — Pipe-separated sequence of 2-4 concise display headlines to cycle and decode (default: "DEPLOY AT LIGHT SPEED | ZERO LATENCY INFERENCE | PRECISION BY DESIGN"). Keep each headline 18-26 characters so it breaks cleanly into 1-2 bold centered lines.
- [EYEBROW_LABEL] — Compact uppercase technical status badge above the headline (default: "STREAM LOCKED · 60FPS CIPHER"). Short monospace status tag displayed quietly above the decode zone.
- [ACCENT_HEX] — Primary decode laser caret and active cipher glyph glow color (default: "#10B981"). Signature emerald green or electric neon accent for the scanning cursor.
- [SECONDARY_HEX] — Secondary harmonic highlight for specular flash and subtle scan bloom (default: "#34D399"). Brighter luminous tint paired with ACCENT_HEX at the active decode boundary.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/kinetic-text-scramble-reveal-fx in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

## Design
### Colors
- Deep Obsidian `#06080D` — Pure uniform full-viewport studio stage background
- Titanium White `#F8FAFC` — Crisp decoded Space Grotesk display characters after lock-in
- Emerald Signal `#10B981` — Primary luminous vertical cursor sweep beam and active cipher glyphs
- Mint Incandescent `#6EE7B7` — High-intensity lock-in flash halo and bright core of the scanning caret
- Cipher Slate `#334155` — Dimmed pre-decode placeholder glyph matrix and subtle 12px corner reticle brackets
- Graphite Panel `#0E131D` — Floating corner chrome pill and expanded Customize/Code popover surface
- Steel Border `#1E293B` — Crisp 1px borders separating controls, tabs, and code view inside the drawer

### Typography
- Locked Display Headline: Space Grotesk (OFL), weights 600/700
- Cipher Matrix & Telemetry Mono: JetBrains Mono (OFL), weights 400/500/600
- Floating Chrome UI Sans: Inter (OFL), weights 400/500/600

### Layout & motion
- Spacing: Pure uniform 100vw x 100vh obsidian stage with generous optical negative space. Centered typography zone occupies max-width 1120px (with 24px horizontal padding on 390px mobile) framed subtly by four delicate 12px corner hairline brackets around the decode field. Floating corner chrome pill sits fixed 16px inset from bottom-right.
- Radius: Full-bleed borderless canvas stage; subtle 6px radius on the micro status pill; 9999px capsule radius on the bottom-right chrome pill; 16px radius on the expanded popover drawer.
- Motion: Deterministic 7.5s seamless 3-headline loop (2.5s per phrase) exposed via window.__vfRenderAt(t) with a phase offset so t=0 opens mid-heroic-decode (~72% through phrase 1's decode wave: leading words locked crisp in Space Grotesk titanium white, glowing emerald cursor bar sweeping through the final word, remaining glyphs actively decoding in bright JetBrains Mono cipher characters).
- Motion: Per-phrase choreography: 0.0s-1.15s crisp left-to-right cipher decode wave with an emerald vertical beam + trailing radial bloom (each character cycles through seeded ASCII/hex symbols at 28Hz for 180ms before snapping into display sans with a 200ms mint-to-white chromatic flash), 1.15s-2.15s razor-sharp locked hold with subtle traveling specular sheen and live blinking terminal cursor, 2.15s-2.50s brisk outward de-cipher sweep preparing the next phrase.
- Motion: Interactive hover rescramble: hovering any glyph fires a smooth localized 4-character cipher ripple around the pointer that settles cleanly back into crisp display sans over 360ms; clicking anywhere on the headline triggers an immediate full-width emerald scan replay.
- Motion: 220ms cubic-bezier(0.22, 1, 0.36, 1) transitions on the floating Customize, Export, and Code drawer.
- Motion: prefers-reduced-motion: holds cleanly at the crisp illuminated t=0 showcase frame while keeping hover feedback, manual scrubbing, and local export fully interactive.
- Imagery: 100% crisp 2D canvas vector typography, luminous radial/linear gradient scan beams, delicate 1px corner registration ticks, and subtle synchronized monospace progress bar drawn purely in code. Zero external images or SVG downloads.

## Pages & Sections
### [BRAND] — Kinetic Text Scramble Reveal FX (`index.html`)
1. **Pure Obsidian Stage & Cipher Decode Typography Canvas** — A full-viewport 100vw x 100vh uniform deep obsidian (#06080D) studio stage with zero headers, sidebars, marketing paragraphs, or footers. Centered with unmistakable architectural precision is the bold two-line display headline cycling across [HEADLINES] ('DEPLOY AT LIGHT SPEED' / 'ZERO LATENCY INFERENCE' / 'PRECISION BY DESIGN'). Above the headline sits a quiet whisper-thin monospace status indicator ('[EYEBROW_LABEL]') with a pulsing emerald dot; framing the headline bounding box are four razor-thin 12px slate registration corner marks that give the motion piece instant technical gravitas without clutter. As the luminous emerald scanning cursor glides across the headline, monospace cipher glyphs (#, /, 0, 1, A-F, <, >, +, =) snap into razor-sharp Space Grotesk 700 titanium white letters with a crisp mint lock-in flare and zero horizontal jitter because every character cell is anchored to exact pre-measured display advances. Beneath the headline sits a sleek minimal monospace telemetry strip showing [BRAND], live decode percentage readout (e.g. 'DECODE 74%'), and subtle clickable phrase selector ticks. Hovering the cursor across any word locally scrambles and re-decodes the touched characters; clicking triggers a tactile replay wave.
   Layout: Fixed 100vw x 100vh full-bleed canvas container on #06080D (overflow hidden, touch-action: none). Responsive font scaling (clamp equivalent computed per viewport width from 84px on 1440px desktop down to 36px on 390px mobile) guarantees balanced 2-line composition with zero clipping or horizontal overflow.
   Motion: 60fps requestAnimationFrame loop bound to deterministic renderAt(t) plus per-character hover excitation array decaying smoothly at 60fps. At t=0, the opening headline is already ~72% decoded with the emerald scan bar actively illuminating the final word so the first frame bursts with readable kinetic identity.
2. **Floating Corner Stage Chrome Pill & Drawer** — A single minimal floating wrapper fixed 16px inside the bottom-right corner carrying the mandatory data-vf-stage-chrome attribute on its outermost container. Collapsed by default into a compact dark translucent capsule (#0E131D/92 with 1px #1E293B border) containing: Play/Pause toggle, Replay icon button, compact interactive scrubber bar with monospace timestamp ('00.0s / 07.5s'), 'Customize' button, 'Code' button, and 'Export' button. Expanding 'Customize' opens a clean 332px floating popover above the pill with live inputs for [HEADLINES] (multi-line or pipe-separated), [BRAND], [EYEBROW_LABEL], cipher charset selector (Technical ASCII / Hex Matrix / Binary Stream / Minimal Punctuation), 4 precision color presets (Emerald Signal / Cobalt Ice / Amber Terminal / Violet Flux) plus custom hex pickers, sliders for Decode Speed (0.25x-2.0x) and Scramble Density, a Reset Defaults button, and subtle optional [CREDIT] link in the drawer footer. Expanding 'Export' offers watermark-free 60fps WebM export (captures one deterministic full headline cycle with live progress readout) and crisp 2x PNG frame snapshot. Expanding 'Code' opens a clean tabbed viewer with ready-to-copy Web (standalone React + Canvas TSX), HyperFrames (deterministic renderAt(t) HTML/JS block), and Remotion (useCurrentFrame TSX component) code pre-populated with the user's live headlines, charset, and colors plus a Copy button with check feedback.
   Layout: Fixed bottom: 16px; right: 16px; z-index: 50; max-width: calc(100vw - 32px) with attribute data-vf-stage-chrome. Popover opens 10px above the capsule with max-height min(74vh, 560px) and clean internal scroll.
   Motion: Popover transitions smoothly in 220ms cubic-bezier(0.22, 1, 0.36, 1); dragging the scrubber updates window.__vfRenderAt(t) at 60fps for frame-accurate cipher inspection.

## Assets
- image: 100% procedural HTML5 Canvas 2D vector typography, glowing emerald scan beams, and precision hairline registration ticks. Zero external image assets.
- icon: lucide-react (ISC license) for minimal 14px-16px transport, replay, sliders, export, code, and copy icons inside the floating stage chrome.
- font: Self-hosted OFL fonts via @fontsource/space-grotesk, @fontsource/jetbrains-mono, and @fontsource/inter imported in src/main.tsx. Zero external font CDN requests.

## Don'ts
- No permanent top navigation bars, sidebars, marketing paragraphs, pricing cards, or footers surrounding the stage.
- Never omit data-vf-stage-chrome on the outermost bottom-right floating controls wrapper and its popover drawer.
- Never start at t=0 with blank text or 100% illegible scrambled characters; open mid-decode (~72% decoded) so both the crisp headline and active emerald decode caret are immediately unmistakable.
- Never use unsupported Unicode symbols or emoji in the cipher charset that can render as missing-glyph tofu boxes; stick to clean ASCII/hex/technical symbols supported by JetBrains Mono.
- No external CDN fonts, external image URLs, third-party scramble libraries, backend calls, analytics, or source maps in dist/.
- Never mention real brands, competitor names, or calendar years in headlines, code snippets, or labels.
- Never open the Customize, Export, or Code popover by default on initial page load.

---
— Prompt by VibeFather · https://vibefather.ai/t/kinetic-text-scramble-reveal-fx · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
