# Mobile Onboarding Card Carousel Dots

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A standalone, zero-chrome 3-screen animated mobile onboarding welcome card component for [BRAND] centered on a crisp frosted daylight studio canvas (#F5F6F8). Features horizontal swipe/drag/click navigation across three clean feature slides with bespoke animated geometric SVG illustrations, morphing capsule progress dots, a circular SVG progress-ring Next button that transforms into a full-pill [FINAL_CTA] button on slide 3, celebratory completion state, and subtle optional Web Audio ticks.

- Audience: Consumer mobile designers, frontend product engineers, and design-system builders crafting welcoming first-run onboarding flows.
- Goal: Showcase one reusable, tactile mobile onboarding card primitive at generous daylight studio scale with fluid swipe physics, custom vector motion, progress-ring button morphing, and one-click code copy.
- Tone: Bright, tactile, inviting, expressive, and crystal-clear.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: motion (MIT), lucide-react (ISC), @fontsource-variable/plus-jakarta-sans (OFL-1.1), @fontsource-variable/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build: { sourcemap: false, target: 'es2020' }.
  - Import @fontsource-variable/plus-jakarta-sans and @fontsource-variable/jetbrains-mono directly in src/main.tsx.
  - Centralize all configurable onboarding copy, slide metadata, tonal palettes, and completion strings inside src/content.ts.
  - Build three bespoke animated inline SVG geometric slide artworks inside src/components/SlideArtworks.tsx.
  - Build the standalone swipeable card, morphing capsule dots, and progress-ring CTA button in src/components/OnboardingCarouselCard.tsx, isolate optional Web Audio soft ticks in src/lib/sound.ts, and place the floating Controls/Code pill in src/components/StageControls.tsx.

## Variables
- [BRAND] — App brand name (default: "Veloa"). Short invented consumer app name displayed subtly in the top card strip and completion state.
- [SLIDE_ONE_TITLE] — Slide 1 headline (default: "Capture ideas in one tap"). Concise 4-6 word headline for the opening feature slide.
- [SLIDE_TWO_TITLE] — Slide 2 headline (default: "Shape calm daily rhythms"). Concise 4-6 word headline for the second feature slide.
- [SLIDE_THREE_TITLE] — Slide 3 headline (default: "Sync seamlessly everywhere"). Concise 4-6 word headline for the final feature slide.
- [FINAL_CTA] — Slide 3 primary CTA label (default: "Get Started"). Short 2-word action label displayed when the circular Next button morphs on slide 3.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/mobile-onboarding-card-carousel-dots in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

## Design
### Colors
- Daylight Studio `#F5F6F8` — Pure zero-chrome crisp light studio canvas backdrop
- Porcelain Surface `#FFFFFF` — Standalone onboarding card chassis with soft elevated studio shadow
- Frosted Well `#EEF2F7` — Inactive dot rail, subtle artwork backing, and secondary pill fill
- Hairline Frost `#E2E8F0` — 1px precision card edge and subtle inner divider lines
- Cobalt Bloom `#2563EB` — Slide 1 expressive tonal accent, active capsule dot, and progress ring stroke
- Apricot Pulse `#F97316` — Slide 2 warm tonal accent, geometric ribbon fill, and active dot highlight
- Emerald Lift `#10B981` — Slide 3 completion accent, sync constellation pulse, and checkmark stroke
- Obsidian Ink `#0F172A` — High-contrast slide titles, primary Next/Get Started button fill, and crisp iconography
- Slate Copy `#526077` — Slide body descriptions, skip link, and subtle monospace step counter

### Typography
- Slide headlines, body copy, pill badges & CTA labels: Plus Jakarta Sans Variable (OFL), weights 400/500/600/700
- Step indicator (01 / 03) & code snippet drawer: JetBrains Mono Variable (OFL), weights 400/500/600

### Layout & motion
- Spacing: Full-viewport centered flex studio stage (min-h-[100dvh], px-4 py-6 on 390px mobile, p-8 on 1440px desktop) with 0px horizontal overflow. Standalone onboarding card max-w-[392px] w-full, internal padding 22px, illustration stage height 244px, bottom action row height 60px with >= 44px touch targets on dots, Skip, Back, and Next/CTA controls.
- Radius: Onboarding card chassis 32px (rounded-[32px]), tonal illustration stage 24px (rounded-[24px]), feature badge pills full pill (9999px), morphing progress dots and capsule full pill (9999px), circular Next / Get Started CTA button full pill (9999px), corner Controls/Code pill full pill (9999px).
- Motion: Horizontal swipe drag and click transitions animate slides with directional spring physics (stiffness 340, damping 30, mass 0.85) where SVG artwork leads copy by 35ms for subtle parallax depth
- Motion: Each slide's bespoke SVG artwork runs continuous gentle ambient geometry loops (floating frosted card stack, sliding rhythmic pill bars, flowing stroke-dashoffset sync arcs) at 60fps
- Motion: Active progress indicator dot morphs smoothly via Motion layout spring from an 8x8px circle into a 32x8px tonal capsule matching the current slide accent
- Motion: Circular SVG progress ring smoothly interpolates strokeDashoffset across 33% -> 66% -> 100% (380ms cubic-bezier(0.22, 1, 0.36, 1)), then the 56px circle button morphs seamlessly via layout spring into a 152px wide [FINAL_CTA] pill on slide 3
- Motion: All transitions and ambient artwork loops respect prefers-reduced-motion by swapping continuous motion for crisp instant opacity and color states
- Imagery: 100% pure code-drawn bespoke animated SVG geometric editorial illustrations inside a soft frosted tonal stage, layered translucent glass cards, crisp SVG progress ring, and Lucide vector icons. Zero raster images or external files.

## Pages & Sections
### [BRAND] — Mobile Onboarding Card Carousel Dots (`index.html`)
1. **Zero-Chrome Daylight Studio Canvas** — Pure crisp #F5F6F8 frosted daylight backdrop with zero outer page title, zero navbar, zero marketing descriptions, and zero page footer. Only the standalone onboarding welcome card sits centered cleanly with refined layered soft drop shadow.
   Layout: Full-viewport centered flex stage (min-h-[100dvh] w-full flex items-center justify-center overflow-x-hidden px-4 py-6) displaying ONLY the centered onboarding card (max-w-[392px] w-full, 0px horizontal overflow at 390x844 and 1440x900).
   Motion: Subtle ambient card shadow warmth shifts softly to echo the active slide's tonal accent.
2. **Card Header & Animated SVG Illustration Stage** — Compact top strip inside the card showing a minimal [BRAND] geometric monogram mark, live monospace step counter ('01 / 03'), and a subtle 'Skip' button (which jumps straight to slide 3, or changes to a compact Back chevron on slides 2 and 3). Beneath sits a rounded 24px frosted tonal illustration frame that smoothly blends background tint per slide (cobalt mist -> apricot blush -> emerald frost) and renders three distinct bespoke animated SVG geometric compositions: Slide 1 concentric floating capture cards with luminous focus spark; Slide 2 interlocking daily rhythm capsules with rotating dial arc; Slide 3 three-node sync constellation with animated light pulse paths and verified shield. Supports touch/mouse horizontal drag-to-swipe and subtle left/right drag cue resistance.
   Layout: Full-width 244px-tall artwork frame with 1px inner frost highlight, overflow-hidden rounded-[24px], touch-pan-y pointer drag layer, and zero layout shift between slides.
   Motion: Directional horizontal spring swipe with velocity snapping, subtle scale-in on new artwork, and continuous gentle 60fps SVG vector motion.
3. **Editorial Copy, Morphing Dots & Progress-Ring CTA** — Below the artwork sits a locked-height copy block (category pill badge, crisp 24px headline initialized with [SLIDE_ONE_TITLE], and concise 2-line supporting sentence for each slide; slides 2 and 3 use [SLIDE_TWO_TITLE] and [SLIDE_THREE_TITLE]). Anchored along the bottom edge sits the signature footer control row: on the left, 3 interactive morphing capsule progress dots (clicking any dot jumps straight to that slide; active dot stretches into a 32px tonal capsule); on the right, the circular 56px Next button ringed by an animated SVG circular progress track (33% on slide 1, 66% on slide 2) that smoothly widens on slide 3 into a full-pill [FINAL_CTA] button with an arrow icon. Tapping [FINAL_CTA] smoothly reveals an in-card 'Ready with [BRAND]' celebratory state with animated SVG check draw, subtle geometric burst sparks, and a 'Replay Flow' button.
   Layout: Fixed min-height copy region (118px) so the card height never jumps across slides, followed by a flex items-center justify-between control footer with >= 44px touch targets and full ArrowLeft / ArrowRight / Enter keyboard support.
   Motion: Staggered directional copy fade/slide, spring layout dot-to-capsule stretch, continuous SVG strokeDashoffset ring progress, and circle-to-pill CTA morphing with optional soft Web Audio clicks.
4. **Floating Corner Controls & Code Chrome** — Compact floating dual-action pill ('Controls' and 'Code') pinned strictly in fixed bottom-4 right-4 with the HTML attribute data-vf-stage-chrome so thumbnail/video captures hide it while live visitors can test every state. Controls drawer lets users jump directly to Slide 1 / Slide 2 / Slide 3 / Ready State, switch tonal accent theme ('Daylight Spectrum' / 'Nordic Indigo' / 'Warm Clay'), toggle auto-advance preview ('Off' / 'Auto'), toggle Web Audio soft ticks ('On' / 'Muted'), replay onboarding from slide 1, and access the subtle [CREDIT] link ('Template by VibeFather' -> https://vibefather.ai/t/mobile-onboarding-card-carousel-dots) tucked cleanly at the drawer footer. Code drawer offers clean tabbed TSX and CSS snippets with one-click Copy.
   Layout: Wrapper strictly fixed bottom-4 right-4 z-50 with data-vf-stage-chrome; upward-opening frosted daylight popover drawers (w-[336px] for Controls, w-[460px] for Code, max-w-[calc(100vw-32px)]) with Escape and outside-click close.
   Motion: 180ms spring scale/fade popover expansion anchored at bottom-right.

## Assets
- icon: Lucide React (ISC) icons imported from lucide-react for arrow-right, chevron-left, check, rotate-ccw, volume toggle, sliders, code, close, and copy actions.
- font: Self-hosted via @fontsource-variable/plus-jakarta-sans (OFL-1.1) and @fontsource-variable/jetbrains-mono (OFL-1.1) bundled directly into dist/.

## Don'ts
- Do NOT add any outer page title, navbar, hero description, marketing copy, or page footer outside the centered onboarding card.
- Do NOT omit the data-vf-stage-chrome attribute on the fixed bottom-4 right-4 Controls/Code pill and its open drawers.
- Do NOT place any VibeFather branding or credit on the daylight studio canvas; place the optional [CREDIT] link strictly inside the Controls drawer footer.
- Do NOT draw a fake smartphone hardware frame, bezel, notch, or status bar around the onboarding card.
- Do NOT mention any real mobile OS, app store, productivity software, or competitor brand names anywhere in copy, comments, or code.
- Do NOT show any calendar dates or years anywhere on the frontend UI.
- Do NOT load external fonts, raster images, CDN scripts, remote audio files, or network APIs — draw all slide illustrations purely in inline SVG and synthesize optional clicks via Web Audio API.
- Do NOT emit source maps in production build and ensure 0px horizontal overflow at 390x844 mobile and 1440x900 desktop.

---
— Prompt by VibeFather · https://vibefather.ai/t/mobile-onboarding-card-carousel-dots · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
