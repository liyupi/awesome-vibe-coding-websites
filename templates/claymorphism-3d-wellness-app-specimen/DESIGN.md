---
name: "Claymorphism 3D Wellness App Specimen"
rounded: "full"
colors:
  warm_cream_clay: "#FBF6F0"
  plush_ivory_surface: "#FFFDF9"
  pistachio_clay: "#A7E3C2"
  coral_clay: "#FF9F89"
  sky_lilac_clay: "#C4B5FD"
  buttercream_clay: "#FDE68A"
  deep_cocoa_ink: "#2B2320"
  warm_taupe_muted: "#6E625B"
  clay_ambient_shadow: "#D8C7B8"
typography:
  display_sculptural_headings: { family: "Fredoka", weights: [500, 600, 700] }
  warm_ui_editorial_body: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  cadence_timers_css_tokens: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Generous airy breathing room inside a max-w-[1280px] centered layout with 24px–32px card internal padding, 20px–28px grid gutters so multi-layered outer clay shadows never clip against siblings, and 72px–96px desktop section rhythm (48px on 390px mobile)."
radius: "Signature 32px plush sculptural corners on primary clay cards and stage cradles (rounded-[32px]), 24px on interactive habit tiles and nested trays, and 9999px full capsule pills on buttons, mood pebbles, and toggles."
---

# Claymorphism 3D Wellness App Specimen — Design System

## Overview
A museum-grade 3D Claymorphism design-style specimen website for [BRAND], a fictional mindful habit and breathing studio. Crafted around plush matte pastel clay surfaces—warm cream (#FBF6F0), pistachio clay (#A7E3C2), coral clay (#FF9F89), sky lilac (#C4B5FD), and buttercream (#FDE68A)—every card, orb, pill, and toggle embodies authentic sculpted clay lighting (multi-layered warm outer drop shadows + crisp inner top-left specular highlight + warm inner bottom-right ambient shading + 32px plush corners). Features an interactive press-and-hold 3D clay breathing orb timer, squishy mood and daily habit check-in tiles persisted to localStorage, a real-time Clay-Depth CSS Token Playground with copyable CSS variables, an interactive clay component anatomy & playable marimba pad strip, and soft gesture-gated Web Audio marimba chimes with a prominent top-bar mute switch.

- Audience: Product designers, creative frontend engineers, indie app makers, and wellness brand founders seeking a tactile, joyful claymorphism design language and interactive showcase.
- Tone: Warm, gentle, buoyant, and tactile—specific mindful rituals, breath cadences, and concrete lighting parameters with playful restraint and zero calendar years or hype.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Warm Cream Clay** `#FBF6F0` — Primary sunlit matte pastel page canvas background
- **Plush Ivory Surface** `#FFFDF9` — Elevated neutral clay cards, floating nav pill, and token workbench trays
- **Pistachio Clay** `#A7E3C2` — Signature calm pastel clay for breathing orb glow, streak badges, and active habit completion fills
- **Coral Clay** `#FF9F89` — Warm joyful primary CTA clay buttons, exhale warmth glow, and priority interactive accents
- **Sky Lilac Clay** `#C4B5FD` — Dreamy evening wind-down clay tiles, range slider thumb beads, and secondary sculptural charms
- **Buttercream Clay** `#FDE68A` — Cheerful morning sunlight clay accents for gratitude icons, mood charms, and highlight pebbles
- **Deep Cocoa Ink** `#2B2320` — Primary high-contrast headings, icons, and crisp body typography (WCAG AAA on #FBF6F0)
- **Warm Taupe Muted** `#6E625B` — Secondary editorial descriptions, cadence metadata, and mono captions (WCAG AA on #FBF6F0)
- **Clay Ambient Shadow** `#D8C7B8` — Warm biscuit-toned outer drop shadows and inner bottom-right ambient clay shading (never cold gray/black)

## Typography
- **Display Sculptural Headings** — Fredoka (OFL), weights 500/600/700. Self-host the font files.
- **Warm UI & Editorial Body** — Plus Jakarta Sans (OFL), weights 400/500/600/700. Self-host the font files.
- **Cadence Timers & CSS Tokens** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Generous airy breathing room inside a max-w-[1280px] centered layout with 24px–32px card internal padding, 20px–28px grid gutters so multi-layered outer clay shadows never clip against siblings, and 72px–96px desktop section rhythm (48px on 390px mobile).
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% bespoke code-crafted 3D claymorphism artwork: layered CSS multi-shadow sculpted surfaces, radial-gradient 3D clay spheres with inner specular crescents, custom inline SVG sculpted matte-clay charms (pebble mascot mark, tea cup, sunbeam, leaf, cloud, mood faces, acoustic bars), subtle procedural SVG matte-clay grain texture, and gentle Canvas/SVG orbiting clay droplets—zero external images or stock photos.

## Shapes
- Border radius: Signature 32px plush sculptural corners on primary clay cards and stage cradles (rounded-[32px]), 24px on interactive habit tiles and nested trays, and 9999px full capsule pills on buttons, mood pebbles, and toggles. (token: `full`)

## Components
- Sculpted Floating Clay Navigation Bar (Sticky top bar wrapped in 16px horizontal padding with max-w-[1280px] centered rounded-[28px] clay pill container; on 390px mobile, collapses nav links into a squishy dropdown clay tray while keeping the brand emblem, Marimba mute toggle, and menu button clearly visible with zero horizontal overflow.)
- 3D Clay Studio Hero & Interactive Press-and-Hold Breathing Orb (12-column responsive hero inside max-w-[1280px] (5 cols editorial / 7 cols sculpted breathing orb stage) with generous 36px gutters so multi-layered shadows breathe cleanly; stacks cleanly on 390px mobile with full touch-friendly breathing orb target (>= 210px diameter).)
- Squishy Mood Check-In & Mindful Habit Board (Full-width rounded-[32px] mood check-in tray above a 3-column × 2-row tactile habit grid (24px gaps) with 32px plush cards; flows smoothly into 1-column cards on 390px mobile with large >= 48px touch areas.)
- Live Clay-Depth Design Token Playground (12-column interactive studio split (6 cols tactile slider console / 6 cols live clay card stage + copyable CSS token code block); stacks vertically on 390px mobile with smooth horizontal-scroll-free code wrapping.)
- Sculpted Component Anatomy & Playable Marimba Pad (3-column equal-height bento showcase (24px gutters, 32px clay cards) inside max-w-[1280px]; stacks cleanly into single-column cards on 390px mobile.)
- Warm Studio Colophon & Footer (3-column balanced footer ledger inside a floating 32px plush clay card with generous bottom margin; stacks cleanly into single column on 390px mobile.)

## Do's and Don'ts
- Don't: No calendar years (no 2024, 2025, 2026) or copyright year strings anywhere on the site.
- Don't: No external CDN font links, remote audio files, stock photo URLs, third-party APIs, or backend submissions.
- Don't: No flat sharp 0px SaaS cards, harsh pure-black drop shadows (#000000), or dark neon cyberpunk accents that destroy soft matte claymorphism warmth.
- Don't: No real wellness or meditation app names, trademarked mascots, or competitor mentions anywhere in code or copy.
- Don't: No hidden sections gated by opacity: 0 or clip-path IntersectionObserver traps; every section must be visible on initial paint and respect prefers-reduced-motion.
- Don't: No source maps in dist/ (build.sourcemap: false) and use relative Vite asset paths (base: './').
- Don't: Keep all copy, habits, moods, cadences, and token presets centralized in src/content.ts and ensure zero horizontal overflow at both 1440x900 desktop and 390x844 mobile.

## Motion
- Playful spring-damped transitions (320ms–480ms cubic-bezier(0.34, 1.56, 0.64, 1)) for clay squish detents, habit tile completion pops, and mood charm bounces.
- Interactive Breathing Orb smoothly interpolates scale (1.0 to 1.24), multi-stop pastel radial gradient hue, top-left specular highlight shift, and floating ambient clay droplets at 60fps during press-and-hold or auto-cadence sessions.
- Every interactive clay button and tile compresses physically on pointer-down (translateY(3px) scale(0.975) with tightened outer shadow and deeper inner shadow) before rebounding softly.
- All sections render immediately visible at full opacity on first paint (zero opacity:0 or clip-path scroll-reveal traps), and every spring/orbit animation respects prefers-reduced-motion cleanly.

## Imagery
100% bespoke code-crafted 3D claymorphism artwork: layered CSS multi-shadow sculpted surfaces, radial-gradient 3D clay spheres with inner specular crescents, custom inline SVG sculpted matte-clay charms (pebble mascot mark, tea cup, sunbeam, leaf, cloud, mood faces, acoustic bars), subtle procedural SVG matte-clay grain texture, and gentle Canvas/SVG orbiting clay droplets—zero external images or stock photos.

## Tone
Warm, gentle, buoyant, and tactile—specific mindful rituals, breath cadences, and concrete lighting parameters with playful restraint and zero calendar years or hype.

---
— Prompt by VibeFather · https://vibefather.ai/t/claymorphism-3d-wellness-app-specimen · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
