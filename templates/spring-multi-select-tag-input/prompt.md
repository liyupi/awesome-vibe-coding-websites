# Spring Multi-Select Tag Input

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A pure-stage minimalist atomic UI component studio showcasing one generously scaled (~58% desktop viewport width) sculptural interactive multi-select tag combobox for [BRAND] dead-center on a pure deep pitch obsidian (#040507) 100dvh canvas: pre-populated with 3 tactile color-coded workspace tags ([TAG_ONE], [TAG_TWO], [TAG_THREE]), a live inline fuzzy search input with a crisp floating suggestion popover showing 4 matching tags right on initial paint, Hooke's-law spring enter/exit physics on add and remove, double-backspace highlight-to-delete arming, custom tag creation on Enter, gesture-gated Web Audio tactile click acoustics, and ONE sleek collapsed bottom-right floating pill (Controls | Code, <= 40px tall) opening a unified 4-finish switcher, live spring physics sliders, SFX toggle, and 1-click Copy TSX drawer.

- Audience: [AUDIENCE] building tactile keyboard-first tag inputs, workspace filter comboboxes, and precision dark/light UI kits in React 19 and Tailwind CSS 4.
- Goal: Deliver a museum-grade pure pitch obsidian (#040507) studio stage on load with zero navbars, open control decks, open code bars, or footers, allowing visitors to immediately see and interact with 3 pre-populated color-coded spring chips and 4 live autocomplete suggestions, test double-backspace deletion and custom tag creation on Enter, tune live spring physics, and copy a 100% self-contained TSX component in one click.
- Tone: Machined, nocturnal, optical-glass crisp, and physically damped — like precision dark-anodized studio hardware floating in silent black air.

## Stack
- Framework: Vite 6 + React 19 + TypeScript
- Styling: Tailwind CSS 4
- Libraries: lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './', @tailwindcss/vite plugin, and build.sourcemap: false so static builds deploy cleanly with relative asset paths and zero source maps.
  - Import self-hosted @fontsource/space-grotesk (500, 600, 700), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (400, 500) in src/main.tsx; never add external CDN font links to index.html.
  - Organize the project into 20 clean modular TypeScript, TSX, and CSS files: src/content.ts, src/types/tagInput.ts, src/lib/finishes.ts, src/lib/fuzzyMatch.ts, src/lib/springSolver.ts, src/lib/soundEngine.ts, src/lib/codeHighlight.ts, src/lib/exportTsx.ts, src/hooks/useReducedMotion.ts, src/hooks/useSpringValue.ts, src/hooks/useRimTracker.ts, src/components/SpringTagChip.tsx, src/components/TagSuggestionPopover.tsx, src/components/SpringMultiSelectTagInput.tsx, src/components/FloatingCornerPill.tsx, src/components/ControlsPopover.tsx, src/components/CodeDrawer.tsx, src/App.tsx, src/main.tsx, and src/index.css.
  - Keep src/components/SpringMultiSelectTagInput.tsx (together with its pure sub-components SpringTagChip.tsx and TagSuggestionPopover.tsx, and cleanly consolidated inside exportTsx.ts) 100% isolated from demo chrome (FloatingCornerPill, ControlsPopover, CodeDrawer) so developers can copy and paste the standalone TSX module straight into any React 19 + Tailwind CSS 4 project.
  - Bind all four studio finishes (pitch-obsidian, carbon-slate, midnight-indigo, studio-alabaster) to CSS custom properties on a single root [data-finish] attribute in src/index.css so canvas background, combobox glass chassis, specular top rim, chip surface contrast, popover frost, and ink tokens switch atomically with zero duplicate theme controls.
  - Implement a real-time requestAnimationFrame second-order Hooke's-law spring solver in src/lib/springSolver.ts and src/hooks/useSpringValue.ts (calibrated by live Stiffness, Damping, and Bounce sliders) driving chip pop-in scale/translate, chip exit collapse, armed-backspace micro-shake, and floating popover glide without layout jitter.
  - Implement pure fuzzy and substring query matching in src/lib/fuzzyMatch.ts returning scored tag suggestions plus exact matched-character spans for luminous inline highlighting, capping the visible suggestion list neatly to 4 matching items on initial paint while supporting full keyboard ArrowUp / ArrowDown / Enter / Escape / Tab navigation.
  - Track pointer hover coordinates across the combobox bezel in src/hooks/useRimTracker.ts to steer a crisp 1px top optical specular rim highlight (--rim-x) at 60fps.
  - Add @media (hover: none), (pointer: coarse) rules in src/index.css to hide all keyboard shortcut keycap badges (.kbd-hint) on touch devices, and full @media (prefers-reduced-motion: reduce) fallbacks that replace spring overshoot and shake animations with crisp 110ms direct state transitions.
  - Keep all default variables, starter selected tags, full 10-tag workspace catalog, and finish metadata centralized in src/content.ts so swapping variables updates both the live component and the exported Copy TSX output automatically.

## Variables
- [BRAND] — Workspace / Studio Brand Name (default: "Obsidian Loom"). Invented workspace or studio name referenced in the page title and exported TSX header comments.
- [TAG_ONE] — First Pre-Selected Tag (default: "Design Systems"). Cyan-accented initial workspace tag rendered inside the combobox on load.
- [TAG_TWO] — Second Pre-Selected Tag (default: "Edge Runtime"). Violet-accented initial workspace tag rendered inside the combobox on load.
- [TAG_THREE] — Third Pre-Selected Tag (default: "60fps Motion"). Amber-accented initial workspace tag rendered inside the combobox on load.
- [INPUT_PLACEHOLDER] — Inline Combobox Placeholder (default: "Filter or create tag..."). Short prompt displayed inside the inline text input beside the selected tag chips.
- [AUDIENCE] — Target Builder Audience (default: "Frontend engineers and product design teams"). Describes the intended developer audience in the brief and component notes.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/spring-multi-select-tag-input in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

## Design
### Colors
- Pure Pitch Obsidian `#040507` — Default full-bleed 100dvh pitch-black studio canvas with abundant uninterrupted gallery whitespace
- Combobox Glass Chassis `#0C0F16` — Elevated dark obsidian frosted-glass well of the multi-select tag input and floating suggestion popover
- Recessed Surface Hover `#151A25` — Active keyboard/hover row highlight inside the suggestion popover and subtle recessed control wells
- Optical Specular White `#F8FAFC` — Primary input text, active suggestion labels, specular top rim peak, and drawer titles (>18:1 contrast on #040507)
- Platinum Secondary Ink `#8B95A7` — Input placeholder, suggestion category metadata, and tabular tag counters (>5.8:1 WCAG AA contrast)
- Cyan Tag Accent `#38BDF8` — Status dot, hairline chip border tint, and luminous match glow for [TAG_ONE] and Systems tags
- Violet Tag Accent `#A78BFA` — Status dot, hairline chip border tint, and focus rim tint for [TAG_TWO] and Runtime tags
- Amber Tag Accent `#FBBF24` — Status dot and warm optical chip border tint for [TAG_THREE] and Motion tags
- Emerald Tag Accent `#34D399` — Status dot and chip tint for Infrastructure, Sync, and newly created custom tags
- Coral Armed Delete Ring `#FB7185` — High-visibility double-backspace armed warning outline and subtle pulse tint on the final tag before deletion
- Carbon Slate Finish `#0E1117` — Alternate brushed dark graphite studio canvas paired with #171C26 well and cool silver specular rim
- Midnight Indigo Finish `#070918` — Alternate deep twilight studio canvas paired with #111630 glass chassis and #818CF8 cobalt-violet optical rim
- Studio Alabaster Finish `#F5F7FA` — Alternate daylight studio canvas paired with #FFFFFF porcelain glass chassis, #0F172A deep ink, and rich high-contrast tag pills

### Typography
- Tag Chip Labels & Drawer Headings: Space Grotesk (OFL), weights 500/600/700
- Search Input & Suggestion Rows: Inter (OFL), weights 400/500/600
- Counters, Keycaps & TSX Code: JetBrains Mono (OFL), weights 400/500

### Layout & motion
- Spacing: Full-bleed 100dvh centered flexbox gallery stage positioning one sculptural multi-select combobox assembly at ~58% viewport width on 1440×900 desktop (width clamp(620px, 58vw, 840px); tag input well min-height 68px with 12px 16px internal padding and 10px chip gap; floating suggestion popover anchored 10px directly below at matching full width with 4 crisp 48px rows so the entire open assembly sits optically balanced with generous pitch-obsidian breathing room above and below). On 390×844 mobile, the assembly fits cleanly inside width calc(100vw - 24px) with wrapping tag chips (min-height 36px, generous tap targets) and compact 44px suggestion rows maintaining strictly 0px horizontal overflow; 20px inset corner clearance for the bottom-right floating pill.
- Radius: 22px continuous outer radius for the sculptural combobox glass chassis and floating suggestion popover; full pill (9999px) for every tactile color-coded tag chip, selected-count badge, and bottom-right floating corner pill; 12px for active suggestion row highlights; 22px for the floating Controls popover; 16px left radius for the slide-over Code drawer.
- Motion: Hooke's-law spring tag enter/exit: inserting a tag via click or Enter launches a real-time JS spring animation (default stiffness 340, damping 24, bounce scale 1.0x) scaling the chip cleanly from 0.78 to 1.0 with slight elastic overshoot; removing a chip springs its scale and width smoothly down to 0 over 170ms before unmounting so sibling tags glide effortlessly into place.
- Motion: Double-backspace arm-to-delete feedback: pressing Backspace while the text input is empty arms the rightmost tag chip with a crisp #FB7185 coral halo and a subtle 220ms damped horizontal micro-shake; pressing Backspace again removes the chip immediately, while typing or blurring disarms cleanly.
- Motion: Optical specular top rim tracking: a 1px luminous hairline along the upper bezel of the combobox chassis dynamically follows pointer X coordinates (--rim-x) at 60fps and softly blooms with a cyan-violet focus aura while typing.
- Motion: Floating autocomplete popover spring glide: opening or toggling the suggestion tray animates translateY (-8px -> 0px), scale (0.985 -> 1.0), and opacity smoothly via spring interpolation, with instant highlight transitions as ArrowUp/ArrowDown moves across rows.
- Motion: Gesture-gated Web Audio tactile SFX: Web Audio API synthesizes subtle micro-mechanical sounds strictly after first user gesture — a crisp upward dual-tone pop on tag add, a soft muted click when arming backspace, a gentle downward release on tag remove, and a warm harmonic two-note chime on custom tag creation — with instant mute toggle in Controls.
- Motion: Reduced-motion discipline: under prefers-reduced-motion: reduce, spring overshoot, chip pop-bounce, and armed-backspace shake collapse gracefully into crisp 110ms direct opacity and border transitions.
- Imagery: 100% code-crafted dark optical-glass geometry, layered specular bezel gradients, color-coded translucent chip surfaces, and crisp Lucide vector glyphs — zero photographs, zero raster bitmaps, and zero external URLs.

## Pages & Sections
### [BRAND] — Spring Multi-Select Tag Input (`index.html`)
1. **Pure Pitch Obsidian Stage & Sculptural Multi-Select Tag Combobox** — A pure full-bleed 100dvh deep pitch obsidian (#040507) minimalist studio canvas with zero top navbar, zero open control/preset docks, zero open code bars, zero footer, and zero VibeFather credit strings. Centered cleanly at generous hero scale (~58% desktop viewport width) sits the sculptural optical-glass multi-select tag combobox pre-populated with 3 tactile color-coded workspace tags: [TAG_ONE] (cyan #38BDF8 dot and translucent teal-glass pill), [TAG_TWO] (violet #A78BFA dot and indigo-glass pill), and [TAG_THREE] (amber #FBBF24 dot and warm amber-glass pill). Each chip renders a subtle 6px glowing category dot, Space Grotesk medium label, and crisp circular × remove trigger (with accessible aria-label). Directly inline beside the chips sits a live borderless search input displaying [INPUT_PLACEHOLDER], flanked on the far right by a tabular JetBrains Mono selection counter pill (e.g., 3 / 8), a discreet Clear All trigger when chips exist, and a rotating popover chevron toggle. Pressing Backspace when the input is empty arms the rightmost chip with a coral #FB7185 outline and subtle shake; pressing Backspace a second time springs the chip out smoothly.
   Layout: Full-bleed 100dvh flexbox stage centering the combobox wrapper (width clamp(620px, 58vw, 840px) on desktop >=768px; width calc(100vw - 24px) on 390×844 mobile with 0px horizontal overflow). The combobox input well uses flex-wrap items-center gap-2.5 px-4 py-3 min-h-[68px] rounded-[22px] border border-white/12 bg-[#0C0F16]/90 backdrop-blur-2xl shadow-[0_24px_70px_rgba(0,0,0,0.65)] with a 1px pointer-tracked optical top specular rim.
   Motion: Visible at full opacity immediately on initial paint. Adding or removing tags animates smoothly via the live Hooke's-law spring solver; arming the last chip on first Backspace runs a 220ms damped micro-shake; hovering or focusing subtly brightens the 1px top specular rim and triggers gesture-gated Web Audio tactile clicks.
2. **Floating Live Autocomplete Suggestion Popover** — Anchored seamlessly directly below the tag combobox — and pre-opened cleanly on initial paint so the full interactive magic is immediately legible — sits the frosted dark-glass suggestion popover displaying 4 crisp matching unselected tags from a rich 10-tag workspace catalog (default initial 4 visible suggestions: 'Shader Pipeline' [Graphics · cyan], 'Micro-Interactions' [Motion · amber], 'Spatial Tokens' [Systems · violet], and 'Zero-Latency Sync' [Runtime · emerald]; additional searchable pool tags include 'Local-First State', 'Vector Primitives', 'Spring Curves', 'Focus Rings', 'Offline Cache', and 'Modular Grid'). Typing in the inline input filters suggestions via fuzzy/substring matching in real time and illuminates matched character spans in crisp optical white/cyan. When the typed text does not exactly match an existing tag, a dedicated '+ Create "<query>"' action row appears with a color-coded preview swatch and Enter keycap hint so pressing Enter or clicking immediately creates and springs the custom tag into the selected well. Clicking outside closes the popover; clicking the combobox well or pressing ArrowDown re-opens it cleanly.
   Layout: Positioned cleanly 10px below the combobox well at matching full width (rounded-[22px] p-2 border border-white/10 bg-[#0C0F16]/95 backdrop-blur-2xl shadow-[0_28px_80px_rgba(0,0,0,0.75)]). Renders up to 4 spacious interactive option rows (min-h-[46px] px-3.5 rounded-[12px]) with WAI-ARIA listbox/option semantics, color dot, title with matched-substring spans, right-aligned category tag, and touch-hidden .kbd-hint '↵' badge on the keyboard-active row, plus a hairline 34px micro-footer showing '↑↓ navigate · ↵ add or create · ⌫×2 remove' (hidden on touch via .kbd-hint).
   Motion: Pre-opened at full opacity on initial load with smooth spring settle when toggled closed/open; selecting an option fires a quick press detent, triggers the tag chip spring-in into the well above, and smoothly slides the next available catalog suggestion into the 4-row popover.
3. **Bottom-Right Collapsed Floating Pill** — Anchored unobtrusively at the bottom-right corner on initial load is ONE sleek translucent dark-glass capsule pill (height 38px, strictly <= 40px) housing exactly two crisp triggers separated by a 1px vertical hairline: 'Controls' (SlidersHorizontal icon) and 'Code' (Code2 icon). Collapsed by default on load so the pure pitch obsidian canvas remains uninterrupted.
   Layout: Fixed bottom-5 right-5 z-30 inline-flex h-[38px] items-center rounded-full border border-white/12 bg-[#0C0F16]/80 backdrop-blur-xl shadow-[0_10px_32px_rgba(0,0,0,0.55)] adapting smoothly across all four studio finishes.
   Motion: 160ms top-rim brighten on hover and crisp 0.97 press detent; cleanly highlights whichever action is open.
4. **Floating Controls Glass Popover** — Clicking 'Controls' opens a translucent frosted-glass popover directly above the bottom-right corner pill (collapsed by default on load). Contains: (1) ONE unified Finish switcher with 4 swatch chips (Pitch Obsidian #040507, Carbon Slate #0E1117, Midnight Indigo #070918, Studio Alabaster #F5F7FA — zero duplicate theme toggles anywhere else); (2) 3 live spring physics sliders with tabular JetBrains Mono readouts: Spring Stiffness (180–540, default 340), Spring Damping (14–38, default 24), and Chip Bounce Scale (0.6x–1.5x, default 1.0x); (3) Gesture-gated Web Audio Click SFX toggle (On/Off with Volume2/VolumeX icon); and (4) a crisp Reset Defaults button restoring initial 3 tags, physics, and finish.
   Layout: Fixed bottom-[68px] right-5 z-40 w-[312px] max-w-[calc(100vw-24px)] rounded-[22px] p-4 border backdrop-blur-2xl shadow-[0_24px_64px_rgba(0,0,0,0.65)]. Dismisses cleanly on Escape or clicking outside.
   Motion: 180ms spring pop-in anchored to bottom-right origin; adjusting sliders immediately updates the live spring physics integrator and optionally plays a subtle preview tick.
5. **Copy TSX Slide-Over Code Drawer** — Clicking 'Code' opens a sleek slide-over drawer presenting the complete, self-contained, zero-CDN React 19 + Tailwind CSS 4 TSX implementation of the isolated SpringMultiSelectTagInput component (dynamically embedding the user's current spring stiffness, damping, bounce multiplier, active finish tokens, and [BRAND] starter tags). Includes a 1-click 'Copy TSX' button with instant 'Copied TSX ✓' confirmation, a 'Standalone TSX · Zero CDN' badge, and lightweight local TypeScript syntax highlighting.
   Layout: Fixed right-0 top-0 bottom-0 z-50 w-full max-w-[540px] flex flex-col border-l backdrop-blur-2xl over a subtle translucent scrim; header displays 'SpringMultiSelectTagInput.tsx', 1-click Copy TSX button, and Close button above a cleanly scrollable monospace code viewport.
   Motion: Smooth 240ms slide-in from the right edge paired with 180ms scrim fade; Escape or scrim click dismisses cleanly.

## Assets
- icon: lucide-react (ISC license) installed locally via npm for combobox controls (Search, X, Plus, ChevronDown, Sparkles, SlidersHorizontal, Code2, Copy, Check, Volume2, VolumeX, RotateCcw).
- font: Self-hosted via @fontsource/space-grotesk (OFL-1.1), @fontsource/inter (OFL-1.1), and @fontsource/jetbrains-mono (OFL-1.1) imported in src/main.tsx; zero CDN font links.

## Don'ts
- Do NOT render any full-width top navbar, studio header, permanent open multi-row control or preset deck, permanent open code bar, or footer anywhere on the live stage.
- Do NOT render any 'VibeFather' or 'Template by VibeFather' credit text, badge, or link anywhere in the live UI — omit [CREDIT] rendering on this pure-stage atomic component.
- Do NOT add duplicate dark/light or theme toggles — keep ONLY the single unified 4-finish switcher inside the collapsed Controls popover.
- Do NOT use real brand names, trademarks, proprietary app icons, commercial hardware silhouettes, or any calendar dates or copyright years anywhere in the UI, tags, or sample data.
- Do NOT load any external CDN stylesheets, scripts, analytics, audio files, or remote fonts; self-host every font via Fontsource and bundle locally with Vite base: './' and build.sourcemap: false.
- Do NOT use real external URLs on interactive elements; use native button/input elements for combobox controls, and href='#' only if an anchor element is ever needed.
- Do NOT initialize or trigger Web Audio before the first user pointer or keyboard gesture, and never ship external .mp3 or .wav audio files.
- Do NOT show keyboard shortcut badges on touch devices — hide all .kbd-hint badges under @media (hover: none), (pointer: coarse).
- Do NOT allow any horizontal overflow at 390×844 mobile or 1440×900 desktop, and never gate initial combobox or popover visibility behind scroll or IntersectionObserver opacity-0 animations.
- Do NOT import demo chrome (FloatingCornerPill, ControlsPopover, CodeDrawer) inside the standalone SpringMultiSelectTagInput component or exported Copy TSX module.
- Do NOT include any backend code, API calls, source maps, or restricted third-party UI kit code.

---
— Prompt by VibeFather · https://vibefather.ai/t/spring-multi-select-tag-input · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
