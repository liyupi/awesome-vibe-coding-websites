---
name: "Interactive API Key Vault Row"
rounded: "full"
colors:
  deep_terminal_charcoal: "#080B10"
  obsidian_vault_surface: "#0E131B"
  recessed_cipher_well: "#090D14"
  machined_graphite_border: "#1E2836"
  crisp_terminal_ink: "#F1F5F9"
  muted_telemetry_slate: "#8B98AD"
  emerald_confirm_glow: "#10B981"
  amber_rotation_guard: "#F59E0B"
typography:
  credential_title_scope_labels_confirmation_copy_controls_ui: { family: "Inter", weights: [400, 500, 600] }
  masked_revealed_api_token_key_revision_counter_telemetry_stats_tsx_code: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Full-bleed 100dvh centered flexbox studio stage displaying ONE developer API credential vault card centered over generous #080B10 charcoal whitespace. Desktop card width clamp(500px, 44vw, 620px) with 22px–24px padding, 16px vertical section rhythm between header metadata, recessed monospace key bar, interactive scope chip strip, and 2-step rotation footer, and >=40px comfortable hit targets on every action button. Mobile 390x844 spans calc(100vw - 24px) with cleanly wrapping action buttons, full monospace key legibility without clipping, and 0px horizontal overflow. Outer bottom-right corner chrome pins strictly at 16px inset (bottom-4 right-4)."
radius: "20px obsidian card shell with 1px machined border and subtle top inner rim highlight; 12px recessed monospace key well and inline rotation confirmation tray; 9999px status LED badge, emerald Copy confirm pill, permission scope chips, and bottom-right corner chrome capsule."
---

# Interactive API Key Vault Row — Design System

## Overview
A Pure Studio Stage standalone UI component for [BRAND] centered on a uniform deep terminal charcoal solid canvas (#080B10) with zero permanent headers, navbars, marketing hero copy, sidebars, or footers. Presents ONE precision developer API secret credential card featuring a monospace masked key ([KEY_PREFIX]••••••••••••8f2a), smooth cipher glyph-scramble Reveal/Hide toggle, 1-click Copy button morphing into an animated emerald confirmation pill, interactive permission scope chips ('Read', 'Deploy', 'Webhooks'), and a crisp 2-step 'Rotate Key' inline confirmation flow that generates a fresh cryptographically random token with subtle gesture-gated Web Audio terminal beeps. Audio mute, Controls popover (Environment preset, Reveal duration, Reset token), and a copyable shadcn/Tailwind + React TypeScript Code drawer sit neatly inside ONE collapsed bottom-right floating corner capsule carrying data-vf-stage-chrome on its outer fixed wrapper.

- Audience: Developer tools teams, cloud infrastructure startups, and frontend engineers building high-trust API credential rows and secret management panels in React and Tailwind CSS.
- Tone: Precision terminal craft, disciplined dark security minimalism, tactile monospace clarity, and zero visual clutter.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Deep Terminal Charcoal** `#080B10` — Uniform 100dvh pure solid studio stage canvas
- **Obsidian Vault Surface** `#0E131B` — Centered developer credential card shell and corner chrome capsule
- **Recessed Cipher Well** `#090D14` — Inset monospace API key readout well and scope counter badge
- **Machined Graphite Border** `#1E2836` — 1px outer card border, inset field rule, and divider hairlines
- **Crisp Terminal Ink** `#F1F5F9` — Credential title, revealed secret glyphs, and primary control text (>15:1 contrast)
- **Muted Telemetry Slate** `#8B98AD` — Eyebrow label, key prefix accent, relative usage telemetry, and inactive chips (>5.8:1 contrast)
- **Emerald Confirm Glow** `#10B981` — Live status LED, animated Copy confirmation pill, active scope indicators, and rotated feedback
- **Amber Rotation Guard** `#F59E0B` — 2-step Rotate Key confirmation border, warning icon, and confirm trigger highlight

## Typography
- **Credential title, scope labels, confirmation copy & Controls UI** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **Masked/revealed API token, key revision counter, telemetry stats & TSX code** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Full-bleed 100dvh centered flexbox studio stage displaying ONE developer API credential vault card centered over generous #080B10 charcoal whitespace. Desktop card width clamp(500px, 44vw, 620px) with 22px–24px padding, 16px vertical section rhythm between header metadata, recessed monospace key bar, interactive scope chip strip, and 2-step rotation footer, and >=40px comfortable hit targets on every action button. Mobile 390x844 spans calc(100vw - 24px) with cleanly wrapping action buttons, full monospace key legibility without clipping, and 0px horizontal overflow. Outer bottom-right corner chrome pins strictly at 16px inset (bottom-4 right-4).
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% pure code terminal vault UI with crisp Lucide vector icons, precision CSS borders, subtle inset specular highlights, and zero external images or CDN assets.

## Shapes
- Border radius: 20px obsidian card shell with 1px machined border and subtle top inner rim highlight; 12px recessed monospace key well and inline rotation confirmation tray; 9999px status LED badge, emerald Copy confirm pill, permission scope chips, and bottom-right corner chrome capsule. (token: `full`)

## Components
- Deep Terminal Charcoal Studio Stage (min-h-[100dvh] w-full bg-[#080B10] flex items-center justify-center p-3 sm:p-8 overflow-x-hidden relative.)
- Credential Header & Live Status Telemetry Bar (flex items-start sm:items-center justify-between gap-3 flex-wrap.)
- Monospace Secret Well with Glyph-Scramble Reveal & Emerald Copy Pill (mt-4 rounded-[12px] bg-[#090D14] border border-[#1E2836] px-3.5 py-3 flex items-center justify-between gap-2.5 flex-wrap sm:flex-nowrap.)
- Interactive Permission Scope Chips & 2-Step Rotate Key Footer (mt-4 flex flex-col gap-4; footer pt-4 border-t border-[#1E2836] flex items-center justify-between gap-3 flex-wrap.)
- Corner Stage Chrome Pill, Controls & Copyable TSX Drawer (data-vf-stage-chrome) (Outer wrapper carries data-vf-stage-chrome with fixed bottom-4 right-4 z-30; Controls popover fixed bottom-[62px] right-4 w-[296px] max-w-[calc(100vw-24px)]; Code drawer fixed inset-y-0 right-0 w-full max-w-[540px] z-50.)

## Do's and Don'ts
- Don't: Do NOT omit the exact HTML attribute data-vf-stage-chrome on the outer fixed bottom-right floating corner chrome wrapper (pinned at fixed bottom-4 right-4).
- Don't: Do NOT render any permanent top navbar, dashboard sidebar, marketing hero copy, or page footer outside the centered API key vault card.
- Don't: Do NOT paint viewport-wide radial gradients, scanline textures, dot grids, or glowing vignettes touching the perimeter of the #080B10 charcoal stage; keep the outer viewport strictly uniform solid #080B10.
- Don't: Do NOT render any 'VibeFather' or 'Template by VibeFather' credit text, badge, or link anywhere in the live UI — omit [CREDIT] rendering on this pure-stage standalone component.
- Don't: Do NOT display any calendar years (e.g. 2024, 2025, 2026) or absolute calendar dates in key creation, expiry, or rotation telemetry.
- Don't: Do NOT use browser native window.confirm or window.alert for the Rotate Key flow; keep the 2-step confirmation cleanly inline inside the card.
- Don't: Do NOT make external network requests, load CDN fonts, or import external audio files; synthesize terminal beeps via gesture-gated Web Audio API and bundle fonts locally with Vite base: './' and build.sourcemap: false.
- Don't: Do NOT allow horizontal overflow or truncated unreadable keys at 390x844 mobile or 1440x900 desktop.
- Don't: Do NOT import demo chrome inside ApiKeyVaultRow.tsx or the exported Copy TSX snippet.

## Motion
- Glyph-scramble reveal & rotation: 360ms–420ms progressive left-to-right monospace cipher cascade locking smoothly onto revealed or newly rotated characters with zero horizontal jitter.
- Copy confirmation morph: 200ms spring transition turning the Copy trigger into an emerald #10B981 confirmation pill with Check icon entrance and soft pulse ring.
- Scope chip toggle: 140ms tactile press detent (scale 0.97) paired with smooth emerald LED glow activation and scope count update.
- 2-step Rotate confirmation expansion: 220ms cubic-bezier(0.22, 1, 0.36, 1) inline amber confirm bar transition replacing the resting rotate trigger cleanly inside the card footprint.
- Reduced-motion compliance: under prefers-reduced-motion: reduce, glyph scramble and spring morphs resolve immediately without continuous pulses.

## Imagery
100% pure code terminal vault UI with crisp Lucide vector icons, precision CSS borders, subtle inset specular highlights, and zero external images or CDN assets.

## Tone
Precision terminal craft, disciplined dark security minimalism, tactile monospace clarity, and zero visual clutter.

---
— Prompt by VibeFather · https://vibefather.ai/t/interactive-api-key-vault-row · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
