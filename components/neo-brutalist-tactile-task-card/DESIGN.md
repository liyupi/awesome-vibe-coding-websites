---
name: "Neo-Brutalist Tactile Task Card"
rounded: "none"
colors:
  warm_cream_studio_canvas: "#FDFAF3"
  bright_cardstock_white: "#FFFFFF"
  solid_drafting_ink: "#141414"
  muted_graphite_ink: "#52525B"
  vivid_signal_yellow: "#FFE033"
  vivid_vermilion: "#FF5E3A"
  vivid_emerald: "#2CE59B"
  soft_paper_inset: "#F6F1E4"
  newsprint_fog_finish: "#EFECE3"
  acid_mint_paper_finish: "#EBFAF1"
  inkwell_dark_finish: "#121316"
typography:
  task_headline_bold_card_stamps: { family: "Space Grotesk", weights: [600, 700] }
  subtask_labels_summary_controls_ui: { family: "Plus Jakarta Sans", weights: [500, 600, 700] }
  ticket_code_priority_badges_progress_ratio_code_drawer: { family: "JetBrains Mono", weights: [500, 600, 700] }
spacing: "Full-bleed 100dvh centered flexbox studio stage placing ONE sculptural neo-brutalist interactive task card dead-center over generous #FDFAF3 warm cream whitespace. On 1440×900 desktop, the task card spans clamp(400px, 36vw, 480px) with a crisp 10px top accent color bar, 20px–24px internal card padding, generous 12px vertical spacing between header/progress/checklist/input/footer zones, and comfortable 44px touch-friendly subtask rows. On 390×844 mobile, the card spans calc(100vw - 28px) maintaining crisp hard-offset shadow clearance and strictly 0px horizontal overflow. Outer bottom-right corner chrome pill sits fixed at 16px inset (bottom-4 right-4)."
radius: "12px crisp neo-brutalist card outer radius (sharp yet modern); 8px for priority badge cycler, inline add-subtask input, and chunky submit button; 6px for 2px-bordered subtask checkboxes and ticket code stamps; 9999px full pill for the bottom-right collapsed Controls | Code corner trigger and progress bar inner fill; 14px for the floating Controls popover; 14px left radius for the slide-over Code drawer."
---

# Neo-Brutalist Tactile Task Card — Design System

## Overview
A pure-stage standalone neo-brutalist interactive UI component showcasing ONE tactile kanban task card for [BRAND] dead-center on a pure warm cream (#FDFAF3) 100dvh studio canvas with zero permanent top headers, sidebars, marketing paragraphs, or footers: built with crisp 2px solid ink borders (#141414) and a physical hard-offset drop shadow that visibly presses down on pointer click, featuring an interactive Priority Badge Cycler (Urgent in vivid vermilion #FF5E3A / High in vivid signal yellow #FFE033 / Normal in vivid emerald #2CE59B), a synchronized chunky completion progress meter, 5 pre-populated spring-animated checklist subtasks (2 completed, 3 active) with animated left-to-right ink strike-through sweep and bouncy checkmark pop, optional gesture-gated Web Audio tactile pop SFX with an accessible sound toggle, an inline add-subtask input that appends new subtasks live, and ONE minimal collapsed bottom-right floating corner pill (Controls | Code, 16px inset, <= 40px tall) wrapped in data-vf-stage-chrome opening finish/shadow/border controls and a 1-click Copy TSX drawer.

- Audience: Product designers, creative frontend engineers, and indie makers building playful kanban boards, tactile checklists, and bold neo-brutalist web interfaces in React 19 and Tailwind CSS 4.
- Tone: Bold, tactile, risograph-sharp, and joyfully mechanical — like thick letterpress cardstock stamped with vivid signal inks and crisp drafting rules.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Warm Cream Studio Canvas** `#FDFAF3` — Default full-bleed 100dvh pure warm cream gallery canvas
- **Bright Cardstock White** `#FFFFFF` — Crisp neo-brutalist task card surface contrasting sharply against the warm cream stage
- **Solid Drafting Ink** `#141414` — Crisp 2px solid borders, hard-offset drop shadows, primary headlines, strike-through sweep, and badge ink (>17:1 contrast)
- **Muted Graphite Ink** `#52525B` — Secondary task scope line, completed subtask labels, placeholder hints, and metadata counters (>7.4:1 contrast)
- **Vivid Signal Yellow** `#FFE033` — High priority badge fill, active progress meter bar fill, inline Add (+) button fill, and hover accents
- **Vivid Vermilion** `#FF5E3A` — Urgent priority badge fill, urgent card header accent strip, and high-attention tag highlight (paired with #141414 bold ink for WCAG AA contrast)
- **Vivid Emerald** `#2CE59B` — Normal priority badge fill, checked subtask square fill, 100% complete progress bar celebration state, and copied confirmation
- **Soft Paper Inset** `#F6F1E4` — Subtle recessed fill for the progress meter track, inline add-subtask input, and ticket code stamp
- **Newsprint Fog Finish** `#EFECE3` — Alternate archival warm-grey studio canvas keeping crisp #FFFFFF cardstock and #141414 ink
- **Acid Mint Paper Finish** `#EBFAF1` — Alternate playful botanical-mint studio paper backdrop pairing brightly with vermilion and yellow badges
- **Inkwell Dark Finish** `#121316` — Alternate high-contrast nocturnal neo-brutalist finish with #1C1E24 card surface, #F5F2EA 2px chalk-white borders, and hard offset light-cream shadow

## Typography
- **Task Headline & Bold Card Stamps** — Space Grotesk (OFL), weights 600/700. Self-host the font files.
- **Subtask Labels, Summary & Controls UI** — Plus Jakarta Sans (OFL), weights 500/600/700. Self-host the font files.
- **Ticket Code, Priority Badges, Progress Ratio & Code Drawer** — JetBrains Mono (OFL), weights 500/600/700. Self-host the font files.

## Layout
- Spacing system: Full-bleed 100dvh centered flexbox studio stage placing ONE sculptural neo-brutalist interactive task card dead-center over generous #FDFAF3 warm cream whitespace. On 1440×900 desktop, the task card spans clamp(400px, 36vw, 480px) with a crisp 10px top accent color bar, 20px–24px internal card padding, generous 12px vertical spacing between header/progress/checklist/input/footer zones, and comfortable 44px touch-friendly subtask rows. On 390×844 mobile, the card spans calc(100vw - 28px) maintaining crisp hard-offset shadow clearance and strictly 0px horizontal overflow. Outer bottom-right corner chrome pill sits fixed at 16px inset (bottom-4 right-4).
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% crisp code-crafted neo-brutalist cardstock geometry, solid 2px drafting ink rules, hard-offset graphic shadows, animated SVG checkmarks, and Lucide vector icons — zero raster images or external URLs.

## Shapes
- Border radius: 12px crisp neo-brutalist card outer radius (sharp yet modern); 8px for priority badge cycler, inline add-subtask input, and chunky submit button; 6px for 2px-bordered subtask checkboxes and ticket code stamps; 9999px full pill for the bottom-right collapsed Controls | Code corner trigger and progress bar inner fill; 14px for the floating Controls popover; 14px left radius for the slide-over Code drawer. (token: `none`)

## Components
- Pure Warm Cream Studio Stage & Tactile Pressable Task Card Shell (Full-bleed 100dvh centered flexbox stage with ample #FDFAF3 breathing space. Card width clamp(400px, 36vw, 480px) on desktop (calc(100vw - 28px) on 390×844 mobile, strictly 0px horizontal overflow), rounded-[12px] overflow-hidden border-[length:var(--card-border-w)] border-[#141414] bg-white shadow-[var(--card-shadow-offset)_var(--card-shadow-offset)_0px_#141414] with crisp pointer-down tactile depression.)
- Live Completion Progress Meter & Spring-Animated Subtask Checklist (Progress meter: 14px tall pill track with 2px solid #141414 border and recessed #F6F1E4 background inside px-5 pt-4 pb-3. Checklist stack: px-5 py-2 space-y-2 where each row is a crisp interactive 44px-min-height tactile item with a 22px × 22px 2px-bordered checkbox, legible wrapped label with custom animated strike-through span, and optional hover delete button.)
- Inline Add-Subtask Input & Compact Card Footer (Inline add row: px-5 pt-2 pb-4 flex items-center gap-2 with flex-1 h-10 rounded-[8px] border-2 border-[#141414] bg-[#F6F1E4] focus-within:bg-white and 40px × 40px chunky '+' submit button. Footer strip: px-5 py-3 border-t-2 border-[#141414] bg-[#FDFAF3]/70 flex items-center justify-between gap-2.)
- Bottom-Right Collapsed Corner Chrome Pill (data-vf-stage-chrome) (Outer wrapper carries data-vf-stage-chrome and pins fixed bottom-4 right-4 z-30 inline-flex h-[38px] items-center rounded-full border-2 border-[#141414] bg-white shadow-[3px_3px_0px_#141414].)
- Floating Controls Popover & Copy TSX Code Drawer (Controls popover: fixed bottom-[64px] right-4 z-40 w-[304px] max-w-[calc(100vw-24px)] rounded-[14px] p-4 border-2 border-[#141414] bg-white shadow-[6px_6px_0px_#141414]. Code drawer: fixed right-0 top-0 bottom-0 z-50 w-full max-w-[540px] flex flex-col border-l-2 border-[#141414] bg-[#141414] text-[#F8FAFC] over a subtle translucent scrim; both dismiss cleanly via Escape or outside click.)

## Do's and Don'ts
- Don't: Do NOT omit the HTML attribute data-vf-stage-chrome on the bottom-right floating Controls | Code corner chrome wrapper (pinned at 16px inset via bottom-4 right-4).
- Don't: Do NOT render any permanent full-width top navbar, multi-column kanban board, studio header, sidebar, open control bar, marketing copy, or footer anywhere on the live stage.
- Don't: Do NOT render any 'VibeFather' or 'Template by VibeFather' credit text, badge, or link anywhere in the live UI — omit [CREDIT] rendering on this pure-stage standalone component.
- Don't: Do NOT include any calendar dates, due dates, sprint dates, or copyright years anywhere on the card, subtasks, or metadata.
- Don't: Do NOT use real project-management brand names, trademarks, real people's names, or recognizable commercial hardware silhouettes.
- Don't: Do NOT load external CDN fonts, stylesheets, scripts, analytics, or external .mp3/.wav audio files; self-host all fonts via Fontsource and bundle locally with Vite base: './' and build.sourcemap: false.
- Don't: Do NOT initialize or trigger Web Audio before the first user pointer or keyboard gesture.
- Don't: Do NOT allow horizontal overflow at 390×844 mobile or 1440×900 desktop, and never hide the task card behind scroll or IntersectionObserver opacity-0 gating.
- Don't: Do NOT import demo chrome (StageCornerChrome, ControlsPopover, CodeDrawer) inside the standalone NeoBrutalistTaskCard component or exported Copy TSX module.
- Don't: Do NOT include any backend code, API requests, source maps, or restricted third-party UI library source.

## Motion
- Physical hard-offset shadow press: clicking or holding on the card press surface or chunky buttons translates the element along the diagonal shadow vector (+4px/+5px) while collapsing its solid hard-offset shadow down to 1px 1px 0px, rebounding crisply on release.
- Interactive priority badge cycler bounce: clicking the priority pill cycles Urgent (#FF5E3A) -> High (#FFE033) -> Normal (#2CE59B) -> Urgent with a 240ms spring squash-and-stretch scale pop, smoothly transitioning the card's top 10px signal accent bar to match.
- Spring subtask checkmark & ink strike-through sweep: checking any subtask pops its 2px-bordered square into vivid emerald (#2CE59B) with an animated SVG check stroke while sweeping a crisp 2px horizontal ink line across the subtask label from left to right via cubic-bezier(0.22, 1.28, 0.36, 1).
- Live completion progress meter interpolation: the chunky 2px-bordered progress fill glides smoothly to the updated completion percentage with tabular monospace readout, flashing into vivid emerald with a brief spring pulse upon reaching 100%.
- Inline add-subtask entrance pop: submitting a new subtask appends it immediately to the checklist with a snappy 220ms spring scale-and-fade arrival.
- Gesture-gated Web Audio tactile pops: strictly initialized on first pointer or keyboard gesture, synthesizing clean short tactile pops on subtask toggle (pitch rises gently as completion increases), crisp mechanical clicks on priority cycling, and a short triad celebration chime at 100%.
- Reduced-motion compliance: under prefers-reduced-motion: reduce, all spring bounces and sweeps transition cleanly in 100ms without overshoot.

## Imagery
100% crisp code-crafted neo-brutalist cardstock geometry, solid 2px drafting ink rules, hard-offset graphic shadows, animated SVG checkmarks, and Lucide vector icons — zero raster images or external URLs.

## Tone
Bold, tactile, risograph-sharp, and joyfully mechanical — like thick letterpress cardstock stamped with vivid signal inks and crisp drafting rules.

---
— Prompt by VibeFather · https://vibefather.ai/t/neo-brutalist-tactile-task-card · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
