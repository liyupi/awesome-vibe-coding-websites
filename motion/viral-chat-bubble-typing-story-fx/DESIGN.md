---
name: "Viral Chat Bubble Typing Story FX"
rounded: "full"
colors:
  pearl_mist_studio: "#EEF3FB"
  frosted_porcelain_bubble: "#FFFFFF"
  electric_cobalt_glass: "#2563EB"
  tangerine_coral_pop: "#F97316"
  mint_signal_active: "#10B981"
  deep_ink_slate: "#0F172A"
  muted_whisper_gray: "#64748B"
  midnight_smoked_glass: "#090D16"
typography:
  thread_header_title_speaker_monograms_reaction_counts: { family: "Plus Jakarta Sans Variable", weights: [600, 700] }
  incoming_outgoing_chat_bubble_message_copy_controls_ui: { family: "Inter Variable", weights: [400, 500, 600] }
  live_status_tags_read_metadata_timecode_code_export: { family: "JetBrains Mono Variable", weights: [500, 600] }
spacing: "Full-viewport locked zero-scroll studio canvas (`h-[100dvh] w-screen overflow-hidden flex items-center justify-center p-4 pb-20 sm:p-8 sm:pb-24`). Enforces clean separation so the bottom-right control pill ALWAYS rests cleanly in the outer studio margin and NEVER touches or overlaps the 16:9 or 9:16 canvas frame on 1440x900 desktop or 390x844 mobile. Inside renderAt(), 16:9 mode suspends a sleek frosted glass conversation frame centered cleanly inside the luminous aurora canvas (occupying ~66% width x ~84% height with balanced 18px inter-bubble spacing and clear reaction badge clearance); 9:16 vertical social mode fills the vertical stage with generous comfortable padding (7% horizontal inset, clean thread header at top, 4 generously spaced message bubbles with >= 13.5 CSS px readable text at 390px viewport, and the live bouncing 3-dot typing indicator cleanly positioned at the bottom of the thread with zero clipping)."
radius: "24px suspended frosted-glass thread container, 20px sculptural pill message bubbles with subtle 6px directional tail corner, 9999px bouncing 3-dot typing pills and floating reaction pop badges, 9999px bottom-right floating corner pill, 16px Controls/Code popover drawer."
---

# Viral Chat Bubble Typing Story FX — Design System

## Overview
A zero-chrome studio-stage 60fps deterministic chat bubble typing story motion effect for [BRAND] between [SPEAKER_A] and [SPEAKER_B] (opening hook '[HOOK_LINE]', primary outgoing glass bubble accent [ACCENT_COLOR]) exposing renderAt(ctx, width, height, tSeconds, config) and window.__VF_RENDER_AT__(t). Crisp minimalist multi-speaker messaging conversation where realistic bouncing 3-dot typing indicators smoothly spring-morph into frosted porcelain incoming bubbles and luminous glass outgoing bubbles, accompanied by popping custom vector reaction badges, animated double read-receipt ticks, and optional muted-by-default Web Audio tactile bubble pops. Opens directly on hero peak frame (t = 5.30s) displaying all four messages, vector reaction pills, read-receipt ticks, and a live bouncing 3-dot typing indicator cleanly with zero blank intro frames. Supports 16:9 widescreen and 9:16 vertical social formats, Light Glass / Dark Glass / Transparent Alpha backdrops, live script editing, watermark-free local 60fps MediaRecorder WebM & 2x PNG export, and Web / HyperFrames / Remotion code tabs inside a discreet bottom-right data-vf-stage-chrome pill and drawer.

- Audience: Product marketers, indie founders, SaaS growth teams, social video editors, and motion designers creating crisp animated chat-story reels and transparent video overlays.
- Tone: Crisp playful glassmorphism: luminous soft pearl studio light, vibrant electric cobalt and tangerine coral accents, tactile elastic spring physics, ultra-legible modern sans typography, and disciplined minimalist balance.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Pearl Mist Studio** `#EEF3FB` — Default Light Glass zero-chrome stage background accented with soft cobalt and coral ambient aurora glow
- **Frosted Porcelain Bubble** `#FFFFFF` — Translucent luminous white incoming message bubble and typing indicator pill with soft shadow and crisp 1px glass edge
- **Electric Cobalt Glass** `#2563EB` — Default [ACCENT_COLOR] vibrant outgoing message bubble fill with glossy top specular gradient and bright white copy
- **Tangerine Coral Pop** `#F97316` — Playful warm secondary hero accent for [SPEAKER_A] geometric monogram ring and vector Flame reaction badge
- **Mint Signal Active** `#10B981` — Live thread presence pip, positive metric emphasis, and sparkle reaction badge highlight
- **Deep Ink Slate** `#0F172A` — High-contrast readable message typography on Light Glass bubbles and thread header title
- **Muted Whisper Gray** `#64748B` — Speaker labels, subtle neutral status metadata ('Delivered' / 'Read' — no calendar dates), and typing dots
- **Midnight Smoked Glass** `#090D16` — Optional Dark Glass studio stage backdrop contrasting smoked translucent incoming bubbles (#151E30) and bright cobalt outgoing pills

## Typography
- **Thread Header Title, Speaker Monograms & Reaction Counts** — Plus Jakarta Sans Variable (OFL), weights 600/700. Self-host the font files.
- **Incoming & Outgoing Chat Bubble Message Copy & Controls UI** — Inter Variable (OFL), weights 400/500/600. Self-host the font files.
- **Live Status Tags, Read Metadata, Timecode & Code Export** — JetBrains Mono Variable (OFL), weights 500/600. Self-host the font files.

## Layout
- Spacing system: Full-viewport locked zero-scroll studio canvas (`h-[100dvh] w-screen overflow-hidden flex items-center justify-center p-4 pb-20 sm:p-8 sm:pb-24`). Enforces clean separation so the bottom-right control pill ALWAYS rests cleanly in the outer studio margin and NEVER touches or overlaps the 16:9 or 9:16 canvas frame on 1440x900 desktop or 390x844 mobile. Inside renderAt(), 16:9 mode suspends a sleek frosted glass conversation frame centered cleanly inside the luminous aurora canvas (occupying ~66% width x ~84% height with balanced 18px inter-bubble spacing and clear reaction badge clearance); 9:16 vertical social mode fills the vertical stage with generous comfortable padding (7% horizontal inset, clean thread header at top, 4 generously spaced message bubbles with >= 13.5 CSS px readable text at 390px viewport, and the live bouncing 3-dot typing indicator cleanly positioned at the bottom of the thread with zero clipping).
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% procedural high-DPI HTML5 Canvas 2D frosted glass conversation graphics: soft twin-orb aurora studio backdrop, elevated translucent glass thread container with crisp top specular rim, rounded incoming/outgoing glass bubbles with subtle depth shadow, geometric speaker monogram avatars, smooth sinusoidal 3-dot bouncing typing indicators, custom crisp vector Flame/Bolt/Sparkle reaction pop badges, and animated double read-receipt checkmarks. Zero external images, zero real messenger logos.

## Shapes
- Border radius: 24px suspended frosted-glass thread container, 20px sculptural pill message bubbles with subtle 6px directional tail corner, 9999px bouncing 3-dot typing pills and floating reaction pop badges, 9999px bottom-right floating corner pill, 16px Controls/Code popover drawer. (token: `full`)

## Components
- Full-Viewport Frosted Glass Chat Story Stage (Fixed full-viewport centered zero-scroll stage (`h-[100dvh] w-screen overflow-hidden flex items-center justify-center p-4 pb-20 sm:p-8 sm:pb-24`). Guarantees clean visual breathing room between the 16:9 or 9:16 canvas frame and the bottom-right control pill on both 1440x900 desktop and 390x844 mobile with zero clipping or overlap.)
- Corner Floating Control Pill & Collapsible Controls/Code Drawer (Pinned discreetly in the bottom-right corner (`fixed bottom-4 right-4 z-30` on desktop, `fixed bottom-3 right-3 z-30` compact pill on 390x844 mobile — never full-width spanning left-to-right), with crisp 1px glass border and 0px horizontal overflow.)

## Do's and Don'ts
- Don't: Do NOT render a blank, empty, or single-bubble initial frame; default live playback and prefers-reduced-motion must open directly at hero peak frame t = 5.30s displaying all 4 crisp bubbles, vector reaction badges, double read-receipt ticks, and the live bouncing 3-dot typing pill simultaneously.
- Don't: Do NOT fluctuate or randomize any metrics or reaction counts across timestamps; every scripted stat (34%, three steps, 14 seconds) and reaction count (4, 2, 6) must stay 100% consistent at every timestamp t.
- Don't: Do NOT rely on raw system emoji fonts inside Canvas for reaction badges (which can render inconsistently or as tofu boxes in headless browsers); draw crisp custom Canvas 2D vector icons for Flame, Bolt, and Sparkle reaction chips.
- Don't: Do NOT draw any real messenger app names, trademarked chat logos, phone status bars (battery, Wi-Fi, 9:41 clock), or calendar years/dates anywhere on the stage.
- Don't: Do NOT autoplay Web Audio bubble pop SFX before an explicit user click; default strictly to muted with a clear mute/unmute toggle.
- Don't: Do NOT let the bottom-right control pill touch or overlap the 16:9 or 9:16 canvas frame on 1440x900 desktop or 390x844 mobile, and NEVER span the mobile collapsed pill across the full screen width (keep mobile strictly Play/Pause + Controls in the bottom-right corner).
- Don't: Do NOT omit window.__VF_RENDER_AT__(t) or renderAt(ctx, width, height, tSeconds, config), and never call non-deterministic Math.random() inside renderAt(t).
- Don't: Do NOT add permanent sidebars, top navbars, marketing copy paragraphs, or visible page footers outside the full-viewport frosted glass motion stage.
- Don't: Do NOT omit the data-vf-stage-chrome attribute on the bottom-right control pill and collapsible drawer container, and keep [CREDIT] ('Template by VibeFather') strictly inside the expanded drawer footer.
- Don't: Do NOT emit source maps (build.sourcemap: false), break relative paths (base: './'), make external network requests, or embed CDN URLs (no fonts.googleapis, unpkg.com, jsdelivr.net, or cdnjs) even inside copyable Web/HyperFrames/Remotion code strings.

## Motion
- Deterministic 60fps renderAt(ctx, width, height, tSeconds, config) seamless 7.2-second loop mirrored on window.__VF_RENDER_AT__(t). Default live playback opens immediately at hero peak frame t = 5.30s (displaying all 4 crisp incoming/outgoing bubbles, all 3 popping vector reaction badges, glowing double read-receipt ticks, AND the playful live bouncing 3-dot typing indicator pill right below Message 4 — zero blank frames!). When prefers-reduced-motion is active, hold crisply at t = 5.30s.
- Phase 1 (t = 0.00s to 2.10s — Hook Anchor & First Outgoing Morph): Message 1 (`[HOOK_LINE]`) is already crisply visible from t = 0.00s while [SPEAKER_B]'s bouncing 3-dot typing pill pulses (`0.30s -> 1.05s`) then spring-morphs elastically (`1.05s -> 1.45s`, gentle 4% overshoot settle) into Outgoing Message 2 ('Shipped an hour ago. Trial signups are up 34%.'), illuminating double read-receipt ticks (`1.55s`) and popping the vector Flame reaction badge (`4`) onto the bubble corner (`1.80s`).
- Phase 2 (t = 2.10s to 3.70s — Incoming Reply Morph & Bolt Reaction): [SPEAKER_A]'s bouncing 3-dot typing pill appears (`2.10s -> 2.75s`) with staggered sinusoidal dot bounce, spring-morphs cleanly (`2.75s -> 3.15s`) into Incoming Message 3 ('34% just from cutting those three onboarding steps?'), followed by the vector Lightning Bolt reaction badge (`2`) popping smoothly into place (`3.40s`).
- Phase 3 (t = 3.70s to 6.45s — Punchline Morph, Sparkle Pop & Live Typing Teaser): [SPEAKER_B]'s typing pill (`3.70s -> 4.25s`) spring-morphs into Outgoing Message 4 ('Zero friction. Checkout takes 14 seconds now.') with double read-receipt ticks (`4.65s`) and vector Sparkle reaction badge (`6`) popping (`4.80s`); from `4.90s -> 6.45s`, a playful frosted-glass 3-dot typing indicator pill from [SPEAKER_A] bounces smoothly below Message 4 while all 4 completed bubbles hold rock-steady and crystal clear.
- Phase 4 (t = 6.45s to 7.20s — Smooth Glass Reset): Messages 2-4 and the typing teaser glide softly upward with graceful fade-out while Message 1 settles smoothly back into its opening anchor position, wrapping seamlessly to t = 7.20s === 0.00s without any dark flash or empty canvas.

## Imagery
100% procedural high-DPI HTML5 Canvas 2D frosted glass conversation graphics: soft twin-orb aurora studio backdrop, elevated translucent glass thread container with crisp top specular rim, rounded incoming/outgoing glass bubbles with subtle depth shadow, geometric speaker monogram avatars, smooth sinusoidal 3-dot bouncing typing indicators, custom crisp vector Flame/Bolt/Sparkle reaction pop badges, and animated double read-receipt checkmarks. Zero external images, zero real messenger logos.

## Tone
Crisp playful glassmorphism: luminous soft pearl studio light, vibrant electric cobalt and tangerine coral accents, tactile elastic spring physics, ultra-legible modern sans typography, and disciplined minimalist balance.

---
— Prompt by VibeFather · https://vibefather.ai/t/viral-chat-bubble-typing-story-fx · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
