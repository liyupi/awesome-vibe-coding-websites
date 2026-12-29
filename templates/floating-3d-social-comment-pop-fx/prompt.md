# Floating 3D Social Comment Pop FX

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A pure-stage 60fps 3D perspective floating frosted acrylic comment and reply thread motion FX studio with spring overshoot physics, animated keyword highlighter sweep, live reaction counter ticks, 16:9 and 9:16 framing, Light/Dark/Transparent stages, synthesized Web Audio bubble foley, real local 60fps WebM and 2x PNG export, and copyable Web, HyperFrames, and Remotion code snippets.

- Audience: Short-form video editors, podcast producers, founder storytellers, and SaaS marketing teams who need crisp, platform-neutral animated comment overlays ready to drop over footage without external desktop plugins.
- Goal: Deliver an ultra-clean, high-legibility 3D floating glass comment stack occupying 90%+ of the viewport with live text/highlight/count editing, Light/Dark/Alpha backdrop modes, 16:9 and 9:16 aspect presets, transparent exports, and instant multi-framework code handoff.
- Tone: Luminous frosted-daylight editorial glass meets playful tactile studio motion — airy, crisp, optically layered, zero platform clutter.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build.sourcemap: false in vite.config.ts so the compiled static output loads reliably from relative paths with no source maps.
  - Import @fontsource/plus-jakarta-sans (500, 600, 700), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (500, 700) in src/main.tsx and await document.fonts.ready before initial canvas text wrapping so exported frames preserve exact typography and highlight alignment.
  - Keep all default comment copy, reply threads, and tonal theme presets centralized in src/content.ts so changing [BRAND], [AUTHOR_NAME], [AUTHOR_HANDLE], [COMMENT_TEXT], [HIGHLIGHT_PHRASE], and [REACTION_COUNT] updates the live 60fps animation and all three code tabs simultaneously.
  - Implement the entire 60fps 3D frosted comment stack as a pure deterministic function renderAt(t, config, ctx, width, height) in src/engine/renderComments.ts over a 6.0-second (360-frame) cycle, supporting both 1920x1080 (16:9) and 1080x1920 (9:16) logical dimensions, subtle 3D affine tilt parallax, intelligent word-wrapping with exact multi-line highlighter bounding rects for [HIGHLIGHT_PHRASE], and Light/Dark/Transparent backdrops.
  - Implement zero-dependency Web Audio synthesis in src/audio/synthEngine.ts (warm pitch-bent sine bubble pops on card arrival, soft filtered noise highlighter swish, and delicate crystalline chime ticks on reaction bursts) gated strictly behind user interaction.
  - Implement genuine local browser export in src/export/exporter.ts: 2x PNG (3840x2160 in 16:9 or 2160x3840 in 9:16) via offscreen canvas toBlob('image/png') preserving true alpha transparency when Backdrop = Alpha, and 60fps WebM via MediaRecorder on captureStream(60) stepping renderAt(t) across all 360 frames with real-time progress UI.

## Variables
- [BRAND] — Subtle studio or thread preset label (default: "AURA THREADS"). Fictional studio or community preset tag (never a real social network name).
- [AUTHOR_NAME] — Hero comment author display name (default: "Mira Vance"). Fictional commenter name displayed on the primary foreground glass card.
- [AUTHOR_HANDLE] — Hero comment author handle (default: "@mira_builds"). Fictional @handle shown beside the author name in monospace.
- [COMMENT_TEXT] — Primary comment body copy (default: "Switching to deterministic 60fps canvas rendering cut our entire clip production time in half — every frame exports razor-sharp."). 2–3 crisp lines of testimonial or discussion copy wrapped automatically inside the hero card.
- [HIGHLIGHT_PHRASE] — Animated marker highlight substring (default: "cut our entire clip production time in half"). Exact phrase inside COMMENT_TEXT illuminated dynamically by the sweeping highlighter brush.
- [REACTION_COUNT] — Target heart reaction count (default: "1842"). Numeric target that ticks upward dynamically during the reaction burst phase.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/floating-3d-social-comment-pop-fx in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/floating-3d-social-comment-pop-fx?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/floating-3d-social-comment-pop-fx · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
