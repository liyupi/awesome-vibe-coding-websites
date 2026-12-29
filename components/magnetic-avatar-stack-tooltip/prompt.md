# Magnetic Avatar Stack Tooltip

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A pure-stage minimalist atomic UI component studio centered on one sculptural 5-member overlapping avatar stack for [BRAND] on a full-bleed 100dvh crisp studio white (#FFFFFF) canvas: spring-physics fan-out separation on hover or keyboard focus, magnetic pointer elevation, bespoke geometric SVG portraits with radial studio luster (zero external photos), a velocity-tilted porcelain-glass profile tooltip card with live pulse status and an interactive [PING_VERB] micro-action, plus one compact collapsed bottom-right floating pill opening unified Controls (4 finishes, live spring sliders, gesture-gated Web Audio SFX) and a 1-click Copy TSX drawer exporting the isolated standalone component.

- Audience: [AUDIENCE] seeking a drop-in, zero-photo-dependency multiplayer presence avatar stack with tactile spring physics and copyable React 19 + Tailwind CSS 4 source.
- Goal: Render an ultra-clean gallery-grade pure studio white stage on initial load where the single sculptural avatar stack commands ~60% focal dominance without navbars, open docks, or footers, letting visitors feel the spring fan-out, tilted glass tooltip, and Ping ripple immediately before inspecting Controls or copying self-contained TSX.
- Tone: Gallery-pure, tactile, porcelain-crisp, and physically weighted — like an architectural hardware object resting on sunlit studio paper.

## Stack
- Framework: Vite 6 + React 19 + TypeScript
- Styling: Tailwind CSS 4
- Libraries: lucide-react (ISC), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './', @tailwindcss/vite plugin, and build.sourcemap: false so all static assets resolve cleanly with zero source maps.
  - Import self-hosted @fontsource/plus-jakarta-sans (500, 600, 700), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (400, 500) inside src/main.tsx; never add external font CDN links to index.html.
  - Structure the project into 17 clean modular TypeScript and CSS files: src/content.ts, src/types/avatar.ts, src/lib/finishes.ts, src/lib/springPhysics.ts, src/lib/portraitData.ts, src/lib/soundEngine.ts, src/lib/codeHighlight.ts, src/lib/exportTsx.ts, src/hooks/useReducedMotion.ts, src/hooks/useSpringFan.ts, src/components/GeometricPortrait.tsx, src/components/PorcelainTooltipCard.tsx, src/components/MagneticAvatarStack.tsx, src/components/FloatingCornerPill.tsx, src/components/ControlsPopover.tsx, src/components/CodeDrawer.tsx, src/App.tsx, src/main.tsx, and src/index.css.
  - Keep src/components/MagneticAvatarStack.tsx (along with its pure helpers GeometricPortrait.tsx and PorcelainTooltipCard.tsx, or inlined cleanly in exportTsx.ts) 100% isolated from demo chrome (FloatingCornerPill, ControlsPopover, CodeDrawer) so developers can copy/paste the standalone TSX module directly into any React 19 + Tailwind CSS 4 project.
  - Bind all four studio finishes (studio-white, warm-alabaster, cool-mist, obsidian-studio) to CSS custom properties under a single root [data-finish] attribute in src/index.css so the pure full-bleed canvas, porcelain bezel cut rings, frosted glass tooltip tint, border hairline, primary ink, and accent hue update atomically with zero duplicate theme controls.
  - Run a single requestAnimationFrame damped Hooke's-law spring loop inside useSpringFan.ts computing per-avatar horizontal fan displacement, lift offset, magnetic pointer pull, tooltip horizontal x glide, and velocity-derived tooltip rotation angle (-9deg to +9deg) with zero React state thrashing per frame.
  - Add @media (hover: none), (pointer: coarse) rules in src/index.css to hide all keyboard shortcut keycaps and hover-only micro-hints (.kbd-hint) on touch devices, and provide crisp tap-to-select / tap-outside-to-dismiss interaction on mobile alongside full @media (prefers-reduced-motion: reduce) fallbacks.
  - Centralize all invented teammate profiles, role badges, presence statuses, workspace copy, and default variables in src/content.ts so swapping [BRAND], [WORKSPACE_NAME], [PING_VERB], or [STATUS_SUMMARY] updates both the live component and the exported Copy TSX source automatically.

## Variables
- [BRAND] — Studio / Team Brand Name (default: "Vellum Atelier"). Invented design or product team brand used in the document title, profile metadata, and exported TSX comments.
- [WORKSPACE_NAME] — Active Workspace Label (default: "Foundry Canvas"). Short 2-word collaborative workspace name displayed in the subtle presence caption beneath the avatar stack.
- [PING_VERB] — Tooltip Action Button Label (default: "Ping"). Single crisp action verb shown on the interactive micro-action button inside the tilted tooltip card.
- [STATUS_SUMMARY] — Compact Stack Presence Caption (default: "5 active in Foundry Canvas"). Single restrained line below the avatar stack summarizing live team presence.
- [AUDIENCE] — Target Builder Audience (default: "Frontend engineers and design systems teams"). Describes the intended developer audience in the brief and component comments.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/magnetic-avatar-stack-tooltip in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

## Design
### Colors
- Pure Studio White `#FFFFFF` — Default full-bleed 100dvh pure studio canvas background and crisp avatar ring knockout cutout border
- Porcelain Ink `#0F172A` — Primary tooltip member name, active UI icons, and high-contrast typography on light finishes (>16:1 WCAG AAA)
- Studio Slate `#64748B` — Secondary role metadata, presence caption, and restrained slider labels (>4.6:1 contrast on #FFFFFF)
- Cobalt Focus Accent `#2563EB` — Primary interactive Ping button highlight, keyboard focus ring, and concentric ping ripple emission
- Emerald Presence Pulse `#10B981` — Live online status indicator dot and soft radial breathing ring on active team members
- Coral Geometric Portrait `#EA580C` — Warm terracotta-coral signature palette accent for member portrait vectors and secondary status accents
- Indigo Geometric Portrait `#4F46E5` — Deep electric indigo architectural vector tone anchoring contrast across the 5-member geometric portrait ensemble
- Warm Alabaster Finish `#F6F3EC` — Alternate warm archival paper studio finish paired with #1C1917 ink and #D97706 ochre-amber accent
- Cool Mist Finish `#EFF3F8` — Alternate daylight architectural mist finish paired with #0F172A ink and #0284C7 optical azure accent
- Obsidian Studio Finish `#090B0E` — Alternate dark studio inspection finish paired with #F8FAFC ink, #141821 frosted glass tooltip, and #38BDF8 sky accent

### Typography
- Member Names & Role Headings: Plus Jakarta Sans (OFL), weights 500/600/700
- Tooltip Metadata & Controls: Inter (OFL), weights 400/500/600
- Physics Readouts & TSX Code: JetBrains Mono (OFL), weights 400/500

### Layout & motion
- Spacing: Full-bleed 100dvh single-stage composition with centered sculptural stage occupying ~60% focal dominance on 1440×900 desktop (generous 220px+ pure white breathing margins on all sides); avatar rings sized clamp(62px, 7.6vw, 108px) overlapping by -22% at rest and expanding smoothly by +18px to +36px on fan-out; 20px inset corner clearance for the bottom-right floating pill; 12px safe horizontal gutters on 390×844 mobile with zero overflow.
- Radius: Full circular rings (9999px) for the 5 sculptural avatars and bottom-right floating pill; 22px sculptural radius for the tilted porcelain-glass profile tooltip card and floating Controls popover; 14px for Ping action capsules and inner swatch buttons; 16px left edge radius for the slide-over Code drawer.
- Motion: Spring fan-out physics: damped Hooke's-law integrator (default stiffness 290, damping 24, mass 1) smoothly drives symmetric horizontal separation of all 5 avatars when any member is hovered, focused, or tapped, parting neighbors outward while keeping the stack optically centered.
- Motion: Magnetic elevation & cursor pull: hovered avatar elevates -14px along Y, scales to 1.12x, raises its z-index cleanly above siblings, and tracks fine pointer deltas within ±7px X / ±4px Y with smooth 0.16 lerp.
- Motion: Velocity-tilted porcelain-glass tooltip: a single persistent floating tooltip container glides horizontally to anchor above the active avatar with spring-interpolated X position and rotational tilt proportional to horizontal velocity (clamped -9deg to +9deg), cross-fading internal profile details in 140ms without flicker.
- Motion: Concentric Ping ripple & micro-confirmation: triggering the Ping micro-action emits a 620ms expanding 2px cobalt concentric ring pulse around the active avatar bezel, bounces the button with a 0.94→1.0 spring detent, increments the member's local ping count, and synthesizes a soft dual-harmonic Web Audio chime after user gesture.
- Motion: Reduced-motion & touch parity: under prefers-reduced-motion: reduce, spring overshoot and velocity tilt flatten into crisp 120ms opacity/border transitions; on coarse pointers, tapping any avatar locks its tilted tooltip open cleanly and tapping the stage background dismisses it.
- Imagery: 100% original code-drawn geometric SVG character portraits and CSS optical glass surfaces — zero real photographs, zero stock images, and zero external URLs. Each of the 5 team members receives a bespoke layered SVG portrait combining a luminous radial studio backdrop gradient, distinct Bauhaus-inspired sculptural head/shoulder geometry, stylized minimal eyewear or architectural collar forms, soft specular glass dome highlight arc, and micro-textured dot sheen so every avatar feels curated and cohesive on pure white.

## Pages & Sections
### [BRAND] — Magnetic Avatar Stack Tooltip (`index.html`)
1. **Pure Studio Canvas & Sculptural 5-Member Avatar Stack** — A serene, museum-grade pure solid #FFFFFF full-bleed 100dvh canvas with zero top navbar, zero open control bars, zero open code bars, zero footer, and zero VibeFather text. Dead-center sits the hero 5-member overlapping avatar stack for [BRAND] representing five invented teammates: Maren Lindqvist (Design Systems, Active now · Prototyping, cobalt-indigo geometric portrait #4F46E5/#DBEAFE), Kenji Takahashi (Motion Physics, Active now · Spring tuning, terracotta-amber portrait #EA580C/#FFEDD5), Soraia Mendes (Core Runtime, In review · Render graph, emerald-teal portrait #059669/#D1FAE5), Devon Okafor (Audio Craft, Active now · Synth pass, plum-violet portrait #7C3AED/#EDE9FE), and Tessa Halvorsen (Visual QA, Idle 4m · Token audit, rose-crimson portrait #E11D48/#FFE4E6). Each circular avatar is framed by a crisp 4px pure-white cutout bezel, a razor-thin 1px translucent specular inner rim, an unobtrusive bottom-right live status dot (emerald pulsing for active, amber for in review, slate for idle), and soft layered gallery contact shadow. Directly below the stack rests one quiet single-line presence caption ([STATUS_SUMMARY] paired with a tiny pulsing emerald dot and a touch-hidden hover/focus cue).
   Layout: Full-bleed 100dvh flex container centered horizontally and vertically with pure #FFFFFF background (switchable via root [data-finish]). The stack stage reserves vertical headroom (~180px) directly above the avatars so the tilted porcelain-glass tooltip never clips at the top edge on 1440×900 desktop or 390×844 mobile. Desktop avatar diameter is 104px (overlapping by -24px at rest, fanning cleanly up to +24px gap on hover); mobile 390px scales avatar diameter cleanly to 62px with -14px rest overlap and +6px fanned spacing so all 5 circles and the centered tooltip stay strictly inside the 390px viewport with 0px horizontal overflow.
   Motion: All 5 avatars render visible immediately on load with zero hidden entrance gating. Hovering, focusing with Tab/Arrow keys, or tapping any avatar activates the Hooke's-law spring fan-out, elevates the target avatar with magnetic pull, and plays a soft woody/porcelain tick via Web Audio (after first user gesture).
2. **Tilted Porcelain-Glass Profile Tooltip Card** — Floating directly above the active avatar is a sculptural frosted porcelain-glass profile card (rgba(255,255,255,0.84) with backdrop-filter: blur(20px) saturate(160%), 1px optical specular border, crisp multi-layer soft studio elevation shadow, and subtle top-edge light catch). Inside the compact card: a top row pairing a 44px version of the member's bespoke SVG portrait (with soft radial luster behind it), full name in Plus Jakarta Sans 600, role badge pill, and live pulsing status indicator with activity subtext; a clean hairline separator; and a bottom action strip showing local timezone offset / focus tag (zero calendar dates or years) alongside the tactile [PING_VERB] button (icon + label that flips to 'Pinged ✓' with a live ping counter badge for 1.8s when clicked).
   Layout: Single persistent absolutely positioned tooltip container anchored above the avatar row (w-[296px] on desktop, w-[min(296px,calc(100vw-24px))] clamped inside viewport bounds on 390px mobile) with a precision diamond pointer caret tracking the active avatar center horizontally. Pointer bridge padding underneath allows moving smoothly from the avatar ring up onto the Ping button without prematurely dismissing the card.
   Motion: Smooth horizontal spring glide tracking the active avatar center combined with real-time velocity-coupled tilt (rotateZ proportional to dx/dt, scaled by the Tooltip Tilt slider, settling softly to 0deg). Clicking Ping launches a 620ms expanding cobalt concentric ripple ring from the corresponding avatar plus a subtle tactile audio chime.
3. **Bottom-Right Collapsed Floating Pill** — Tucked unobtrusively in the bottom-right corner on initial load is ONE compact translucent frosted-glass capsule pill (height 38px, strictly <= 40px) containing exactly two crisp pill buttons separated by a 1px hairline divider: 'Controls' (SlidersHorizontal icon) and 'Code' (Code2 icon). Collapsed by default on initial load so 98%+ of the studio canvas remains pure sculptural breathing room.
   Layout: Fixed bottom-5 right-5 z-30 inline-flex h-[38px] items-center rounded-full border bg-white/75 backdrop-blur-xl shadow-[0_8px_28px_rgba(15,23,42,0.08)] adapting seamlessly to dark Obsidian finish when switched. Touch targets meet accessible hit comfort while keeping compact pill height <= 40px.
   Motion: Subtle 160ms border-luminance highlight on hover and crisp 0.97 press compression detent; active state highlights whichever overlay (Controls popover or Code drawer) is currently open.
4. **Floating Controls Glass Popover** — Clicking 'Controls' toggles a sleek floating glass popover anchored directly above the bottom-right pill (closed by default on initial load). Contains: (1) ONE unified Finish switcher with 4 tactile swatch chips (Studio White #FFFFFF, Warm Alabaster #F6F3EC, Cool Mist #EFF3F8, Obsidian Studio #090B0E — zero duplicate theme switchers anywhere else); (2) 3 live precision physics sliders with tabular monospace value readouts: Fan Spread (8px–44px, default 24px), Spring Stiffness (140–480, default 290), and Tooltip Tilt (0x–1.8x, default 1.0x); (3) Gesture-gated Web Audio Sound toggle (On/Off with Volume2/VolumeX icon, soft mechanical clicks & ping chimes); and (4) a quiet Reset Defaults action.
   Layout: Fixed bottom-[68px] right-5 z-40 w-[308px] max-w-[calc(100vw-24px)] rounded-[22px] p-4 border backdrop-blur-2xl shadow-[0_24px_60px_rgba(15,23,42,0.14)]. Escape key or clicking outside dismisses cleanly.
   Motion: Spring scale-and-fade reveal anchored from bottom-right origin (180ms cubic-bezier(0.22, 1, 0.36, 1)); moving any slider updates the live avatar stack physics immediately with zero jitter.
5. **Copy TSX Slide-Over Code Drawer** — Clicking 'Code' opens a clean slide-over inspector drawer displaying the complete, self-contained, zero-CDN React 19 + Tailwind CSS 4 TSX source code for the isolated MagneticAvatarStack component (reflecting the current live spring stiffness, fan spread, tilt multiplier, finish tokens, and [BRAND] member data). Includes a prominent 1-click 'Copy TSX' button (with instant 'Copied TSX ✓' confirmation state), a line-count / zero-dependency badge ('Standalone TSX · Zero CDN'), and lightweight client-side syntax highlighting.
   Layout: Fixed right-0 top-0 bottom-0 z-50 w-full max-w-[540px] flex flex-col border-l backdrop-blur-2xl over a subtle translucent scrim; header bar holds filename ('MagneticAvatarStack.tsx'), Copy TSX button, and Close button, with vertically scrollable monospace code pane underneath.
   Motion: Smooth 240ms horizontal slide-in from the right edge paired with 180ms scrim fade; pressing Escape or clicking the scrim closes smoothly.

## Assets
- image: 100% bespoke inline multi-layer geometric SVG portraits rendered in src/components/GeometricPortrait.tsx with radial luster gradients and architectural character forms — zero external photos, zero stock URLs, zero binary image downloads.
- icon: lucide-react (ISC license) installed locally via npm for compact UI glyphs (SlidersHorizontal, Code2, BellRing, Check, Copy, X, Volume2, VolumeX, RotateCcw).
- font: Self-hosted via @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/inter (OFL-1.1), and @fontsource/jetbrains-mono (OFL-1.1) imported in src/main.tsx; zero CDN font links.

## Don'ts
- Do NOT render any full-width top navbar, studio header, permanent open multi-row control/preset panel, permanent open code bar, or footer anywhere on the stage.
- Do NOT render any 'VibeFather' or 'Template by VibeFather' credit text, badge, or link anywhere in the live UI — omit [CREDIT] rendering on this pure-stage atomic component.
- Do NOT add duplicate theme or dark/light toggles — keep ONLY the single unified 4-finish switcher inside the collapsed Controls popover.
- Do NOT use any real human photographs, stock image sites, Gravatar/DiceBear/Unsplash/Pexels URLs, or external image links; draw every avatar exclusively as original inline geometric SVG art.
- Do NOT use real brand names, real human names, commercial hardware silhouettes, or any calendar dates or copyright years anywhere in copy or data.
- Do NOT load any external CDN stylesheets, scripts, analytics, or remote fonts; self-host every font via Fontsource and bundle locally with Vite base: './' and build.sourcemap: false.
- Do NOT use real external URLs on interactive elements; use buttons for interactive triggers and href='#' only if an anchor element is ever needed.
- Do NOT auto-play or initialize Web Audio before the first user pointer or keyboard gesture, and never import external .mp3 or .wav files.
- Do NOT leave keyboard shortcut keycaps or hover-only hints visible on touchscreens — hide .kbd-hint with @media (hover: none), (pointer: coarse).
- Do NOT allow any horizontal overflow at 390×844 mobile or 1440×900 desktop, and never hide the core avatar stack behind scroll or IntersectionObserver opacity-0 gating.
- Do NOT leak demo chrome (FloatingCornerPill, ControlsPopover, CodeDrawer) into the standalone MagneticAvatarStack component or exported Copy TSX code.
- Do NOT ship any backend code, API calls, source maps, or restricted third-party UI kit code.

---
— Prompt by VibeFather · https://vibefather.ai/t/magnetic-avatar-stack-tooltip · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
