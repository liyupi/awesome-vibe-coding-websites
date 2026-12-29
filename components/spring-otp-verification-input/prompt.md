## PURE MINIMALIST STUDIO STAGE (HIGHEST-PRIORITY VISUAL & ARCHITECTURE DIRECTIVE)
- **Full-Viewport Pure Gallery Presentation**: On initial load (both 1440×900 desktop and 390×844 mobile), render a calm, full-bleed 100dvh canvas in pure crisp studio white (#FFFFFF) centering the tactile spring 6-digit OTP tile cluster.
- **Hero Focal Component Only (Zero Workbench Clutter)**: Center ONLY the single interactive component itself dead-center in the viewport at generous, sculptural hero scale (~55–68% visual dominance with abundant breathing room). Do NOT render a full-width top navigation header, do NOT render open multi-row preset/slider control panels below the stage, do NOT render an open code bar, and do NOT render any footer or "Template by VibeFather" text on the canvas.
- **Ultra-Clean Collapsible Floating Corner Pill**: Place ONE compact, refined floating translucent capsule in the bottom-right corner (`Controls` + `Code` icon buttons, <= 40px tall, collapsed by default on load). Clicking `Controls` opens a sleek floating glass popover with the unified finish/theme switcher, live parameters, and gesture-gated SFX toggle; clicking `Code` opens a sleek slide-over drawer with 1-click `Copy TSX` (self-contained React 19 + Tailwind CSS v4 code with ZERO external CDN links).

---

# Spring OTP Verification Input

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
An atomic single-component interactive studio showcasing a generously scaled, centered Spring OTP Verification Input for [BRAND] on a luminous precision canvas, complete with spring-pop digit entry, gliding focus halo, smart paste-all wave, simulated error shake versus verified emerald glow, optional Web Audio clicks, live prop controls, and copyable React + Tailwind TSX.

- Audience: Frontend engineers, design engineers, and security UX teams evaluating and integrating a high-craft tactile verification code input in React applications.
- Goal: Put the interactive 6-digit OTP verification component front and center above the fold so visitors can immediately type, paste, trigger valid/error verification states, switch visual presets and spring physics, and copy production-ready TSX in one click.
- Tone: Precision Swiss-modernist security craft: luminous, crisp, tactile, and focused entirely on the verification component and its live studio controls.

## Stack
- Framework: Vite 6 + React 19 + TypeScript
- Styling: Tailwind CSS 4
- Libraries: motion (MIT), lucide-react (ISC), @tailwindcss/vite (MIT), @fontsource/outfit (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/ibm-plex-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './', plugins: [react(), tailwindcss()], and build: { sourcemap: false }.
  - Enable @tailwindcss/vite in Vite and define @import "tailwindcss"; along with Light, Dark, and Glass studio theme CSS variables and prefers-reduced-motion fallbacks in src/styles/studio.css.
  - Import @fontsource/outfit (500, 600, 700), @fontsource/inter (400, 500, 600, 700), and @fontsource/ibm-plex-mono (400, 500, 600) in src/main.tsx so all typography is self-hosted locally with zero CDN requests.
  - Build as a genuine modular multi-file React + TypeScript project (15+ files): src/content.ts (all brand copy, valid demo code, preset definitions, scenario buttons), src/types/studio.ts, src/lib/sound.ts (lazy Web Audio API tactile tick, backspace thud, error buzz, and verified harmonic chime synthesizer), src/lib/physics.ts (Snappy/Bouncy/Silky spring configs and error shake keyframes), src/lib/code-generator.ts (dynamic self-contained SpringOtpInput.tsx, Usage.tsx, and Install & Tokens generator), src/lib/syntax-highlight.ts (pure TS code highlighter), src/hooks/useOtpController.ts (focus index, keyboard arrows/Home/End/Backspace, smart paste-all staggered wave, async simulated verification state machine), src/hooks/useReducedMotion.ts, src/components/StudioHeader.tsx, src/components/StudioStage.tsx, src/components/VerificationCard.tsx, src/components/SpringOtpInput.tsx, src/components/OtpSlot.tsx, src/components/ScenarioBar.tsx, src/components/ControlDock.tsx, src/components/CodeDrawer.tsx, and src/components/BrandSeal.tsx.
  - Centralize all brand strings, demo codes, recipient mask, and copyable example identifiers in src/content.ts so updating prompt variables automatically adapts both the interactive studio and generated TSX snippets.
  - Ensure every non-navigational interactive anchor uses href="#" with e.preventDefault() (or semantic <button type="button">) so no interaction ever triggers a reload or relative directory navigation.

## Variables
- [BRAND] — Invented brand name displayed inside the verification card and TSX examples (default: "Beryl ID"). Short invented product or workspace name
- [VERIFY_HEADLINE] — Primary heading inside the verification card above the OTP slots (default: "Verify your workspace session"). Concise 3–5 word security prompt
- [RECIPIENT_MASK] — Masked delivery destination displayed beneath the headline (default: "m***n@beryl-id.example"). Masked email or device label using a fictional .example domain
- [DEMO_VALID_CODE] — 6-digit reference code that triggers the verified emerald state (default: "482916"). 6 numeric digits; automatically adapts to 4 or 8 slots when slot count changes
- [ACCENT_COLOR] — Primary focus halo and active border accent hex color (default: "#0284C7"). Crisp high-contrast accent hex for the gliding focus halo
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/spring-otp-verification-input in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

## Design
### Colors
- Porcelain Studio `#F3F5F9` — Default luminous studio canvas with fine technical dot grid
- Pure Instrument White `#FFFFFF` — Elevated verification card and crisp milled digit tile surface in Light mode
- Cobalt Sky `#0284C7` — Primary focus accent ([ACCENT_COLOR]) for the gliding focus halo, active caret, and interactive highlights
- Signal Emerald `#10B981` — Verified success state borders, celebratory burst ring, and status glow
- Crimson Coral `#F43F5E` — Invalid code error shake border flash, soft crimson aura, and retry cue
- Obsidian Vault `#0A0D12` — Dark backdrop mode canvas surface paired with #131823 elevated digit wells
- Graphite Ink `#0F172A` — High-contrast primary digit numerals, headline, and active controls on Light canvas
- Steel Muted `#64748B` — Recipient subtitle, keyboard cheat-sheet hints, and monospace telemetry badges

### Typography
- display: Outfit (OFL), weights 500/600/700
- body: Inter (OFL), weights 400/500/600/700
- mono: IBM Plex Mono (OFL), weights 400/500/600

### Layout & motion
- Spacing: Centered instrument studio proportions: 56px top bar, spacious focal canvas (min-h-[440px] sm:min-h-[490px]) keeping the verification card and tactile controls above the fold on desktop, 10px–14px inter-slot gaps (scaling neatly to 6px–8px on 390px mobile or 8-slot mode), and max-w-[1120px] studio container.
- Radius: 24px for the studio canvas and verification card; 14px–16px for Vault Tiles, 9999px pill capsules for Floating Pills, 0px bottom-rail hairline underline for Bottom Rail, and 18px frosted panes for Biometric Glass.
- Motion: Spring-pop digit entry animates each newly typed or pasted numeral from scale 0.45 and y +12px into place using selectable physics profiles (Snappy: 520/30, Bouncy: 380/18, Silky: 260/26)
- Motion: Single shared layoutId="otp-focus-halo" luminous focus ring glides smoothly across slots during typing, backspace retreat, click focus, and Left/Right/Home/End keyboard traversal
- Motion: Smart paste-all populates remaining slots in a rapid 45ms staggered wave so pasted codes visibly ripple across the input matrix
- Motion: Invalid code triggers a damped horizontal spring shake (x: [0, -12, 11, -8, 6, -3, 0]) paired with a brief crimson slot aura; valid [DEMO_VALID_CODE] runs a 360ms shimmer check then blossoms into a staggered emerald wave and expanding SVG verification ring
- Motion: Procedural Web Audio API synthesizer generates distinct, low-volume tactile sounds: crisp mechanical tick on digit entry, soft low thud on backspace, brief dissonant double-tap on error, and gentle ascending triad chime on verified success
- Motion: Full prefers-reduced-motion compliance substitutes instant crisp visual state changes without shake or travel motion
- Imagery: 100% vector & CSS optical craft: custom geometric [BRAND] inline SVG seal icon, crisp Lucide icons, dual-tone atmospheric radial stage lighting (cobalt sky + mint emerald in Light mode; deep oceanic aurora in Glass mode), subtle 24px studio dot grid, and an animated SVG radial ring burst on successful verification. Zero bitmap photos.

## Pages & Sections
### [BRAND] — Spring OTP Verification Input Studio (`index.html`)
1. **Minimal Studio Header Bar** — Left displays a crisp geometric inline SVG shield-grid mark, the title "Spring OTP Verification Input", and a compact monospace tag "Atomic UI". Right holds three minimal studio controls: a 3-way Backdrop Theme switcher ("Light", "Dark", "Glass"), a procedural Web Audio Sound toggle ("Sound On" / "Muted" with volume icon and emerald status indicator dot), and a "View TSX" button that smoothly toggles the bottom code drawer.
   Layout: Full-width single-row studio header (h-14, px-4 sm:px-6, max-w-[1160px] mx-auto) with subtle bottom hairline divider. Cleanly adapts on 390px mobile without wrapping or overflow.
   Motion: Backdrop theme switcher glides a shared layoutId pill; sound toggle gives a crisp 0.95 press detent and plays a subtle verification tick on unmute.
2. **Interactive Studio Canvas & Centered Spring OTP Card** — The main above-the-fold focal arena centering a generously scaled verification card for [BRAND] (default "Beryl ID"). Inside the card: Top row shows the geometric [BRAND] inline SVG seal alongside a live status pill ("Awaiting Input", "Verifying…", "Verified", or "Invalid Code"). Below sits the headline [VERIFY_HEADLINE] (default "Verify your workspace session") and recipient subtitle "Enter the verification code sent to [RECIPIENT_MASK]" paired with a clickable valid-code hint chip ("Demo code: [DEMO_VALID_CODE] · Copy") so users can copy and test real Cmd/Ctrl+V paste immediately. Centerpiece is the interactive Spring OTP Input matrix: 6 generously scaled digit slots by default (or 4 / 8 via studio controls) with optional midpoint group divider, gliding layoutId focus halo, blinking active caret, tabular-nums monospace digits (or animated spring dots when Masked PIN is enabled), full keyboard navigation (0–9, Backspace, Delete, ArrowLeft/ArrowRight, Home, End), and clipboard paste-all support. Completing the active valid code (derived from [DEMO_VALID_CODE], sliced to 4 digits or padded with "25" for 8 digits) transitions through a 360ms verifying shimmer into the Verified Emerald state with glowing emerald slot borders, staggered digit lift, expanding SVG success ring, and "Session authenticated — Continue" reset action; completing any other digits triggers the damped crimson error shake, inline error feedback with aria-live="assertive", and instant retry on next keystroke. Directly below the card inside the stage floats a compact Scenario Bar with 4 one-click test buttons: "Try Valid", "Try Error", "Simulate Paste", and "Clear".
   Layout: Centered rounded-3xl interactive canvas (max-w-[1120px] mx-auto, min-h-[440px] sm:min-h-[485px], p-4 sm:p-8) supporting Light (#F3F5F9 porcelain + dual radial sky-cobalt #BAE6FD and mint #A7F3D0 aura + 24px dot matrix), Dark (#0A0D12 obsidian vault + deep cyan/emerald ambient glow), and Glass (vivid oceanic aurora mesh #0C4A6E -> #0F766E -> #1E1B4B behind frosted backdrop-blur panes). Verification card is centered (w-full max-w-[540px], rounded-3xl, p-6 sm:p-8). Digit slots measure 56px×68px on desktop (scaling cleanly down to 44px×56px on 390px mobile or 8-slot mode so all slots fit comfortably on a single row without horizontal scroll).
   Motion: Digits spring-pop into place on entry; gliding focus halo smoothly tracks active index via shared layoutId; paste-all cascades with a 45ms per-slot stagger; error state runs damped horizontal spring shake; verified state triggers staggered emerald wave, glowing emerald border transition, and subtle SVG burst ring.
3. **Tactile Preset & Live Prop Control Dock** — Compact two-row architectural dock directly below the studio stage. Row 1 presents 4 distinct visual presets with mini swatch previews: "Vault Tiles" (precision-milled elevated tiles with crisp bevel shadow and cobalt halo), "Floating Pills" (generous rounded-full capsule wells with soft cushion elevation), "Bottom Rail" (minimalist Swiss architectural bottom underline slots with gliding cobalt indicator bar), and "Biometric Glass" (frosted translucent optical wells with specular top edge highlights). Row 2 offers 4 live interactive prop controls: (1) "Digits" segmented control ("4", "6", "8"), (2) "Spring Feel" segmented selector ("Snappy", "Bouncy", "Silky" with live stiffness/damping mono readout), (3) "Group Divider" toggle switch (toggles midpoint separator dash), and (4) "Masked PIN" toggle switch (switches between crisp monospace digits and tactile security dots).
   Layout: Centered floating control dock (max-w-[1120px] mx-auto, mt-4, rounded-2xl, p-4) arranged as a balanced 4-column control row on desktop and a clean 2-column responsive grid on 390px mobile with generous touch targets and zero overflow.
   Motion: Preset selector and segmented controls animate active indicators with shared layoutId springs; toggling slot count or divider smoothly morphs the OTP slot row layout.
4. **Collapsible Copyable Code & TSX Studio Drawer** — Clean bottom code drawer anchored beneath the control dock with an always-visible header bar ("React + Tailwind TSX", live props summary pill such as "Vault Tiles · 6 digits · Snappy", "Expand Code" / "Hide Code" toggle button, and one-click "Copy TSX" action). Expanding reveals 3 tabs: (1) "SpringOtpInput.tsx" with complete, drop-in React + TypeScript + Tailwind CSS + Motion source code dynamically reflecting the active visual preset, slot length, group divider, masked mode, spring physics constants, and [ACCENT_COLOR]; (2) "Usage.tsx" showing a concise verification wrapper with [BRAND] state handling and paste support; (3) "Install & Tokens" listing local npm dependencies ("npm install motion lucide-react") and CSS custom properties. Strictly zero external CDN links inside any snippet.
   Layout: Max-w-[1120px] mx-auto, mt-4, rounded-2xl dark code workbench (#0B0F19) with monospace line-number gutter, pure-TS syntax token coloring, and contained horizontal scroll inside the `<pre>` viewport.
   Motion: Drawer opens and closes with smooth spring height/opacity transition; Copy button pops into an emerald checkmark state ("Copied!") accompanied by an optional soft harmonic Web Audio chime.
5. **Minimal Studio Micro-Footer** — Quiet single-line keyboard interaction legend ("0–9 Type", "⌘V Paste All", "← → Move", "⌫ Retreat") on the left and the optional [CREDIT] link on the right. No dates, no copyright years, and no marketing clutter.
   Layout: Max-w-[1120px] mx-auto, py-6 px-2 flex flex-wrap items-center justify-between gap-3 text-xs muted monospace.
   Motion: Subtle opacity hover transition on the optional credit link only.

## Assets
- font: Install @fontsource/outfit, @fontsource/inter, and @fontsource/ibm-plex-mono via npm and import weights directly in src/main.tsx. Never reference external font CDNs.
- icon: Install lucide-react (ISC license) for crisp 1.75px stroke icons across status badges, sound mute/unmute toggle, scenario triggers, preset indicators, and copy confirmation.
- image: Draw the geometric [BRAND] security seal and the verified emerald radial burst animation directly as inline React SVGs. Zero external bitmaps or hotlinked media.

## Don'ts
- Do NOT build a full login page, marketing landing page, feature grid, or multi-step auth flow—keep the entire application strictly an atomic single-component studio focused on the centered Spring OTP Verification Input.
- Do NOT write any external CDN URLs (cdn.jsdelivr.net, unpkg.com, cdnjs.cloudflare.com, esm.sh, fonts.googleapis.com, fonts.gstatic.com) anywhere in the repository, HTML, CSS, JS, comments, or even inside the copyable TSX code strings.
- Do NOT use href="./" on interactive links; use semantic buttons or href="#" with event.preventDefault() so clicking never reloads or leaves the studio.
- Do NOT mention VibeFather, any competitor, or any real fintech/auth vendor brand names inside the UI, masked email, demo code labels, or generated TSX code (except the optional [CREDIT] footer link).
- Do NOT display any calendar years, dates, or copyright years anywhere in the studio.
- Do NOT load external MP3/WAV sound files; synthesize all optional mechanical ticks, error buzzes, and verification chimes strictly via the browser Web Audio API after the first user gesture, with an accessible mute/unmute toggle in the top bar.
- Do NOT copy restricted UI library source code (Aceternity UI, Tailwind Plus, etc.) or use commercial fonts.
- Do NOT hide primary elements behind clip-path or opacity:0 scroll observers; the OTP input studio must be immediately rendered and interactive on initial paint.
- Do NOT generate production source maps (build.sourcemap: false) and guarantee zero console errors and zero horizontal overflow at both 1440×900 desktop and 390×844 mobile.

---
— Prompt by VibeFather · https://vibefather.ai/t/spring-otp-verification-input · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
