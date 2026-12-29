---
name: "Spring Fluid Onboarding Stepper"
rounded: "full"
colors:
  pure_studio_white: "#FFFFFF"
  soft_bento_cloud: "#F8FAFC"
  crisp_hairline_slate: "#E5E7EB"
  crisp_charcoal_ink: "#111827"
  friendly_slate_muted: "#64748B"
  electric_cobalt_accent: "#2563EB"
  joyful_coral_swatch: "#FF5A36"
  spring_mint_swatch: "#10B981"
  playful_violet_swatch: "#7C3AED"
  sunbeam_amber_swatch: "#F59E0B"
typography:
  step_titles_role_tile_names_cta_buttons_drawer_headings: { family: "Plus Jakarta Sans", weights: [500, 600, 700, 800] }
  step_helper_captions_workspace_input_badge_text_controls_ui: { family: "Inter", weights: [400, 500, 600] }
  live_workspace_url_slug_preview_step_counter_tsx_code: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Full-bleed 100dvh centered flexbox studio stage placing ONE joyful white bento onboarding card dead-center over generous pure #FFFFFF gallery whitespace. Desktop card width clamp(448px, 38vw, 512px) with 24px internal padding, 16px vertical rhythm across morphing progress header, animated step body, and footer navigation bar, and >=44px touch targets on all step pills, swatches, role tiles, and CTA buttons. Mobile 390x844 spans calc(100vw - 24px) with 18px padding and 0px horizontal overflow. Outer bottom-right corner chrome pins strictly at 16px inset (bottom-4 right-4)."
radius: "24px crisp white bento card shell with 1px hairline border; 16px inner bento tiles (role cards, swatch cards, summary preview); 12px workspace input & emblem buttons; 9999px full pill for elastic morphing step indicators, URL badge, primary CTA button, and bottom-right corner chrome pill."
---

# Spring Fluid Onboarding Stepper — Design System

## Overview
A Pure Studio Stage standalone UI component for [BRAND] centered on a uniform crisp pure white solid canvas (#FFFFFF) with zero permanent headers, navbars, hero marketing copy, sidebars, or footers. Presents ONE joyful 4-step minimalist bento workspace setup card featuring an elastic morphing step-progress bar with instant click-any-step navigation, spring-animated directional slide transitions across 4 genuinely interactive steps (1. Workspace Identity pre-filled with '[DEFAULT_WORKSPACE]', live URL preview, and 6 geometric emblems; 2. Accent Palette Picker live-theming the entire card; 3. Primary Role Tiles tactile bento selector; 4. Ready Launch Celebration showing personalized summary and a crisp local canvas confetti burst), and cheerful gesture-gated Web Audio soft pop tones. Mute toggle, Controls popover, and copyable shadcn/Tailwind React TypeScript Code drawer sit neatly inside ONE collapsed bottom-right floating corner capsule carrying data-vf-stage-chrome on its outer fixed wrapper.

- Audience: Frontend developers, product designers, and SaaS founders crafting delightful spring-animated onboarding flows and multi-step setup cards in React and Tailwind CSS.
- Tone: Joyful, crisp gallery white, playful tactile bento geometry, elastic spring warmth, and minimal precision.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Pure Studio White** `#FFFFFF` — Default uniform 100dvh pure solid backdrop and primary card surface
- **Soft Bento Cloud** `#F8FAFC` — Inset bento trays for emblem picker, URL preview pill, role tiles, and summary card
- **Crisp Hairline Slate** `#E5E7EB` — 1px outer card border, divider lines, input borders, and inactive progress track
- **Crisp Charcoal Ink** `#111827` — Step headings, workspace name input, active role labels, and primary UI text (>16:1 contrast)
- **Friendly Slate Muted** `#64748B` — Step subtitles, URL domain prefix, helper labels, and step counter (>4.8:1 contrast)
- **Electric Cobalt Accent** `#2563EB` — Default active theme accent for morphing progress bar, CTA button, active emblem, and rings
- **Joyful Coral Swatch** `#FF5A36` — Selectable warm coral palette theme option and confetti ribbon accent
- **Spring Mint Swatch** `#10B981` — Selectable emerald mint palette option, completed step checkmarks, and ready badge
- **Playful Violet Swatch** `#7C3AED` — Selectable vivid violet palette option and confetti highlight
- **Sunbeam Amber Swatch** `#F59E0B` — Selectable marigold palette option and celebration sparkle accent

## Typography
- **Step titles, role tile names, CTA buttons & drawer headings** — Plus Jakarta Sans (OFL), weights 500/600/700/800. Self-host the font files.
- **Step helper captions, workspace input, badge text & Controls UI** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **Live workspace URL slug preview, step counter & TSX code** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Full-bleed 100dvh centered flexbox studio stage placing ONE joyful white bento onboarding card dead-center over generous pure #FFFFFF gallery whitespace. Desktop card width clamp(448px, 38vw, 512px) with 24px internal padding, 16px vertical rhythm across morphing progress header, animated step body, and footer navigation bar, and >=44px touch targets on all step pills, swatches, role tiles, and CTA buttons. Mobile 390x844 spans calc(100vw - 24px) with 18px padding and 0px horizontal overflow. Outer bottom-right corner chrome pins strictly at 16px inset (bottom-4 right-4).
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% pure code bento card surfaces, geometric vector workspace emblems, live interactive palette swatches, local HTML5 Canvas confetti burst, and Lucide vector icons — zero raster images, external fonts, or remote URLs.

## Shapes
- Border radius: 24px crisp white bento card shell with 1px hairline border; 16px inner bento tiles (role cards, swatch cards, summary preview); 12px workspace input & emblem buttons; 9999px full pill for elastic morphing step indicators, URL badge, primary CTA button, and bottom-right corner chrome pill. (token: `full`)

## Components
- Pure White Gallery Studio Stage (min-h-[100dvh] w-full bg-[#FFFFFF] flex items-center justify-center p-3 sm:p-8 overflow-x-hidden relative.)
- Elastic Morphing Step-Progress Bar & Click-Any-Step Navigation (px-6 pt-5 pb-4 border-b border-[#E5E7EB]/80 flex flex-col gap-3.)
- Spring-Animated 4-Step Interactive Content Stage (px-6 py-5 min-h-[296px] relative overflow-hidden flex flex-col justify-between.)
- Tactile Step Footer Navigation Bar (px-6 py-4 bg-[#F8FAFC]/80 border-t border-[#E5E7EB]/80 flex items-center justify-between gap-3 rounded-b-[24px].)
- Corner Stage Chrome Pill, Controls & Copyable TSX Drawer (data-vf-stage-chrome) (Outer wrapper carries data-vf-stage-chrome with fixed bottom-4 right-4 z-30; Controls popover fixed bottom-[62px] right-4 w-[292px] max-w-[calc(100vw-24px)]; Code drawer fixed inset-y-0 right-0 w-full max-w-[540px] z-50.)

## Do's and Don'ts
- Don't: Do NOT omit the exact HTML attribute data-vf-stage-chrome on the outer fixed bottom-right floating corner chrome wrapper (pinned at fixed bottom-4 right-4).
- Don't: Do NOT render any permanent top navbar, page heading, marketing copy, full account-signup landing page, sidebar, or page footer outside the centered onboarding stepper card.
- Don't: Do NOT paint viewport-wide radial gradients, tinted pastel washes, or decorative blobs touching the edges of the #FFFFFF pure white studio stage; keep the outer viewport perimeter strictly uniform solid #FFFFFF and keep Step 4 confetti strictly inside the card container.
- Don't: Do NOT render any 'VibeFather' or 'Template by VibeFather' credit text, badge, or link anywhere in the live UI — omit [CREDIT] rendering on this pure-stage standalone component.
- Don't: Do NOT display any calendar years or absolute calendar dates anywhere in UI copy or workspace previews.
- Don't: Do NOT use real SaaS workspace or collaboration platform brand names.
- Don't: Do NOT load external audio files, CDN confetti libraries, CDN fonts, or external network requests; synthesize cheerful pop tones purely via gesture-gated Web Audio API and bundle fonts locally with Vite base: './' and build.sourcemap: false.
- Don't: Do NOT allow horizontal overflow at 390x844 mobile or 1440x900 desktop, and never open Step 1 with empty/blank placeholder-only inputs.
- Don't: Do NOT import demo chrome inside SpringOnboardingStepper.tsx or the exported Copy TSX snippet.

## Motion
- Elastic morphing step-progress bar: 320ms cubic-bezier(0.22, 1.24, 0.36, 1) active pill width expansion and smooth progress fill glide across all 4 steps.
- Directional spring step slide: 300ms direction-aware horizontal slide (+/-28px) and opacity cross-fade matching forward or backward navigation.
- Tactile tile & swatch bounce: 180ms crisp press detent (scale 0.96) and bouncy checkmark pop on emblem, accent swatch, and role tile selection.
- Step 4 local canvas confetti burst: 60fps geometric ribbon and circle burst with realistic gravity and flutter confined inside the card bounds.
- Reduced-motion compliance: under prefers-reduced-motion: reduce, replaces spring slides and confetti bursts with clean instant cross-fades and a crisp static celebratory badge.

## Imagery
100% pure code bento card surfaces, geometric vector workspace emblems, live interactive palette swatches, local HTML5 Canvas confetti burst, and Lucide vector icons — zero raster images, external fonts, or remote URLs.

## Tone
Joyful, crisp gallery white, playful tactile bento geometry, elastic spring warmth, and minimal precision.

---
— Prompt by VibeFather · https://vibefather.ai/t/spring-fluid-onboarding-stepper · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
