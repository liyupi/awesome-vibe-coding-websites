# Mobile Elastic Toggle Switch Pack

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A standalone, zero-chrome Mobile Elastic Toggle Switch Pack UI component for [BRAND] presenting [CARD_TITLE] ([DEVICE_LABEL]) inside one crisp frosted-glass mobile settings card centered on a bright studio canvas (#F5F7FA). Showcases four distinct tactile spring switches with authentic preference copy—refractive liquid-glass pill, mechanical detent rail, sun/moon SVG icon morph, and async loading spinner commit toggle—with subtle Web Audio click synthesis and ONE compact floating Controls & Code pill strictly at fixed bottom-4 right-4 tagged with data-vf-stage-chrome.

- Audience: Mobile product designers, frontend interaction engineers, and design-system builders crafting tactile frosted-glass toggles and micro-interactions.
- Goal: Present one singular, museum-grade frosted-daylight mobile switch pack card at authentic reusable UI proportions, opening directly in a high-contrast mixed active state with zero outer page chrome and clean copyable TSX/CSS snippets.
- Tone: Refractive frosted glass, sunlit architectural minimalism, precision mechanical tactility, playful elastic spring physics, and whisper-quiet audio craft.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: motion (MIT), lucide-react (ISC), @fontsource-variable/plus-jakarta-sans (OFL-1.1), @fontsource-variable/inter (OFL-1.1), @fontsource-variable/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build: { sourcemap: false, target: 'es2020' }.
  - Import @fontsource-variable/plus-jakarta-sans, @fontsource-variable/inter, and @fontsource-variable/jetbrains-mono directly in src/main.tsx and map them in tailwind.config.ts.
  - Centralize all configurable defaults ([BRAND], [CARD_TITLE], [DEVICE_LABEL], [SYNC_STATUS]), the 4 preference row definitions, spring physics presets (Crisp, Bouncy, Weighted), accent tint presets, and clean copyable TSX & CSS code snippets inside src/content.ts.
  - Implement a zero-dependency Web Audio API tactile sound synthesizer in src/lib/hapticAudio.ts (soft liquid pop, crisp mechanical detent click, warm celestial chime, and subtle async commit confirmation tone; lazy-initialized strictly after the first pointer/key gesture and guarded by mute state).
  - Build the 4 tactile switch components in src/components/switches/ (LiquidGlassSwitch.tsx, MechanicalDetentSwitch.tsx, SunMoonMorphSwitch.tsx, AsyncSpinnerSwitch.tsx), compose them inside src/components/ToggleSwitchCard.tsx, and isolate the bottom-right floating Controls & Code chrome (tagged strictly with data-vf-stage-chrome) in src/components/StageControls.tsx.

## Variables
- [BRAND] — Invented companion app brand (default: "Looma Home"). Fictional smart-environment companion brand shown subtly with its geometric emblem in the card header.
- [CARD_TITLE] — Mobile settings card title (default: "Studio Preferences"). Primary heading of the centered mobile preferences card.
- [DEVICE_LABEL] — Active device subtitle (default: "Desk Sensor · Living Room"). Concise fictional device or zone subtitle beneath the card title.
- [SYNC_STATUS] — Async toggle initial status label (default: "Cloud Sync Ready"). Short secondary caption for the async loading-spinner switch row.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/mobile-elastic-toggle-switch-pack in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

## Design
### Colors
- Studio Daylight Canvas `#F5F7FA` — Pure bright zero-chrome studio canvas letting the frosted glass settings card breathe cleanly
- Frosted Porcelain Card `#FFFFFF` — Translucent elevated settings card surface (rgba(255,255,255,0.84) with backdrop-blur-xl) and inner specular top bevel
- Glass Hairline Border `#E2E8F0` — Crisp 1px frosted card perimeter, hairline row dividers, and recessed mechanical track trim
- Recessed Switch Well `#E9EEF5` — Inactive switch track fill, machined detent slot recess, and subtle audio chip surface
- Obsidian Slate Ink `#0F172A` — Primary preference labels, card heading, active mechanical thumb core, and WCAG AAA text
- Muted Slate Copy `#64748B` — Secondary row subtitles, device zone caption, async status readout, and inactive labels
- Liquid Optical Cobalt `#2563EB` — Active refractive liquid-glass pill illumination, luminous specular gradient, and primary focus ring
- Sunlit Amber Gold `#F59E0B` — Active daylight Sun state track glow and radiating sun-core icon fill on the celestial morph toggle
- Twilight Indigo `#312E81` — Moon state night-sky track backdrop on the Sun/Moon icon morph switch with crisp starlight dots
- Verified Sync Emerald `#10B981` — Confirmed active state for the Async Loading Spinner toggle and active mechanical relay status LED

### Typography
- Card heading, preference row titles, and drawer headers: Plus Jakarta Sans Variable (OFL), weights 500/600/700
- Preference subtitles, async state helper copy, and stage controls: Inter Variable (OFL), weights 400/500/600
- Active state counters, latency readouts, and TSX/CSS code snippets: JetBrains Mono Variable (OFL), weights 400/500/600

### Layout & motion
- Spacing: Full-viewport centered zero-chrome bright studio stage (min-h-[100dvh] w-full flex items-center justify-center px-4 py-6 on 390px mobile, p-8 on 1440px desktop) with strict 0px horizontal overflow. Standalone frosted settings card constrained to w-full max-w-[396px] with 20px outer padding, 4 balanced preference rows each at >=64px height separated by 1px hairline dividers, and >=44px accessible interactive hit areas on every switch and header audio button.
- Radius: Settings card 28px (rounded-[28px]), liquid-glass and async switch tracks full pill (9999px), mechanical detent rail 12px machined capsule (rounded-[12px]) with 9px thumb bevel, sun/moon pill full pill (9999px), audio pill full pill (9999px), and bottom-right Controls/Code pill full pill (9999px).
- Motion: Pressing and holding any switch elastically stretches the thumb width by +5px in the travel direction before releasing into a physical Motion spring overshoot (default Crisp: stiffness 520, damping 30, mass 0.85; Bouncy: stiffness 420, damping 19; Weighted: stiffness 320, damping 34)
- Motion: Liquid-Glass pill crossfades an inner optical highlight sheen and translucent refractive ring shadow around the floating glass thumb as it glides across the track
- Motion: Mechanical Detent Rail thumb snaps crisply across three engraved recessed center micro-ticks with a tight 140ms tactile bounce and ignites a recessed 5px indicator LED
- Motion: Sun/Moon Icon Morph rotates and morphs the SVG glyph 180deg between a radiating 8-ray sun and a sculpted crescent moon while twinkling miniature star dots fade in over the Twilight Indigo track
- Motion: Async Loading Spinner toggle locks pointer input for the configured commit delay (default 780ms), shrinks the inner thumb badge into a smooth 360deg rotating dual-arc SVG loader, then pops into its confirmed state with a crisp checkmark micro-flash
- Motion: All spring overshoots, sun-ray rotations, star twinkles, and spinner loops honor prefers-reduced-motion: reduce with clean instant state transitions
- Imagery: 100% pure code-drawn frosted-glass vector UI: custom geometric [BRAND] emblem SVG, layered CSS refractive specular bevels and optical inner rims, custom SVG machined detent tick rail, custom animated Sun/Moon celestial SVG with twinkling stars, custom dual-arc async SVG spinner, and Lucide React iconography. Zero raster images, zero external audio files, and zero external URLs.

## Pages & Sections
### [BRAND] — Mobile Elastic Toggle Switch Pack (`index.html`)
1. **Zero-Chrome Bright Studio Stage** — Pure clean bright studio canvas (#F5F7FA) accented by a whisper-soft cool-daylight radial glow directly behind the centered card and strict zero outer clutter: zero page title, zero navbar, zero marketing descriptions, zero fake smartphone bezel/notch/status bar, and zero page footer.
   Layout: Full-viewport centered flex stage (min-h-[100dvh] w-full flex items-center justify-center overflow-x-hidden px-4 py-6 sm:p-8) framing ONLY the standalone frosted mobile settings card (w-full max-w-[396px], strict 0px horizontal overflow at 390x844 and 1440x900).
   Motion: Gentle 320ms ambient backlight wash subtly warming or cooling in response to the card's active toggles.
2. **Frosted Settings Card Header & Audio Toggle** — Clean architectural top bar inside the translucent frosted card displaying [BRAND]'s minimal geometric SVG emblem, card heading '[CARD_TITLE]', subtitle '[DEVICE_LABEL]', and an unobtrusive compact >=44px Web Audio toggle button (Volume2 / VolumeX icon in a frosted pill) that mutes or unmutes synthesized click audio without adding visual clutter. Also displays a refined tabular mono active count badge (e.g. '3 / 4 Active').
   Layout: Balanced flex header with 16px bottom padding and 1px frosted hairline rule (#E2E8F0) separating it cleanly from the four preference rows.
   Motion: Subtle 160ms icon scale detent when toggling sound feedback.
3. **Row 1 — Refractive Liquid-Glass Pill Switch** — Authentic preference row titled 'Adaptive Room Glow' with dynamic status subtitle ('Refractive daylight tint · Active' when ON, 'Ambient glass tint · Off' when OFF). Opens ON by default. Features a generous 62x34px frosted refractive pill track whose active Liquid Optical Cobalt gradient (#2563EB to #38BDF8) glows softly beneath an inner top specular arc, paired with a luminous translucent glass thumb carrying a crisp inner white refractive ring and soft specular drop shadow that elastically stretches while pressed.
   Layout: Horizontal preference row (min-h-[68px], flex items-center justify-between gap-4) with clean left icon chip, two-line text stack, and right-aligned accessible role='switch' button (>=44px hit target).
   Motion: Elastic pointer-down thumb elongation + spring glide + subtle Web Audio liquid pop on toggle.
4. **Row 2 — Tactile Mechanical Detent Rail Switch** — Authentic preference row titled 'Precision Quiet Mode' with dynamic subtitle ('Acoustic relay · Engaged' when ON, 'Mechanical detent · Standby' when OFF). Opens OFF by default so the machined anodized recessed rail, 5 engraved vertical center micro-notches, and subtle hardware slider ridges are immediately visible and sharply contrasted against Row 1. Sliding or tapping snaps a beveled tactile slider cap with 3 micro-grip lines cleanly into the opposite detent and illuminates a crisp 5px Emerald LED pinhole.
   Layout: Horizontal preference row (min-h-[68px]) separated by a 1px hairline border; machined 64x32px rounded-[12px] recessed track with recessed inner shadow and crisp grip thumb.
   Motion: Crisp high-stiffness spring snap with zero mushiness + synthesized double-transient mechanical micro-click via Web Audio.
5. **Row 3 — Celestial Sun / Moon Icon Morph Switch** — Authentic preference row titled 'Circadian Appearance' with dynamic subtitle ('Daylight tone · Sunlit' when Sun/ON, 'Evening calm · Twilight' when Moon/OFF). Opens in Sun (ON) state by default. Features a 66x34px pill track that crossfades smoothly between warm Sunlit Amber Gold (#F59E0B -> #FBBF24) with faint soft cloud wisps and deep Twilight Indigo (#312E81 -> #1E1B4B) sprinkled with 3 crisp SVG micro-stars. Inside the gliding thumb, a custom vector sun glyph smoothly rotates and morphs into a carved crescent moon.
   Layout: Horizontal preference row (min-h-[68px]) separated by a 1px hairline border; high-contrast animated SVG sun/moon thumb centered inside a full-pill track.
   Motion: 180deg spring glyph morph + track color & starfield opacity crossfade + soft warm chime click via Web Audio.
6. **Row 4 — Async Loading Spinner Commit Switch** — Authentic preference row titled 'Encrypted Mesh Sync' with dynamic live subtitle ('[SYNC_STATUS]' initially ON -> 'Committing state...' while spinning -> 'Mesh synced · Verified' or 'Sync paused · Local only' upon completion, strictly relative wording with zero calendar dates). Opens ON by default. Tapping triggers a crisp asynchronous commit cycle (default 780ms, configurable in Controls) during which the track shifts to a calm slate-blue pending state, pointer input safely locks (`aria-busy='true'`), and a smooth rotating dual-arc SVG spinner animates inside the centered or transitioning thumb before snapping with a spring pop into the confirmed Emerald ON or Recessed OFF state.
   Layout: Horizontal preference row (min-h-[68px]) as the clean bottom row of the card with a 62x34px pill switch and embedded status dot beside the subtitle.
   Motion: Smooth 360deg dual-arc SVG spinner during async lock + spring settle pop + distinct subtle two-note confirmation click via Web Audio.
7. **Floating Corner Controls & Code Chrome** — ONE compact frosted-light floating dual-action pill (`Controls` and `Code`) pinned strictly at `fixed bottom-4 right-4 z-50` with the mandatory HTML attribute `data-vf-stage-chrome` on its outer wrapper AND open popover drawers so automated thumbnail and hover-video captures auto-hide all chrome and crop cleanly to the pure switch card. The `Controls` drawer lets users switch Spring Physics (`Crisp` / `Bouncy` / `Weighted`), toggle Web Audio Sound (`On` / `Muted`), switch Liquid Accent Hue (`Cobalt` / `Emerald` / `Violet` / `Rose`), adjust Async Commit Latency (`450ms` / `780ms` / `1400ms`), trigger `Toggle All` or `Reset Defaults`, and access the subtle `[CREDIT]` link (`"Template by VibeFather"` -> `https://vibefather.ai/t/mobile-elastic-toggle-switch-pack`) tucked strictly inside the bottom of the Controls drawer (NEVER on the studio canvas). The `Code` drawer offers tabbed `TSX` and `CSS` reusable component snippets with one-click Copy confirmation.
   Layout: Outer wrapper strictly `fixed bottom-4 right-4 z-50` with `data-vf-stage-chrome`; upward-opening frosted glass drawers (`w-[324px]` for Controls, `w-[460px]` for Code, `max-w-[calc(100vw-32px)]`) with Escape and outside-click dismiss.
   Motion: 180ms spring scale/fade expansion anchored at bottom-right.

## Assets
- icon: Use lucide-react (ISC license) for crisp 1.75px stroke sparkles, sliders-horizontal, volume-2, volume-x, shield-check, sun-medium, code-2, copy, check, rotate-ccw, and x icons.
- image: Draw the [BRAND] minimal geometric emblem, refractive liquid-glass bevel rings, machined detent rail notches, animated Sun/Moon celestial morph glyph with twinkling stars, and dual-arc async spinner purely in React/SVG/CSS with zero external image URLs or audio files.
- font: Self-host Plus Jakarta Sans Variable, Inter Variable, and JetBrains Mono Variable via @fontsource-variable npm packages bundled directly into dist/.

## Don'ts
- Do NOT add any outer page header, hero heading, navbar, marketing copy, description paragraph, or page footer outside the centered standalone settings card on the #F5F7FA canvas.
- Do NOT omit the data-vf-stage-chrome attribute on the fixed bottom-4 right-4 Controls/Code pill wrapper and its open drawers.
- Do NOT place 'Template by VibeFather' or any VibeFather credit directly on the #F5F7FA studio canvas; tuck the optional [CREDIT] link strictly inside the bottom footer of the Controls drawer.
- Do NOT draw a fake commercial smartphone bezel, notch, Dynamic Island, or mobile OS status bar around the component.
- Do NOT use test-harness or showcase wording inside the card itself (such as 'Switch Variant 1', 'Demo Toggle', or 'Test Haptic'); keep all row labels authentic mobile product preferences.
- Do NOT use any real hardware, OS, audio, or smart-home brand names anywhere in copy, code, or comments.
- Do NOT display any calendar years, calendar dates, or wall-clock calendar timestamps anywhere on the frontend UI.
- Do NOT load external .mp3/.wav audio files, external CDN fonts, or emit source maps in dist/; synthesize all tactile clicks purely via Web Audio API after user interaction and ensure strict 0px horizontal overflow at 390x844 mobile and 1440x900 desktop.

---
— Prompt by VibeFather · https://vibefather.ai/t/mobile-elastic-toggle-switch-pack · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
