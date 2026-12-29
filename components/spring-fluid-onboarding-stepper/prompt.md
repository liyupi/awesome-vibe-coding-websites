# Spring Fluid Onboarding Stepper

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A Pure Studio Stage standalone UI component for [BRAND] centered on a uniform crisp pure white solid canvas (#FFFFFF) with zero permanent headers, navbars, hero marketing copy, sidebars, or footers. Presents ONE joyful 4-step minimalist bento workspace setup card featuring an elastic morphing step-progress bar with instant click-any-step navigation, spring-animated directional slide transitions across 4 genuinely interactive steps (1. Workspace Identity pre-filled with '[DEFAULT_WORKSPACE]', live URL preview, and 6 geometric emblems; 2. Accent Palette Picker live-theming the entire card; 3. Primary Role Tiles tactile bento selector; 4. Ready Launch Celebration showing personalized summary and a crisp local canvas confetti burst), and cheerful gesture-gated Web Audio soft pop tones. Mute toggle, Controls popover, and copyable shadcn/Tailwind React TypeScript Code drawer sit neatly inside ONE collapsed bottom-right floating corner capsule carrying data-vf-stage-chrome on its outer fixed wrapper.

- Audience: Frontend developers, product designers, and SaaS founders crafting delightful spring-animated onboarding flows and multi-step setup cards in React and Tailwind CSS.
- Goal: Showcase one joyful pure-white bento onboarding stepper card where the elastic morphing progress bar, instant click-any-step navigation, direction-aware spring slide transitions, live accent palette theming, crisp Step 4 confetti celebration, and cheerful soft pop audio feel effortlessly fluid and rewarding.
- Tone: Joyful, crisp gallery white, playful tactile bento geometry, elastic spring warmth, and minimal precision.

## Stack
- Framework: Vite 6 + React 19 + TypeScript
- Styling: Tailwind CSS 4
- Libraries: react (MIT), react-dom (MIT), lucide-react (ISC), tailwindcss (MIT), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './', plugins: [react(), tailwindcss()], and build: { sourcemap: false }.
  - Import self-hosted @fontsource/plus-jakarta-sans (500, 600, 700, 800), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx; zero external CDN links.
  - Organize cleanly into modular files: src/content.ts, src/types/onboarding.ts, src/lib/popAudio.ts, src/lib/exportTsx.ts, src/hooks/useReducedMotion.ts, src/components/ConfettiBurstCanvas.tsx, src/components/ElasticStepProgress.tsx, src/components/SpringOnboardingStepper.tsx, src/components/StageCornerChrome.tsx, src/components/ControlsPopover.tsx, src/components/CodeDrawer.tsx, src/App.tsx, src/main.tsx, and src/index.css.
  - CRITICAL: Pin the outer bottom-right floating corner chrome container (holding the Mute toggle, Controls trigger/popover, and Code drawer trigger/slide-over) at fixed bottom-4 right-4 (16px inset) and ALWAYS put the exact HTML attribute data-vf-stage-chrome on that outer fixed wrapper so thumbnails and hover videos cleanly hide corner chrome while keeping it 100% interactive in the live demo.
  - Keep the outer 100dvh studio backdrop strictly pure uniform solid #FFFFFF with zero viewport-wide radial gradients, tinted stage washes, or decorative background shapes touching the viewport edges! Confine the Step 4 confetti canvas cleanly inside the rounded card container (overflow-hidden) so outer studio framing remains razor-clean.
  - Build src/components/ElasticStepProgress.tsx at the top of the card combining a live elastic morphing step-progress track with 4 clickable step pills ('Identity', 'Palette', 'Role', 'Launch'): the active pill expands smoothly into a wide vibrant accent capsule, completed steps show crisp emerald checkmarks, and clicking ANY step pill jumps directly to that step with accurate forward (+1) or backward (-1) directional spring slide.
  - Implement 4 genuinely interactive steps with smooth direction-aware horizontal spring slide + fade transitions (and consistent comfortable body height so buttons never jump erratically): Step 1 'Workspace Identity' — pre-filled workspace name input ('[DEFAULT_WORKSPACE]'), live sanitized URL preview pill ('[WORKSPACE_DOMAIN]sunbeam-studio' in tabular JetBrains Mono), and 6 clickable geometric workspace emblems inside a soft #F8FAFC bento tray; Step 2 'Accent Palette Picker' — 6 vibrant accent bento swatches (Cobalt #2563EB default, Coral #FF5A36, Mint #10B981, Violet #7C3AED, Amber #F59E0B, Rose #E11D48) that immediately re-theme the progress bar, emblem badge, focus rings, active borders, and primary CTA button across the whole card; Step 3 'Primary Role Tiles' — 6 tactile bento role tiles ('Product Design', 'Frontend Eng', 'Founder', 'Motion Craft', 'Research', 'Indie Maker', defaulting to 'Product Design' selected) supporting effortless toggle selection with bouncy spring checkmark badges; Step 4 'Ready Launch Celebration' — live personalized bento preview card reflecting the chosen emblem, workspace name, slug, accent color, and selected role(s), paired with a crisp local HTML5 Canvas confetti burst firing automatically on arrival plus a 'Replay Confetti' button and '[LAUNCH_CTA]' button.
  - Build src/components/ConfettiBurstCanvas.tsx purely locally using HTML5 <canvas> inside the Step 4 card (zero external confetti libraries): launch crisp vibrant geometric rectangles, circles, and ribbons tinted with the chosen accent palette under realistic gravity and air drag, automatically disabling particle bursts under prefers-reduced-motion: reduce.
  - Build src/lib/popAudio.ts using pure Web Audio API (zero external audio files, strictly gesture-gated on first user interaction): synthesize cheerful, gentle soft marimba/bubble pop notes ascending across steps 1 to 4, crisp soft plinks on emblem/palette/role tile taps, and a bright celebratory 3-note harmonic triad chime when entering Step 4 or replaying confetti.
  - Keep SpringOnboardingStepper.tsx and its subcomponents cleanly decoupled from StageCornerChrome so the Code drawer's 1-click Copy TSX exports a clean standalone shadcn/Tailwind + React TypeScript snippet.

## Variables
- [BRAND] — Fictional Workspace Product Name (default: "Kitework"). Invented SaaS product name used in page title and exported TSX header.
- [DEFAULT_WORKSPACE] — Pre-Filled Sample Workspace Name (default: "Sunbeam Studio"). Friendly fictional workspace name pre-populated in Step 1 so the card looks alive on load.
- [WORKSPACE_DOMAIN] — Workspace URL Prefix (default: "kitework.app/"). Monospace domain prefix paired with the live sanitized workspace slug.
- [PRIMARY_CTA] — Forward Step Button Label (default: "Continue"). Label on the primary accent button advancing steps 1 through 3.
- [LAUNCH_CTA] — Final Launch Button Label (default: "Launch Workspace"). Celebratory final CTA button displayed on Step 4 Ready Launch Celebration.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/spring-fluid-onboarding-stepper in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

## Design
### Colors
- Pure Studio White `#FFFFFF` — Default uniform 100dvh pure solid backdrop and primary card surface
- Soft Bento Cloud `#F8FAFC` — Inset bento trays for emblem picker, URL preview pill, role tiles, and summary card
- Crisp Hairline Slate `#E5E7EB` — 1px outer card border, divider lines, input borders, and inactive progress track
- Crisp Charcoal Ink `#111827` — Step headings, workspace name input, active role labels, and primary UI text (>16:1 contrast)
- Friendly Slate Muted `#64748B` — Step subtitles, URL domain prefix, helper labels, and step counter (>4.8:1 contrast)
- Electric Cobalt Accent `#2563EB` — Default active theme accent for morphing progress bar, CTA button, active emblem, and rings
- Joyful Coral Swatch `#FF5A36` — Selectable warm coral palette theme option and confetti ribbon accent
- Spring Mint Swatch `#10B981` — Selectable emerald mint palette option, completed step checkmarks, and ready badge
- Playful Violet Swatch `#7C3AED` — Selectable vivid violet palette option and confetti highlight
- Sunbeam Amber Swatch `#F59E0B` — Selectable marigold palette option and celebration sparkle accent

### Typography
- Step titles, role tile names, CTA buttons & drawer headings: Plus Jakarta Sans (OFL), weights 500/600/700/800
- Step helper captions, workspace input, badge text & Controls UI: Inter (OFL), weights 400/500/600
- Live workspace URL slug preview, step counter & TSX code: JetBrains Mono (OFL), weights 400/500/600

### Layout & motion
- Spacing: Full-bleed 100dvh centered flexbox studio stage placing ONE joyful white bento onboarding card dead-center over generous pure #FFFFFF gallery whitespace. Desktop card width clamp(448px, 38vw, 512px) with 24px internal padding, 16px vertical rhythm across morphing progress header, animated step body, and footer navigation bar, and >=44px touch targets on all step pills, swatches, role tiles, and CTA buttons. Mobile 390x844 spans calc(100vw - 24px) with 18px padding and 0px horizontal overflow. Outer bottom-right corner chrome pins strictly at 16px inset (bottom-4 right-4).
- Radius: 24px crisp white bento card shell with 1px hairline border; 16px inner bento tiles (role cards, swatch cards, summary preview); 12px workspace input & emblem buttons; 9999px full pill for elastic morphing step indicators, URL badge, primary CTA button, and bottom-right corner chrome pill.
- Motion: Elastic morphing step-progress bar: 320ms cubic-bezier(0.22, 1.24, 0.36, 1) active pill width expansion and smooth progress fill glide across all 4 steps.
- Motion: Directional spring step slide: 300ms direction-aware horizontal slide (+/-28px) and opacity cross-fade matching forward or backward navigation.
- Motion: Tactile tile & swatch bounce: 180ms crisp press detent (scale 0.96) and bouncy checkmark pop on emblem, accent swatch, and role tile selection.
- Motion: Step 4 local canvas confetti burst: 60fps geometric ribbon and circle burst with realistic gravity and flutter confined inside the card bounds.
- Motion: Reduced-motion compliance: under prefers-reduced-motion: reduce, replaces spring slides and confetti bursts with clean instant cross-fades and a crisp static celebratory badge.
- Imagery: 100% pure code bento card surfaces, geometric vector workspace emblems, live interactive palette swatches, local HTML5 Canvas confetti burst, and Lucide vector icons — zero raster images, external fonts, or remote URLs.

## Pages & Sections
### [BRAND] — Spring Fluid Onboarding Stepper (`index.html`)
1. **Pure White Gallery Studio Stage** — Full-viewport uniform solid pure white canvas (#FFFFFF) with zero permanent navbar, zero marketing hero copy, zero sidebar, zero footer, and zero VibeFather credit text. Centers the singular Spring Fluid Onboarding Stepper card cleanly with generous bright gallery whitespace.
   Layout: min-h-[100dvh] w-full bg-[#FFFFFF] flex items-center justify-center p-3 sm:p-8 overflow-x-hidden relative.
   Motion: Static uniform solid #FFFFFF canvas with zero viewport-wide gradients or edge tints.
2. **Elastic Morphing Step-Progress Bar & Click-Any-Step Navigation** — Top header inside the crisp white bento card featuring an elastic progress track tinted with the live selected accent color and 4 clickable step navigation pills ('1. Identity', '2. Palette', '3. Role', '4. Launch'). The active step pill expands fluidly into a vibrant capsule while completed steps morph into crisp emerald checkmark pills; clicking any pill jumps immediately to that step with soft pop audio.
   Layout: px-6 pt-5 pb-4 border-b border-[#E5E7EB]/80 flex flex-col gap-3.
   Motion: 320ms elastic cubic-bezier pill morph and dynamic accent progress glide.
3. **Spring-Animated 4-Step Interactive Content Stage** — Direction-aware sliding content viewport transitioning smoothly across 4 real interactive steps: Step 1 'Workspace Identity' (pre-filled '[DEFAULT_WORKSPACE]' input, live JetBrains Mono '[WORKSPACE_DOMAIN]sunbeam-studio' slug pill, and 6 selectable geometric emblem tiles); Step 2 'Accent Palette Picker' (6 curated vibrant bento color swatches live-theming the entire card instantly); Step 3 'Primary Role Tiles' (2x3 tactile bento role grid with bouncy checkmark selection); Step 4 'Ready Launch Celebration' (personalized live bento summary of workspace emblem, name, slug, accent color, and role plus a crisp local HTML5 Canvas confetti burst and 'Replay Confetti' trigger).
   Layout: px-6 py-5 min-h-[296px] relative overflow-hidden flex flex-col justify-between.
   Motion: 300ms direction-aware spring slide transition and Step 4 local canvas confetti burst.
4. **Tactile Step Footer Navigation Bar** — Clean bottom navigation bar anchored inside the card pairing a subtle 'Back' button on the left, tabular step indicator ('Step 1 of 4') in the center, and the live accent-themed primary action button ('[PRIMARY_CTA] →' on steps 1–3, morphing smoothly into '[LAUNCH_CTA]' with sparkle icon on Step 4).
   Layout: px-6 py-4 bg-[#F8FAFC]/80 border-t border-[#E5E7EB]/80 flex items-center justify-between gap-3 rounded-b-[24px].
   Motion: Crisp button press detent (scale 0.97) and dynamic accent color morph.
5. **Corner Stage Chrome Pill, Controls & Copyable TSX Drawer (data-vf-stage-chrome)** — Pinned strictly to fixed bottom-4 right-4 (16px inset) inside an outer fixed wrapper carrying the exact HTML attribute data-vf-stage-chrome. Collapsed by default as ONE minimal pure-white glass capsule pill (height 38px, border #E5E7EB, bg-white/95 backdrop-blur-md shadow-sm) containing three triggers: Audio Mute/Unmute (Volume2/VolumeX), 'Controls' (SlidersHorizontal), and 'Code' (Code2). Clicking 'Controls' opens a clean light popover offering instant Jump-to-Step pills (1–4), Spring Feel selector ('Bouncy', 'Crisp', 'Smooth'), 'Replay Confetti', and 'Reset Onboarding'. Clicking 'Code' opens a right-edge slide-over drawer displaying a clean, copyable shadcn/Tailwind + React TypeScript snippet (SpringOnboardingStepper.tsx) with 1-click Copy TSX.
   Layout: Outer wrapper carries data-vf-stage-chrome with fixed bottom-4 right-4 z-30; Controls popover fixed bottom-[62px] right-4 w-[292px] max-w-[calc(100vw-24px)]; Code drawer fixed inset-y-0 right-0 w-full max-w-[540px] z-50.
   Motion: 180ms popover scale-fade and 240ms Code drawer slide-over; Escape and outside-click dismiss.

## Assets
- icon: lucide-react (ISC license) installed via npm for workspace emblems, role tiles, step checkmarks, celebration, and corner chrome (Sparkles, Compass, Layers, Orbit, Flame, Blocks, Palette, Briefcase, Code2, PenTool, Rocket, Microscope, Check, ArrowRight, ArrowLeft, PartyPopper, RotateCcw, Volume2, VolumeX, SlidersHorizontal, Copy, X).
- font: Self-hosted via @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/inter (OFL-1.1), and @fontsource/jetbrains-mono (OFL-1.1) imported in src/main.tsx; zero external font requests.

## Don'ts
- Do NOT omit the exact HTML attribute data-vf-stage-chrome on the outer fixed bottom-right floating corner chrome wrapper (pinned at fixed bottom-4 right-4).
- Do NOT render any permanent top navbar, page heading, marketing copy, full account-signup landing page, sidebar, or page footer outside the centered onboarding stepper card.
- Do NOT paint viewport-wide radial gradients, tinted pastel washes, or decorative blobs touching the edges of the #FFFFFF pure white studio stage; keep the outer viewport perimeter strictly uniform solid #FFFFFF and keep Step 4 confetti strictly inside the card container.
- Do NOT render any 'VibeFather' or 'Template by VibeFather' credit text, badge, or link anywhere in the live UI — omit [CREDIT] rendering on this pure-stage standalone component.
- Do NOT display any calendar years or absolute calendar dates anywhere in UI copy or workspace previews.
- Do NOT use real SaaS workspace or collaboration platform brand names.
- Do NOT load external audio files, CDN confetti libraries, CDN fonts, or external network requests; synthesize cheerful pop tones purely via gesture-gated Web Audio API and bundle fonts locally with Vite base: './' and build.sourcemap: false.
- Do NOT allow horizontal overflow at 390x844 mobile or 1440x900 desktop, and never open Step 1 with empty/blank placeholder-only inputs.
- Do NOT import demo chrome inside SpringOnboardingStepper.tsx or the exported Copy TSX snippet.

---
— Prompt by VibeFather · https://vibefather.ai/t/spring-fluid-onboarding-stepper · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
