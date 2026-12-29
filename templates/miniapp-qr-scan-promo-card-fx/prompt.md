# Miniapp QR Scan Promo Card FX

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A pure full-viewport 60fps transparent-ready motion studio that renders a frosted-daylight glass QR scan promo card outro for [BRAND], featuring a deterministic procedural QR matrix, vivid emerald laser scanner sweep, synchronized mini-app preview pop-up, synthesized Web Audio scan tones, local 60fps WebM and 2x PNG export, and copyable Web / HyperFrames / Remotion code inside a compact collapsible corner pill.

- Audience: Video creators, indie makers, mobile product teams, and growth marketers who need crisp animated QR scan outro overlays for launch videos and social reels.
- Goal: Let anyone preview the signature frosted glass QR scan motion on an uncluttered full-viewport stage, customize copy and colors live, export transparent 60fps WebM or 2x PNG offline, or copy production-ready code.
- Tone: Crisp, luminous, tactile, studio-grade frosted daylight glass with energetic emerald scanner precision.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource-variable/plus-jakarta-sans (OFL-1.1), @fontsource-variable/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build.sourcemap: false in vite.config.ts so all bundled assets resolve cleanly under static subpaths without source maps.
  - Import @fontsource-variable/plus-jakarta-sans, @fontsource-variable/inter, and @fontsource/jetbrains-mono in src/main.tsx and call document.fonts.ready before locking Canvas typography.
  - Keep all default content, variable values, accent presets, and code snippet generators inside src/content.ts so swapping variables updates the entire canvas and exported code consistently.
  - Isolate the deterministic animation engine inside src/engine/renderScene.ts exposing renderAt(ctx, width, height, t, state, opts) and a seeded 25x25 geometric QR matrix generator with 3 finder patterns, quiet zone, and center badge cutout.
  - Isolate pure Web Audio synthesis in src/engine/sound.ts (muted by default; activates only on explicit user click on the Sound toggle; plays a soft glass settle tick, filtered laser sweep shimmer, and dual-harmonic lock-on ping without any external audio files).
  - Isolate local 60fps WebM recording (canvas.captureStream(60) + MediaRecorder with vp9/vp8 fallback preserving alpha when transparent mode is enabled) and 2x high-DPI PNG rendering in src/engine/exporter.ts.

## Variables
- [BRAND] — Miniapp name (default: "Linden Go"). Short invented product or mini-app name displayed on the promo card and preview pop-up.
- [APP_TAGLINE] — Short subtitle (default: "Order ahead · Skip the morning line"). Concise 4–7 word benefit line shown inside the mini-app preview pop-up.
- [CTA_TEXT] — Scan call-to-action (default: "Scan to Open Miniapp"). Action pill text printed below the frosted QR code card.
- [QR_SEED] — QR payload text (default: "lindengo.app/pickup"). Short URL or identifier used to deterministically seed the geometric QR matrix pattern.
- [ACCENT_HEX] — Scanner accent hex (default: "#10B981"). Primary hex color for the glowing scanner beam, reticle corners, and active pill highlights.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/miniapp-qr-scan-promo-card-fx in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

## Design
### Colors
- Daylight Mist Canvas `#EEF4F7` — Primary frosted-daylight studio backdrop in Solid mode, layered with soft sky and mint radial fields
- Sky Horizon Wash `#DDF1FA` — Upper-left tonal-expressive daylight atmosphere wash behind the floating frosted glass card
- Frosted Glass Panel `#FFFFFF` — Translucent white glass card body (rgba 0.76) with specular 1.5px rim highlight and inner refraction sheen
- Deep Slate Ink `#0F172A` — High-contrast primary typography, deterministic QR matrix modules, and crisp viewfinder brackets
- Cool Slate Muted `#475569` — Secondary descriptors, micro metadata pills, and drawer form labels
- Vivid Emerald Laser `#10B981` — Signature laser scanner beam core, verified lock-on ring, and primary interactive accent
- Luminous Mint Glow `#34D399` — Trailing phosphor scan gradient, active dot sparkle, and specular edge refraction bloom
- Refraction Cobalt `#0EA5E9` — Secondary cool tonal glow accent balancing the frosted glass card edge and mini-app badge

### Typography
- Display & Card Headings: Plus Jakarta Sans (OFL), weights 600/700/800
- Body & UI Labels: Inter (OFL), weights 400/500/600
- Technical Payload & Code Drawer: JetBrains Mono (OFL), weights 400/500/600

### Layout & motion
- Spacing: Full-viewport zero-chrome stage (100vw × 100dvh, overflow hidden) where the animation canvas occupies 100% of the viewport with the hero motion composition framed comfortably inside the central 86% safe area; bottom-right collapsible corner chrome sits 16px inset from viewport edges.
- Radius: 32px outer frosted promo card, 20px recessed QR matrix well, 22px floating mini-app preview card, 999px CTA and corner chrome pills, 4px softly rounded QR finder modules.
- Motion: Deterministic 5.20s seamless 60fps master cycle driven by renderAt(ctx, width, height, t, state, opts) using analytic spring curves (stiffness 260, damping 22) and smoothstep envelopes.
- Motion: Phase 1 (0.00s–0.75s): Frosted glass promo card springs upward from +44px with subtle 3D tilt-settle (0.92 -> 1.00 scale) while tonal daylight light sweeps diagonally across its specular bevel edge.
- Motion: Phase 2 (0.75s–2.35s): Four emerald corner reticle brackets expand and lock onto the QR matrix well; the vivid emerald laser beam (#10B981 -> #34D399) sweeps cleanly top-to-bottom and returns mid-frame with trailing phosphor fade and micro shimmer pulses on intersected QR modules.
- Motion: Phase 3 (2.15s–4.45s): Scan lock-on ripple radiates from the QR center monogram badge, a verified emerald check chip clicks into place, and the companion mini-app preview card springs out smoothly to the right (or above on narrow 390px mobile viewports) revealing [BRAND], [APP_TAGLINE], instant-open metric badges, and a glowing shimmer across the [CTA_TEXT] pill.
- Motion: Phase 4 (4.45s–5.20s): Gentle floating micro-hover hold with soft specular glint sweep, followed by a smooth settle transition back into the next seamless loop.
- Motion: Opens on initial load already playing cleanly from t = 2.40s (signature active state with frosted card, active emerald scanner beam, and popped mini-app preview clearly visible immediately) so no first frame is blank; under prefers-reduced-motion, pauses statically at the crisp hero peak frame t = 2.55s.
- Imagery: 100% procedural high-DPI HTML5 Canvas 2D rendering with custom layered translucent frosted glass surfaces, diagonal specular glass sheen, radial tonal daylight mist fields, seeded geometric QR matrix, glowing emerald laser sweep, and crisp inline Lucide UI icons inside the collapsible corner drawer. Zero external image or audio files.

## Pages & Sections
### [BRAND] — QR Scan Promo Card FX (`index.html`)
1. **Full-Viewport 60fps Motion Canvas Stage** — A clean, edge-to-edge studio canvas occupying 100% of the viewport (with the active motion graphic occupying 85%+ of the central safe frame) and zero permanent headers, sidebars, marketing paragraphs, or page footers. In Solid mode, renders a luminous frosted-daylight tonal backdrop (#EEF4F7 with drifting soft sky #DDF1FA and mint #D1FAE5 ambient glows plus ultra-fine dot grid micro-texture). In Transparent mode, displays a subtle neutral transparency checkerboard behind the transparent-cleared canvas so creators immediately see alpha edges while exported WebM and 2x PNG files preserve true alpha=0 transparency. At the center of the stage sits the signature layered frosted glass QR Promo Card for [BRAND]: a translucent white rounded card with 1.5px specular bevel edge, soft multi-stop ambient shadow, floating emerald status pill ('INSTANT MINIAPP · READY'), crisp recessed square QR well containing a deterministic 25×25 rounded-module geometric QR code seeded from [QR_SEED] with three architectural finder squares and a custom vector monogram badge at the center, four animated emerald corner scan brackets, the sweeping vivid emerald laser scan beam (#10B981) with trailing phosphor sheen and illuminated module glints, and the bottom [CTA_TEXT] glass action pill with monospaced [QR_SEED] caption. As the scanner beam completes its sweep, a companion frosted mini-app preview card pops cleanly beside the main card (docking neatly below/overlapping on 390px mobile screens so nothing clips) showcasing a procedural geometric brand emblem, '[BRAND]', '[APP_TAGLINE]', two crisp micro-badges ('Instant Launch', 'No Install'), and a verified emerald scan-lock indicator.
   Layout: Fixed 100vw × 100dvh full-bleed stage with ResizeObserver-backed high-DPI HTML5 `<canvas>` (dpr clamped 1–2 for real-time 60fps smoothness; exact 2x offscreen resolution for PNG export). Responsive layout math inside renderAt() automatically switches between a horizontal hero composition on desktop (1440×900: main QR card centered-left + popped mini-app preview card floating right with connecting emerald telemetry arc) and a balanced vertical stacked composition on mobile (390×844) with generous safe margins.
   Motion: Starts live at t = 2.40s in the signature active scanned state and loops seamlessly every 5.20s via requestAnimationFrame synced to a deterministic clock. Clicking directly on the canvas smoothly toggles play/pause with a brief subtle HUD pulse; scrubbing in the drawer calls renderAt(t) instantaneously with zero stutter.
2. **Collapsible Bottom-Right Stage Chrome Pill** — A single compact, frosted glass pill bar pinned at the outer bottom-right corner (`bottom: 16px; right: 16px`) and explicitly wrapped in a container carrying the HTML attribute `data-vf-stage-chrome`. In its default collapsed state, the pill stays minimal and unobtrusive with quick-action icon/label buttons: Play/Pause, Transparent/Solid backdrop toggle, Web Audio Sound toggle (muted by default with clear icon state), and three drawer tab triggers (`Controls`, `Export`, `Code`). Opening any tab expands a sleek frosted glass floating popover drawer (`max-width: 340px`, max-height constrained for mobile and desktop with internal scroll) directly above the pill without ever shifting or resizing the underlying animation canvas. The bottom footer line inside the expanded drawer discreetly displays the optional [CREDIT] link so the open canvas remains 100% zero-chrome.
   Layout: Fixed corner overlay (`position: fixed; right: 16px; bottom: 16px; z-index: 30`) with `data-vf-stage-chrome` on the outer wrapper. Pill height 44px, rounded-full frosted glass surface (`bg-white/82 backdrop-blur-xl border border-slate-900/10 shadow-lg`), with clean 40px+ touch targets on mobile.
   Motion: Drawer opens and closes with a crisp 180ms cubic-bezier(0.22, 1, 0.36, 1) scale-and-fade transition from bottom-right origin; switching tabs cross-fades panels smoothly without layout jump.
3. **Controls, Export & Code Drawer Panels** — Three tabbed panels inside the collapsible bottom-right drawer:
1) Controls tab: deterministic timeline scrubber slider (0.00s–5.20s) with numeric readout and speed chips (`0.75×`, `1×`, `1.25×`), live text inputs for App Title (default '[BRAND]'), Subtitle (default '[APP_TAGLINE]'), CTA Pill (default '[CTA_TEXT]'), and QR Payload Seed (default '[QR_SEED]'), four curated tonal accent presets (Emerald `#10B981`, Cobalt `#0EA5E9`, Coral `#F43F5E`, Violet `#7C3AED`) plus custom color picker, Backdrop switch (`Frosted Daylight` vs `Transparent Alpha`), and Web Audio FX switch (`Muted` / `Scan Chime On`) with a quick 'Test Chime' button.
2) Export tab: real offline browser exporters — 'Export 60fps WebM' button (renders one full 5.20s deterministic loop at 60fps via offscreen canvas captureStream + MediaRecorder with transparent alpha channel when Transparent mode is active, showing live progress percentage and saving `<brand-slug>-qr-outro.webm`), plus 'Export 2x PNG' button (renders a crisp 2x high-DPI PNG at current frame or peak hero frame `t = 2.55s` with transparent or frosted backdrop, saving `<brand-slug>-qr-outro-2x.png`) and an option toggle for 'Current Frame' vs 'Hero Peak Frame'.
3) Code tab: segmented selector for `Web`, `HyperFrames`, and `Remotion` showing clean, syntax-highlighted, copy-ready TypeScript/HTML code that dynamically injects the user's current App Title, Tagline, CTA, QR Seed, Accent Hex, and Transparent mode setting, complete with a one-click Copy button and confirmation badge.
   Layout: Structured vertical stack inside the 340px frosted popover drawer (on 390px mobile, expands to `calc(100vw - 32px)` width cleanly above the bottom-right pill) with high-contrast slate labels, compact segmented controls, and monospace `<pre>` code viewport.
   Motion: Live form edits immediately re-render the canvas on the next animation frame; clicking Export triggers a smooth progress bar fill inside the button; clicking Copy shows a 1.5s emerald check state.

## Assets
- image: 100% procedural Canvas 2D graphics — layered frosted-daylight glass cards, specular edge bevels, seeded 25×25 geometric QR matrix, glowing emerald laser sweep, and geometric brand monogram drawn directly in src/engine/renderScene.ts. No external raster images.
- icon: lucide-react (ISC) icons imported locally for the collapsible corner chrome controls, playback, audio, backdrop, export, and code copy buttons.
- font: Self-hosted OFL fonts via @fontsource-variable/plus-jakarta-sans, @fontsource-variable/inter, and @fontsource/jetbrains-mono imported in src/main.tsx. Zero external font CDN requests.

## Don'ts
- No permanent sidebars, top navigation bars, hero marketing copy, feature grids, or page footers around the motion stage — the full-viewport canvas must occupy 85%+ of the viewport.
- Always attach the attribute data-vf-stage-chrome to the outer bottom-right floating Controls/Export/Code pill and drawer wrapper so thumbnail captures hide the chrome automatically while keeping live demos interactive.
- Never place real messaging app, OS, or platform logos or names (such as WeChat, Alipay, Apple, Google, iOS, Android) or commercial smartphone hardware bezels anywhere in the UI, code snippets, or defaults.
- No calendar years, timestamps, or dates anywhere on the frontend UI.
- No backend, no external API calls, no CDN scripts or stylesheets, no external image/audio/font URLs, and no source maps in dist/.
- Never start Web Audio automatically before a user gesture; default to muted and synthesize all scan sounds purely via Web Audio API oscillators and filters.
- Never open on a blank or invisible frame: initialize playback at t = 2.40s so the frosted glass card, emerald laser beam, and mini-app preview pop-up are immediately crisp and visible on load, and pause on hero frame t = 2.55s when prefers-reduced-motion is enabled.
- Keep all copy in clean US English, never mention VibeFather in the artwork itself (keep optional [CREDIT] discreetly inside the collapsible drawer), and never mention any competitor or restricted platform names.

---
— Prompt by VibeFather · https://vibefather.ai/t/miniapp-qr-scan-promo-card-fx · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
