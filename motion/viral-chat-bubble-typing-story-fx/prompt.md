# Viral Chat Bubble Typing Story FX

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A zero-chrome studio-stage 60fps deterministic chat bubble typing story motion effect for [BRAND] between [SPEAKER_A] and [SPEAKER_B] (opening hook '[HOOK_LINE]', primary outgoing glass bubble accent [ACCENT_COLOR]) exposing renderAt(ctx, width, height, tSeconds, config) and window.__VF_RENDER_AT__(t). Crisp minimalist multi-speaker messaging conversation where realistic bouncing 3-dot typing indicators smoothly spring-morph into frosted porcelain incoming bubbles and luminous glass outgoing bubbles, accompanied by popping custom vector reaction badges, animated double read-receipt ticks, and optional muted-by-default Web Audio tactile bubble pops. Opens directly on hero peak frame (t = 5.30s) displaying all four messages, vector reaction pills, read-receipt ticks, and a live bouncing 3-dot typing indicator cleanly with zero blank intro frames. Supports 16:9 widescreen and 9:16 vertical social formats, Light Glass / Dark Glass / Transparent Alpha backdrops, live script editing, watermark-free local 60fps MediaRecorder WebM & 2x PNG export, and Web / HyperFrames / Remotion code tabs inside a discreet bottom-right data-vf-stage-chrome pill and drawer.

- Audience: Product marketers, indie founders, SaaS growth teams, social video editors, and motion designers creating crisp animated chat-story reels and transparent video overlays.
- Goal: Deliver a polished, zero-chrome 60fps deterministic Canvas 2D animated chat story studio that opens on a high-recognition complete hero frame (showing incoming/outgoing glass bubbles, reaction pops, read ticks, and a bouncing 3-dot typing pill simultaneously), renders razor-sharp on 1440x900 desktop and 390x844 mobile across 16:9 and 9:16 with zero pill overlap, exports crisp 60fps WebM and 2x PNG locally (preserving transparency in Alpha mode), and makes zero external network requests.
- Tone: Crisp playful glassmorphism: luminous soft pearl studio light, vibrant electric cobalt and tangerine coral accents, tactile elastic spring physics, ultra-legible modern sans typography, and disciplined minimalist balance.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource-variable/plus-jakarta-sans (OFL-1.1), @fontsource-variable/inter (OFL-1.1), @fontsource-variable/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build: { sourcemap: false, target: 'es2020' }.
  - Import @fontsource-variable/plus-jakarta-sans, @fontsource-variable/inter, and @fontsource-variable/jetbrains-mono in src/main.tsx and await document.fonts.ready before initial high-DPI canvas painting.
  - Centralize all editable defaults ([BRAND], [SPEAKER_A], [SPEAKER_B], [HOOK_LINE], [ACCENT_COLOR]), the editable 4-message product launch conversation script (Message 1 incoming [SPEAKER_A]: [HOOK_LINE]; Message 2 outgoing [SPEAKER_B]: 'Shipped an hour ago. Trial signups are up 34%.' with Flame reaction count 4; Message 3 incoming [SPEAKER_A]: '34% just from cutting those three onboarding steps?' with Bolt reaction count 2; Message 4 outgoing [SPEAKER_B]: 'Zero friction. Checkout takes 14 seconds now.' with Sparkle reaction count 6), 4 vibrant glass palette presets (Cobalt & Coral #2563EB / #F97316, Emerald & Amber #10B981 / #F59E0B, Violet & Rose #7C3AED / #EC4899, Graphite & Cyan #0F172A / #06B6D4), 3 stage themes ('light', 'dark', 'transparent'), and aspect ratios ('16:9', '9:16') in src/content.ts.
  - Build the pure deterministic HTML5 Canvas 2D chat bubble typing story engine in src/engine/renderChatStoryFx.ts exporting renderAt(ctx, width, height, tSeconds, config) with ZERO Math.random() calls, ZERO external images, and custom Canvas 2D vector icons for reaction badges (Flame, Lightning Bolt, Sparkle Starburst — avoiding inconsistent system emoji glyphs) and double read-receipt checkmarks, registering window.__VF_RENDER_AT__ = (t: number) => void on mount.
  - Animate genuine spring-physics morphing from bouncing 3-dot typing pills into full-size rounded glass message bubbles (smooth elastic width/height expansion with gentle 4% overshoot settle, synchronized cross-fade from bouncing dots to wrapped message typography, crisp top-edge glass specular highlight, pop-in vector reaction pills anchored cleanly on bubble corners, and animated double read-receipt ticks on outgoing bubbles).
  - Compute clean responsive stage framing inside renderAt() for both 16:9 widescreen and 9:16 vertical reel layouts using ctx.measureText word wrapping so every message bubble, speaker monogram badge, reaction chip, read-receipt tick, and bouncing 3-dot typing pill reads crisply (>= 13.5 CSS px message copy at 390px mobile) with generous studio margin keeping the canvas strictly clear of the bottom-right floating control pill on both 1440x900 desktop and 390x844 mobile.
  - Synthesize soft tactile Web Audio bubble pop SFX (gentle upward pitch-swept sine/triangle droplet pop on message bubble arrival and subtle sparkling chime pop on reaction badge appearance) purely in src/engine/sound.ts, strictly muted by default and unlocked only after an explicit user click.
  - Build live parameter-synced code generators for Web (standalone Canvas/HTML using local/system fonts, zero CDN URLs), HyperFrames (deterministic 7.2s loop), and Remotion (60fps TSX composition) in src/engine/codeExport.ts.

## Variables
- [BRAND] — Fictional team or channel title (default: "NORTHSTAR TEAM"). Invented studio or workspace thread title shown in the minimal glass thread header.
- [SPEAKER_A] — Incoming speaker first name (default: "Maya"). Fictional team member sending incoming porcelain-glass bubbles and triggering the live typing indicator.
- [SPEAKER_B] — Outgoing speaker first name (default: "Devon"). Fictional team member sending outgoing accent-glass bubbles with double read-receipt checkmarks.
- [HOOK_LINE] — Opening conversation hook message (default: "Wait — did the new checkout flow already go live?"). First incoming message that anchors the start of the story script immediately at t = 0.00s.
- [ACCENT_COLOR] — Outgoing glass bubble accent hex (default: "#2563EB"). Vibrant primary color driving outgoing glass bubbles, read-receipt glow, and active indicator accents.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/viral-chat-bubble-typing-story-fx in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/motion/viral-chat-bubble-typing-story-fx?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/viral-chat-bubble-typing-story-fx · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
