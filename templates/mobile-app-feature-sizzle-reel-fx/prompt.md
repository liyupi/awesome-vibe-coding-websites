# Mobile App Feature Sizzle Reel FX

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A full-viewport 60fps fast-paced 3-act mobile app launch sizzle reel motion studio for [BRAND] occupying 85%+ of the viewport with dual Bright Daylight Editorial (#F7F8FA) and Dark Neon (#080A10) themes plus Transparent Alpha compositing. Across a deterministic 9.0-second loop: Act 1 slams the kinetic hook headline [HOOK_HEADLINE] into a spring-bouncing geometric mobile UI card; Act 2 quick-cuts via crisp tonal swipe wipes across three animated feature micro-cards ([FEATURE_ONE], [FEATURE_TWO], [FEATURE_THREE]); Act 3 lands with a bold generic Download Free badge and an animated 4.9-star rating burst with subtle procedural Web Audio whooshes and chimes. Features Play/Pause + timeline scrubber with 3-act ticks, live customization, genuine client-side 60fps WebM and 2x PNG exports, and synchronized Web Canvas / HyperFrames / Remotion code inside a compact bottom-right data-vf-stage-chrome floating dock.

- Audience: Mobile app makers, growth marketers, indie founders, and motion designers creating punchy launch sizzle reels and feature teasers locally in the browser.
- Goal: Deliver a razor-sharp, unobstructed 60fps 3-act app feature sizzle reel studio with deterministic frame rendering, dual Daylight/Dark Neon themes, genuine WebM/PNG export, and copyable Web / HyperFrames / Remotion code.
- Tone: High-energy daylight editorial clarity, expressive tonal pill color accents, razor-sharp kinetic timing, and tactile launch polish.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource-variable/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build: { sourcemap: false } so static output runs cleanly from any relative subpath with zero source maps.
  - Import @fontsource-variable/plus-jakarta-sans and @fontsource/jetbrains-mono directly in src/main.tsx; map Tailwind fontFamily sans and mono and ensure canvas rendering awaits document.fonts.ready for crisp kinetic typography.
  - Store [BRAND], [HOOK_HEADLINE], [FEATURE_ONE], [FEATURE_TWO], [FEATURE_THREE], [ACCENT_HEX], three domain presets (Flow Productivity, Pulse Fitness, Milo Language), tonal accent palettes, dual theme palettes (Daylight Editorial & Dark Neon), and synchronized Web Canvas / HyperFrames / Remotion code generators in src/content.ts.
  - Implement the deterministic 60fps 3-act Canvas 2D motion engine in src/engine/sizzleRenderer.ts exposing renderSizzleFrame(ctx, width, height, dpr, timeSec, config) with exact cubic/spring easing curves, directional tonal swipe wipes, animated procedural mobile UI micro-cards (zero commercial hardware bezels), and Act 3 golden star-burst particle physics so live playback, scrubbing, 2x PNG export, and 60fps WebM capture match frame-for-frame across Solid and Transparent Alpha modes.
  - Implement a procedural Web Audio foley synthesizer in src/lib/audio.ts (muted by default, AudioContext unlocked strictly on user toggle click) generating a tight sub-bass kinetic thud on Act 1 slam, crisp bandpass noise swipe whooshes across Act 2 quick cuts, and a bright 5-note ascending star-pop chime on Act 3 finale, with zero external audio files.
  - Expose window.__vfRenderAt = (t: number) => void for deterministic frame verification and honor prefers-reduced-motion by pausing auto-playback on the crisp Act 3 peak showcase frame (t = 7.40s) while keeping timeline scrubbing, editing, and export fully functional.
  - Set document <title> to '[BRAND] — Mobile App Feature Sizzle Reel FX' and include an inline geometric indigo-amber kinetic spark SVG favicon in index.html.

## Variables
- [BRAND] — Featured mobile app name (default: "Kino"). Fictional mobile app name shown across the Act 1 UI card pill, Act 3 download finale, page title, and exported code.
- [HOOK_HEADLINE] — Act 1 kinetic hook headline (default: "Plan Less. Move Faster."). Punchy 3-5 word opening hook that slams into Act 1 above the spring-bouncing mobile UI card.
- [FEATURE_ONE] — Act 2 first feature cut headline (default: "One-Tap Voice Capture"). Short 2-4 word headline for the first swipe-wipe feature micro-card in Act 2.
- [FEATURE_TWO] — Act 2 second feature cut headline (default: "Live Focus Rhythms"). Short 2-4 word headline for the second swipe-wipe feature micro-card in Act 2.
- [FEATURE_THREE] — Act 2 third feature cut headline (default: "Instant Team Sync"). Short 2-4 word headline for the third swipe-wipe feature micro-card in Act 2.
- [ACCENT_HEX] — Primary expressive tonal accent hex (default: "#4F46E5"). Primary vivid accent driving tonal swipe curtains, kinetic badge fills, and download CTA highlights.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/mobile-app-feature-sizzle-reel-fx in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/mobile-app-feature-sizzle-reel-fx?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/mobile-app-feature-sizzle-reel-fx · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
