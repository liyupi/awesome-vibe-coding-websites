# Playful Emoji Reaction Burst Bar

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A Pure Studio Stage standalone UI component for [BRAND] centered on a uniform crisp pure white canvas (#FFFFFF) with zero permanent headers, navbars, marketing paragraphs, sidebars, or footers. Features a floating tactile reaction capsule dock containing 6 completely original hand-crafted multi-color SVG reaction badges with live tabular-nums counter pills (pre-populated with lively starter counts [COUNT_LOVE], [COUNT_FIRE], [COUNT_CLAP], [COUNT_SPARK], 11, and 7, with two subtly active on load), smooth pointer-proximity spring magnification lifting hovered and neighboring badges, a multi-tap combo counter (x2, x3, x5+) launching 60fps unclipped physics particle burst sprites, an expandable '+ More' quick-reaction popover ([POPOVER_TITLE]) with 8 extra custom SVG reactions that add live to the dock, and cheerful user-gesture Web Audio pentatonic pop ticks. Mute toggle, Controls popover, and clean copyable shadcn/Tailwind React TypeScript Code drawer live inside a bottom-right floating corner pill tagged with data-vf-stage-chrome.

- Audience: Frontend developers, design engineers, product designers, and indie makers seeking a joyful, drop-in interactive reaction bar component.
- Goal: Spotlight one museum-grade playful reaction capsule dock on a crisp pure white studio stage at realistic reusable UI proportions, opening alive and immediately inviting users to sweep across spring-magnified SVG badges, hammer multi-tap combos with physics bursts, and append new reactions from the '+ More' popover.
- Tone: Playful, crisp, minimal pure-white studio craft with elastic spring joy and razor-sharp vector detail.

## Stack
- Framework: Vite 6 + React 19 + TypeScript
- Styling: Tailwind CSS 4
- Libraries: react (MIT), react-dom (MIT), lucide-react (ISC), tailwindcss (MIT), @tailwindcss/vite (MIT), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './', plugins: [react(), tailwindcss()], and build: { sourcemap: false, minify: 'esbuild' }.
  - Import self-hosted @fontsource/plus-jakarta-sans (500, 600, 700), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx with zero external CDN links.
  - Organize cleanly into modular files: src/content.ts, src/types/reaction.ts, src/lib/popAudio.ts, src/lib/particleEngine.ts, src/lib/codeExport.ts, src/hooks/useReducedMotion.ts, src/components/ReactionIcons.tsx, src/components/ReactionBurstBar.tsx, src/components/MoreReactionsPopover.tsx, src/components/ParticleCanvas.tsx, src/components/StageCornerChrome.tsx, src/components/ControlsPopover.tsx, src/components/CodeDrawer.tsx, src/App.tsx, src/main.tsx, and src/index.css.
  - Pin the outer bottom-right floating corner chrome container (holding Sound mute toggle, Controls trigger/popover, and Code drawer trigger/slide-over) at fixed bottom-4 right-4 (16px inset) and ALWAYS put the exact HTML attribute data-vf-stage-chrome on that outer fixed wrapper so automated card thumbnails and hover videos cleanly hide corner chrome while keeping it 100% interactive in the live demo.
  - Craft all 14 reaction icons (6 primary dock badges: Love Heart, Fire Flame, Bravo Clap, Mind-Blown Spark, Ship-It Rocket, Gold Trophy; plus 8 '+ More' popover badges: Idea Bulb, Groove Note, Gem Diamond, Rainbow Cloud, Royal Crown, Fresh Sprout, Target Bullseye, Flash Bolt) as 100% original crisp multi-layered inline SVG components in src/components/ReactionIcons.tsx — NEVER use platform Unicode emoji glyphs.
  - Implement smooth pointer-proximity spring magnification on the desktop reaction dock: track pointer X relative to each reaction button's center and compute a Gaussian falloff curve (sigma ~72px) that scales icons smoothly from 1.0 up to 1.38x with upward lift (-7px) using requestAnimationFrame spring interpolation, snapping gracefully to neutral on pointer leave and disabling smoothly on coarse touch pointers or prefers-reduced-motion.
  - Implement the multi-tap combo engine and unclipped 60fps Canvas particle burst system in src/lib/particleEngine.ts and src/components/ParticleCanvas.tsx: rapid taps on the same reaction within 1,400ms increment an animated combo counter badge (x2, x3, x4... x10+) positioned floating right above that pill and spawn 14-24 physics sprites (vector stars, hearts, confetti pills, expanding spark rings, and floating '+1' micro-tags) with radial impulse, gravity, drag, and rotation on a full-viewport pointer-events-none HiDPI canvas overlay so bursts never clip.
  - Implement cheerful procedural Web Audio synthesis in src/lib/popAudio.ts (zero external audio files, initialized strictly inside user pointer/keyboard gestures): ascending pentatonic marimba/bubble pop frequencies scaled by active combo streak (C5 through E6), a sparkling harmonic chime at x5 and x10 combo milestones, and a soft airy click when opening or selecting from the '+ More' popover, all honoring the mute toggle inside data-vf-stage-chrome.
  - Keep src/components/ReactionBurstBar.tsx, ReactionIcons.tsx, MoreReactionsPopover.tsx, ParticleCanvas.tsx, particleEngine.ts, and popAudio.ts cleanly decoupled from StageCornerChrome so the Code drawer exports a clean, self-contained, zero-CDN shadcn/Tailwind + React TypeScript snippet (ReactionBurstBar.tsx) with 1-click copy.

## Variables
- [BRAND] — Fictional workspace or app name for page title and TSX export (default: "Looma Studio"). Short invented creative app name used in document title and exported code comments (not rendered as a navbar).
- [COUNT_LOVE] — Starter count for Love Heart reaction (default: "42"). Realistic pre-filled count so the first reaction pill opens visibly alive.
- [COUNT_FIRE] — Starter count for Fire Flame reaction (default: "28"). Realistic pre-filled count for the second reaction pill.
- [COUNT_CLAP] — Starter count for Bravo Clap reaction (default: "19"). Realistic pre-filled count for the third reaction pill.
- [COUNT_SPARK] — Starter count for Mind-Blown Spark reaction (default: "14"). Realistic pre-filled count for the fourth reaction pill.
- [POPOVER_TITLE] — Compact header inside the expandable '+ More' reaction popover (default: "Quick Reactions"). Short 2-3 word label at the top of the expandable quick-picker grid.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/playful-emoji-reaction-burst-bar in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

## Design
### Colors
- Pure Studio White `#FFFFFF` — Full-bleed 100dvh uniform solid studio backdrop canvas with zero background gradients or patterns
- Porcelain Capsule Surface `#FFFFFF` — Floating reaction capsule dock and expandable quick-picker popover body
- Cloud Pill Hover `#F4F6FA` — Subtle resting hover wash behind unactivated reaction pills and popover cells
- Crisp Hairline Border `#E4E7EE` — 1px precision border around the floating reaction capsule, popover, and bottom-right corner chrome pill
- Obsidian Ink Primary `#111827` — High-contrast reaction counters, floating hover tooltip pills, and crisp button labels
- Cool Slate Secondary `#64748B` — Muted unactivated pill counters, divider accents, and popover micro-headings
- Joyful Coral Rose `#FF4D6D` — Love Heart badge primary fill, active rose pill highlight ring (#FFF1F4 tint), and combo burst particles
- Sunburst Tangerine `#FF7A2F` — Fire Flame & Bravo Clap warm glow, mid-streak combo badge gradient, and confetti sparks
- Electric Iris Violet `#7C3AED` — Mind-Blown Spark badge accent, active violet pill ring (#F5F3FF tint), and high-combo milestone shimmer
- Cobalt Sky Accent `#2563EB` — Ship-It Rocket accent, focus-visible ring, and active popover selection check highlight

### Typography
- Reaction labels, popover header & combo burst badge: Plus Jakarta Sans (OFL), weights 500/600/700
- Controls popover options & status copy: Inter (OFL), weights 400/500/600
- Tabular reaction counts, combo multipliers & TSX code snippet: JetBrains Mono (OFL), weights 400/500/600

### Layout & motion
- Spacing: Full-viewport 100dvh centered flexbox studio stage positioning ONE crisp floating reaction capsule dock dead-center on uniform #FFFFFF with generous pure white gallery whitespace on all sides. At 1440x900 desktop, the floating capsule dock occupies a realistic reusable UI width of ~580px-640px and height of 62px (padded 8px around 46px tall reaction pills with 6px horizontal gap, plus a 1px vertical divider and 42px circular '+ More' trigger), allowing ample vertical clearance above for the floating tooltip, combo multiplier badge, physics burst canvas, and 276px-wide '+ More' popover. At 390x844 mobile, the dock wraps cleanly into a balanced compact 2-row rounded-[26px] pill container within calc(100vw - 24px) with >=44px touch targets and 0px horizontal overflow. Outer bottom-right corner chrome pins strictly at 16px inset (bottom-4 right-4).
- Radius: 9999px full capsule floating reaction dock (26px rounded container on narrow mobile wrap), 9999px individual reaction counter pills and circular '+ More' trigger, 9999px combo multiplier pill and hover tooltips, 20px expandable quick-reaction popover with 12px inner icon cells, 9999px bottom-right corner chrome pill, 16px Controls popover, 14px left radius on Code drawer.
- Motion: Pointer-proximity spring magnification: sweeping the pointer across the desktop reaction dock smoothly lifts (-7px) and magnifies hovered badges up to 1.38x with Gaussian falloff across adjacent pills at 60fps, settling smoothly back to 1.0x on pointer leave.
- Motion: Elastic tap squash-and-stretch + rolling count bump: clicking a reaction compresses the SVG badge briefly (scale 0.86) before springing outward (1.24 -> 1.0) while the tabular-nums counter slides smoothly upward to the new value.
- Motion: Escalating multi-tap combo counter: consecutive taps within 1.4 seconds pop a vibrant floating combo pill (x2, x3, x5, x10+) directly above the clicked reaction, escalating color energy and playful micro-tilt with each tap before gently fading away once the streak rests.
- Motion: Unclipped 60fps Canvas physics particle bursts: each click emits 14-24 colorful custom-drawn sprites (4-point stars, mini hearts, rounded confetti pills, expanding ripple ring, and floating '+1' echoes) with buoyant upward impulse, gravity arc, angular velocity, and smooth alpha decay.
- Motion: Spring-animated '+ More' quick reaction popover: clicking '+' pops the 4x2 extra SVG reaction grid cleanly above the right edge of the dock over 200ms cubic-bezier(0.22, 1, 0.36, 1); picking an icon inserts it smoothly into the dock with an immediate burst.
- Motion: User-gesture Web Audio pentatonic pops: ascending pitch bubble/marimba pop ticks scale with the active combo streak, plus a soft chime on x5/x10 milestones and subtle popover click, respecting mute and prefers-reduced-motion.
- Imagery: 100% custom hand-crafted multi-color inline SVG reaction badges (14 distinct original vector icons with layered highlights, crisp 1.5px detail strokes, and joyful geometric charm) paired with live HTML5 Canvas geometric burst particles and Lucide UI chrome icons (zero OS Unicode emojis, zero photographs, zero external network assets).

## Pages & Sections
### [BRAND] — Playful Emoji Reaction Burst Bar (`index.html`)
1. **Pure White Studio Stage** — Full-viewport uniform crisp pure white studio canvas (#FFFFFF) with zero top navbar, zero hero title or marketing copy, zero sidebars, and zero page footer. Houses an unclipped full-viewport pointer-events-none HiDPI Canvas layer for physics burst sprites and centers ONE floating reaction capsule dock cleanly in the optical middle of the stage.
   Layout: min-h-[100dvh] w-full bg-[#FFFFFF] flex items-center justify-center p-4 sm:p-8 overflow-x-hidden relative.
   Motion: Static uniform pure white canvas (#FFFFFF) with an unclipped 60fps Canvas particle burst overlay triggered on reaction clicks.
2. **Floating Reaction Capsule Dock** — Sleek floating porcelain-white pill dock (rounded-full on desktop, rounded-[26px] wrap on mobile, 1px #E4E7EE border, layered crisp studio elevation shadow) containing 6 custom hand-crafted SVG reaction buttons with live tabular-nums counter pills: Love Heart ([COUNT_LOVE], pre-activated with soft rose #FFF1F4 fill & #FDA4AF ring), Fire Flame ([COUNT_FIRE]), Bravo Clap ([COUNT_CLAP]), Mind-Blown Spark ([COUNT_SPARK], pre-activated with soft violet #F5F3FF fill & #C4B5FD ring), Ship-It Rocket (11), and Gold Trophy (7). Hovering any pill lifts a sleek dark-ink micro-tooltip ('Love', 'Fire', 'Bravo', 'Mind-Blown', 'Ship It', 'Gold') cleanly above it. Clicking any pill increments its count, activates its tinted highlight ring, launches a physics particle burst, and rapid multi-taps spawn an escalating floating combo multiplier badge ('x2', 'x3', 'x5!' ...) right above that reaction. Separated by a crisp 1px #E4E7EE vertical divider on the right sits the circular '+' trigger button for adding extra reactions.
   Layout: Relative inline-flex flex-wrap sm:flex-nowrap items-center justify-center gap-1.5 rounded-[26px] sm:rounded-full border border-[#E4E7EE] bg-white px-2.5 py-2 shadow-[0_14px_38px_-12px_rgba(15,23,42,0.12),0_2px_6px_rgba(15,23,42,0.04)] max-w-[calc(100vw-24px)].
   Motion: Pointer-proximity Gaussian spring magnification on desktop hover, elastic squash-and-stretch badge pop on tap, rolling numeric counter bump, and buoyant multi-tap combo counter pill above the active badge.
3. **Expandable '+ More' Quick Reaction Popover** — Anchored cleanly above the right side of the floating capsule dock and toggled by the circular '+' button (closed on initial load so the resting dock stays iconic and clean). Displays a concise micro-header ([POPOVER_TITLE]) with an active count tag ('8 more') and a crisp 4x2 grid of 8 additional hand-crafted custom SVG reactions: Idea Bulb, Groove Note, Gem Diamond, Rainbow Cloud, Royal Crown, Fresh Sprout, Target Bullseye, and Flash Bolt. Each tile shows the crisp vector icon and short 1-word label on hover/focus; clicking any tile appends that reaction live into the main capsule dock (with count starting at 1 and active tint ring), closes the popover, plays a cheerful pop chime, and triggers a burst. Already-added icons show a subtle check dot and clicking them boosts their count in the dock.
   Layout: Absolute bottom-[calc(100%+12px)] right-0 z-30 w-[280px] max-w-[calc(100vw-32px)] rounded-[20px] border border-[#E4E7EE] bg-white p-3 shadow-[0_22px_52px_-14px_rgba(15,23,42,0.18),0_4px_12px_rgba(15,23,42,0.05)].
   Motion: Pops smoothly upward from bottom-right origin over 200ms cubic-bezier(0.22, 1, 0.36, 1) and dismisses cleanly on Escape or outside click.
4. **Corner Stage Chrome Pill (data-vf-stage-chrome)** — Pinned strictly to the outer bottom-right corner inside an outer fixed wrapper carrying the exact HTML attribute data-vf-stage-chrome. Renders ONE minimal crisp white capsule pill (height 38px, 1px #E4E7EE border, bg-white/95 backdrop-blur-md, subtle soft shadow) with three triggers separated by 1px dividers: (1) Sound mute/unmute icon button (Volume2/VolumeX, synced to Web Audio pop ticks); (2) 'Controls' button (SlidersHorizontal icon); and (3) 'Code' button (Code2 icon). Collapsed by default on load so the pure white studio stage stays spotless and automatically hidden in card thumbnails and preview videos via data-vf-stage-chrome.
   Layout: Outer wrapper carries data-vf-stage-chrome and pins fixed bottom-4 right-4 z-30.
   Motion: Crisp 140ms hover tint and tactile press scale detent.
5. **Floating Controls Popover & Copyable TSX Code Drawer** — Both panels live inside the data-vf-stage-chrome wrapper and stay collapsed on initial load. Clicking 'Controls' opens a crisp white popover above the corner pill offering: (1) Stage Backdrop swatch selector ('Pure White #FFFFFF', 'Snow Mist #F8FAFC', 'Warm Paper #FAF8F5'); (2) Dock Magnification toggle ('On' / 'Off'); (3) Burst Intensity segmented control ('Subtle', 'Playful', 'Party'); and (4) Quick Actions ('Trigger Burst' firing a celebratory multi-badge demo burst, and 'Reset Counts' restoring the 6 initial badges and counts). Clicking 'Code' opens a sleek right slide-over drawer showing the clean, self-contained, zero-CDN shadcn/Tailwind + React TypeScript snippet (ReactionBurstBar.tsx) reflecting the active settings, with a 1-click 'Copy TSX' button and instant 'Copied TSX' badge.
   Layout: Controls popover: fixed bottom-[64px] right-4 z-40 w-[296px] max-w-[calc(100vw-24px)] rounded-[16px] border border-[#E4E7EE] bg-white p-4 shadow-[0_20px_50px_-14px_rgba(15,23,42,0.16)]. Code drawer: fixed right-0 top-0 bottom-0 z-50 w-full max-w-[540px] flex flex-col border-l border-[#1E293B] bg-[#0F172A] text-[#F8FAFC]; both dismiss on Escape or outside click.
   Motion: Controls popover fades and scales smoothly over 180ms; Code drawer glides from right edge over 240ms.

## Assets
- icon: 14 completely original hand-crafted multi-color inline SVG reaction badges in src/components/ReactionIcons.tsx, plus lucide-react (ISC license) installed locally via npm for UI chrome icons (Plus, Check, Volume2, VolumeX, SlidersHorizontal, Code2, Copy, RotateCcw, Sparkles, X).
- font: Self-hosted via @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/inter (OFL-1.1), and @fontsource/jetbrains-mono (OFL-1.1) imported in src/main.tsx; zero external CDN links.

## Don'ts
- Do NOT omit the exact HTML attribute data-vf-stage-chrome on the outer fixed bottom-right floating corner chrome wrapper (pinned at 16px inset via bottom-4 right-4).
- Do NOT render any permanent top navbar, page heading, marketing paragraph, fake social post card wrapper, sidebar, open control bar, or page footer anywhere on the studio stage.
- Do NOT put background gradients, radial blobs, or patterned grids across the default #FFFFFF studio canvas; keep the outer studio backdrop strictly uniform pure solid #FFFFFF.
- Do NOT render any 'VibeFather' or 'Template by VibeFather' credit text, badge, or link anywhere in the live UI — omit [CREDIT] rendering on this pure-stage standalone component.
- Do NOT use OS native Unicode emoji characters for the reaction badges or pull any external emoji PNG/SVG CDN; draw all 14 reaction badges as crisp, colorful, 100% original inline SVG components.
- Do NOT clip physics particle bursts, hovering badges, combo counters, or the '+ More' popover with overflow-hidden on the reaction dock.
- Do NOT display any calendar years or dates anywhere in visible UI copy.
- Do NOT include external CDN URLs, Google Fonts links, third-party script URLs, or external audio files anywhere in HTML, CSS, JS, or inside the Code drawer's exported TSX string.
- Do NOT initialize or play Web Audio before the first direct user pointer or keyboard gesture.
- Do NOT allow horizontal overflow at 390x844 mobile or 1440x900 desktop, and never hide the component behind scroll or IntersectionObserver opacity-0 gating.

---
— Prompt by VibeFather · https://vibefather.ai/t/playful-emoji-reaction-burst-bar · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
