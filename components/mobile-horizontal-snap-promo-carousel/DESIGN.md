---
name: "Mobile Horizontal Snap Promo Carousel"
rounded: "full"
colors:
  studio_porcelain: "#F5F7FA"
  frosted_card_glass: "#FFFFFF"
  slate_ink: "#0F172A"
  cobalt_sky: "#2563EB"
  coral_tangerine: "#FF6B4A"
  emerald_mint: "#059669"
  royal_iris: "#6D28D9"
  mist_muted: "#64748B"
typography:
  card_display_titles_and_feature_headings: { family: "Outfit", weights: [500, 600, 700] }
  card_subtitles_action_pills_and_controls_ui: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  slide_index_badges_prop_values_and_tsx_code_drawer: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Pure centered single-viewport stage (h-[100dvh] w-full flex items-center justify-center overflow-hidden) with generous breathing room around the carousel; carousel track max-w-[820px] on desktop (100% width with 0px page overflow on 390x844 mobile), card width 336px on desktop / 300px on mobile, 20px inter-card gap, 24px gap between carousel track and morphing pagination bar."
radius: "28px promo feature cards with inner specular 1px white/30 border, 999px card CTA pills, pagination pills, and floating Controls/Code pill, 20px Controls and Code drawers."
---

# Mobile Horizontal Snap Promo Carousel — Design System

## Overview
A pure zero-chrome standalone Mobile Horizontal Scroll-Snap Promo Carousel UI component for [BRAND], centered alone on a crisp #F5F7FA light studio canvas at generous scale. Features smooth pointer/touch drag-and-snap across 5 bespoke tonal-expressive SVG feature cards, continuous scroll-driven center-scale and artwork parallax, a morphing pill-dot pagination bar with auto-advance toggle, and a compact Controls & Code pill strictly pinned at fixed bottom-4 right-4 with data-vf-stage-chrome.

- Audience: UI/UX engineers, design-system teams, mobile web developers, and indie makers seeking a drop-in high-craft touch-and-pointer promo carousel component.
- Tone: Tonal-expressive daylight studio clarity — buoyant, sculptural, spring-snappy, and effortlessly minimal.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Studio Porcelain** `#F5F7FA` — Pure zero-chrome light studio canvas backdrop
- **Frosted Card Glass** `#FFFFFF` — Floating Controls/Code pill, inner badge surfaces, crisp foreground text on tonal cards
- **Slate Ink** `#0F172A` — Active pagination pill, Code drawer heading, high-contrast button text
- **Cobalt Sky** `#2563EB` — Card 2 default centered tonal gradient anchor (#2563EB -> #38BDF8)
- **Coral Tangerine** `#FF6B4A` — Card 1 tonal gradient anchor (#FF6B4A -> #FF9A62)
- **Emerald Mint** `#059669` — Card 3 tonal gradient anchor (#059669 -> #34D399)
- **Royal Iris** `#6D28D9` — Card 4 tonal gradient anchor (#6D28D9 -> #A855F7)
- **Mist Muted** `#64748B` — Inactive pagination dots and subtle Controls drawer labels

## Typography
- **Card display titles and feature headings** — Outfit (OFL), weights 500/600/700. Self-host the font files.
- **Card subtitles, action pills, and Controls UI** — Plus Jakarta Sans (OFL), weights 400/500/600/700. Self-host the font files.
- **Slide index badges, prop values, and TSX code drawer** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Pure centered single-viewport stage (h-[100dvh] w-full flex items-center justify-center overflow-hidden) with generous breathing room around the carousel; carousel track max-w-[820px] on desktop (100% width with 0px page overflow on 390x844 mobile), card width 336px on desktop / 300px on mobile, 20px inter-card gap, 24px gap between carousel track and morphing pagination bar.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% bespoke code-drawn layered SVG feature illustrations inside each of the 5 tonal promo cards (acoustic waveform reel, luminous orbital focus prism, Bauhaus floating moodboard tiles, Bezier spring tension graph, isometric glass vault prism) with frosted specular glass overlays and zero external images.

## Shapes
- Border radius: 28px promo feature cards with inner specular 1px white/30 border, 999px card CTA pills, pagination pills, and floating Controls/Code pill, 20px Controls and Code drawers. (token: `full`)

## Components
- Pure Zero-Chrome Studio Stage (min-h-[100dvh] w-full bg-[#F5F7FA] flex flex-col items-center justify-center overflow-hidden select-none.)
- Horizontal Scroll-Snap Tonal Promo Carousel (Relative container max-w-[840px] w-full with soft horizontal edge fade masks on desktop; scrollable track with calculated side padding so index 0 and index 4 snap cleanly to dead center; cards sized 336x448px on desktop and 296x412px on 390px mobile.)
- Morphing Pill-Dot Pagination & Auto-Advance Bar (Inline frosted pill row (flex items-center gap-2.5) centered beneath the carousel with >=40px clickable hit areas.)
- Floating Corner Controls & Code Pill (data-vf-stage-chrome) (fixed bottom-4 right-4 z-50 wrapper bearing data-vf-stage-chrome; crisp white/90 backdrop-blur-md pill with 1px slate-200 border and soft shadow; compact 320px popover drawer aligned above-right without overflowing mobile viewports.)

## Do's and Don'ts
- Don't: No permanent page headers, marketing titles, hero paragraphs, feature sections, sidebars, or visible page footers on the studio canvas — keep the stage 100% pure zero-chrome showing ONLY the standalone carousel and its pagination bar.
- Don't: Never place the VibeFather [CREDIT] link directly on the studio canvas; tuck it discreetly inside the collapsible Controls drawer inside the data-vf-stage-chrome wrapper.
- Don't: Always place the attribute data-vf-stage-chrome on the fixed bottom-4 right-4 Controls & Code chrome wrapper and its popover drawers.
- Don't: No recognizable commercial smartphone hardware silhouettes, device frames, notches, or real brand names anywhere in code, copy, or labels.
- Don't: No calendar dates or years anywhere on the frontend UI.
- Don't: No external network requests, CDN fonts, external images, external audio files, or backend API calls; bundle everything locally in dist/.
- Don't: No source maps in production build (build.sourcemap: false) and use relative Vite asset paths (base: './').
- Don't: No unmuted auto-playing audio: unlock Web Audio API only after a user gesture, with sound toggle inside Controls.

## Motion
- Continuous requestAnimationFrame scroll-progress calculation driving smooth card scale (0.90 at periphery -> 1.00 at center), opacity (0.68 -> 1.00), subtle elevation shadow, and +-16px horizontal counter-parallax on each card's inner vector artwork
- Pointer/mouse click-and-drag inertia with native CSS scroll-snap-type: x mandatory and smooth snap settle when released (respects prefers-reduced-motion with crisp instant transitions)
- Morphing pagination pill smoothly expanding from 8px dot to 32px active capsule (320ms cubic-bezier(0.22, 1, 0.36, 1)) with linear inner progress fill bar during auto-advance
- Crisp 180ms spring scale-and-fade entrance for the bottom-right Controls and Code popover drawers

## Imagery
100% bespoke code-drawn layered SVG feature illustrations inside each of the 5 tonal promo cards (acoustic waveform reel, luminous orbital focus prism, Bauhaus floating moodboard tiles, Bezier spring tension graph, isometric glass vault prism) with frosted specular glass overlays and zero external images.

## Tone
Tonal-expressive daylight studio clarity — buoyant, sculptural, spring-snappy, and effortlessly minimal.

---
— Prompt by VibeFather · https://vibefather.ai/t/mobile-horizontal-snap-promo-carousel · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
