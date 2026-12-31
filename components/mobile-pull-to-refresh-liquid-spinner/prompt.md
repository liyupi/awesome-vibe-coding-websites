# Mobile Pull-to-Refresh Liquid Spinner

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A zero-chrome minimalist studio stage showcasing ONE atomic Mobile Pull-to-Refresh Liquid Droplet Spinner component for [BRAND] ('[FEED_TITLE]', liquid accent [ACCENT_HEX], detachment threshold [PULL_THRESHOLD]px) centered on a pure #FFFFFF white canvas (with optional #07090E obsidian toggle in the collapsed corner drawer). Features a translucent glass floating mobile feed card (no fake phone frame), an SVG gooey metaball liquid meniscus that stretches elastically under pointer/touch drag or one-tap Trigger Pull, rubber-band resistance physics, a tactile threshold tick arc, smooth morph into a spinning precision ring and emerald completion badge, and a collapsed bottom-right Controls & Code corner pill tagged with data-vf-stage-chrome containing copyable React/Tailwind/shadcn TSX.

- Audience: Design engineers, mobile UI specialists, and React developers seeking a production-ready tactile pull-to-refresh micro-interaction with real spring physics and SVG metaball fluid morphing.
- Goal: Present a singular, museum-grade tactile liquid pull-to-refresh component centered on a spotless studio stage with zero surrounding webpage chrome, immediately legible liquid droplet geometry on initial load, smooth 60fps pointer/touch drag and one-tap refresh cycles, and clean copyable TSX source.
- Tone: Optical frosted-glass clarity meets tactile industrial precision: crisp porcelain studio surfaces, specular cobalt-azure fluid highlights, responsive rubber-band spring detents, and uncluttered craftsmanship.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build: { sourcemap: false, target: 'es2020' } so all assets resolve cleanly from any static subpath with zero source maps.
  - Import @fontsource/plus-jakarta-sans (500, 600, 700) and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx and map fontFamily.sans and fontFamily.mono in tailwind.config.ts.
  - Centralize all variable defaults ([BRAND], [FEED_TITLE], [ACCENT_HEX], [PULL_THRESHOLD]), fictional feed items (with relative timestamps like 'Just now', '3m ago', '12m ago', '28m ago' and zero calendar years or dates), incoming refresh dispatches, spring physics presets (Snappy, Balanced, Elastic), and the copyable React/Tailwind/shadcn LiquidPullToRefresh.tsx snippet in src/content.ts.
  - Implement a dedicated SVG metaball renderer in src/components/LiquidDropletWell.tsx using a clean SVG filter (<feGaussianBlur> + alpha-contrast <feColorMatrix values='1 0 0 0 0  0 1 0 0 0  0 0 1 0 0  0 0 0 22 -9' />) linking an anchored top ceiling meniscus curve with a descending teardrop bead that elongates smoothly along velocity, pinches into a thin viscous filament near [PULL_THRESHOLD]px, detaches on release, and cross-fades cleanly into a crisp 28px precision conic/SVG arc spinner and emerald check pill without filter blur clipping the spinner.
  - Implement real requestAnimationFrame spring-damper physics and logarithmic rubber-band drag resistance (y = maxPull * (1 - Math.exp(-rawDy / resistance))) in src/lib/springPhysics.ts supporting mouse pointer drag, touch drag, and an automated 'Trigger Pull' choreography (smooth elastic pull down past threshold -> momentary tension hold -> liquid snap & spin for 1050ms -> emerald synced badge -> gentle spring snapback inserting a fresh card at the top of the feed).
  - Implement zero-dependency Web Audio API tactile sound synthesis in src/lib/tactileAudio.ts (strictly muted/inactive until the user explicitly enables sound in the Controls popover after a user gesture), generating soft micro-ticks at 25%/50%/75% pull intervals, a resonant liquid drop pop at threshold crossing, and a warm two-note completion chime.
  - Honor prefers-reduced-motion: reduce by disabling continuous ambient droplet breathing and collapsing spring oscillation into crisp 150ms eased state transitions.

## Variables
- [BRAND] — Fictional mobile app brand (default: "Driftline"). Short invented product name displayed subtly in the frosted mobile feed pull-header.
- [FEED_TITLE] — Mobile feed header title (default: "Design Pulse"). Concise 2-word title in the floating mobile feed header.
- [ACCENT_HEX] — Liquid droplet primary hex color (default: "#2563EB"). Primary saturated pigment for the SVG metaball droplet, specular gradient, and precision spinner ring.
- [PULL_THRESHOLD] — Detachment pull threshold in pixels (default: "84"). Numeric pull distance in px where the liquid neck snaps and arms refresh (default 84).
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/mobile-pull-to-refresh-liquid-spinner in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

## Design
### Colors
- Pure Studio Canvas `#FFFFFF` — Default zero-chrome full-viewport minimalist gallery canvas (switchable to Obsidian #07090E inside the collapsed corner Controls popover)
- Frosted Glass Feed Surface `#F8FAFC` — Translucent glass mobile feed shell and recessed liquid well chamber with subtle inner top specular highlight
- Crisp Card Porcelain `#FFFFFF` — Individual interactive mobile dispatch cards with layered soft drop shadow and 1px hairline border
- Deep Slate Ink `#0F172A` — Primary feed titles, headline copy, and high-contrast numeric indicators (WCAG AAA on white)
- Calibrated Slate Muted `#64748B` — Relative timestamps ('Just now', '3m ago'), subtle drag cue labels, and secondary card summaries
- Liquid Cobalt Core `#2563EB` — Primary SVG metaball liquid droplet body, meniscus bridge, and active Trigger Pull emphasis (driven by [ACCENT_HEX])
- Optical Cyan Glint `#0EA5E9` — Secondary fluid gradient lobe, droplet specular rim highlight, and spinning precision arc tail
- Detent Armed Emerald `#10B981` — Threshold-crossed armed pulse ring, tactile tick lock-in highlight, and 'Synced' completion check burst
- Architectural Hairline Rim `#E2E8F0` — 1px glass surface borders, recessed pull-track calibration ruler ticks, and divider rules

### Typography
- Feed header title, card titles, Trigger Pull action pill, and Controls/Code drawer headings: Plus Jakarta Sans (OFL), weights 500/600/700
- Tabular pull-depth readout (e.g. '66 / 84 px'), tension percentage badge, relative feed timestamps, and copyable TSX code viewer: JetBrains Mono (OFL), weights 400/500/600

### Layout & motion
- Spacing: Full-viewport 100dvh flex-centered studio stage with minimum 24px outer breathing room on mobile and generous gallery whitespace on 1440x900 desktop; standalone mobile feed component fixed at max-w-[380px] w-full with 20px internal header padding and 12px card stack rhythm.
- Radius: 32px outer floating glass feed surface, 20px inner feed cards, 9999px full pills for the Trigger Pull trigger, status badge, and collapsed bottom-right Controls & Code corner pill.
- Motion: Real-time rubber-band drag curve (y = maxPull * (1 - exp(-dy / resistance))) translating pointer or touch vertical drag directly into liquid well expansion and SVG metaball filament elongation
- Motion: SVG gooey metaball bridge uniting the top ceiling meniscus and descending cobalt-cyan liquid bead with dynamic neck thinning and clean pinch-off at [PULL_THRESHOLD]px
- Motion: Spring-damper release choreography (configurable stiffness/damping via Controls) morphing the detached droplet into a crisp 28px dual-arc precision spinner, then an emerald checkmark pop, then sliding a fresh feed card into index 0
- Motion: Initial showcase poised state: opens with the liquid droplet gracefully suspended at 76% pull tension (gentle subtle breathing oscillation) so the elastic liquid bridge and tactile tick ruler are immediately legible at frame 0, releasing smoothly into full interactive control on first drag or click
- Imagery: 100% crisp code-drawn SVG metaball liquid graphics, specular droplet highlights, calibrated hairline pull-ruler ticks, minimalist geometric monogram avatars for fictional feed authors, and lucide-react icons. Zero external bitmap downloads or stock images.

## Pages & Sections
### [BRAND] — Mobile Pull-to-Refresh Liquid Spinner (`index.html`)
1. **Pure Zero-Chrome Studio Stage** — Empty pure studio canvas (#FFFFFF default, switchable to deep obsidian #07090E in the corner Controls popover) containing ONLY the centered standalone floating mobile pull-to-refresh component and the collapsed bottom-right Controls/Code pill. Zero top navigation bar, zero page title banner, zero marketing paragraphs, zero sidebars, zero footers, and zero fake phone bezels or hardware notches.
   Layout: min-h-[100dvh] w-full flex items-center justify-center p-4 sm:p-8 relative overflow-hidden select-none on pure flat studio background.
   Motion: Smooth 240ms background and glass surface theme cross-fade when toggled inside Controls.
2. **Floating Mobile Glass Feed & Elastic Liquid Pull-Header** — Centered standalone 380px floating translucent glass mobile feed surface for [BRAND]. Top bar displays a compact brand glyph + '[FEED_TITLE]' on the left, live pull-state status dot, and a sleek tactile 'Trigger Pull' pill button on the right (with subtle down-arrow icon so desktop or mobile visitors can trigger a full simulated elastic pull with one tap, or drag anywhere down on the feed body). Immediately beneath the frosted header sits the expandable recessed Liquid Metaball Well: on initial load it renders in its poised showcase state (~64px open, 76% tension) showing the stretched cobalt-to-cyan SVG metaball liquid neck anchored to the header lip, specular glass highlight inside the droplet, a calibrated 9-tick horizontal/arc resistance gauge with tabular readout ('64 / [PULL_THRESHOLD] px · Pull to detach'), and a live state pill ('Pulling' / 'Release' / 'Refreshing' / 'Synced'). Below the liquid well sit 4 crisp stacked mobile dispatch cards (e.g., 'Optical Glass Spec v4', 'Spring Curve Audit', 'Haptic Detent Notes', 'Micro-Arc Timing') with invented author names (Maya Lin, Devon Park, Soren Lind, Priya Nair), category chips, compact metric pills, and relative timestamps ('Just now', '3m ago', '14m ago', '29m ago' — zero calendar years/dates). Dragging down past [PULL_THRESHOLD]px illuminates the emerald armed ring; releasing triggers the liquid snap-off, 1.05s spinning precision ring, emerald checkmark pop, and prepends a newly rotated fictional dispatch card at the top of the list.
   Layout: w-full max-w-[380px] rounded-[32px] border border-slate-200/90 bg-slate-50/85 backdrop-blur-xl shadow-[0_24px_64px_-20px_rgba(15,23,42,0.16),0_2px_8px_rgba(15,23,42,0.05)] overflow-hidden relative; top sticky glass bar (px-5 py-4), elastic SVG liquid well container dynamically sized by spring height (0px to 132px), and pointer-draggable feed list (px-3.5 pb-4 space-y-2.5 cursor-grab active:cursor-grabbing touch-none).
   Motion: 60fps requestAnimationFrame spring solver driving pullY, dropletY, neckWidth, spinnerRotation, and card list translateY; smooth velocity-stretched SVG metaball bridge snapping into a clean non-blurred rotating precision ring; staggered spring entrance when a newly refreshed card slides into slot 0.
3. **Collapsed Corner Controls & Code Pill** — ONE minimal floating glass pill cluster pinned strictly to fixed bottom-4 right-4 and wrapped in an element carrying data-vf-stage-chrome. Collapsed by default on load so the studio stage remains 100% pure. Contains two crisp micro-buttons: 'Controls' (SlidersHorizontal icon) and 'Code' (Code2 icon). Clicking 'Controls' opens a sleek 272px floating popover directly above the pill offering: Stage Canvas toggle (Light #FFFFFF / Obsidian #07090E), Liquid Viscosity slider (4 to 10 blur intensity), Spring Feel segmented control (Snappy / Balanced / Elastic), Initial Pose toggle (Showcase Poise / Rest Collapsed), and Web Audio Ticks switch (Off by default). Clicking 'Code' opens a clean floating code sheet (max-w-[560px]) showing clean, self-contained React + Tailwind + shadcn TSX source for LiquidPullToRefresh.tsx with tabs for 'Component TSX' and 'Usage' plus a one-click 'Copy TSX' button with instant checkmark confirmation.
   Layout: fixed bottom-4 right-4 z-40 with data-vf-stage-chrome attribute; compact h-10 rounded-full pill bar with 1px hairline border, backdrop-blur-md, and subtle shadow; popover and code drawer open upward from bottom-16 right-4 without ever shifting the centered component.
   Motion: Crisp 180ms scale-and-fade spring popover entry anchored from bottom-right origin.

## Assets
- image: Code-drawn SVG gooey metaball liquid droplet, meniscus ceiling bridge, specular highlight arcs, calibrated pull-tension tick marks, and spinning precision ring rendered inline in React.
- icon: lucide-react (ISC license): ArrowDown, RefreshCw, Check, SlidersHorizontal, Code2, Copy, Volume2, VolumeX, Sparkles, Sun, Moon, X.
- font: Self-hosted via @fontsource/plus-jakarta-sans (OFL-1.1) and @fontsource/jetbrains-mono (OFL-1.1) imported directly in src/main.tsx.

## Don'ts
- Do not add any top page header, navigation bar, hero marketing headline, descriptive blurb, sidebar, or page footer outside the centered atomic component.
- Do not draw a fake smartphone bezel, hardware notch, Dynamic Island, battery/signal status bar, or any recognizable commercial device silhouette.
- Do not hardcode any calendar year (such as 2024, 2025, 2026, or 2027) or calendar date anywhere in UI copy, feed timestamps, code comments, or sample data; use relative times only ('Just now', '3m ago').
- Do not leave the Controls popover or Code drawer expanded on initial load; both must start strictly collapsed inside the bottom-right corner pill carrying data-vf-stage-chrome.
- Do not hide the liquid droplet completely at 0px on initial page load; open in the poised showcase pull state (~76% tension) so the signature elastic liquid metaball bridge is immediately visible on first paint and remains seamlessly interactive on drag or click.
- Do not load external CDN fonts, scripts, stylesheets, or remote images; bundle all Fontsource fonts and SVG graphics locally with zero external network requests.
- Do not emit source maps in production (sourcemap: false) and do not copy src/ files into dist/.
- Do not auto-play Web Audio on page load or throw AudioContext errors; synthesize sounds strictly after explicit user toggle.
- Do not mention real social apps, real brands, or VibeFather anywhere in the UI copy.

---
— Prompt by VibeFather · https://vibefather.ai/t/mobile-pull-to-refresh-liquid-spinner · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
