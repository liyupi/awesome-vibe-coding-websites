---
name: "Mobile Onboarding Card Carousel Dots"
rounded: "full"
colors:
  daylight_studio: "#F5F6F8"
  porcelain_surface: "#FFFFFF"
  frosted_well: "#EEF2F7"
  hairline_frost: "#E2E8F0"
  cobalt_bloom: "#2563EB"
  apricot_pulse: "#F97316"
  emerald_lift: "#10B981"
  obsidian_ink: "#0F172A"
  slate_copy: "#526077"
typography:
  slide_headlines_body_copy_pill_badges_cta_labels: { family: "Plus Jakarta Sans Variable", weights: [400, 500, 600, 700] }
  step_indicator_01_03_code_snippet_drawer: { family: "JetBrains Mono Variable", weights: [400, 500, 600] }
spacing: "Full-viewport centered flex studio stage (min-h-[100dvh], px-4 py-6 on 390px mobile, p-8 on 1440px desktop) with 0px horizontal overflow. Standalone onboarding card max-w-[392px] w-full, internal padding 22px, illustration stage height 244px, bottom action row height 60px with >= 44px touch targets on dots, Skip, Back, and Next/CTA controls."
radius: "Onboarding card chassis 32px (rounded-[32px]), tonal illustration stage 24px (rounded-[24px]), feature badge pills full pill (9999px), morphing progress dots and capsule full pill (9999px), circular Next / Get Started CTA button full pill (9999px), corner Controls/Code pill full pill (9999px)."
---

# Mobile Onboarding Card Carousel Dots — Design System

## Overview
A standalone, zero-chrome 3-screen animated mobile onboarding welcome card component for [BRAND] centered on a crisp frosted daylight studio canvas (#F5F6F8). Features horizontal swipe/drag/click navigation across three clean feature slides with bespoke animated geometric SVG illustrations, morphing capsule progress dots, a circular SVG progress-ring Next button that transforms into a full-pill [FINAL_CTA] button on slide 3, celebratory completion state, and subtle optional Web Audio ticks.

- Audience: Consumer mobile designers, frontend product engineers, and design-system builders crafting welcoming first-run onboarding flows.
- Tone: Bright, tactile, inviting, expressive, and crystal-clear.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Daylight Studio** `#F5F6F8` — Pure zero-chrome crisp light studio canvas backdrop
- **Porcelain Surface** `#FFFFFF` — Standalone onboarding card chassis with soft elevated studio shadow
- **Frosted Well** `#EEF2F7` — Inactive dot rail, subtle artwork backing, and secondary pill fill
- **Hairline Frost** `#E2E8F0` — 1px precision card edge and subtle inner divider lines
- **Cobalt Bloom** `#2563EB` — Slide 1 expressive tonal accent, active capsule dot, and progress ring stroke
- **Apricot Pulse** `#F97316` — Slide 2 warm tonal accent, geometric ribbon fill, and active dot highlight
- **Emerald Lift** `#10B981` — Slide 3 completion accent, sync constellation pulse, and checkmark stroke
- **Obsidian Ink** `#0F172A` — High-contrast slide titles, primary Next/Get Started button fill, and crisp iconography
- **Slate Copy** `#526077` — Slide body descriptions, skip link, and subtle monospace step counter

## Typography
- **Slide headlines, body copy, pill badges & CTA labels** — Plus Jakarta Sans Variable (OFL), weights 400/500/600/700. Self-host the font files.
- **Step indicator (01 / 03) & code snippet drawer** — JetBrains Mono Variable (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Full-viewport centered flex studio stage (min-h-[100dvh], px-4 py-6 on 390px mobile, p-8 on 1440px desktop) with 0px horizontal overflow. Standalone onboarding card max-w-[392px] w-full, internal padding 22px, illustration stage height 244px, bottom action row height 60px with >= 44px touch targets on dots, Skip, Back, and Next/CTA controls.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% pure code-drawn bespoke animated SVG geometric editorial illustrations inside a soft frosted tonal stage, layered translucent glass cards, crisp SVG progress ring, and Lucide vector icons. Zero raster images or external files.

## Shapes
- Border radius: Onboarding card chassis 32px (rounded-[32px]), tonal illustration stage 24px (rounded-[24px]), feature badge pills full pill (9999px), morphing progress dots and capsule full pill (9999px), circular Next / Get Started CTA button full pill (9999px), corner Controls/Code pill full pill (9999px). (token: `full`)

## Components
- Zero-Chrome Daylight Studio Canvas (Full-viewport centered flex stage (min-h-[100dvh] w-full flex items-center justify-center overflow-x-hidden px-4 py-6) displaying ONLY the centered onboarding card (max-w-[392px] w-full, 0px horizontal overflow at 390x844 and 1440x900).)
- Card Header & Animated SVG Illustration Stage (Full-width 244px-tall artwork frame with 1px inner frost highlight, overflow-hidden rounded-[24px], touch-pan-y pointer drag layer, and zero layout shift between slides.)
- Editorial Copy, Morphing Dots & Progress-Ring CTA (Fixed min-height copy region (118px) so the card height never jumps across slides, followed by a flex items-center justify-between control footer with >= 44px touch targets and full ArrowLeft / ArrowRight / Enter keyboard support.)
- Floating Corner Controls & Code Chrome (Wrapper strictly fixed bottom-4 right-4 z-50 with data-vf-stage-chrome; upward-opening frosted daylight popover drawers (w-[336px] for Controls, w-[460px] for Code, max-w-[calc(100vw-32px)]) with Escape and outside-click close.)

## Do's and Don'ts
- Don't: Do NOT add any outer page title, navbar, hero description, marketing copy, or page footer outside the centered onboarding card.
- Don't: Do NOT omit the data-vf-stage-chrome attribute on the fixed bottom-4 right-4 Controls/Code pill and its open drawers.
- Don't: Do NOT place any VibeFather branding or credit on the daylight studio canvas; place the optional [CREDIT] link strictly inside the Controls drawer footer.
- Don't: Do NOT draw a fake smartphone hardware frame, bezel, notch, or status bar around the onboarding card.
- Don't: Do NOT mention any real mobile OS, app store, productivity software, or competitor brand names anywhere in copy, comments, or code.
- Don't: Do NOT show any calendar dates or years anywhere on the frontend UI.
- Don't: Do NOT load external fonts, raster images, CDN scripts, remote audio files, or network APIs — draw all slide illustrations purely in inline SVG and synthesize optional clicks via Web Audio API.
- Don't: Do NOT emit source maps in production build and ensure 0px horizontal overflow at 390x844 mobile and 1440x900 desktop.

## Motion
- Horizontal swipe drag and click transitions animate slides with directional spring physics (stiffness 340, damping 30, mass 0.85) where SVG artwork leads copy by 35ms for subtle parallax depth
- Each slide's bespoke SVG artwork runs continuous gentle ambient geometry loops (floating frosted card stack, sliding rhythmic pill bars, flowing stroke-dashoffset sync arcs) at 60fps
- Active progress indicator dot morphs smoothly via Motion layout spring from an 8x8px circle into a 32x8px tonal capsule matching the current slide accent
- Circular SVG progress ring smoothly interpolates strokeDashoffset across 33% -> 66% -> 100% (380ms cubic-bezier(0.22, 1, 0.36, 1)), then the 56px circle button morphs seamlessly via layout spring into a 152px wide [FINAL_CTA] pill on slide 3
- All transitions and ambient artwork loops respect prefers-reduced-motion by swapping continuous motion for crisp instant opacity and color states

## Imagery
100% pure code-drawn bespoke animated SVG geometric editorial illustrations inside a soft frosted tonal stage, layered translucent glass cards, crisp SVG progress ring, and Lucide vector icons. Zero raster images or external files.

## Tone
Bright, tactile, inviting, expressive, and crystal-clear.

---
— Prompt by VibeFather · https://vibefather.ai/t/mobile-onboarding-card-carousel-dots · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
