# Mobile Rating Review Bottom Sheet

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build a standalone, zero-chrome Mobile Rating Review Bottom Sheet UI component centered on a warm ivory studio canvas (#F6F3EC). The component features a spring-animated morphing SVG face across 5 rating tiers with pointer-scrub and tap support, contextual multi-select feedback chips that change per rating tier, an optional note input with live character counter, an animated confetti thank-you state, synthesized Web Audio tactile feedback, and a compact floating Controls/Code corner pill marked with data-vf-stage-chrome.

- Audience: Mobile web engineers, product designers, and indie builders adding high-craft post-order or post-session feedback drawers to React apps.
- Goal: Deliver a museum-grade, drop-in interactive mobile feedback sheet with effortless single-thumb ergonomics, expressive micro-interactions, and clean copyable TSX usage code.
- Tone: Warm, humanist, tactile, and unhurried—inviting quick feedback without corporate survey friction.

## Stack
- Framework: Vite 6 + React 19 + TypeScript
- Styling: Tailwind CSS v4
- Libraries: motion (MIT), lucide-react (ISC), @fontsource-variable/plus-jakarta-sans (OFL-1.1), @fontsource-variable/dm-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure Vite with base: './' and build.sourcemap: false so the static bundle runs cleanly from any subpath without exposing source maps.
  - Import @fontsource-variable/plus-jakarta-sans, @fontsource-variable/dm-sans, and @fontsource/jetbrains-mono directly in src/main.tsx with zero external font links.
  - Centralize all copy, rating tier definitions, contextual tag lists, scenario presets, and code snippets in src/content.ts so brand and copy changes require editing one file.
  - Implement synthesized Web Audio tactile ticks, chip pops, and a soft major-triad completion chime in src/lib/sound.ts; unlock AudioContext strictly on first pointer/keyboard gesture and honor a user mute toggle.
  - Isolate the reusable component primitive inside src/components/RatingReviewSheet.tsx with typed props so the Code drawer displays clean, real drop-in TSX.

## Variables
- [BRAND] — Fictional service or shop name (default: "Hearthstone Bakehouse"). Displayed in the subtle order context badge inside the sheet header.
- [ORDER_REF] — Reference label without dates or years (default: "Order #HB-4082"). Short non-dated order or session identifier.
- [PROMPT_HEADING] — Primary feedback question inside the sheet (default: "How was your morning pastry box?"). Concise 5-8 word question above the morphing face.
- [SUBHEADING] — Supporting helper line beneath the heading (default: "Takes five seconds and goes straight to our bakers."). Short warm line under the title.
- [REWARD_NOTE] — Confirmation perk line shown after submit (default: "15% thank-you perk unlocked for your next morning order."). Displayed inside the confetti thank-you state.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/mobile-rating-review-bottom-sheet in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

## Design
### Colors
- Warm Ivory Stage `#F6F3EC` — Uniform full-viewport studio backdrop behind the standalone sheet.
- Porcelain Sheet `#FFFFFF` — Primary bottom-sheet card surface with subtle warm border.
- Linen Hairline `#E6DFD3` — 1px hairline borders, drag handle track, and unselected chip outlines.
- Espresso Ink `#1D1A16` — Primary headings, selected numerals, and high-contrast icons.
- Warm Stone `#6B6257` — Secondary labels, helper copy, and inactive slot text.
- Burnt Terracotta `#D95D39` — Primary submit CTA button, active focus rings, and selected compliment chip accent.
- Sunburst Amber `#F59E0B` — Hero morphing face highlight, active stars, and celebratory glow on high ratings.
- Blush Apricot Tint `#FFF2EB` — Selected feedback chip background fill and soft mood halo.
- Crimson Recovery `#DC2626` — Low-rating expression accent (tiers 1-2) for clear emotional shift.
- Botanical Sage `#2F855A` — Thank-you checkmark badge and verified confirmation tint.

### Typography
- Display & Sheet Heading: Plus Jakarta Sans (OFL), weights 600/700
- Body, Chips & Controls: DM Sans (OFL), weights 400/500/600
- Order Reference & Code Snippet: JetBrains Mono (OFL), weights 400/500

### Layout & motion
- Spacing: Centered studio stage with 16px mobile / 24px desktop outer padding; bottom-sheet card max-width 404px (full width up to 404px on mobile with 0px overflow), internal padding 24px horizontal and 14px top / 24px bottom, 18px vertical rhythm between visual zones, and >= 44px minimum touch targets on every rating button and CTA.
- Radius: 28px bottom-sheet card corners, 9999px pills for contextual tags and corner chrome controls, 16px rounded textarea and primary CTA button, 20px rounded rating track container.
- Motion: Hero SVG face interpolates eyebrow tilt, eye aperture, cheek blush opacity, and mouth cubic Bezier control points using spring physics (stiffness 340, damping 24) across ratings 1 through 5.
- Motion: Five rating buttons support both tap selection and continuous horizontal pointer scrubbing with spring scale detents (scale 1.12 active, 0.94 press) and floating active indicator pill.
- Motion: Contextual tag chip grid cross-fades and cascades subtly (25ms stagger) when moving between low (1-2), mid (3), and high (4-5) rating tiers, with instant state fallback under prefers-reduced-motion.
- Motion: Vertical drag handle on the sheet supports elastic downward pull with spring snap-back or dismissal into a centered 'Open Rating Sheet' recovery pill.
- Motion: Submitting launches an inline HTML5 Canvas confetti burst clipped gracefully over the upper sheet while smoothly transitioning into the thank-you confirmation card.
- Imagery: 100% pure vector SVG and HTML5 Canvas craft—custom geometric morphing expression face, warm radial glow rings, crisp Lucide icons, and multi-shape confetti particles. Zero raster photos, zero stock imagery, and zero external requests.

## Pages & Sections
### [BRAND] — Rating Review Sheet (`index.html`)
1. **Pure Zero-Chrome Studio Stage** — Full-viewport warm ivory canvas (#F6F3EC) containing ONLY the centered standalone Mobile Rating Review Bottom Sheet component at realistic mobile sheet proportions. Zero page header, zero navbar, zero surrounding marketing copy, and zero footer text on the canvas. If the user dismisses the sheet via its close icon or downward drag gesture, a single clean centered porcelain pill button ('Reopen Rating Sheet') appears on the canvas so they can spring it back open.
   Layout: min-h-screen w-full flex items-center justify-center p-4 sm:p-6 bg-[#F6F3EC] overflow-x-hidden.
   Motion: Sheet enters cleanly already visible on initial render with subtle spring vertical lift on reopen; never hidden by opacity-0 scroll triggers.
2. **Sheet Handle, Context Header & Morphing Expression Face** — Top tactile grab pill (36x4px, #DDD5C7), compact context row displaying '[ORDER_REF] · [BRAND]' in JetBrains Mono muted badge alongside a subtle 32x32 dismiss button. Beneath it sits the heading '[PROMPT_HEADING]' and helper line '[SUBHEADING]'. Centered below is the 80x80 custom SVG expression face inside a soft shifting mood halo, paired with a live animated mood caption ('Rough experience', 'Could be better', 'Pretty good', 'Really enjoyed it', 'Loved every bite') that defaults to rating 5 ('Loved every bite') on load so the component immediately shines in its signature active state.
   Layout: Vertical centered stack inside the 404px porcelain card (#FFFFFF, 1px solid #E6DFD3, 28px radius, soft layered warm shadow).
   Motion: SVG face curves, brow angle, eye blink/squint, glow halo tint, and mood label morph smoothly with spring physics whenever the active score changes.
3. **Interactive 5-Point Scrubbable Rating Track** — Five equally spaced tactile rating targets (48x48px touch zones) inside a subtle warm recessed rail (#F7F4EE, rounded-[20px]). Supports both Emoji+Star mode (mini custom expression glyphs + star pips) and Stars-Only mode (switchable from the Controls drawer). Supports click/tap, left/right arrow keys (radiogroup ARIA semantics), and smooth horizontal pointer scrubbing across the track.
   Layout: 5-column flex/grid rail with 6px gaps, active pill highlight sliding behind the chosen slot, and numeric score pill ('5 / 5').
   Motion: Shared-layout spring pill slides between slots; each crossed detent plays a soft pitched Web Audio tick when audio is enabled.
4. **Contextual Multi-Select Feedback Chips & Optional Note** — Section prompt adapts dynamically to the selected tier ('What stood out most?' for 4-5, 'What felt average?' for 3, 'What went wrong?' for 1-2) with a subtle selected counter badge. Six multi-select rounded-full tactile chips adapt to the tier (default 5-star chips: 'Still piping hot' [pre-selected], 'Spot-on packaging' [pre-selected], 'Friendly handoff', 'Generous portions', 'Ahead of estimate', 'Flaky & fresh'). Below the chips sits an optional concise textarea ('Share a quick note for the team...') capped at 180 characters with live tabular-nums counter, followed by a full-width Burnt Terracotta (#D95D39) primary submit button ('Submit Feedback') with subtle haptic-style press detent.
   Layout: Wrapped flex chip cloud (8px gap, 36px+ chip height) above a compact 2-row rounded-2xl textarea and 50px full-width primary CTA button.
   Motion: Tapping chips toggles Burnt Terracotta borders, Blush Apricot fills (#FFF2EB), and animated checkmark icons with crisp spring bounce and a muted woodblock Web Audio pop.
5. **Confetti Thank-You Confirmation State** — Upon clicking 'Submit Feedback', the card smoothly morphs into a celebratory confirmation view without resizing harshly: an animated Botanical Sage (#2F855A) checkmark medallion, 'Thanks for sharing!' title, compact summary pill showing the submitted rating and chosen compliment chips, a warm tinted perk callout showing '[REWARD_NOTE]', and a subtle secondary button ('Rate Another Order') that resets the sheet to its interactive state.
   Layout: Centered vertical stack matching the sheet card width, with an absolute pointer-events-none HTML5 Canvas overlay firing warm terracotta, amber, sage, and cream geometric confetti particles across the top half.
   Motion: Confetti physics decay smoothly over 1.8s at 60fps; plays a gentle Web Audio three-note confirmation chime if sound is enabled; honors prefers-reduced-motion by showing a static celebratory ring.
6. **Corner Studio Chrome Pill & Drawers (data-vf-stage-chrome)** — Minimal floating porcelain pill group strictly pinned to fixed bottom-4 right-4 with the data-vf-stage-chrome attribute on the wrapper, containing only two compact triggers: 'Controls' (SlidersHorizontal icon) and 'Code' (Code2 icon). Opening 'Controls' reveals a tidy floating popover panel (also marked data-vf-stage-chrome) with Scenario Presets (Bakery Delivery / Boutique Stay / Express Courier), Display Style toggle (Face + Track / Stars Focus), Web Audio Sound toggle (On / Muted), Quick State jump (Active / Submitted / Dismissed), and at the bottom of the drawer the subtle optional [CREDIT] link ('Template by VibeFather'). Opening 'Code' reveals a clean modal/drawer (marked data-vf-stage-chrome) with syntax-highlighted drop-in TSX usage and component props plus a one-click Copy Code button.
   Layout: fixed bottom-4 right-4 z-40 flex items-center gap-1.5; popovers open cleanly above the pill and stay within viewport bounds on 390px mobile.
   Motion: Fast spring pop-in (200ms) from bottom-right origin with clean Escape-key and click-outside dismissal.

## Assets
- icon: Install lucide-react (ISC) for UI chrome icons (X, Check, Sparkles, SlidersHorizontal, Code2, Volume2, VolumeX, Copy, RotateCcw, Star).
- image: All expressive morphing faces, mood halos, rating stars, and celebratory confetti are drawn directly in inline SVG and HTML5 Canvas code with zero external raster assets.
- font: Self-host Plus Jakarta Sans (@fontsource-variable/plus-jakarta-sans), DM Sans (@fontsource-variable/dm-sans), and JetBrains Mono (@fontsource/jetbrains-mono), all OFL-1.1, imported in src/main.tsx.

## Don'ts
- Do not add any top page header, navbar, hero headline, descriptive paragraph, sidebar, or canvas footer outside the standalone bottom sheet component.
- Do not draw a fake smartphone bezel, status bar, notch, or commercial hardware silhouette around the sheet.
- Do not omit data-vf-stage-chrome on the fixed bottom-4 right-4 Controls/Code pill container and its open popover/modal overlays.
- Do not place the VibeFather [CREDIT] link on the open studio canvas; keep it exclusively inside the collapsible Controls drawer.
- Do not use any real brand names (such as Uber, DoorDash, Apple, iOS, WeChat, Alipay, or Airbnb) anywhere in UI copy, presets, or code snippets.
- Do not display any calendar dates, timestamps, or years anywhere in the frontend UI.
- Do not make external network requests, load CDN fonts/scripts, or fetch external audio files; synthesize all tactile sounds locally with the Web Audio API.
- Do not create horizontal overflow on 390px mobile viewports or leave source maps in dist/.
- Do not use clip-path or opacity-0 scroll triggers that hide the sheet on initial load; the component must render immediately visible in its active state.

---
— Prompt by VibeFather · https://vibefather.ai/t/mobile-rating-review-bottom-sheet · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
