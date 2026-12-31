# Podcast Split Guest Waveform Reel FX

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A pure studio-stage 60fps deterministic dual-speaker podcast clip video studio for [BRAND] featuring host [HOST_NAME] ('[HOST_QUOTE]') and guest [GUEST_NAME] ('[GUEST_QUOTE]') with primary accent [ACCENT_HEX], exposing renderAt(ctx, width, height, tSeconds, config) and window.__VF_RENDER_AT__(t). Both split host & guest cards are clearly visible, crisp, and luminous from t=0.4s with alternating active-speaker glowing borders, synchronized 28-band dual frequency waveforms with peak-hold bars, and kinetic word-highlighted editorial captions. Includes 16:9 / 9:16 switcher, Obsidian Dark / Transparent Alpha / Editorial Slate backdrop toggle, editable show/speaker names and quotes, watermark-free 60fps WebM & 2x PNG local export, and Web / HyperFrames / Remotion code tabs inside a single bottom-right data-vf-stage-chrome pill.

- Audience: Podcast producers, tech interview hosts, video editors, and indie creators turning two-person conversations into polished horizontal and vertical social clips.
- Goal: Deliver a deterministic 60fps high-DPI HTML5 Canvas 2D dual-speaker podcast reel studio that is immediately sharp, balanced, and active at t=0.4s-0.85s (zero blank frames or dark loop seams), adapts cleanly to 16:9 and 9:16 on both 1440px desktop and 390px mobile with zero cropped badges or overlapping pills, exports genuine alpha WebM and 2x PNG locally, and makes zero external requests.
- Tone: Tactical broadcast editorial: obsidian studio acoustic depth, sharp tactical corner reticles, warm amber and cool cyan channel separation, and crisp kinetic magazine caption typography.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource-variable/space-grotesk (OFL-1.1), @fontsource-variable/inter (OFL-1.1), @fontsource-variable/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build: { sourcemap: false, target: 'es2020' }.
  - Import @fontsource-variable/space-grotesk, @fontsource-variable/inter, and @fontsource-variable/jetbrains-mono in src/main.tsx and await document.fonts.ready before initial canvas rendering.
  - Centralize default variables ([BRAND], [HOST_NAME], [GUEST_NAME], [HOST_QUOTE], [GUEST_QUOTE], [ACCENT_HEX]), speaker roles ('HOST · CH 01' and 'GUEST · CH 02'), episode badge ('EP. 42'), 4 dual-channel broadcast palette presets (Amber/Cyan #F59E0B/#22D3EE, Emerald/Violet #34D399/#A78BFA, Coral/Sky #FB7185/#38BDF8, Gold/Crimson #FBBF24/#F43F5E), aspect ratios ('16:9', '9:16'), and backdrop modes ('obsidian', 'transparent', 'slate') in src/content.ts.
  - Build the deterministic high-DPI HTML5 Canvas 2D broadcast reel engine in src/engine/renderPodcastReelFx.ts exporting renderAt(ctx, width, height, tSeconds, config) with ZERO Math.random() calls and ZERO WebGL dependency, and register window.__VF_RENDER_AT__ = (t: number) => void on mount.
  - Render refined procedural editorial broadcast avatars inside each split booth card (layered architectural studio backdrop with subtle acoustic foam ribbing, backlit key-rim halo ring that brightens when speaking, stylized clean geometric-editorial portrait bust + broadcast studio headphones + suspended boom condenser microphone silhouette, and crisp lower-left speaker nameplate) so cards look unmistakably studio-produced with zero external photos and zero crude initials-only circles.
  - Drive both 28-band frequency waveforms from deterministic multi-harmonic trigonometric envelopes synced to spoken word syllable boundaries (active channel reaches vibrant 25%-95% bar height with smooth falling peak-hold caps and mirror reflection glow; idle channel rests at calm 8%-18% studio noise floor) while highlighting individual words in the kinetic caption ribbon cleanly without line jitter.
  - Synthesize an ultra-subtle broadcast room-tone click/chime on speaker handover in src/engine/sound.ts via Web Audio API unlocked strictly after user gesture and muted by default.
  - Build live parameter-synced code generators for Web (HTML5 Canvas), HyperFrames (deterministic 8.0s timeline), and Remotion (60fps TSX composition) in src/engine/codeExport.ts.

## Variables
- [BRAND] — Fictional podcast show name (default: "Signal Desk FM"). Invented broadcast or podcast show title displayed in the top editorial telemetry strip.
- [HOST_NAME] — Host speaker full name (default: "Elena Vance"). Fictional host name rendered on Channel 01 split card and active speaker badge.
- [GUEST_NAME] — Guest speaker full name (default: "Marcus Okafor"). Fictional guest name rendered on Channel 02 split card and active speaker badge.
- [HOST_QUOTE] — Host kinetic caption line (default: "Great tools stay calm when the workflow accelerates."). Concise 6-12 word spoken sentence highlighted word-by-word during the host's active turn.
- [GUEST_QUOTE] — Guest kinetic caption line (default: "Every millisecond of deterministic motion builds instant trust."). Concise 6-12 word reply highlighted word-by-word after the active spotlight hands off to the guest.
- [ACCENT_HEX] — Primary host channel accent hex (default: "#F59E0B"). Primary luminous border, waveform, and caption pill highlight hue for Channel 01.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/podcast-split-guest-waveform-reel-fx in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/motion/podcast-split-guest-waveform-reel-fx?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/podcast-split-guest-waveform-reel-fx · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
