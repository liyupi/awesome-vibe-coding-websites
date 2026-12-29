# 3D Mobile App Promo Showcase FX

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A pure-stage 60fps 3D multi-device mobile app launch showcase motion studio for [BRAND] occupying 85%+ of the viewport on deep obsidian (#06080E) with luminous cyan-violet rim lighting. Three generic borderless obsidian glass slabs (strictly zero commercial smartphone hardware silhouettes) orbit and tilt smoothly in deterministic 3D perspective, mapping three live animated procedural app UI screens alongside a diagonal specular glass sweep, floating feature callout pills ([CALLOUT_ONE], [CALLOUT_TWO], [CALLOUT_THREE]), and a clean studio lockup featuring [BRAND] and [TAGLINE]. Features Play/Pause + timeline scrubbing, optional procedural Web Audio synth rise, Solid Obsidian & Transparent Alpha backdrop modes, live customization, genuine client-side 60fps WebM and 2x PNG exports, and copyable Web Canvas / HyperFrames / Remotion code folded cleanly into a compact bottom-right data-vf-stage-chrome floating dock.

- Audience: Mobile product founders, launch video makers, SaaS marketing teams, and motion engineers creating crisp 3D app showcase sequences directly in the browser.
- Goal: Deliver an unobstructed, museum-grade 60fps 3D multi-slab mobile app promo studio with deterministic frame rendering, realistic specular rim lighting, transparent alpha WebM/PNG export, and synchronized Web/HyperFrames/Remotion code.
- Tone: Studio obsidian precision, luminous cyan-violet optical rim lighting, effortless 3D spatial poise, and razor-sharp legibility.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource-variable/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build: { sourcemap: false } so static output runs cleanly from any relative subpath with zero source maps.
  - Import @fontsource-variable/plus-jakarta-sans and @fontsource/jetbrains-mono directly in src/main.tsx; map Tailwind fontFamily sans and mono and ensure canvas typography uses Plus Jakarta Sans and JetBrains Mono after document.fonts.ready.
  - Store [BRAND], [TAGLINE], [CALLOUT_ONE], [CALLOUT_TWO], [CALLOUT_THREE], [ACCENT_HEX], three domain presets (Luminous Fintech, Spatial Wellness, AI Workspace), accent rim pairs, and synchronized Web Canvas / HyperFrames / Remotion code generators in src/content.ts.
  - Build a deterministic 3D perspective HTML5 Canvas 2D renderer in src/engine/showcase3d.ts paired with high-DPI offscreen procedural app screen renderers in src/engine/appScreens.ts exposing renderShowcaseFrame(ctx, width, height, dpr, timeSec, config) so live 60fps playback, scrubbing, 2x PNG export, and 60fps WebM capture produce frame-identical visuals with full Solid Obsidian and Transparent Alpha support.
  - Implement a procedural Web Audio synth engine in src/lib/audio.ts (muted by default, AudioContext unlocked strictly on user toggle click) generating a soft warm low-pass harmonic synth swell synced to orbit crests and delicate glass shimmer tones on callout reveals, with zero external audio files.
  - Expose window.__vfRenderAt = (t: number) => void for deterministic frame inspection and honor prefers-reduced-motion by pausing auto-playback at the hero peak showcase frame (t = 4.20s) while keeping timeline scrubbing, editing, and export fully functional.
  - Set document <title> to '[BRAND] — 3D Mobile App Promo Showcase FX' and include an inline geometric obsidian-cyan prism SVG favicon in index.html.

## Variables
- [BRAND] — Featured mobile app name (default: "Veloce"). Fictional mobile app name rendered in the top studio lockup, center slab UI header, and exported code snippets.
- [TAGLINE] — App launch tagline (default: "Zero-latency treasury in your pocket"). Short 4-7 word launch positioning line displayed crisply beneath [BRAND] on the showcase stage.
- [CALLOUT_ONE] — First floating feature pill (default: "Instant Ledger Sync"). Concise 2-3 word callout floating beside the left orbiting 3D device slab.
- [CALLOUT_TWO] — Second floating feature pill (default: "Biometric Vault Lock"). Concise 2-3 word callout floating near the hero center 3D device slab.
- [CALLOUT_THREE] — Third floating feature pill (default: "Live Yield Telemetry"). Concise 2-3 word callout floating beside the right orbiting 3D device slab.
- [ACCENT_HEX] — Primary rim light accent hex (default: "#38BDF8"). Luminous rim highlight color paired with electric violet across the 3D slab edges, screen charts, and floating callout accents.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/3d-mobile-app-promo-showcase-fx in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/3d-mobile-app-promo-showcase-fx?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/3d-mobile-app-promo-showcase-fx · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
