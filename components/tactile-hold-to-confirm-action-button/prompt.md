# Tactile Hold-to-Confirm Action Button

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A Pure Studio Stage standalone UI component for [BRAND] centered on a uniform pure matte charcoal solid canvas (#0D0F13) with zero permanent headers, navbars, marketing copy, sidebars, or footers. Features a compact machined tactile action confirmation cluster containing: (1) a 3-way segmented action preset switcher ('Purge Cache', 'Transfer Vault', 'Publish Release') displaying realistic target telemetry ([PURGE_TARGET], [VAULT_TARGET], [RELEASE_TARGET]); (2) a precision machined hold-to-confirm pill button supporting both pointer/touch press-and-hold and Spacebar hold ([HOLD_SECONDS]s default duration) with synchronized SVG radial progress ring + directional interior sweep progress fill, a subtle micro-vibration tension curve ramping between 65% and 100%, a crisp lock-in confirmation state morph ('Confirmed · Snapshot Purged' for Purge Cache, 'Confirmed · Vault Transferred' for Transfer Vault, 'Confirmed · Release Published' for Publish Release) with an instant 'Undo' reset button, and damped smooth spring-back on early release; and (3) user-gesture Web Audio synthesis producing a subtle rising harmonic hum during hold and a crisp tactile lock click on completion. Mute toggle, Controls popover, and copyable shadcn/Tailwind React TypeScript Code drawer live inside a bottom-right floating corner pill tagged with data-vf-stage-chrome.

- Audience: Design engineers, frontend developers, and product designers building high-stakes confirmation flows in developer tools, cloud consoles, and fintech apps.
- Goal: Showcase one museum-grade tactile hold-to-confirm component cluster at realistic reusable UI proportions on a uniform matte charcoal studio canvas, inviting immediate press-and-hold interaction, preset switching, and clean TSX code copying.
- Tone: Precision machined dark industrial craft — tactile, restrained, high-contrast, and mechanically satisfying.

## Stack
- Framework: Vite 6 + React 19 + TypeScript
- Styling: Tailwind CSS 4
- Libraries: react (MIT), react-dom (MIT), lucide-react (ISC), tailwindcss (MIT), @tailwindcss/vite (MIT), @fontsource/inter (OFL-1.1), @fontsource/space-grotesk (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './', plugins: [react(), tailwindcss()], and build: { sourcemap: false, minify: 'esbuild' }.
  - Import self-hosted @fontsource/space-grotesk (500, 600, 700), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx with zero external CDN links.
  - Structure code cleanly across modular files: src/content.ts, src/types/action.ts, src/lib/tactileAudio.ts, src/lib/codeExport.ts, src/hooks/useReducedMotion.ts, src/components/HoldConfirmCluster.tsx, src/components/HoldPillButton.tsx, src/components/StageCornerChrome.tsx, src/components/ControlsPopover.tsx, src/components/CodeDrawer.tsx, src/App.tsx, src/main.tsx, and src/index.css.
  - Pin the outer bottom-right floating corner chrome container (holding Sound mute toggle, Controls button/popover, and Code drawer trigger/slide-over) at fixed bottom-4 right-4 (16px inset) and ALWAYS add the exact HTML attribute data-vf-stage-chrome on that outer fixed wrapper so automated card thumbnails and hover videos cleanly hide corner chrome while keeping it 100% interactive in the live demo.
  - Drive hold progress strictly with a requestAnimationFrame performance.now() loop (never jagged CSS-only transitions that cannot smoothly reverse mid-hold): pressing via pointer/touch or Spacebar advances progress smoothly from 0 to 1 over the selected duration (default [HOLD_SECONDS]s = 1200ms); releasing early smoothly decays progress back to 0 over ~260ms ease-out so aborted holds feel physically damped.
  - Synchronize two visual progress indicators inside the machined hold pill: (a) a crisp 36px SVG radial progress ring around the left action emblem (strokeDashoffset 0..100%) and (b) a translucent directional sweep fill expanding smoothly from left to right across the pill interior with a bright 1.5px luminous leading hairline.
  - Apply a subtle, physically restrained micro-vibration tension curve between 65% and 100% hold progress: compute smooth high-frequency sinusoidal x/y offsets scaling from 0px at 65% up to +/-1.6px horizontally and +/-0.7px vertically at 99%, snapping to crisp 0px with a brief scale detent (0.985 -> 1.015 -> 1.0) and emerald/accent confirmation ring flash upon hitting 100%; honor both prefers-reduced-motion and the Tension Haptics setting.
  - Synthesize pure procedural Web Audio feedback in src/lib/tactileAudio.ts (zero external audio files, initialized strictly inside direct user pointer/keyboard gestures): soft mechanical press-down thock, smooth rising harmonic tension hum (dual filtered oscillators gliding softly from ~135Hz to ~340Hz proportional to live hold progress and fading out smoothly on early release), crisp dual-stage tactile lock detent click + warm consonant confirmation chord at 100%, and quiet micro-tick when switching presets or pressing Undo, respecting the mute toggle.
  - Keep src/components/HoldConfirmCluster.tsx, HoldPillButton.tsx, and tactileAudio.ts cleanly decoupled from StageCornerChrome so the Code drawer exports a clean, self-contained, zero-CDN shadcn/Tailwind + React TypeScript snippet (HoldToConfirmButton.tsx) with 1-click Copy TSX.

## Variables
- [BRAND] — Fictional platform name for document title and exported TSX comments (default: "Kestrel Cloud"). Short invented developer infrastructure name (not rendered as a navbar).
- [PURGE_TARGET] — Target resource readout for Purge Cache preset (default: "edge-prod-eu · 4.8 GB"). Concise monospace target identifier shown in the compact telemetry strip.
- [VAULT_TARGET] — Target resource readout for Transfer Vault preset (default: "escrow-key-09 · 14,200 CR"). Concise monospace vault target shown when Transfer Vault is selected.
- [RELEASE_TARGET] — Target resource readout for Publish Release preset (default: "v4.8.0-rc3 · 12 regions"). Concise monospace release target shown when Publish Release is selected.
- [HOLD_SECONDS] — Default press-and-hold confirmation duration in seconds (default: "1.2"). Decimal seconds between 0.8 and 1.8 for the default hold ramp.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/tactile-hold-to-confirm-action-button in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

## Design
### Colors
- Matte Studio Charcoal `#0D0F13` — Full-bleed 100dvh uniform solid studio backdrop canvas with zero gradients or patterns
- Anodized Chassis Slate `#151820` — Compact machined action confirmation cluster housing surface with subtle specular top edge
- Recessed Track Obsidian `#0B0D11` — Segmented preset switcher recessed well and recessed keycap badge fill
- Machined Pill Graphite `#1C2029` — Resting hold-to-confirm pill surface with precision chamfer border
- Titanium Hairline Border `#2A303C` — 1px structural outlines on the cluster chassis, pill rim, and corner chrome capsule
- Tungsten Snow Ink `#F4F6FA` — High-contrast button action label, active preset text, and confirmed status text
- Machined Steel Muted `#8B93A6` — Target telemetry metadata, inactive preset tabs, and keyboard hint copy
- Signal Vermilion Purge `#F97316` — Primary accent for Purge Cache radial ring, directional sweep leading edge, and destructive LED
- Vault Telemetry Cyan `#38BDF8` — Primary accent for Transfer Vault radial ring, directional sweep fill, and active status dot
- Lock-In Confirm Emerald `#10B981` — Confirmed state morph ring, checkmark emblem, Publish Release accent, and lock verification glow

### Typography
- Primary hold button action label & confirmation morph copy: Space Grotesk (OFL), weights 500/600/700
- Preset switcher tabs, undo action & Controls popover labels: Inter (OFL), weights 400/500/600
- Target resource identifiers, live hold percentage, keycap badge & TSX code: JetBrains Mono (OFL), weights 400/500/600

### Layout & motion
- Spacing: Full-viewport 100dvh centered flexbox studio stage positioning ONE compact machined tactile action cluster dead-center on uniform #0D0F13 with generous matte charcoal gallery whitespace all around. At 1440x900 desktop, the centered cluster occupies realistic reusable UI proportions: width 432px (max-w-[432px]), internal padding 20px, containing a 40px-tall 3-way segmented preset bar, a 28px single-line target telemetry row, and a 64px-tall full-width machined hold-to-confirm pill button (total cluster height ~206px), leaving clean framing for thumbnails and interactive inspection. At 390x844 mobile, the cluster scales smoothly within calc(100vw - 24px) with >=44px touch targets on presets, hold pill, and undo action, and 0px horizontal overflow. Outer bottom-right corner chrome pins strictly at 16px inset (bottom-4 right-4).
- Radius: 24px precision chamfered cluster chassis, 9999px full-pill segmented preset track and sliding active indicator, 9999px full-pill machined hold-to-confirm button and inline Undo pill, 6px recessed SPACE keycap badge, 9999px bottom-right corner chrome pill, 16px Controls popover, 14px left radius on Code drawer.
- Motion: Sliding segmented preset pill: switching between Purge Cache, Transfer Vault, and Publish Release glides a machined active indicator pill smoothly over 220ms cubic-bezier(0.22, 1, 0.36, 1) while crossfading target metadata and accent spectrum.
- Motion: Dual-channel 60fps hold progress ramp: holding the machined pill via pointer or Spacebar sweeps an interior translucent fill from 0% to 100% with a luminous 1.5px leading hairline in lockstep with a 36px SVG radial progress ring around the left emblem.
- Motion: Micro-vibration tension curve: between 65% and 100% hold progress, a restrained high-frequency micro-tremor builds tactile tension (ramping up to +/-1.6px horizontally) before locking cleanly at 100% with a subtle 0.985 -> 1.015 -> 1.0 mechanical detent.
- Motion: Damped spring-back release: releasing before 100% smoothly retracts both radial ring and interior sweep back to 0% over ~260ms ease-out so canceled holds feel fluid and controlled.
- Motion: Confirmation state morph & Undo reset: reaching 100% morphs the emblem smoothly into an animated SVG checkmark, flashes a crisp radial pulse ring, shifts the pill into its locked confirmation state ('Confirmed · Snapshot Purged') and reveals a crisp inline 'Undo' reset button.
- Motion: User-gesture Web Audio tension & lock: subtle rising harmonic hum tracks live hold percentage and resolves into a crisp dual-stage mechanical lock click and soft chime at 100%, honoring mute and prefers-reduced-motion.
- Imagery: 100% precision code-rendered machined UI geometry, crisp custom inline SVG radial progress ring and animated lock-in checkmark, tactile inner top-highlight shadows, and Lucide vector icons (zero photographs, zero third-party logos, zero external network assets).

## Pages & Sections
### [BRAND] — Tactile Hold-to-Confirm Action Button (`index.html`)
1. **Pure Matte Charcoal Studio Stage** — Full-viewport uniform matte charcoal solid studio canvas (#0D0F13) with zero top navbar, zero hero title or marketing copy, zero sidebars, and zero page footer. Centers ONE compact precision machined tactile action confirmation cluster cleanly in the optical center of the viewport.
   Layout: min-h-[100dvh] w-full bg-[#0D0F13] flex items-center justify-center p-4 sm:p-8 overflow-x-hidden relative.
   Motion: Static uniform pure solid #0D0F13 backdrop canvas with zero distracting ambient blobs or background animations.
2. **Segmented Action Preset Switcher & Target Strip** — Seated cleanly at the top of the compact anodized charcoal cluster (#151820 chassis, 1px #2A303C hairline border, subtle top-edge specular inset highlight). Includes a recessed 3-way pill track (#0B0D11) allowing one-click switching between three realistic high-stakes actions: (1) 'Purge Cache' (default active on load, Signal Vermilion #F97316 accent, target '[PURGE_TARGET]', severity chip 'DESTRUCTIVE', confirmed copy 'Confirmed · Snapshot Purged'); (2) 'Transfer Vault' (Vault Cyan #38BDF8 accent, target '[VAULT_TARGET]', severity chip 'SIGNED', confirmed copy 'Confirmed · Vault Transferred'); and (3) 'Publish Release' (Confirm Emerald #10B981 accent, target '[RELEASE_TARGET]', severity chip 'PRODUCTION', confirmed copy 'Confirmed · Release Published'). Directly below the preset track sits a refined single-line monospace telemetry strip showing a live glowing status LED dot, the active target string, and the live tabular hold readout ('HOLD 1.2s' at rest, live '0%–100%' progress while holding, or 'CONFIRMED' when locked).
   Layout: Cluster wrapper: w-full max-w-[432px] rounded-[24px] border border-[#2A303C] bg-[#151820] p-5 shadow-[0_24px_60px_-20px_rgba(0,0,0,0.75),inset_0_1px_0_rgba(255,255,255,0.06)]. Preset bar: relative grid grid-cols-3 rounded-full bg-[#0B0D11] p-1 border border-[#222733]. Telemetry strip: mt-4 mb-3 flex items-center justify-between gap-2 px-1 text-[11px] font-mono.
   Motion: Smooth 220ms sliding active indicator pill with crisp accent color transition and gentle mechanical selector tick.
3. **Precision Machined Hold-to-Confirm Pill Button** — The signature tactile pill control (64px tall, rounded-full, machined #1C2029 housing with precision inner highlight and hairline rim) supporting both pointer/touch press-and-hold and Spacebar hold (with a subtle 'SPACE' keycap cue on desktop). Houses an inline 36px SVG radial progress ring framing the active preset icon on the left, a synchronized full-pill directional interior sweep fill with bright 1.5px leading hairline, and crisp Space Grotesk label text ('Hold to Purge Cache' at rest -> 'Keep holding…' mid-hold -> 'Confirmed · Snapshot Purged' on 100% completion). Reaching 100% locks the button into a rich emerald-rimmed confirmation state with an animated SVG checkmark and reveals a crisp tactile 'Undo' button right beside the confirmed label so users can reset cleanly in one click (pressing Undo or switching presets restores resting hold-ready state immediately). Underneath the pill sits a razor-clean 1-line micro-cue showing 'Hold button or Spacebar · 1.2s' (updating subtly to 'Release early to cancel' while holding, or 'Action locked · click Undo to reset' when confirmed).
   Layout: Relative w-full h-[64px] rounded-full border border-[#2F3644] bg-[#1C2029] px-3.5 flex items-center justify-between gap-3 select-none touch-none overflow-hidden shadow-[0_10px_28px_-10px_rgba(0,0,0,0.65),inset_0_1px_0_rgba(255,255,255,0.08)].
   Motion: 60fps requestAnimationFrame dual radial + directional sweep progress fill, restrained micro-vibration tension curve between 65% and 100%, crisp scale lock-in detent + radial flash on confirmation, damped 260ms spring-back on early release, and gesture-gated rising harmonic Web Audio hum + mechanical lock click.
4. **Corner Stage Chrome Pill (data-vf-stage-chrome)** — Pinned strictly to the outer bottom-right corner inside an outer fixed wrapper carrying the exact HTML attribute data-vf-stage-chrome. Renders ONE minimal smoked-charcoal capsule pill (height 38px, 1px #2A303C border, bg-[#151820]/95 backdrop-blur-md) containing three triggers separated by 1px dividers: (1) Sound mute/unmute icon button (Volume2/VolumeX synced to Web Audio); (2) 'Controls' button (SlidersHorizontal icon); and (3) 'Code' button (Code2 icon). Collapsed by default on load and automatically hidden in card thumbnails and hover preview videos via data-vf-stage-chrome.
   Layout: Outer wrapper carries data-vf-stage-chrome and pins fixed bottom-4 right-4 z-30.
   Motion: Crisp 140ms hover highlight and press detent.
5. **Floating Controls Popover & Copyable TSX Code Drawer** — Both panels live inside the data-vf-stage-chrome wrapper and remain collapsed on initial load. Clicking 'Controls' opens a sleek dark popover above the corner pill offering: (1) Hold Duration segmented buttons ('0.8s', '1.2s', '1.8s'); (2) Tension Haptics mode ('Subtle', 'Crisp', 'Off'); (3) Stage Canvas swatch ('Charcoal #0D0F13', 'Obsidian #07090C', 'Graphite #131720'); and (4) Quick Actions ('Simulate Hold' running an automated smooth 1.2s hold-to-confirm demonstration, and 'Reset' restoring resting state). Clicking 'Code' opens a sleek right slide-over drawer displaying the clean, decoupled, self-contained, zero-CDN shadcn/Tailwind + React TypeScript snippet (HoldToConfirmButton.tsx) reflecting the active hold duration and preset config, complete with 1-click 'Copy TSX' button and instant 'Copied TSX' feedback.
   Layout: Controls popover: fixed bottom-[64px] right-4 z-40 w-[296px] max-w-[calc(100vw-24px)] rounded-[16px] border border-[#2A303C] bg-[#151820] p-4 shadow-[0_24px_60px_-14px_rgba(0,0,0,0.8)]. Code drawer: fixed right-0 top-0 bottom-0 z-50 w-full max-w-[540px] flex flex-col border-l border-[#252A36] bg-[#0B0D12] text-[#F4F6FA]; both close on Escape or outside click.
   Motion: Controls popover fades/scales cleanly over 180ms; Code drawer slides from right over 240ms.

## Assets
- icon: Custom crisp inline SVG radial progress ring and animated lock-in checkmark inside HoldPillButton.tsx, plus lucide-react (ISC license) installed locally via npm for action emblems and chrome icons (Flame, ShieldAlert, KeyRound, Rocket, Check, RotateCcw, Volume2, VolumeX, SlidersHorizontal, Code2, Copy, Play, X).
- font: Self-hosted via @fontsource/space-grotesk (OFL-1.1), @fontsource/inter (OFL-1.1), and @fontsource/jetbrains-mono (OFL-1.1) imported in src/main.tsx; zero external CDN links.

## Don'ts
- Do NOT omit the exact HTML attribute data-vf-stage-chrome on the outer fixed bottom-right floating corner chrome wrapper (pinned at 16px inset via bottom-4 right-4).
- Do NOT render any permanent top navbar, page heading, marketing paragraph, sidebar, open toolbar, or page footer anywhere on the studio stage.
- Do NOT add background gradients, spotlights, grids, or ambient radial glows across the default #0D0F13 matte charcoal studio canvas; keep the outer canvas strictly uniform solid #0D0F13.
- Do NOT render any 'VibeFather' or 'Template by VibeFather' credit text, badge, or link anywhere in the live UI — omit [CREDIT] rendering on this pure-stage standalone component.
- Do NOT use real brand trademarks, logos, or commercial hardware silhouettes anywhere in copy, icons, or presets.
- Do NOT display any calendar years or dates anywhere in visible UI copy.
- Do NOT include external CDN URLs, Google Fonts links, third-party script URLs, or external audio files anywhere in HTML, CSS, JS, or inside the Code drawer's exported TSX string.
- Do NOT initialize or play Web Audio before the first direct user pointer or keyboard gesture.
- Do NOT trigger Spacebar hold while an input or drawer control has focus, and always release hold cleanly on window blur or pointer cancel.
- Do NOT allow horizontal overflow at 390x844 mobile or 1440x900 desktop, and never gate initial visibility behind scroll or IntersectionObserver opacity-0.

---
— Prompt by VibeFather · https://vibefather.ai/t/tactile-hold-to-confirm-action-button · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
