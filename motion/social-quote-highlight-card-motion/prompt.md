## PURE MINIMALIST 60FPS MOTION STAGE (HIGHEST-PRIORITY VISUAL & ARCHITECTURE DIRECTIVE)
- **Full-Viewport Pure Cinema Stage**: On initial load (both 1440×900 desktop and 390×844 mobile), fill the 100dvh viewport with pure crisp gallery porcelain (#FAFAFA) full-bleed stage so the kinetic editorial quote card & chisel-tip marker highlight command 75%+ of the frame and showcase the live looping 60fps motion canvas dead-center at generous full-bleed scale (taking 75%+ of the viewport with crisp framing).
- **Zero Permanent Editor Chrome on Initial Paint**: Do NOT render a permanent top toolbar, do NOT render a permanent right inspector sidebar, do NOT render a heavy bottom timeline deck, and do NOT render any footer or "Template by VibeFather" text on initial load. Let the pure 60fps animation breathe and captivate immediately!
- **Ultra-Clean Collapsible Floating Corner Controls**: Place ONE sleek, low-profile floating translucent pill in the bottom-right corner (`Play/Pause`, `Controls`, `Export`, `Code`, <= 40px tall, collapsed by default). Clicking `Controls / Export` opens a sleek floating glass popover with aspect switcher (`16:9 / 9:16 / 1:1 / Alpha`), copy/theme/color inputs, gesture-gated SFX toggle, `Export 60fps WebM`, and `Export 2x PNG`; clicking `Code` opens the slide-over drawer with 1-click copy tabs for `HTML+GSAP (HyperFrames)`, `Remotion TSX`, and `React Motion` (zero external CDN links).

---

# Social Quote Highlight Card Motion

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A standalone atomic 60fps editorial motion studio for [BRAND] focused on an animated marker-pen highlight text reveal and author quote card featuring [QUOTE_TEXT] attributed to [AUTHOR_NAME] ([AUTHOR_ROLE]) with badge [EPISODE_TAG]. Users edit highlighted phrases live via inline ==phrase== markup, swap editorial themes, marker stroke styles, and card layouts, switch between 16:9, 9:16, 1:1, and transparent Alpha frames, scrub a deterministic 60fps timeline, export real offline 60fps WebM video or 2x transparent PNG snapshots, and copy clean HTML+GSAP, Remotion TSX, or React Motion code.

- Audience: Podcast hosts, video essayists, newsletter editors, social reel creators, and design engineers who drop animated editorial pull-quotes into videos and social clips.
- Goal: Auto-play a tactile, print-grade 60fps marker highlight quote card animation immediately on load while offering intuitive live copy and color editing, real offline WebM/PNG export, and CDN-free multi-engine code generation with zero backend.
- Tone: Tactile printroom editorial precision, kinetic highlighter energy, high-contrast magazine typography, zero marketing clutter.

## Stack
- Framework: Vite 6 + React 19 + TypeScript
- Styling: Tailwind CSS 4
- Libraries: lucide-react (ISC), @tailwindcss/vite (MIT), @fontsource/fraunces (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './', plugins: [react(), tailwindcss()], and build: { sourcemap: false, outDir: 'dist' }.
  - Import @fontsource/fraunces (500, 600, 700), @fontsource/plus-jakarta-sans (400, 500, 600, 700), and @fontsource/jetbrains-mono (400, 500, 600, 700) in src/main.tsx and await document.fonts.ready before measuring Canvas 2D serif typography and word-wrap boxes.
  - Organize the workspace into 18 clean modular TypeScript and React files: src/content.ts, src/types.ts, src/engine/quoteParser.ts, src/engine/paperTexture.ts, src/engine/markerStroke.ts, src/engine/quoteRenderer.ts, src/engine/presets.ts, src/engine/audioSynth.ts, src/engine/exporter.ts, src/engine/codeSnippets.ts, src/components/StudioHeader.tsx, src/components/CinemaStage.tsx, src/components/TransportBar.tsx, src/components/QuoteCopyEditor.tsx, src/components/StyleControls.tsx, src/components/InspectorPanel.tsx, src/components/CodePanel.tsx, and src/components/StudioFooter.tsx.
  - Implement a pure deterministic Canvas 2D compositor renderQuoteCardFrame(ctx, width, height, t, state) keyed strictly to normalized progress t in [0, 1], parsing inline ==highlight== tokens across auto-wrapped serif lines, drawing chisel-tip fluorescent marker sweeps with seeded organic edge taper, subtle paper grain, oversized quotation glyph, author monogram badge, and live voice-bar waveform — ensuring exact parity across 60fps live playback, frame scrubbing, Alpha transparency (alpha=0), 2x PNG capture, and single-pass 60fps WebM export.
  - Centralize all default variables, quote presets, theme palettes, marker style options, and export filename prefixes in src/content.ts so editing [BRAND], [QUOTE_TEXT], [AUTHOR_NAME], [AUTHOR_ROLE], or [EPISODE_TAG] updates the live stage, controls, and copyable code snippets cohesively.

## Variables
- [BRAND] — Editorial motion studio brand (default: "QuillMark"). Short invented studio name shown in the top bar and export filename prefix.
- [QUOTE_TEXT] — Quote copy with ==highlight== spans (default: "Great interfaces never shout; they ==clear the noise== so the ==one idea that matters== lands in half a second."). Wrap up to three phrases in ==double equals== to animate marker-pen highlights across them.
- [AUTHOR_NAME] — Fictional speaker or author name (default: "Maren Lindholm"). Invented author name rendered in the attribution lockup.
- [AUTHOR_ROLE] — Author title and show or publication (default: "Principal Systems Designer · Signal & Form Podcast"). Invented role and fictional podcast, essay, or studio name.
- [EPISODE_TAG] — Editorial issue or episode tag (default: "EP. 42 · DESIGN CRAFT"). Short uppercase capsule label above the quote card (no calendar years or dates).
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/social-quote-highlight-card-motion in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

## Design
### Colors
- Printroom Midnight `#0B0E18` — Primary studio surround backdrop and deep stage well matting
- Editorial Slate `#141928` — Sticky top instrument bar, docked playhead transport bar, and inspector panel surface
- Rule Hairline `#252E45` — Crisp 1px structural borders, segmented dividers, and timeline track edges
- Archival Cream `#FAF4E6` — Primary floating paper quote card sheet inside the default Printroom Acid stage theme
- Cobalt Ink `#141D3D` — High-contrast Fraunces display quote typography and author lockup ink on archival paper
- Acid Chartreuse `#D9FF3F` — Signature chisel-tip fluorescent highlighter marker sweep behind ==highlighted== phrases and active primary export accent
- Signal Vermilion `#FF4D2E` — Oversized sculptural quotation glyph, corner registration pips, live voice-waveform bars, and editorial rule accent
- Studio Chalk `#F1F5FF` — Primary studio chrome labels, button text, and active telemetry readouts
- Editorial Pewter `#8B96B2` — Secondary field labels, monospace timestamps, and keyboard shortcut hints

### Typography
- Display Quote Serif & Oversized Quotation Mark: Fraunces (OFL), weights 500/600/700
- Studio UI Controls & Author Attribution: Plus Jakarta Sans (OFL), weights 400/500/600/700
- Episode Badges, Timecode & Code Drawer: JetBrains Mono (OFL), weights 400/500/600/700

### Layout & motion
- Spacing: Balanced darkroom editorial workspace: 56px top instrument bar, generous centered canvas well with 16px stage surround padding (12px on mobile), 64px docked playhead console underneath, and a 376px right-hand copy and style parameter deck.
- Radius: Tactile print-studio geometry: 16px floating quote card sheet inside the canvas (with optional crisp editorial corner crop ticks), 12px stage well and inspector cards, 8px swatches and segmented controls, and 999px waveform bars and playhead thumb.
- Motion: Deterministic normalized clock t in [0, 1] across user-configurable duration (default 4.5s at 60fps = 270 frames) with smooth seamless looping.
- Motion: Phase 1 — Card Entrance & Registration Lock (t 0.00 to 0.16): The archival quote card lifts gently into frame with damped spring easing (scale 0.94 to 1.00, 18px upward glide, layered drop shadow bloom) while four corner editorial crop marks and the [EPISODE_TAG] capsule snap crisply into place.
- Motion: Phase 2 — Oversized Quote Mark & Kinetic Line Reveal (t 0.14 to 0.34): The sculptural Signal Vermilion quotation glyph sweeps in from the upper left while each auto-wrapped Fraunces serif quote line rises smoothly out of clean line masks with staggered 40ms cadence.
- Motion: Phase 3 — Chisel-Tip Marker Highlight Sweeps (t 0.34 to 0.68): Each ==highlighted== phrase receives a sequential left-to-right fluorescent Acid Chartreuse marker sweep drawn with an 18-degree slanted chisel nib, subtle seeded pressure undulation along top and bottom ink edges, slight edge ink buildup, fine horizontal felt-fiber streaks, and a crisp leading nib highlight gleam. Multi-line highlighted phrases hand off smoothly from line end to next line start.
- Motion: Phase 4 — Author Attribution & Live Voice Waveform (t 0.66 to 0.86): The hairline divider draws left-to-right beneath the quote, revealing the procedural duotone monogram avatar, [AUTHOR_NAME], [AUTHOR_ROLE], and an 11-bar Signal Vermilion audio waveform pulsing organically with deterministic harmonic phases.
- Motion: Phase 5 — Editorial Hold & Loop Reset (t 0.86 to 1.00): A crisp poised reading hold followed by a gentle 0.06 opacity/lift boundary settle prepares a clean loop seam for 60fps WebM recordings.
- Motion: Prefers-reduced-motion: pauses automatically at hero showcase frame t = 0.84 on load so the full quote card, completed Acid Chartreuse chisel-tip highlights, oversized Signal Vermilion quote mark, and author lockup with waveform are immediately crisp without forced motion.
- Imagery: 100% procedural Canvas 2D printroom artwork: cached offscreen fine archival paper grain texture, editorial corner registration crop marks, sculpted vector quotation glyph, realistic chisel-tip fluorescent marker sweeps with multi-pass fiber strokes, geometric duotone monogram emblem, animated voice waveform bars, and CSS alpha checkerboard — zero stock images or external bitmaps.

## Pages & Sections
### [BRAND] — Social Quote Highlight Card Motion Studio (`index.html`)
1. **Top Editorial Instrument Bar** — Left: original inline SVG geometric chisel-nib emblem + [BRAND] wordmark + subtle mono pill 'QUOTE MOTION · 60FPS'. Center: segmented aspect & alpha switcher ('16:9', '9:16', '1:1', 'Alpha') displaying exact export dimensions (1280×720, 720×1280, 1080×1080). Right: quick Light/Dark Stage Theme toggle pill, immediately visible procedural Web Audio SFX mute/unmute toggle (felt-tip marker swoosh + warm settle chime, muted by default), 'PNG 2x' snapshot button, high-contrast Acid Chartreuse 'Export WebM' primary button with live single-pass progress indicator, and 'Code' tab shortcut.
   Layout: Sticky 56px instrument bar on #141928 with 1px #252E45 bottom hairline. Clean single row on 1440px desktop; compacts gracefully into a crisp two-row header (brand + export actions on top, scrollable aspect pills beneath) on 390px mobile with zero horizontal overflow.
   Motion: 120ms tactile border highlight on hover, subtle press detent, and live smooth recording fill inside Export WebM.
2. **Centered 60fps Cinema Stage** — Hero centerpiece: a razor-sharp high-DPI HTML5 Canvas continuously rendering the animated editorial quote card inside a generous darkroom frame. Displays the floating Archival Cream paper sheet with subtle fiber grain and crisp corner registration ticks, the [EPISODE_TAG] monospace capsule, oversized Signal Vermilion quotation glyph, Fraunces display serif rendering of [QUOTE_TEXT] with animated Acid Chartreuse chisel-tip marker sweeps behind every ==highlighted== phrase, hairline divider, code-drawn duotone monogram badge, [AUTHOR_NAME], [AUTHOR_ROLE], and animated Signal Vermilion voice-waveform bars. Dynamically adapts typography scale, card proportions, and safe margins across 16:9 widescreen, 9:16 vertical reel, and 1:1 square formats, and clears cleanly to alpha=0 over a subtle dark checkerboard in 'Alpha' mode for drag-and-drop video overlays.
   Layout: Primary center-left canvas well (~68% width on 1440px desktop, full width on 390px mobile) on #0B0E18 with faint technical framing guides and zero canvas clipping at any aspect ratio. Clicking the stage toggles play/pause.
   Motion: Locked 60fps requestAnimationFrame loop keyed purely to deterministic t in [0, 1]; instant pointer scrubbing via timeline and reduced-motion pause at showcase frame t = 0.84.
3. **Playhead Transport & Phase Timeline** — Play/Pause button, Step Back (-1f) and Step Forward (+1f) frame-steppers, Restart button, scrubbable timeline track annotated with four clear motion phase markers ('CARD IN', 'TYPE REVEAL', 'MARKER SWEEP', 'AUTHOR LOCK'), glowing chartreuse-vermilion playhead handle, live monospace frame counter ('F 226 / 270 · 3.77s · 60FPS'), Loop toggle, and playback speed pills ('0.5×', '1×', '1.5×'). Keyboard shortcuts: Space (play/pause), Left/Right arrows (step 1 frame), R (restart), M (mute/unmute Web Audio SFX).
   Layout: Docked directly below the Cinema Stage on #141928 with 1px #252E45 border and >= 44px touch targets on 390px mobile.
   Motion: Strict 60fps playhead lock with the Canvas compositor; dragging the scrubber lets creators inspect every chisel-nib highlight pixel.
4. **Quote Copy, Marker & Theme Parameter Deck** — Right-hand tabbed inspector ('Controls' | 'Code'). Under 'Controls': (1) Editorial Scenario Presets ('Design Craft Podcast', 'Engineering Manifesto', 'Editorial Essay', 'Founder Note') swapping quote copy, highlight phrases, and fictional author metadata in one click; (2) Quote Textarea with an inline helper note explaining ==highlight== markup plus a 'Wrap Selection' quick button that wraps selected words in ==...== automatically, alongside live inputs for [AUTHOR_NAME], [AUTHOR_ROLE], and [EPISODE_TAG]; (3) Stage Theme Switcher ('Printroom Acid', 'Nocturne Neon', 'Sunset Editorial', 'Cobalt Monograph') plus direct Highlight Ink Swatches (Acid Chartreuse #D9FF3F, Electric Cyan #00E5FF, Solar Amber #FFB800, Hot Coral #FF5C77, Soft Lilac #C084FC); (4) Card Layout pills ('Editorial Sheet', 'Lower-Third Pullout', 'Bold Poster') and Marker Stroke Style pills ('Chisel Felt', 'Double Swipe', 'Underline Brush', 'Boxed Pill'); (5) Fine-tuning sliders and toggles: Marker Sweep Speed (0.6× to 1.8×), Duration (3.0s to 6.5s, default 4.5s), Quote Font Scale, Paper Grain toggle, and Voice Waveform toggle; (6) Reset Studio button.
   Layout: 376px scrollable right inspector on desktop (>= 1024px) styled on #141928 with structured compact fieldsets; stacks cleanly beneath the transport bar on 390px mobile.
   Motion: Instant zero-latency Canvas 2D redraw on every keystroke, swatch pick, or slider drag.
5. **Multi-Engine Copyable Code Drawer** — Inside the 'Code' tab, dynamically generates three self-contained production snippets synchronized to the active quote copy, parsed highlight spans, author details, chosen color theme, marker style, layout preset, and duration: 'HTML + GSAP' (semantic editorial quote card HTML/CSS + ES module importing gsap from local 'gsap' package with deterministic progress timeline), 'Remotion TSX' (frame-accurate component importing useCurrentFrame, interpolate, spring, AbsoluteFill from 'remotion'), and 'React Motion' (component importing motion from 'motion/react' with staggered scaleX chisel marker sweep and spring entrance). Includes one-click 'Copy Code' button, copied confirmation badge, monospace line numbers, and local syntax coloring — strictly zero external CDN URLs.
   Layout: Deep #0B0E18 code well in JetBrains Mono with segmented engine switcher across the top, clean horizontal scroll, and sticky Copy action.
   Motion: 150ms segmented tab pill glide and crisp copied-badge transition.
6. **Offline WebM/PNG Exporter & Minimal Footer** — Zero-backend browser media exports wired to the top bar: (1) 'Export WebM' executes a deterministic single pass from t = 0 to t = 1 at locked 60fps via canvas.captureStream(60) and MediaRecorder (probing video/webm;codecs=vp9, video/webm;codecs=vp8, then video/webm with clean user notice if unsupported), rendering live percent/frame progress and downloading '[brand-slug]-quote-highlight.webm'; (2) 'PNG 2x' draws the active scrubbed frame t onto a 2x high-DPI offscreen canvas (preserving clean transparent alpha=0 in Alpha mode) and downloads '[brand-slug]-quote-highlight-2x.png'. Compact 36px footer strip lists keyboard shortcuts ('Space Play · ←/→ Step · R Reset · M Audio'), a clean href='#' reset anchor, and optional [CREDIT] attribution.
   Layout: Non-blocking floating bottom-left status toast positioned cleanly above the 36px #0B0E18 footer bordered by a 1px #252E45 hairline.
   Motion: Smooth slide-up confirmation toast after PNG or WebM export completes, auto-dismissing cleanly.

## Assets
- font: Self-hosted OFL fonts installed via @fontsource/fraunces (500, 600, 700), @fontsource/plus-jakarta-sans (400, 500, 600, 700), and @fontsource/jetbrains-mono (400, 500, 600, 700); zero external CDN font stylesheets.
- icon: All UI icons come from lucide-react (ISC license), paired with an original inline SVG geometric chisel-nib emblem for [BRAND].
- image: All archival paper textures, editorial registration marks, chisel-tip fluorescent marker sweeps, oversized quotation glyphs, geometric duotone author monogram badges, voice waveforms, and CSS alpha checkerboards are rendered procedurally with HTML5 Canvas 2D and CSS — zero external images.

## Don'ts
- No backend, remote APIs, telemetry scripts, or external asset requests.
- Never include external CDN URLs (no cdn.jsdelivr.net, unpkg.com, cdnjs.cloudflare.com, or fonts.googleapis.com) anywhere in index.html, TypeScript source, or copyable HTML+GSAP / Remotion / React Motion snippet strings.
- Never use href='./' or bare directory links anywhere; use href='#' for in-page actions and explicit filenames for file links.
- No source maps in production builds (set build.sourcemap: false in vite.config.ts) and keep dist/ well under 20 MB.
- Never use real authors, real podcasts, real magazines, social network logos, social verified checkmarks, commercial OS window chrome, or real calendar years/dates anywhere in the canvas or UI.
- Never mention VibeFather inside the studio UI, rendered canvas quote cards, or copyable code snippets (except the optional [CREDIT] footer link), and never mention competitors or restricted marketing phrases.
- Never autoplay Web Audio on load; synthesize felt-tip marker swooshes and settle chimes strictly via the Web Audio API only after explicit user unmute, with zero external audio files.
- Never hide sections with clip-path: inset(...) plus IntersectionObserver; the cinema stage must render immediately visible on load.
- Zero horizontal overflow and zero console errors at both 1440×900 desktop and 390×844 mobile.

---
— Prompt by VibeFather · https://vibefather.ai/t/social-quote-highlight-card-motion · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
