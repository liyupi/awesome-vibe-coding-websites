# Mobile Tactile Volume Brightness HUD

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A standalone, zero-chrome tactile vertical glass volume and brightness slider HUD component for [BRAND] centered on a moody soft refractive slate gradient studio canvas. Features two thick frosted-glass vertical pill sliders with volume-preserving rubber-band stretch at 0% and 100%, continuously morphing inline SVG sun and speaker icons, subtle pitch-mapped Web Audio API feedback ticks, ambient backdrop luminance response, and crisp live tabular percentage readouts.

- Audience: Interaction designers, mobile UI engineers, and design-system teams building tactile glass control primitives with realistic physical drag feel.
- Goal: Present one reusable, tactile vertical frosted-glass HUD component at generous studio scale with authentic rubber-band overscroll physics, animated SVG icon morphing, pitch-mapped Web Audio ticks, and instant code copy.
- Tone: Tactile, optical, industrial-precision, fluid, and quietly expressive.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: motion (MIT), lucide-react (ISC), @fontsource-variable/space-grotesk (OFL-1.1), @fontsource-variable/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build: { sourcemap: false, target: 'es2020' }.
  - Import @fontsource-variable/space-grotesk and @fontsource-variable/jetbrains-mono directly in src/main.tsx.
  - Centralize all configurable defaults (brand, slider labels, initial percentage levels, preset scenes, and refractive backdrop themes) inside src/content.ts.
  - Isolate pure Web Audio API pitch-mapped detent ticks and overscroll limit thump synthesis inside src/lib/sound.ts unlocked strictly after the first user gesture.
  - Build custom animated SVG sun and speaker icons in src/components/MorphingHudIcons.tsx, the vertical rubber-band glass slider primitive in src/components/GlassVerticalSlider.tsx, the dual HUD composition in src/components/TactileHudStage.tsx, and the floating Controls/Code pill in src/components/StageControls.tsx.

## Variables
- [BRAND] — HUD hardware system name (default: "Sonara"). Short invented audio/optical control system name displayed subtly in the HUD micro-header.
- [BRIGHTNESS_LABEL] — Left slider label (default: "Display Glow"). Concise 2-word label beneath the vertical brightness glass slider.
- [VOLUME_LABEL] — Right slider label (default: "Audio Output"). Concise 2-word label beneath the vertical volume glass slider.
- [INITIAL_BRIGHTNESS] — Starting brightness percent (default: "76"). Initial integer level (0-100) for the Display Brightness glass slider on load.
- [INITIAL_VOLUME] — Starting volume percent (default: "68"). Initial integer level (0-100) for the Audio Volume glass slider on load.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/mobile-tactile-volume-brightness-hud in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/components/mobile-tactile-volume-brightness-hud?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/mobile-tactile-volume-brightness-hud · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
