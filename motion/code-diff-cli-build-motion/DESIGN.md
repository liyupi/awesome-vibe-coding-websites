---
name: "Code Diff & CLI Build Motion"
rounded: "full"
colors:
  carbon_midnight: "#070B10"
  terminal_obsidian: "#0E141C"
  slate_hairline: "#202B3A"
  build_emerald: "#00E599"
  diff_crimson: "#FF4D6D"
  electric_cyan: "#22D3EE"
  compiler_amber: "#FBBF24"
  phosphor_white: "#ECF4FF"
  gutter_slate: "#7D90A8"
typography:
  instrument_brand_stage_badges: { family: "Sora", weights: [500, 600, 700] }
  studio_controls_copy: { family: "DM Sans", weights: [400, 500, 600, 700] }
  code_diff_terminal_snippets: { family: "JetBrains Mono", weights: [400, 500, 600, 700] }
spacing: "Crisp developer cinema workstation: 56px top instrument bar, generous centered stage container with 16px framing padding (12px on mobile), 64px docked playhead transport strip underneath, and a structured 372px right-hand patch editor and code drawer."
radius: "Chamfered technical precision: 14px floating terminal-diff chassis inside the canvas, 12px inspector and stage frames, 6px monospace tag badges and segmented buttons, and 999px status LEDs and playhead thumbs."
---

# Code Diff & CLI Build Motion — Design System

## Overview
A standalone atomic 60fps developer motion studio for [BRAND] focused on an animated [CLI_TOOL] terminal run and red-green code diff reveal for [TARGET_FILE], culminating in a live build stream and emerald test-pass burst. Users edit the command, patch lines, layout mode, dark/light phosphor themes, typing cadence, and burst intensity, scrub the deterministic timeline, export real offline 60fps WebM video or 2x transparent PNG frames, and copy HTML+GSAP, Remotion TSX, or React Motion code.

- Audience: Developer-tools founders, open-source maintainers, DevRel engineers, and technical video creators crafting changelog teasers, docs loops, and release films.
- Tone: High-craft phosphor terminal clarity, crisp Swiss diff precision, rhythmic mechanical cadence, zero marketing fluff.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Carbon Midnight** `#070B10` — Primary studio surround background and deep code canvas inset
- **Terminal Obsidian** `#0E141C` — Floating IDE diff chassis, sticky instrument bar, transport console, and inspector surface
- **Slate Hairline** `#202B3A` — Crisp 1px chassis borders, gutter dividers, and timeline track edges
- **Build Emerald** `#00E599` — Added (+) code diff gutter and highlight tint, verified test-pass shockwave burst, and primary export CTA
- **Diff Crimson** `#FF4D6D` — Deleted (-) code diff gutter, soft crimson removal wash, and strike emphasis
- **Electric Cyan** `#22D3EE` — CLI prompt chevron, syntax keywords, active format pills, and playhead cursor
- **Compiler Amber** `#FBBF24` — Hunk range metadata, numeric literals, module timing readouts, and active step spinner
- **Phosphor White** `#ECF4FF` — High-contrast primary code ink and UI labels
- **Gutter Slate** `#7D90A8` — Line numbers, comments, secondary badges, and keyboard shortcut legends

## Typography
- **Instrument Brand & Stage Badges** — Sora (OFL), weights 500/600/700. Self-host the font files.
- **Studio Controls & Copy** — DM Sans (OFL), weights 400/500/600/700. Self-host the font files.
- **Code Diff, Terminal & Snippets** — JetBrains Mono (OFL), weights 400/500/600/700. Self-host the font files.

## Layout
- Spacing system: Crisp developer cinema workstation: 56px top instrument bar, generous centered stage container with 16px framing padding (12px on mobile), 64px docked playhead transport strip underneath, and a structured 372px right-hand patch editor and code drawer.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% procedural Canvas 2D engineering graphics: layered chamfered terminal/diff chassis with original geometric status indicators (no OS traffic lights), custom syntax-highlighted monospace lines, animated build progress meter, radial geometric test-pass burst particles, and CSS alpha checkerboard — zero stock images or external bitmaps.

## Shapes
- Border radius: Chamfered technical precision: 14px floating terminal-diff chassis inside the canvas, 12px inspector and stage frames, 6px monospace tag badges and segmented buttons, and 999px status LEDs and playhead thumbs. (token: `full`)

## Components
- Top Developer Instrument Bar (Sticky 56px bar on #0E141C with 1px #202B3A bottom hairline. Clean single row on 1440px desktop; stacks smoothly into a neat two-row bar (brand + theme/export actions above, horizontally scrollable aspect pills below) on 390px mobile with zero horizontal overflow.)
- Centered 60fps Cinema Stage (Fills the primary center-left stage well (~68% width on 1440px desktop, full width on 390px mobile) on #070B10 with subtle technical grid hairlines and zero clipping at any aspect ratio. Clicking the canvas toggles playback.)
- Playhead Transport & Phase Timeline (Anchored cleanly beneath the Cinema Stage on #0E141C with 1px #202B3A border and >= 44px touch targets on 390px mobile.)
- Diff, Terminal & Theme Parameter Deck (372px scrollable right inspector on desktop (>= 1024px) styled on #0E141C with tidy grouped fieldsets; stacks cleanly below the transport bar on 390px mobile via the 'Controls' / 'Code' switcher.)
- Multi-Engine Copyable Code Drawer (Deep #070B10 monospace code well in JetBrains Mono with engine selector pills across the top, clean horizontal scrolling, and sticky Copy button.)
- Offline WebM/PNG Exporter & Studio Footer (Non-blocking floating bottom-left toast positioned cleanly above the 36px #070B10 footer separated by a 1px #202B3A hairline.)

## Do's and Don'ts
- Don't: No backend, remote execution APIs, telemetry scripts, or external asset requests.
- Don't: Never include external CDN URLs (no cdn.jsdelivr.net, unpkg.com, cdnjs.cloudflare.com, or fonts.googleapis.com) anywhere in index.html, TypeScript source, or copyable HTML+GSAP / Remotion / React Motion snippet strings.
- Don't: Never use href='./' or bare directory links anywhere; use href='#' for in-page actions and explicit filenames for file links.
- Don't: No source maps in production builds (set build.sourcemap: false in vite.config.ts) and keep dist/ well under 20 MB.
- Don't: No commercial OS traffic-light window dots, proprietary code editor logos, real developer platform brands, real CLI tool names in default terminal output, or calendar years/dates anywhere.
- Don't: Never mention VibeFather inside the studio UI, rendered canvas code/terminal, or copyable code snippets (except the optional [CREDIT] footer link), and never reference competitors or restricted marketing slogans.
- Don't: Never autoplay Web Audio on load; synthesize all mechanical keyswitch clicks and pass chimes strictly via the Web Audio API only after explicit user unmute, with zero external audio files.
- Don't: Never hide sections with clip-path: inset(...) plus IntersectionObserver; the cinema stage must render immediately visible on initial load.
- Don't: Zero horizontal overflow and zero console errors at both 1440×900 desktop and 390×844 mobile.

## Motion
- Deterministic normalized clock t in [0, 1] across configurable duration (default 4.5s at 60fps = 270 frames) with clean continuous looping.
- Phase 1 — Realistic Keystroke Entry (t 0.00 to 0.22): The shell prompt types [BUILD_COMMAND] using a deterministic seeded cadence generator that varies per-character dwell times (faster on home-row bigrams, natural micro-pauses before flags and spaces) accompanied by a sharp glowing cyan block cursor and optional mechanical keyswitch Web Audio ticks.
- Phase 2 — Red/Green Code Diff Reveal (t 0.22 to 0.56): The diff pane unfolds the hunk header for [TARGET_FILE], sweeping a thin luminous scanline down each line with staggered easing. Removed lines flash crisp Diff Crimson with subtle strike opacity dim, while added lines slide in 10px from the left with emerald gutter bars, soft green wash, and syntax token coloring.
- Phase 3 — Live CLI Build Stream (t 0.56 to 0.76): The terminal pane streams staggered compiler milestones ('parse AST · 12ms', 'verify types · 24ms', 'bundle 14 chunks · 48ms') alongside an animated segmented emerald-cyan progress bar and ticking elapsed millisecond counter.
- Phase 4 — Test Pass Burst & Verified Badge (t 0.76 to 0.92): The final test assertion flips emerald displaying [PASS_SUMMARY], unleashing a deterministic Canvas 2D celebration burst (concentric expanding emerald shockwave ring, 22 radial geometric vector sparks, and a specular sheen sweep across the 'BUILD VERIFIED' status pill).
- Phase 5 — Clean Loop Settle (t 0.92 to 1.00): Gentle contrast fade and cursor reset prepare a seamless loop boundary for 60fps WebM recordings.
- Prefers-reduced-motion: pauses automatically at dramatic showcase frame t = 0.82 on load so the completed typed command, full syntax-highlighted red/green code diff, compiled CLI log, and glowing emerald test-pass burst are all crisply visible immediately without forced animation.

## Imagery
100% procedural Canvas 2D engineering graphics: layered chamfered terminal/diff chassis with original geometric status indicators (no OS traffic lights), custom syntax-highlighted monospace lines, animated build progress meter, radial geometric test-pass burst particles, and CSS alpha checkerboard — zero stock images or external bitmaps.

## Tone
High-craft phosphor terminal clarity, crisp Swiss diff precision, rhythmic mechanical cadence, zero marketing fluff.

---
— Prompt by VibeFather · https://vibefather.ai/t/code-diff-cli-build-motion · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
