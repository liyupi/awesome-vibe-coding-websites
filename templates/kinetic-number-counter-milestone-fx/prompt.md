# Kinetic Number Counter Milestone FX

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A pure full-viewport 60fps viral milestone and traction counter slam motion studio for [BRAND] on a stark architectural coordinate grid over carbon obsidian. Massive auto-fitting tabular numerals ([TARGET_FIGURE]) accelerate exponentially with vertical motion blur and slam into lock with damped micro camera shake, triple radial volt-acid shockwave rings illuminating grid crosshairs, 72 seeded confetti/spark shards, optional procedural Web Audio tick ramp and sub-bass impact boom, solid/transparent backdrop toggle, local 60fps WebM and 2x PNG export, and live Web / HyperFrames / Remotion code generation.

- Audience: Startup founders, indie hackers, growth marketers, and motion engineers creating punchy 60fps milestone celebration clips and transparent alpha metric overlays.
- Goal: Open directly into an unmistakable, high-impact deterministic 60fps kinetic counter slam stage occupying 85%+ of the viewport, delivering razor-sharp tabular typography, shockwave physics, and instant WebM, 2x PNG, and code exports.
- Tone: Stark Swiss-grid precision, electric volt-fintech punch, kinetic, bold, and hyper-crisp.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure Vite with base: './' and build.sourcemap: false for clean relative static deployment with no source maps.
  - Import @fontsource/space-grotesk (500, 600, 700), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (500, 600, 700) in src/main.tsx and await document.fonts.ready before measuring and painting massive canvas numerals.
  - Centralize all default editable copy, variable bindings ([BRAND], [TARGET_FIGURE], [MILESTONE_LABEL], [BADGE_TAG], [CAPTION]) plus parsed initial prefix/number/suffix fields, instant milestone presets ('100,000+ ACTIVE BUILDERS', '$1.2M ARR', '1,000,000 API CALLS/MIN', '99.99% UPTIME'), volt-fintech accent palettes, and live-parameterized Web / HyperFrames / Remotion code builders inside src/content.ts.
  - Implement the deterministic 60fps Canvas 2D kinetic renderer in src/engine/counterSlamRenderer.ts exporting renderAt(ctx, width, height, elapsedSec, state): render the stark architectural grid with reactive crosshair intersections (skipped cleanly in Transparent mode for true alpha export), dynamically auto-fit massive tabular JetBrains Mono/Space Grotesk numerals using ctx.measureText so long strings never crop on 390px mobile or 1440px desktop, paint multi-sample vertical directional motion-blur streaks during high-velocity numeric spin-up, execute exact impact slam overshoot + damped deterministic camera shake, expand 3 concentric radial shockwave rings that energize grid nodes as the wave passes, simulate 72 deterministic seeded confetti/spark shards (zero Math.random() inside renderAt), and glide a crisp diagonal specular glint across the locked numerals.
  - Implement client-side 60fps WebM video recording (canvas.captureStream(60) + MediaRecorder with vp9/vp8 fallback across the full 6.5s loop) and 2x PNG snapshot export (preserving true alpha transparency in Transparent Backdrop mode) in src/engine/exporter.ts.
  - Implement a procedural Web Audio API sound engine in src/engine/counterAudio.ts synthesizing rapid rising digital odometer ticks during count acceleration, a visceral 55Hz-to-28Hz sine sub-bass impact boom + crisp transient click at slam lock (t=2.65s), and a subtle crystalline spark scatter tail — strictly initialized inside the user's explicit audio toggle click handler.
  - Expose window.__MOTION_STUDIO__ with renderAt(tNorm), setPlaying(bool), and getState() for deterministic frame scrubbing and inspection.

## Variables
- [BRAND] — Startup or product brand name (default: "Voltmark"). Invented company or community name displayed in the crisp eyebrow stamp above the counter.
- [TARGET_FIGURE] — Target milestone figure with prefix/suffix (default: "100,000+"). Complete milestone figure parsed into editable prefix, number, and suffix fields (e.g. '100,000+' or '$1.2M').
- [MILESTONE_LABEL] — Bold milestone headline below number (default: "ACTIVE BUILDERS"). Punchy 2–3 word uppercase milestone unit stamped directly beneath the locked figure.
- [BADGE_TAG] — Eyebrow status badge label (default: "TRACTION MILESTONE"). Short uppercase milestone badge paired with [BRAND] above the counter.
- [CAPTION] — Subtle traction subtitle (default: "VERIFIED NETWORK MILESTONE · LIVE TELEMETRY"). Concise single-line tracked uppercase footer stamp beneath the milestone label.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/kinetic-number-counter-milestone-fx in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

## Design
### Colors
- Carbon Void `#06070A` — Deep stark obsidian studio canvas maximizing numeral impact and shockwave glow
- Stark Grid Ink `#151923` — Precision 1px architectural coordinate grid hairlines and framing registration marks
- Crosshair Steel `#272F42` — Subtle grid intersection plus-ticks and calibrated horizontal scale ruler marks
- Volt Acid `#C8FF2E` — Primary electric volt-fintech shockwave ring, prefix/suffix highlight, spark core, and active studio pill accent
- Plasma Cyan `#38BDF8` — Secondary shockwave echo ring, cyan diamond spark shards, and specular sweep edge
- Kinetic White `#F8FAFC` — Massive high-contrast locked tabular numerals and punchy [MILESTONE_LABEL] headline
- Obsidian Glass `#0F121A` — Compact bottom-right studio control pill and collapsible drawer surface
- Telemetry Mist `#8B95A8` — Eyebrow tag, subtle [CAPTION], clip timecode, and secondary control labels

### Typography
- Massive kinetic tabular counter numerals, clip timecode & code export: JetBrains Mono (OFL), weights 500/600/700
- Bold uppercase [MILESTONE_LABEL], eyebrow stamp & [CAPTION]: Space Grotesk (OFL), weights 500/600/700
- Studio drawer controls, sliders & preset labels: Inter (OFL), weights 400/500/600

### Layout & motion
- Spacing: Pure full-viewport studio canvas (100vw × 100dvh, overflow hidden) with 85%+ active motion area. Centerpiece counter uses dynamic canvas ctx.measureText auto-scaling inside safe horizontal margins (width - 44px on 390px mobile, max 1180px on 1440px desktop) so any target number length stays razor-sharp, centered, and completely uncropped with zero horizontal overflow. Collapsible studio pill pinned 16px from bottom-right on desktop (12px inset bottom floating bar on <640px mobile).
- Radius: Stark coordinate grid frame and ruler ticks stay razor-sharp (0px–2px); eyebrow milestone badge uses 6px chamfered precision corners; bottom-right studio pill uses 9999px radius and collapsible drawer uses 14px dark glass corners.
- Motion: Deterministic 60fps 6.5-second seamless milestone slam sequence via renderAt(ctx, width, height, elapsedSec, state): plays continuously across calibration pre-charge, hyper-velocity blurred count-up, impact slam & shockwave explosion, and hero hold.
- Motion: Act I (0.00s–0.55s) Stark Grid Calibration: eyebrow tag ([BRAND] · [BADGE_TAG]) locks into place, crisp symmetric horizontal scale ticks sweep outward from center, and the counter awakens at 0 with taut rising tension.
- Motion: Act II (0.55s–2.65s) Hyper-Velocity Tabular Spin-Up & Motion Blur: massive tabular numerals race exponentially from 0 toward the parsed target of [TARGET_FIGURE] (preserving decimal precision and comma grouping cleanly) while multi-sample vertical directional motion-blur ghosts streak behind fast-changing right-hand digits and the stage subtly pushes in (scale 0.94 -> 1.05).
- Motion: Act III (2.65s–3.25s) Impact Slam, Shockwave Rings & Confetti Sparks: exact target figure ([TARGET_FIGURE]) slams into center lock with calibrated impact punch (scale 1.18 -> 0.97 -> 1.0) and deterministic 220ms damped micro camera shake; three staggered expanding radial shockwave rings (Volt Acid #C8FF2E and Plasma Cyan #38BDF8) surge across the stark grid lighting up crosshair nodes on contact as 72 seeded geometric confetti/spark shards burst outward with realistic drag and arc.
- Motion: Act IV (3.25s–5.80s) Hero Milestone Hold & Specular Sweep: bold [MILESTONE_LABEL] and tracked [CAPTION] stamp smoothly beneath the locked numerals while a bright diagonal specular light glint travels cleanly across the figure and sparks drift gracefully away.
- Motion: Act V (5.80s–6.50s) Seamless Loop Reset: clean opacity/scale shutter transition back into Act I; prefers-reduced-motion opens directly paused on the iconic post-impact hero frame (elapsedSec = 3.55s) displaying the sharp locked milestone figure, glowing shockwave halo, suspended spark shards, and bold [MILESTONE_LABEL].
- Imagery: 100% procedurally rendered in HTML5 Canvas 2D with zero external raster assets: stark architectural micro-grid with reactive intersection crosshairs, crisp calibrated horizontal framing ticks, massive auto-fitting tabular numerals with multi-sample vertical motion blur and diagonal specular glint, triple expanding additive shockwave rings, and 72 seeded geometric volt-acid, cyan, and white confetti sparks.

## Pages & Sections
### [BRAND] — Kinetic Number Counter Milestone FX (`index.html`)
1. **Full-Viewport Kinetic Counter Slam Stage** — A full-viewport 60fps carbon-obsidian stark-grid motion canvas occupying 85%+ of the screen with zero persistent sidebars, top navigation bars, or marketing text. Dead center, massive tabular numerals auto-scaled to viewport width race from zero with vertical motion blur before slamming into exact lock ([TARGET_FIGURE], default '100,000+'), backed by triple expanding volt-acid and plasma-cyan radial shockwave rings that energize surrounding stark grid crosshair intersections and an outward burst of 72 seeded geometric confetti sparks. Anchored cleanly above is a compact chamfered eyebrow stamp ('[BRAND] · [BADGE_TAG]') and directly below sits the bold tracked uppercase headline ([MILESTONE_LABEL], default 'ACTIVE BUILDERS') paired with [CAPTION] ('VERIFIED NETWORK MILESTONE · LIVE TELEMETRY'). Switching to Transparent Backdrop clears the obsidian void and grid fill to reveal a subtle dark-neutral alpha checkerboard while keeping the kinetic numerals, shockwave rings, sparks, and labels 100% alpha-clean for direct drop-in video compositing.
   Layout: Fixed 100vw × 100dvh viewport (overflow: hidden). Dynamic ctx.measureText auto-fit guarantees crisp, centered, uncropped typography on both 1440×900 desktop and 390×844 mobile regardless of figure length, with strict 0px horizontal overflow. Supports Full Bleed, 16:9 Widescreen, and 9:16 Vertical safe-frame guides.
   Motion: Auto-plays immediately at 60fps in a 6.5s deterministic loop (or pauses cleanly on the post-impact hero frame t=3.55s under prefers-reduced-motion) driven strictly by renderAt(elapsedSec). Supports Spacebar Play/Pause, R key instant re-slam, and direct canvas tap to replay the slam.
2. **Compact Bottom-Right Studio Pill & Collapsible Drawer** — A compact dark-glass floating studio control pill pinned to the bottom-right corner and wrapped with the mandatory data-vf-stage-chrome attribute so thumbnail and hover video captures stay completely chrome-free while live visitors get instant editing and export power. Collapsed by default. Includes: Play/Pause button, Re-Slam Restart button, interactive timeline scrubber with act markers (Charge, Spin, Slam, Hold) and monospace clip timecode (e.g. 03.5s / 06.5s — clip playback seconds only), Web Audio toggle button (muted by default; enables procedural odometer tick acceleration, deep 55Hz sub-bass slam boom, and spark shimmer), Backdrop toggle button (Solid Stark Grid vs Transparent Alpha Checker), and 'Studio' drawer button opening a collapsible obsidian-glass panel above the pill with 3 tabs: (1) Controls — quick viral milestone presets ('100,000+ ACTIVE BUILDERS', '$1.2M ARR', '500K DOWNLOADS', '99.99% UPTIME'), live inputs for Brand, Target Number, Prefix, Suffix, Milestone Label, and Caption, Palette Presets (Volt Acid, Plasma Cyan, Crimson Surge, Solar Gold), Impact Intensity slider (motion blur + shake + spark count), and Aspect Frame guide (Full / 16:9 / 9:16); (2) Export — 'Export 60fps WebM' (records full 6.5s deterministic 60fps slam clip with live progress % and downloads watermark-free .webm) and 'Export 2x PNG' (downloads crisp 2× current frame with genuine alpha transparency in Transparent mode); (3) Code — live-parameterized copyable tabs for Web (Canvas 2D deterministic ES module), HyperFrames (deterministic HTML/JS composition calling renderAt(t)), and Remotion (React TSX Composition using useCurrentFrame and useVideoConfig). The subtle [CREDIT] link ('Template by VibeFather' -> https://vibefather.ai/t/kinetic-number-counter-milestone-fx) sits cleanly inside the drawer footer.
   Layout: Pinned bottom-right (bottom: 16px, right: 16px, z-index: 30) with data-vf-stage-chrome on the outer wrapper. Compact single row (<= 46px tall) on desktop; adapts cleanly to a bottom-docked floating bar (left: 12px, right: 12px, bottom: 12px) on mobile (< 640px) with zero horizontal overflow. Expanded drawer floats cleanly above the pill (max-width: min(360px, calc(100vw - 24px)), max-height: 62dvh with internal scroll) and closes via toggle button, Escape key, or outside click.
   Motion: Snappy 180ms cubic-bezier(0.16, 1, 0.3, 1) dark-glass slide-fade on drawer open/close, crisp volt-acid hover border accent, and pulsing recording dot during WebM capture.

## Assets
- icon: Install lucide-react (ISC license) for minimal studio HUD icons (Play, Pause, RotateCcw, Volume2, VolumeX, Layers, SlidersHorizontal, Download, Code2, Copy, Check, X, Video, Image, Zap).
- font: Self-host @fontsource/space-grotesk, @fontsource/inter, and @fontsource/jetbrains-mono via npm imports (OFL-1.1). Zero external font CDN requests.
- image: All stark architectural grid lines, reactive crosshair intersections, motion-blurred tabular numerals, radial shockwave rings, and 72 seeded confetti/spark shards are 100% procedurally rendered in HTML5 Canvas 2D with zero external images.

## Don'ts
- Do not include any real startup, SaaS, fintech, social platform, or proprietary video-editing software brand names anywhere in the stage, presets, code, or exported snippets.
- Do not display any calendar dates, years, quarters (such as Q4), or wall-clock timestamps anywhere on the frontend UI — show only milestone metrics and clip playback timecode (03.5s / 06.5s).
- Do not add any top navigation bar, persistent sidebar, marketing copy sections, or visible page footers outside the collapsible studio drawer — the motion canvas must occupy 85%+ of the viewport.
- Do not omit data-vf-stage-chrome on the outer wrapper of the bottom-right control pill and collapsible drawer.
- Do not place any VibeFather branding or credit directly on the motion stage; tuck the optional [CREDIT] link strictly inside the collapsible drawer footer.
- Do not mention any competitor platforms or external video-tool brands anywhere in the UI, comments, or exported snippets.
- Do not load any external fonts, images, audio files, scripts, or CDN assets; bundle everything locally into dist/ with Vite base: './' and sourcemap: false.
- Do not use Math.random() inside renderAt(elapsedSec) — keep numeric spin-up, motion blur, camera shake, shockwave rings, and all 72 confetti sparks 100% deterministic.
- Do not autoplay Web Audio on page load; initialize AudioContext strictly on the user's explicit audio toggle click.
- Do not allow clipped numerals, overlapping captions, or horizontal overflow at 390×844 mobile or 1440×900 desktop.

---
— Prompt by VibeFather · https://vibefather.ai/t/kinetic-number-counter-milestone-fx · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
