# Mobile App Download Badge Bounce FX

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A pure full-viewport 60fps transparent-ready mobile app launch outro motion studio for [BRAND]. Features a glossy squircle app icon bouncing in with damped spring physics and diagonal specular sheen sweep, smooth baseline-masked [BRAND] and [TAGLINE] typography reveal, two trademark-free frosted-glass pill badges ([PRIMARY_BADGE] and [SECONDARY_BADGE] with a procedural QR matrix) entering with staggered spring bounce and subtle cursor shimmer, optional Web Audio glass pop chimes, solid/transparent backdrop toggle, local 60fps WebM and 2x PNG export, and live Web / HyperFrames / Remotion code generation.

- Audience: Indie app makers, mobile product marketers, motion designers, and content creators needing crisp, trademark-free 60fps app download outro animations and transparent video overlays.
- Goal: Open immediately into a luminous, deterministic 60fps frosted-daylight outro studio occupying 85%+ of the viewport, delivering silky spring choreography and one-click WebM, 2x PNG, and code exports with zero external requests.
- Tone: Frosted daylight optical glass, tactile, crisp, airy, and precision-minimal.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure Vite with base: './' and build.sourcemap: false for clean relative static hosting with no source maps.
  - Import @fontsource/plus-jakarta-sans (500, 600, 700, 800), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (400, 500) in src/main.tsx and await document.fonts.ready before painting Canvas 2D typography.
  - Centralize all default editable copy, variable bindings ([BRAND], [TAGLINE], [PRIMARY_BADGE], [SECONDARY_BADGE], [APP_CATEGORY]), color presets, icon motifs, and parameterized code-export builders in src/content.ts.
  - Implement the deterministic 60fps Canvas 2D renderer in src/engine/outroRenderer.ts exporting renderAt(ctx, width, height, elapsedSec, state) with seeded deterministic QR matrix generation (three crisp finder squares + seeded timing/data bits) and analytical damped-spring easing (zero Math.random() inside the render loop).
  - Implement client-side 60fps WebM video recording (deterministic 60fps canvas capture via captureStream(60) + MediaRecorder with vp9/vp8 codec fallback) and 2x high-DPI PNG frame snapshot download (preserving genuine alpha transparency when transparent backdrop mode is active) in src/engine/exporter.ts.
  - Implement a procedural Web Audio glass-marimba chime synthesizer in src/engine/outroAudio.ts triggering a warm elastic pop on icon landing, soft harmonic fifth bloom on wordmark reveal, staggered twin glass pops on badge bounce, and a delicate shimmer tick on cursor highlight — strictly initialized inside the user's explicit audio toggle click handler.
  - Expose window.__MOTION_STUDIO__ with renderAt(tNorm), setPlaying(bool), and getState() for deterministic frame scrubbing and verification.

## Variables
- [BRAND] — App or product name (default: "LumaNote"). Fictional mobile app name rendered as the hero wordmark under the bouncing app icon
- [TAGLINE] — Single-line value tagline (default: "Capture voice memos and turn thoughts into clear notes"). Short single-line subtitle gliding smoothly below the app name
- [PRIMARY_BADGE] — Primary mobile download pill label (default: "Download for Mobile"). Generic trademark-free call-to-action label for the left frosted glass badge
- [SECONDARY_BADGE] — Secondary QR pill label (default: "Scan QR Code"). Generic label paired with the procedural vector QR tile on the right frosted glass badge
- [APP_CATEGORY] — Small pill kicker above or under lockup (default: "AVAILABLE NOW · MOBILE EDITION"). Short uppercase micro-caption (no store brand names, no calendar dates or years)
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/mobile-app-download-badge-bounce-fx in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

## Design
### Colors
- Porcelain Daylight `#F3F6FB` — Primary luminous frosted-daylight studio stage background
- Azure Refraction `#DCEBFF` — Soft ambient glass refraction bloom in the upper-left atmosphere
- Apricot Prism `#FDE6D8` — Warm counter-balanced optical prism glow in the lower-right atmosphere
- Cobalt Prism `#2563EB` — Primary app icon gradient start, active shimmer rim, and studio accent
- Solar Coral `#FF5A36` — Secondary energetic prism accent inside the custom app icon glyph and playhead marker
- Obsidian Ink `#0F172A` — High-contrast brand wordmark, primary badge labels, and crisp QR matrix modules
- Slate Mist `#475569` — Tagline typography, micro badge overlines, and secondary studio captions
- Frosted Surface `#FFFFFF` — Translucent frosted pill badge fill (rendered with layered alpha, inner top bevel, and soft drop shadow)

### Typography
- Brand wordmark and frosted badge titles: Plus Jakarta Sans (OFL), weights 500/600/700/800
- Tagline, micro pill overlines, and studio drawer UI: Inter (OFL), weights 400/500/600
- Clip timecode, QR metadata label, and code export snippets: JetBrains Mono (OFL), weights 400/500

### Layout & motion
- Spacing: Pure full-viewport studio canvas (100vw × 100dvh, overflow hidden) with 85%+ active motion area. Centered vertical outro composition holds generous optical breathing room (40px+ desktop margins, 20px mobile side padding) with clean spacing between icon, wordmark, tagline, and dual badges. Collapsible studio pill pinned 16px from bottom-right on desktop (12px inset bottom bar on <640px mobile).
- Radius: Squircle app icon uses continuous superellipse-style 26% corner radius with layered specular edge; frosted download/QR badges use 20px–9999px sleek pill geometry; floating studio pill uses 9999px radius and collapsible drawer uses 16px soft glass corners.
- Motion: Deterministic 60fps 6.0-second seamless launch outro timeline via renderAt(ctx, width, height, elapsedSec, state): plays smoothly from icon drop to shimmer hold and loops cleanly.
- Motion: Act I (0.00s–1.25s) App Icon Spring Drop & Specular Sheen: squircle app icon enters from -44px Y and scale 0.28 with underdamped spring overshoot (peak 1.09 → 0.97 → 1.00) and gentle -7° rotation settle; grounded soft oval shadow scales inversely with height; at 0.55s–1.15s a crisp 45° translucent white specular sheen glides diagonally across the glass icon surface with a faint outer halo ripple.
- Motion: Act II (1.00s–2.05s) Wordmark & Tagline Optical Slide: [APP_CATEGORY] micro-pill fades softly, [BRAND] glides upward 24px out of an invisible horizontal clip mask with subtle tracking lock-in (0.04em → -0.02em), followed 160ms later by [TAGLINE] rising 16px with cubic-out ease.
- Motion: Act III (1.85s–3.05s) Dual Frosted Badge Staggered Bounce: left badge ([PRIMARY_BADGE] with minimalist vector smartphone-download icon) springs in at 1.85s (scale 0.72 → 1.05 → 1.00, +28px Y → 0) followed 180ms later by right badge ([SECONDARY_BADGE] with procedural vector QR code square) with matching damped spring pop and crisp frost border highlight.
- Motion: Act IV (3.05s–5.30s) Subtle Cursor Shimmer & QR Scan Gleam: a refined minimalist glass pointer orb enters softly, sweeps across the Download badge (triggering a diagonal specular glass sweep + 2px magnetic lift detent), then glides to the Scan QR badge (illuminating a crisp cobalt micro scan-bar across the procedural QR matrix) before fading gently into a serene final outro hold.
- Motion: Respect prefers-reduced-motion: open directly paused on the signature complete outro frame (elapsedSec = 3.85s) showing icon, wordmark, tagline, and both frosted pills in razor-sharp balance while keeping scrubber and Play button fully interactive.
- Imagery: 100% procedurally rendered on HTML5 Canvas 2D with zero external raster assets: soft multi-radial frosted-daylight refraction blooms, subtle architectural dot-glass texture, beveled superellipse app icon with selectable geometric vector emblem (Prism Wave, Orbit Ring, Spark Diamond, Pulse Bars) and specular light sweep, generic minimalist mobile download arrow glyph, crisp deterministic vector QR code matrix with finder patterns, translucent layered glass pill shadows, and sleek cursor shimmer halo.

## Pages & Sections
### [BRAND] — Mobile App Download Badge Bounce FX (`index.html`)
1. **Full-Viewport Frosted Daylight Outro Stage** — A full-viewport 60fps luminous frosted-daylight studio stage occupying 85%+ of the screen with zero persistent sidebars, headers, or marketing copy. Soft azure and apricot glass refraction blooms float gently behind a crisp centered mobile launch outro lockup: (1) a tactile beveled squircle app icon with Cobalt Prism and Solar Coral layered vector emblem, contact shadow, and animated specular sheen sweep; (2) the uppercase [APP_CATEGORY] micro kicker pill, bold [BRAND] display wordmark, and crisp single-line [TAGLINE]; (3) two completely generic, trademark-free frosted-glass pill badges side by side on desktop (and neatly stacked or compactly paired on narrow mobile screens): the left pill featuring a minimalist mobile-device downward-arrow vector icon + micro caption 'GET THE APP' + bold [PRIMARY_BADGE], and the right pill featuring a crisp procedurally drawn square QR code matrix + micro caption 'INSTANT INSTALL' + bold [SECONDARY_BADGE]. A sleek translucent cursor shimmer sweeps across both pills during the hold phase, lifting each card slightly with a diagonal highlight pass and running a delicate cobalt laser gleam over the QR tile. Toggling Transparent Backdrop clears the porcelain daylight fill to a clean neutral alpha checkerboard while preserving crisp frosted pills, soft shadows, and full alpha transparency for direct video compositing.
   Layout: Fixed 100vw × 100dvh viewport (overflow: hidden). Composition scales proportionally from viewport dimensions so 1440×900 desktop displays an expansive, high-craft horizontal badge lockup and 390×844 mobile seamlessly stacks the two frosted pills vertically with generous margins, clear legibility, zero cropping, and zero horizontal overflow. Supports Full Bleed, 16:9 Widescreen, and 9:16 Vertical safe-frame guide overlays.
   Motion: Auto-plays immediately at 60fps in a smooth 6.0s loop (or pauses on signature frame t=3.85s under prefers-reduced-motion) driven purely by deterministic renderAt(elapsedSec). Supports Spacebar Play/Pause and R key instant restart.
2. **Compact Bottom-Right Studio Pill & Collapsible Drawer** — A compact frosted-glass floating control pill pinned to the bottom-right corner and wrapped with the mandatory data-vf-stage-chrome attribute so thumbnail and hover video captures stay completely unobstructed while interactive visitors get full studio control. Collapsed by default. Includes: Play/Pause button, quick Restart button, interactive timeline scrubber with keyframe phase ticks (Icon, Type, Badges, Shimmer) and monospace clip timecode (e.g. 03.8s / 06.0s — clip playback seconds only), Web Audio toggle button (muted by default; enables procedural glass-marimba bounce pop, wordmark chord bloom, staggered badge pops, and shimmer chime), Backdrop toggle button (Solid Daylight / Midnight Glass vs Transparent Alpha Checker), and 'Studio' button toggling a collapsible 350px glass drawer above the pill with 3 tabs: (1) Controls — live inputs for Brand, Tagline, Primary Badge, Secondary Badge, and Micro Kicker, Palette presets (Cobalt Glass, Emerald Mint, Sunset Coral, Midnight Quartz), Icon Motif selector (Prism Wave, Orbit Ring, Spark Diamond, Pulse Bars), Stage Surface switcher (Frosted Daylight / Midnight Glass), Speed selector (0.75x / 1.0x / 1.25x), and Aspect Frame guide (Full / 16:9 / 9:16); (2) Export — 'Export 60fps WebM' (records full 6.0s deterministic outro sequence at 60fps with live progress % and downloads watermark-free .webm) and 'Export 2x PNG' (downloads crisp 2× current frame with true alpha transparency in Transparent mode); (3) Code — live-parameterized copyable tabs for Web (standalone Canvas 2D ES module), HyperFrames (deterministic HTML/JS composition calling renderAt(t)), and Remotion (React TSX Composition using useCurrentFrame and useVideoConfig). The subtle [CREDIT] attribution link lives cleanly inside the drawer footer.
   Layout: Pinned bottom-right (bottom: 16px, right: 16px, z-index: 30) with data-vf-stage-chrome on the outer wrapper. Compact single row (<= 46px tall) on desktop; switches cleanly to a bottom-docked floating bar (left: 12px, right: 12px, bottom: 12px) on mobile (< 640px). Expanded drawer floats cleanly above the pill (max-width: min(360px, calc(100vw - 24px)), max-height: 62dvh with internal scroll) and closes via toggle button, Escape key, or outside click.
   Motion: Smooth 180ms cubic-bezier(0.16, 1, 0.3, 1) glass spring slide-fade on drawer open/close, crisp button press detents, and subtle pulsing sapphire indicator while recording WebM.

## Assets
- icon: Install lucide-react (ISC license) for minimal studio control icons (Play, Pause, RotateCcw, Volume2, VolumeX, Layers, SlidersHorizontal, Download, Code2, Copy, Check, X, Video, Image, Sparkles).
- font: Self-host @fontsource/plus-jakarta-sans, @fontsource/inter, and @fontsource/jetbrains-mono via npm imports (OFL-1.1). Zero external font CDN requests.
- image: All frosted-daylight refraction blooms, beveled squircle app icons, geometric app emblems, generic smartphone download icons, procedural QR code matrices, glass pill layers, and cursor shimmers are 100% procedurally rendered in HTML5 Canvas 2D with zero external images.

## Don'ts
- Do not include any real mobile storefront logos, trademarks, store brand names, or proprietary badge artwork anywhere in the canvas, controls, presets, or generated code.
- Do not draw recognizable commercial smartphone hardware silhouettes or branded device frames.
- Do not add any top navigation bar, persistent sidebar, marketing copy sections, feature grids, or visible page footers outside the collapsible studio drawer — the motion canvas must occupy 85%+ of the viewport.
- Do not omit data-vf-stage-chrome on the outer wrapper of the bottom-right control pill and collapsible drawer.
- Do not display any calendar dates, years, release dates, or wall-clock timestamps anywhere in the UI or canvas (only clip playback timecode like 03.8s / 06.0s).
- Do not mention any real brands, video editing software names, or competitor platforms anywhere in the UI, code, or generated snippets.
- Do not load any external fonts, images, audio files, scripts, or CDN assets; bundle everything locally into dist/ with Vite base: './' and sourcemap: false.
- Do not use Math.random() inside renderAt(elapsedSec) — keep the QR matrix, sheen sweep, and spring choreography 100% deterministic for frame-accurate scrubbing and WebM/PNG export.
- Do not autoplay Web Audio on page load; initialize AudioContext strictly on the user's explicit audio toggle click.
- Do not allow clipped badges, overlapping text, or horizontal overflow at 390×844 mobile or 1440×900 desktop.

---
— Prompt by VibeFather · https://vibefather.ai/t/mobile-app-download-badge-bounce-fx · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
