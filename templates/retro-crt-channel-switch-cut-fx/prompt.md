# Retro CRT Channel Switch Cut FX

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A pure studio-stage 60fps deterministic (`renderAt(t)`) analog CRT television channel-switch static burst, phosphor horizontal beam collapse, and glowing green OSD (`[CHANNEL_LABEL]`, default `CH 03`) title cut transition studio for [BRAND]. Real procedural CRT scanlines, curved glass tube vignette, RGB phosphor chromatic shift, white-noise burst Web Audio foley, and an instant snap-back reveal into customizable broadcast typography (`[HEADLINE]`) are already richly composed by t = 0.4s–0.9s, paired with an interactive Cut Now trigger, editable controls, 60fps WebM & 2x PNG local export, Web / HyperFrames / Remotion code tabs, and crisp 1440px desktop & 390px mobile layout.

- Audience: Motion designers, title-sequence creators, indie filmmakers, broadcast graphics artists, and creative engineers producing authentic analog CRT channel-switch cuts and retro television overlays.
- Goal: Render a high-craft, zero-asset 60fps deterministic CRT channel-switch transition canvas occupying 85%+ of the viewport where the curved CRT frame, glowing green OSD 'CH 03', kinetic broadcast headline, and dynamic scanlines are already vividly visible by t = 0.4s–0.9s, while delivering full beam-collapse static cuts, Web Audio noise bursts, 60fps WebM & 2x PNG export, and Web / HyperFrames / Remotion code export cleanly across 1440x900 desktop and 390x844 mobile.
- Tone: Dark industrial broadcast hardware precision, crisp monochrome tube contrast, electric emerald phosphor OSD clarity, tactile analog signal energy, and restrained studio minimalism.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/space-grotesk (OFL), @fontsource/inter (OFL), @fontsource/jetbrains-mono (OFL)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure base: './' and build.sourcemap: false in vite.config.ts so relative static asset paths resolve cleanly and zero source maps ship.
  - Import @fontsource/space-grotesk (weights 600, 700), @fontsource/inter (weights 400, 500, 600), and @fontsource/jetbrains-mono (weights 400, 500, 700) locally in src/main.tsx and await document.fonts.ready before painting the initial canvas frame.
  - Centralize default brand ([BRAND]), channel OSD label ([CHANNEL_LABEL]), broadcast headline ([HEADLINE]), technical subline ([SUBLINE]), outgoing Scene A label ([SCENE_A_LABEL]), default phosphor preset ([PHOSPHOR_PRESET]), four curated phosphor presets (Broadcast Mono, P31 Green, Amber Tube, Steel Ice), and aspect ratio presets in src/content.ts.
  - Build a deterministic seeded PRNG, procedural scanline/aperture-grille offscreen pattern cache, and fast deterministic analog snow/static tile generator in src/engine/crtNoise.ts so every static grain, horizontal tear line, and phosphor flicker is 100% reproducible for any timestamp t with zero Math.random() calls inside renderAt(t).
  - Build the deterministic 60fps HTML5 Canvas 2D CRT transition renderer in src/engine/renderCrtCutFx.ts exposing renderAt(ctx, width, height, tSeconds, config), modeling curved CRT glass bezel & corner geometry, phosphor horizontal collapse flash, brief high-energy monochrome snow static burst, RGB chromatic aberration snap-back reveal, crisp emerald OSD '[CHANNEL_LABEL]' with signal lock telemetry, animated raster scanlines, moving slow hum bar, and live deterministic signal waveform strip.
  - Synthesize analog broadcast foley in src/engine/sound.ts via Web Audio API — band-passed white-noise static burst, 15.7kHz-inspired soft flyback high-voltage snap sweep, and mechanical rotary tuner click — muted by default and unlocked strictly after user interaction.
  - Build live parameter-synced code snippet generators for Web (Canvas/JS), HyperFrames, and Remotion (TSX) in src/engine/codeExport.ts.

## Variables
- [BRAND] — Fictional broadcast studio call sign (default: "CATHODE SIGNAL LAB"). Concise fictional broadcast house or creative lab eyebrow displayed inside the lower-left CRT telemetry strip.
- [CHANNEL_LABEL] — Green CRT OSD channel badge (default: "CH 03"). Classic short channel identifier rendered in glowing phosphor green in the upper-right CRT screen corner.
- [HEADLINE] — Primary kinetic broadcast title (default: "NIGHT SHIFT"). Bold 2–3 word monochrome display headline revealed with RGB chromatic snap-back inside the CRT frame.
- [SUBLINE] — Broadcast telemetry subline (default: "ANALOG TRANSMISSION · VHF-HI"). Spaced uppercase monospace subline beneath [HEADLINE] with zero calendar dates or years.
- [SCENE_A_LABEL] — Outgoing channel caption before cut (default: "CH 02 · STANDBY"). Short outgoing channel badge shown briefly right before the horizontal beam collapse and static cut.
- [PHOSPHOR_PRESET] — Default phosphor tint preset key (default: "mono"). One of four curated tube tint presets: mono, phosphor-green, amber, or steel-ice.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/retro-crt-channel-switch-cut-fx in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/retro-crt-channel-switch-cut-fx?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/retro-crt-channel-switch-cut-fx · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
