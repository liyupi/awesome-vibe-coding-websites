---
name: "Liquid Gooey Morphing FAB Menu"
rounded: "full"
colors:
  studio_porcelain: "#F7F8FA"
  glass_surface: "#FFFFFF"
  hairline_frost: "#E2E8F0"
  obsidian_ink: "#0F172A"
  electric_cobalt: "#2563EB"
  cobalt_glow: "#3B82F6"
  slate_secondary: "#64748B"
  pure_specular: "#F8FAFC"
typography:
  tooltip_labels_status_pill_mode_switcher: { family: "Plus Jakarta Sans", weights: [500, 600, 700] }
  controls_popover_interactive_captions: { family: "Inter", weights: [400, 500, 600] }
  physics_readouts_shortcut_keys_tsx_code_drawer: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "Full-viewport flex-centered zero-chrome stage (min-h-screen w-full p-4 md:p-8) with zero page header, marketing text, or footer. Centered interactive gooey arena spans 400px x 380px on desktop (compact 336px x 336px on 390px mobile with zero horizontal overflow), housing a 76px central anchor orb and four 56px satellite droplets with orbit radius 82px–96px, a floating contextual feedback pill 24px above, and a sleek 256px Radial/Arc/Linear frosted capsule 24px below."
radius: "All gooey metaball spheres 9999px (true circles), layout switcher pill and active indicator 9999px, contextual tooltips 10px, floating corner controls pills 9999px, code drawer modal 18px."
---

# Liquid Gooey Morphing FAB Menu — Design System

## Overview
Build a standalone, zero-chrome Liquid Gooey Morphing FAB Menu UI component for [BRAND] centered on a pure studio light canvas (#F7F8FA). Using calibrated inline SVG feGaussianBlur + feColorMatrix gooey fusion physics paired with a synchronized unfiltered icon overlay, clicking the high-contrast ink-black central orb (#0F172A) splits viscous electric cobalt droplets (#2563EB) smoothly outward with spring overshoot into 4 contextual quick actions ([ACTION_ONE], [ACTION_TWO], [ACTION_THREE], [ACTION_FOUR]), complete with dramatic liquid meniscus bridges, hover tooltips, a live Radial / Arc / Linear morph switcher, and a minimal bottom-right Controls & Code pill.

- Audience: Design engineers, creative frontend developers, interaction designers, and app builders looking for a drop-in SVG gooey floating action menu with crisp iconography and fluid spring physics.
- Tone: Tactile studio sculpture — razor-crisp optics over viscous fluid physics, high-contrast ink and electric cobalt on pure light.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Studio Porcelain** `#F7F8FA` — Default full-viewport zero-chrome pure studio light backdrop
- **Glass Surface** `#FFFFFF` — Frosted layout switcher capsule, hover tooltips, and controls popover surface
- **Hairline Frost** `#E2E8F0` — Subtle 1px studio capsule borders, divider hairlines, and soft ground rings
- **Obsidian Ink** `#0F172A` — Central tactile action orb body, high-contrast typography, and Studio Dark backdrop
- **Electric Cobalt** `#2563EB` — Viscous satellite action droplets, liquid meniscus bridges, and active mode accents
- **Cobalt Glow** `#3B82F6` — Hovered satellite orb illumination and soft radial stage halo
- **Slate Secondary** `#64748B` — Inactive mode tabs, shortcut hints, and subtle status metadata
- **Pure Specular** `#F8FAFC` — Crisp Lucide icons inside dark/cobalt spheres and delicate specular rim highlights

## Typography
- **Tooltip labels, status pill & mode switcher** — Plus Jakarta Sans (OFL), weights 500/600/700. Self-host the font files.
- **Controls popover & interactive captions** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **Physics readouts, shortcut keys & TSX code drawer** — JetBrains Mono (OFL), weights 400/500. Self-host the font files.

## Layout
- Spacing system: Full-viewport flex-centered zero-chrome stage (min-h-screen w-full p-4 md:p-8) with zero page header, marketing text, or footer. Centered interactive gooey arena spans 400px x 380px on desktop (compact 336px x 336px on 390px mobile with zero horizontal overflow), housing a 76px central anchor orb and four 56px satellite droplets with orbit radius 82px–96px, a floating contextual feedback pill 24px above, and a sleek 256px Radial/Arc/Linear frosted capsule 24px below.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% code-drawn SVG filter liquid geometry, optical specular highlights, soft tonal ambient glow, and Lucide vector icons—zero external images or bitmaps.

## Shapes
- Border radius: All gooey metaball spheres 9999px (true circles), layout switcher pill and active indicator 9999px, contextual tooltips 10px, floating corner controls pills 9999px, code drawer modal 18px. (token: `full`)

## Components
- Zero-Chrome Pure Studio Light Stage (Full-viewport flex-column centered container (min-h-screen w-full flex flex-col items-center justify-center overflow-x-hidden p-4) working cleanly at 1440x900 desktop and 390x844 mobile.)
- Dual-Layer SVG Gooey Morphing FAB Arena (Centered relative arena with ample padding around the filtered layer so SVG blur never clips at edges; all interactive targets maintain >= 48px accessible hit areas and stay fully within 336px on 390px mobile.)
- Integrated Radial / Arc / Linear Morph Switcher (Centered inline-flex frosted pill (max-w-[264px], bg-white/85 backdrop-blur-md, 1px solid #E2E8F0, shadow-sm) with an animated sliding active background thumb.)
- Floating Bottom-Right Controls & Code Pill (Fixed bottom-4 right-4 z-50 flex items-center gap-2 container tagged with data-vf-stage-chrome; popovers and modals open cleanly within viewport boundaries.)

## Do's and Don'ts
- Don't: Do NOT render any outer page header, marketing hero title, subtitle paragraph, navigation bar, sidebar, or page footer outside the standalone FAB component—keep the #F7F8FA pure studio light stage 100% zero-chrome.
- Don't: Do NOT forget the exact attribute data-vf-stage-chrome on the fixed bottom-4 right-4 floating Controls/Code/Credit wrapper so automated thumbnail and hover-video capture cleanly frames only the liquid FAB component.
- Don't: Do NOT place Lucide icons inside the SVG feGaussianBlur filtered layer (which makes icons blurry and unreadable)—always keep icons and specular rim highlights in a synchronized unfiltered overlay layer.
- Don't: Do NOT open collapsed as a single lone dot on initial load—open directly in the expanded liquid bloom state with visible viscous meniscus bridges so the metaball effect reads dramatically on first paint.
- Don't: Do NOT draw fake phone bezels, operating system status bars, real brand names, or trademarked hardware silhouettes.
- Don't: Do NOT display any calendar dates, timestamps with years, or copyright years anywhere in the UI.
- Don't: Do NOT load external CDN fonts, external images, or audio files; synthesize optional subtle droplet sounds via Web Audio API and bundle fonts via Fontsource with base: './' and sourcemap: false.
- Don't: Do NOT allow horizontal overflow on 390x844 mobile viewports in Radial, Arc, or Linear mode; scale orbit radius safely within 336px width and list all package licenses in ASSETS.md.

## Motion
- 60fps requestAnimationFrame second-order spring physics drives every satellite droplet and intermediate meniscus tether bead with staggered launch offsets (0ms, 38ms, 76ms, 114ms) and organic elastic overshoot.
- Calibrated SVG filter (feGaussianBlur stdDeviation=11 + feColorMatrix alpha gain 26 / offset -10) fuses overlapping spheres and meniscus beads into crisp, razor-sharp hourglass liquid bridges with zero icon blur thanks to the synchronized unfiltered overlay layer.
- Switching between Radial, Arc, and Linear modes smoothly re-targets all 4 droplet spring vectors in real time while the liquid bridges stretch, pinch, and reform.
- Hovering any satellite droplet gently pulls it 5px magnetically toward the pointer, swells its meniscus tether bead to amplify the liquid tension bridge, and reveals a floating frosted tooltip with shortcut badge.
- Clicking the central orb rotates its Plus icon 45deg into an X with spring overshoot and collapses/expands the liquid cluster cleanly; all motion degrades gracefully under prefers-reduced-motion.

## Imagery
100% code-drawn SVG filter liquid geometry, optical specular highlights, soft tonal ambient glow, and Lucide vector icons—zero external images or bitmaps.

## Tone
Tactile studio sculpture — razor-crisp optics over viscous fluid physics, high-contrast ink and electric cobalt on pure light.

---
— Prompt by VibeFather · https://vibefather.ai/t/liquid-gooey-morphing-fab-menu · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
