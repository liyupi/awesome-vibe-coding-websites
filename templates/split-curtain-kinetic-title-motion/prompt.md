# Split-Curtain Kinetic Title Motion

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A standalone atomic 60fps motion studio for [BRAND] focused on a single precision editorial split-curtain kinetic headline opener. Users customize upper and lower typography, accent colors, curtain physics, aspect ratio, and transparent alpha output on a centered live canvas, scrub the deterministic timeline, export 60fps WebM videos or 2x transparent PNG frames offline, and copy ready-to-paste HTML+GSAP, Remotion TSX, or React Motion code.

- Audience: Motion designers, video editors, creative directors, indie creators, and frontend engineers producing crisp title cards and launch openers.
- Goal: Deliver immediate live 60fps visual impact on load and let visitors customize, scrub, export production media, or copy clean motion code in seconds with zero backend.
- Tone: Swiss editorial precision, crisp studio instrumentation, high-contrast tactile craft, restrained technical copy.

## Stack
- Framework: Vite 6 + React 19 + TypeScript
- Styling: Tailwind CSS 4
- Libraries: lucide-react (ISC), @fontsource/syne (OFL-1.1), @fontsource/space-grotesk (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base set to './', the @tailwindcss/vite plugin, @vitejs/plugin-react, and build.sourcemap set to false.
  - Import @fontsource/syne (700, 800), @fontsource/space-grotesk (400, 500, 600, 700), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx and wait for document.fonts.ready before initial high-DPI canvas measure so typography renders crisply in canvas and PNG exports.
  - Organize the project into at least 14 modular TypeScript files across src/content.ts, src/types.ts, src/engine/ (easing.ts, renderer.ts, audioSynth.ts, exporter.ts, codeSnippets.ts, presets.ts), and src/components/ (StudioHeader.tsx, CinemaStage.tsx, TransportBar.tsx, InspectorPanel.tsx, CodePanel.tsx, ExportControls.tsx, StatusToast.tsx, StudioFooter.tsx).
  - Drive the Canvas 2D stage from a pure deterministic function renderSplitCurtainFrame(ctx, width, height, t, state) where normalized progress t is strictly in [0, 1], shared identically across live 60fps requestAnimationFrame playback, manual playhead scrubbing, 2x PNG capture, and 60fps WebM MediaRecorder export.
  - Keep every default copy string, preset name, variable value, and filename prefix derived from src/content.ts so replacing [BRAND], [TOP_HEADLINE], [BOTTOM_HEADLINE], [KICKER_LABEL], and [ACCENT_HEX] updates the entire studio and exported code snippets automatically.

## Variables
- [BRAND] — Studio brand name (default: "FolioCut"). Short invented workspace name shown in the studio top bar and used as the prefix for downloaded WebM/PNG files.
- [TOP_HEADLINE] — Upper split headline (default: "QUIET FORM"). Bold uppercase headline line that rises out of the upper side of the hairline curtain.
- [BOTTOM_HEADLINE] — Lower split headline (default: "LOUD MOTION"). Bold uppercase headline line that drops out of the lower side of the hairline curtain.
- [KICKER_LABEL] — Editorial kicker metadata (default: "ISSUE 04 · EDITORIAL OPENER"). Short monospaced eyebrow caption displayed above the title lockup; avoid calendar years or dates.
- [ACCENT_HEX] — Primary hairline blade accent (default: "#FF4D2E"). Saturated hex color for the precision split cutter blade, active playhead marker, and studio highlights.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/split-curtain-kinetic-title-motion in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

## Design
### Colors
- Studio Obsidian `#0B0C0F` — Main application viewport and cinema surround background
- Slate Deck `#14161C` — Top header bar, inspector panel, transport dock, and code drawer surface
- Graphite Hairline `#262A34` — 1px structural borders, registration ticks, and slider tracks
- Bone Paper `#F4EFE6` — High-contrast stage typography on dark canvas and light editorial backdrop preset
- Ink Primary `#F7F5F0` — Primary UI labels, headings, and active buttons on dark panels
- Ink Muted `#98A0B3` — Secondary inspector labels, frame counters, and keyboard shortcut badges
- Vermilion Blade `#FF4D2E` — Default [ACCENT_HEX] precision horizontal cutter hairline, playhead needle, and primary CTA
- Signal Lime `#D4FF3F` — 60fps telemetry dot, live corner registration marks, and active export confirmation accent

### Typography
- Stage Display: Syne (OFL), weights 700/800
- Studio UI: Space Grotesk (OFL), weights 400/500/600/700
- Timecode & Code: JetBrains Mono (OFL), weights 400/500/600

### Layout & motion
- Spacing: Tight architectural instrument grid: 56px top studio bar, 16px outer workspace gutters on desktop (12px on mobile), 12px internal control stack rhythm, generous centered matte framing around the cinema stage so the artwork commands primary visual weight.
- Radius: Crisp Swiss micro-corners: 10px for stage bezel and floating panels, 6px for segmented buttons and inputs, 2px for technical badges and registration chips.
- Motion: Normalized deterministic timeline t in [0, 1] over configurable duration (default 3.0s at 60fps = 180 frames) with seamless looping.
- Motion: Phase 1 (t 0.00 to 0.18): Precision horizontal hairline blade draws outward from center crosshair with glowing vermilion tip sparks while corner registration marks lock into the stage perimeter.
- Motion: Phase 2 (t 0.18 to 0.46): Opposing split-curtain reveal — upper clip plane lifts [TOP_HEADLINE] upward from behind the blade while lower clip plane drops [BOTTOM_HEADLINE] downward with spring-damped deceleration and letter-tracking settle, while [KICKER_LABEL] glides into the upper margin.
- Motion: Phase 3 (t 0.46 to 0.76): Editorial showcase hold with subtle counter-drift micro-parallax, crisp blade sheen sweep, and rotating corner crosshairs.
- Motion: Phase 4 (t 0.76 to 0.94): Swift opposing curtain retraction back into the central slit followed by hairline collapse to a pinpoint spark at t = 0.98 for an invisible loop seam.
- Motion: Prefers-reduced-motion: automatically pauses at peak showcase frame t = 0.54 on load so both headlines and the vermilion blade are immediately sharp and readable while still allowing manual scrubbing or explicit playback.
- Imagery: 100% procedural Canvas 2D typography, precision vector registration crosshairs, subtle micro-grain film texture drawn on an offscreen canvas pattern, and crisp transparent checkerboard matte — zero external photographs or raster downloads.

## Pages & Sections
### [BRAND] — Split-Curtain Kinetic Title Studio (`index.html`)
1. **Top Studio Header** — Left: geometric split-curtain SVG emblem + [BRAND] wordmark + subtle mono tag 'SPLIT-CURTAIN · 60FPS'. Center: segmented aspect & alpha mode switcher ('16:9', '9:16', '1:1', 'Alpha') showing live output dimensions (e.g. 1280×720, 720×1280, 1080×1080). Right: immediately visible tactile SFX mute/unmute toggle button (Web Audio mechanical shutter synth, muted by default until clicked), quick 'PNG 2x' snapshot button, primary vermilion 'Export WebM' button with recording progress indicator, and 'Code' panel toggle button.
   Layout: Sticky 56px horizontal bar on #14161C with 1px #262A34 bottom hairline. On desktop (1440px) displays all three groups on one row; on mobile (390px) collapses cleanly into a compact top row (brand + SFX + Export) with a scrollable aspect-ratio pill strip directly underneath and zero horizontal overflow.
   Motion: Crisp 120ms detent press scale (0.97) on buttons, pulsing #D4FF3F status indicator dot next to 60fps readout, and live recording progress bar sweep inside the Export WebM button during capture.
2. **Centered Cinema Stage** — The single dominant visual anchor: an interactive high-DPI HTML5 Canvas displaying the live Split-Curtain Kinetic Title animation for [TOP_HEADLINE], [BOTTOM_HEADLINE], and [KICKER_LABEL]. Renders crisp editorial paper/obsidian grain, four Swiss corner registration brackets with live normalized coordinate ticks, the razor-sharp [ACCENT_HEX] horizontal cutter blade (or optional Diagonal Shear / Dual Curtain variant), and hardware-clipped opposing typography curtains. In 'Alpha' mode, the canvas background clears to full alpha=0 transparency over a subtle dark CSS checkerboard backdrop so users verify clean cutout edges before exporting transparent PNGs.
   Layout: Takes primary center-left column (~68% width on 1440px desktop, full width on 390px mobile) inside a deep #0B0C0F studio well with subtle dot-grid mat framing. Maintains exact aspect ratio (16:9, 9:16, or 1:1) scaled cleanly within available viewport height without clipping or scrollbars. Clicking the stage toggles play/pause.
   Motion: Runs seamlessly at 60fps via requestAnimationFrame on load (or holds at peak frame t = 0.54 when prefers-reduced-motion is active). Clicking/dragging directly on the canvas or transport scrubber updates t in real time with zero frame lag.
3. **Transport & Scrubbable Timeline Bar** — Play/Pause button, Step Back (-1f) and Step Forward (+1f) buttons, Reset to t=0 button, interactive full-width timeline scrubber displaying phase ticks ('BLADE', 'REVEAL', 'HOLD', 'CLOSE') with a glowing [ACCENT_HEX] playhead needle, live monospace frame/time counter ('F 096 / 180 · 1.60s'), loop toggle, and playback rate switcher ('0.5×', '1×', '1.5×'). Supports keyboard shortcuts: Space (play/pause), Left/Right arrows (step 1 frame), R (restart), M (toggle SFX).
   Layout: Docked directly beneath the Cinema Stage inside a clean #14161C pill/panel with 1px #262A34 border. Touch-friendly 44px minimum target heights for scrubber thumb and transport buttons on 390px mobile.
   Motion: Smooth 60fps playhead tracking synchronized directly with the canvas clock; dragging the timeline snaps frame readouts immediately and emits subtle damped Web Audio detent clicks when SFX is enabled.
4. **Parameter Inspector & Presets Dock** — Tabbed right-hand studio dock ('Controls' | 'Code') with instant switcher. Under 'Controls': (1) One-click Visual Style Presets ('Obsidian Vermilion', 'Editorial Bone', 'Cobalt Blueprint', 'Alpha Cutout') that update stage background, ink, and accent cleanly; (2) Copy Inputs for Top Headline ([TOP_HEADLINE]), Bottom Headline ([BOTTOM_HEADLINE]), and Kicker Label ([KICKER_LABEL]); (3) Color Controls featuring curated swatch chips plus native hex color picker for Blade Accent ([ACCENT_HEX]) and Stage Ink; (4) Motion & Geometry sliders: Split Style ('Horizontal' / 'Diagonal Shear' / 'Dual Frame'), Duration (1.5s–5.0s), Easing Curve ('Swiss Expo' / 'Spring Overshoot' / 'Quintic Silk' / 'Linear'), Split Gap (4px–44px), Blade Weight (1px–6px), Letter Tracking (-0.04em to 0.14em), and Subtle Grain toggle; (5) Reset Defaults action.
   Layout: 360px fixed-width scrollable right dock on desktop (>= 1024px) bordered by 1px #262A34 on #14161C; stacks cleanly below the Transport Bar on tablet/mobile (390px) with crisp segmented 'Controls' / 'Code' tabs.
   Motion: Every input mutates the live canvas immediately on the very next animation frame with zero reload; preset switches trigger a crisp replay from t = 0 so users immediately feel the new look.
5. **Multi-Engine Copyable Code Panel** — Accessible via the 'Code' tab in the right dock or the 'Code' button in the top bar. Displays clean, dynamically generated, production-ready code synced to all active parameters across three engine tabs: 'HTML + GSAP' (clean HTML/CSS markup plus modular ES import gsap timeline using local 'gsap' package), 'Remotion TSX' (deterministic frame-driven React component importing useCurrentFrame, interpolate, spring, AbsoluteFill from 'remotion'), and 'React Motion' (React component importing motion from 'motion/react'). Includes a one-click 'Copy Code' button with checkmark confirmation state and a concise note explaining local package install without any CDN URLs.
   Layout: Monospace JetBrains Mono code block inside #0B0C0F inset surface with subtle line numbers, horizontal scroll protection, clean color-coded token highlights rendered in TypeScript (zero heavy external highlighter bundles), and top segmented engine selector.
   Motion: Smooth tab indicator transition between the 3 engines and tactile copy-confirmation pill swap ('Copy' -> 'Copied').
6. **Offline Export Pipeline & Studio Footer** — Real offline browser media exports triggered from the header or inspector: (1) 'Export 60fps WebM' locks the canvas to an exact single loop from t = 0 to t = 1 at 60fps, records via canvas.captureStream(60) and MediaRecorder (negotiating video/webm;codecs=vp9, vp8, or generic webm cleanly with fallback messaging if unsupported), shows a live percentage progress indicator, and downloads '[brand-slug]-split-curtain.webm'; (2) 'Export 2x PNG' renders the current timestamp t onto a 2x offscreen high-DPI canvas (preserving full alpha transparency in Alpha mode or when 'Transparent PNG' checkbox is checked) and downloads '[brand-slug]-split-curtain-2x.png'. Compact 36px bottom footer bar shows keyboard shortcut legend ('Space Play · ←/→ Step · R Reset · M Audio'), a reset link using href='#', and optional [CREDIT] attribution.
   Layout: Subtle floating toast notifications anchored bottom-left above the compact 36px footer strip (#0B0C0F with #262A34 top border), never obscuring the cinema stage.
   Motion: Toast enters with 180ms upward slide-and-fade and auto-dismisses cleanly after download trigger.

## Assets
- font: Self-hosted OFL fonts bundled via @fontsource/syne (700, 800), @fontsource/space-grotesk (400, 500, 600, 700), and @fontsource/jetbrains-mono (400, 500, 600); zero external font CDNs.
- icon: Crisp studio UI icons imported from lucide-react (ISC license) plus a custom inline SVG geometric split-curtain brand emblem for [BRAND].
- image: All cinema stage artwork, hairline cutter glow, corner registration marks, micro-grain noise texture, and transparent alpha checkerboard are procedurally drawn in code via Canvas 2D and CSS; zero external image files.

## Don'ts
- Do not include any backend, API endpoints, analytics, tracking scripts, or remote media requests.
- Do not include any external CDN URL strings (such as cdn.jsdelivr.net, unpkg.com, cdnjs.cloudflare.com, or fonts.googleapis.com) anywhere in index.html, source code, or inside the copyable HTML+GSAP / Remotion / React Motion code snippet strings.
- Do not use href='./' or bare directory links anywhere; use href='#' for placeholder or reset anchors and explicit file names for any page link.
- Do not emit source maps in production builds (set build.sourcemap: false in vite.config.ts) and keep dist/ cleanly under 20 MB.
- Do not display calendar years, dates, real brand names, third-party product logos, or recognizable commercial hardware silhouettes anywhere in copy or graphics.
- Do not mention VibeFather anywhere inside the studio UI, canvas, or exported snippets (only the optional [CREDIT] footer link is allowed), and never use the phrase 'Vibe Motion' or reference any competing library.
- Do not start Web Audio automatically on page load; audio synthesis must stay muted until a user clicks the sound toggle, with zero external MP3/WAV files.
- Do not hide primary UI elements or canvas sections using clip-path: inset(...) waiting for an IntersectionObserver; the cinema stage must render immediately visible on load.
- Do not break layout at 390×844 mobile or 1440×900 desktop; verify zero console errors and zero horizontal overflow.

---
— Prompt by VibeFather · https://vibefather.ai/t/split-curtain-kinetic-title-motion · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
