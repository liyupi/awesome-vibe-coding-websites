# Neon Cyber Glitch Logo Sting FX

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A pure studio-stage 60fps high-voltage kinetic logo sting motion generator where concentric segmented laser rings converge into a crisp RGB chromatic slice shockwave that reveals an editable geometric monogram emblem, bold channel title, and tracked tagline with synthesized Web Audio sub-bass impact, Transparent/Solid backdrop switching, watermark-free 60fps WebM and 2x PNG local export, and live Web / HyperFrames / Remotion code snippets.

- Audience: Esports broadcasters, gaming video creators, creative technologists, electronic audio labels, and dark-mode product launch editors needing crisp repeatable channel intro stings.
- Goal: Deliver a razor-sharp, full-viewport 60fps deterministic logo sting canvas occupying 85%+ of the viewport with live text and dual-neon color customization, scrubbing, transparent alpha video/PNG export, and zero external dependencies.
- Tone: High-voltage tactical esports precision: pitch-black obsidian void, electric volt and laser cyan geometry, razor-clean chromatic splits, and punchy mechanical velocity.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/chakra-petch (OFL), @fontsource/space-grotesk (OFL), @fontsource/jetbrains-mono (OFL)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure base: './' and build.sourcemap: false in vite.config.ts so relative static paths work cleanly and no source maps ship.
  - Import @fontsource/chakra-petch (weights 600, 700), @fontsource/space-grotesk (weights 500, 700), and @fontsource/jetbrains-mono (weights 500, 600) in src/main.tsx and await document.fonts.ready before initial canvas rendering.
  - Centralize default monogram, channel title, tagline, dual neon palette presets, aspect ratios, and backdrop modes in a single src/content.ts file.
  - Build a deterministic pure Canvas 2D renderer in src/engine/renderStingFx.ts exporting renderAt(ctx, width, height, tSeconds, config) so live 60fps animation, timeline scrubbing, transparent 2x PNG capture, and 60fps WebM MediaRecorder recording share identical frame-accurate output.
  - Synthesize Web Audio API charge sweep, deep sub-bass drop impact, and crisp glitch slice transients in src/engine/sound.ts, strictly initialized and unmuted only after explicit user interaction.
  - Build live parameter-synced code generators for Web (Canvas/JS), HyperFrames, and Remotion (TSX) in src/engine/codeExport.ts.

## Variables
- [BRAND] — Channel or brand title (default: "STRYKON"). Short bold uppercase channel, team, or studio title revealed after the shockwave impact.
- [MONOGRAM] — Emblem monogram (default: "SK"). 1 to 3 uppercase characters centered inside the geometric chamfered neon emblem.
- [TAGLINE] — Tracked subtitle (default: "TACTICAL ARENA BROADCAST"). Concise wide-tracked descriptor shown beneath the main title and glowing voltage divider.
- [PRIMARY_COLOR] — Primary neon accent hex (default: "#CCFF00"). High-voltage lead neon color for primary laser arcs, emblem core rim, and chromatic lead edge.
- [SECONDARY_COLOR] — Secondary neon accent hex (default: "#00F0FF"). Complementary laser color for counter-rotating rings, cyan RGB split channel, and corner reticles.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/neon-cyber-glitch-logo-sting-fx in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/neon-cyber-glitch-logo-sting-fx?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/neon-cyber-glitch-logo-sting-fx · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
