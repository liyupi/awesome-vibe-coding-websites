# Morphing Card to Modal Expander

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A museum-grade, zero-chrome standalone shared-element Morphing Card-to-Modal Expander UI component for [BRAND] ([COLLECTION_LABEL]), centered on a bright frosted-daylight studio stage (#F6F7F9) with spring-driven FLIP bounding-box morphing, interactive modal tabs, live checklist state, and a compact bottom-right floating Controls & Code pill.

- Audience: Design engineers, product teams, and frontend developers implementing spatial shared-element card expansions inside calm SaaS workspaces, catalog grids, or interactive portfolios.
- Goal: Demonstrate silky, zero-jump shared-element card-to-modal spring morphing at realistic reusable proportions on an uncluttered daylight canvas, complete with interactive detail tabs, live physics tuning controls, and copyable TSX source code.
- Tone: Calm daylight precision — airy, architectural, tactile, and effortlessly legible.

## Stack
- Framework: Vite 6 + React 19 + TypeScript
- Styling: Tailwind CSS 4
- Libraries: motion (MIT), lucide-react (ISC), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build: { sourcemap: false } so static subpath hosting works cleanly with zero source maps.
  - Import @fontsource/plus-jakarta-sans (500, 600, 700), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (400, 500) in src/main.tsx with zero external CDN links.
  - Use Motion (motion/react) LayoutGroup, shared layoutId elements (shell, artwork banner, eyebrow badge, title), and AnimatePresence for true bounding-box shared-element spring morphing with zero layout shift.
  - Wrap the root in MotionConfig reducedMotion='user' so prefers-reduced-motion cleanly disables spring travel and uses short opacity transitions.
  - Centralize all 3 cards, spec rows, checklists, variable defaults, and the copyable TSX snippet inside src/content.ts.
  - Synthesize subtle optional tactile click/pop feedback purely via Web Audio API in src/utils/sound.ts, initializing AudioContext only after first user interaction.
  - Attach the HTML attribute data-vf-stage-chrome to the outer fixed bottom-4 right-4 floating Controls/Code/Credit wrapper so automated thumbnail and video capture hides stage chrome cleanly.

## Variables
- [BRAND] — Studio or workspace brand name (default: "Linden Studio"). Displayed in the page title and subtle card catalog references.
- [COLLECTION_LABEL] — Card strip collection name (default: "Workspace Modules"). Describes the 3 expandable showcase cards in accessible labels and code snippets.
- [ACCENT_COLOR] — Primary daylight accent hex (default: "#2563EB"). Drives active focus rings, interactive checklist highlights, and primary action badges.
- [CARD_DOMAIN] — Showcase card subject matter (default: "Calm Studio Objects & Acoustic Fixtures"). Guides the 3 fictional items, specifications, checklists, and code-drawn vector diagrams.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/morphing-card-to-modal-expander in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

## Design
### Colors
- Frosted Daylight Canvas `#F6F7F9` — Pure uniform bright studio stage background
- Crisp Paper Card Surface `#FFFFFF` — Showcase cards, expanded detail modal, and floating studio pills
- Hairline Graphite Border `#E3E6EC` — Razor-thin 1px borders framing cards, segmented controls, and spec dividers
- Primary Charcoal Ink `#111827` — Card titles, modal headings, and primary specification values
- Muted Slate Ink `#5B6474` — Card summaries, eyebrows, tab labels, and technical captions
- Daylight Cobalt Accent `#2563EB` — Default [ACCENT_COLOR] and Card 1 (Vesper Acoustic Baffle) architectural motif
- Warm Amber Lumina `#D97706` — Card 2 (Solis Task Lamp) optical radial artwork and badge tint
- Calm Sage Emerald `#059669` — Card 3 (Kora Desk Mat) contour vector artwork and completion indicator

### Typography
- Card & Modal Titles: Plus Jakarta Sans (OFL), weights 500/600/700
- Body Copy, Tabs & Controls: Inter (OFL), weights 400/500/600
- Module IDs, Metrics & TSX Code: JetBrains Mono (OFL), weights 400/500

### Layout & motion
- Spacing: Full-viewport zero-chrome flex centering (min-h-screen w-full bg-[#F6F7F9] overflow-x-hidden flex items-center justify-center p-4 sm:p-8). The 3-card showcase strip spans max-w-[920px] w-full in a balanced 3-column grid (grid-cols-1 md:grid-cols-3 gap-5) with 16px inner card padding around a crisp 16:10 artwork header. Expanded detail modal centers at max-w-[640px] w-full with max-h-[86vh] internal scrolling and clean 24px content rhythm; at 390x844 mobile, cards stack vertically cleanly with zero horizontal overflow and the modal fills calc(100vw - 24px).
- Radius: 20px card corner radius morphing smoothly into 24px modal radius, 12px inner artwork frame and spec tiles, 9999px full pill on category badges, segmented tab highlight, and bottom-right Controls/Code floating bar, and 16px on the Controls popover and Code drawer.
- Motion: Shared-element spring transition (default Snappy preset: stiffness 340, damping 30, mass 0.9) interpolating card shell, artwork header, eyebrow pill, and title directly from clicked card coordinates to centered modal and back.
- Motion: Tactile hover elevation (-3px translateY and crisp border tint shift) and press scale detent (0.985) on each showcase card.
- Motion: Frosted daylight backdrop blur overlay fading smoothly over 220ms with configurable blur intensity (default 12px).
- Motion: Spring-sliding active tab pill (layoutId='modal-active-tab') inside the expanded modal with 160ms directional content crossfade.
- Motion: Optional 0.4x slow-motion toggle in the Controls popover so users can inspect the shared-element spring geometry interpolation frame by frame; prefers-reduced-motion switches all transitions to crisp instant/fade updates.
- Imagery: Zero external photos or remote assets. Render 3 crisp, daylight architectural inline SVG illustrations in src/components/ModuleArtwork.tsx — soft pastel technical blueprint backgrounds (#EEF3FD cobalt mist, #FDF6E9 warm parchment, #ECF8F3 mineral sage) layered with clean geometric hardware diagrams, measurement hairlines, and translucent glass planes that scale cleanly from 16:10 card banner to wide modal header.

## Pages & Sections
### [BRAND] — Morphing Card to Modal Expander (`index.html`)
1. **Zero-Chrome Daylight Studio & 3-Card Morphing Showcase Strip** — Pure uniform #F6F7F9 studio canvas with zero outer page headers, top navigation bars, descriptive paragraphs, or footers. Centered directly in the viewport is a refined 3-card showcase strip for [BRAND] ([COLLECTION_LABEL], zero dates or years anywhere): (1) 'Vesper Acoustic Baffle' — Eyebrow 'ACOUSTICS · MOD-01', Cobalt Daylight (#2563EB) SVG acoustic louver waveform diagram on #EEF3FD, summary 'Suspended wool-felt ceiling diffuser tuned for quiet open studios.', footer metric 'NRC 0.85 · 120 cm'; (2) 'Solis Task Lamp' — Eyebrow 'LIGHTING · MOD-02', Warm Amber (#D97706) SVG cantilevered luminaire and concentric radial light rings on #FDF6E9, summary 'Stepless circadian desk luminaire with zero-glare optical louver.', footer metric '2700K-5000K · CRI 97'; (3) 'Kora Desk Mat' — Eyebrow 'SURFACE · MOD-03', Calm Sage (#059669) SVG stitched workpad contours and flush magnetic tray grid on #ECF8F3, summary 'Mineral-tanned cork and linen workpad with flush magnetic dock.', footer metric '80 x 38 cm · 4 mm'. Each card is an accessible button with crisp 1px #E3E6EC border, subtle multi-layer ambient shadow, and a subtle circular expand arrow icon (ArrowUpRight) in the lower-right corner indicating immediate expandability.
   Layout: Full-viewport flex centering container (min-h-screen w-full bg-[#F6F7F9] overflow-x-hidden flex items-center justify-center px-4 py-8 sm:px-8). Grid container uses max-w-[920px] w-full grid grid-cols-1 md:grid-cols-3 gap-5. When a card is expanded into the modal, its grid slot maintains stable placeholder footprint so neighboring cards never reflow or jump.
   Motion: Each card responds to hover with a refined -3px lift, subtle border darkening to #CFD6E2, and 3px diagonal nudge on the ArrowUpRight icon. Pressing triggers a tactile 0.985 scale detent before launching the shared-element spring morph.
2. **Shared-Element Expanded Frosted-Daylight Detail Modal** — Clicking any of the 3 cards smoothly morphs its exact bounding box, artwork banner, category eyebrow, and title into a spacious centered detail modal over a frosted daylight backdrop scrim (rgba(238,241,246,0.72) with configurable backdrop-filter blur). The expanded modal retains the full-bleed vector artwork header with a floating frosted circular Close button (X icon + subtle 'ESC' keyboard hint badge) in its top-right corner. Beneath the morphing title sits an interactive 3-tab segmented control ('Overview', 'Specifications', 'Checklist') with a sliding spring pill indicator: (1) 'Overview' shows a crisp architectural description, 3 precision metric tiles (e.g. 'Acoustic Rating: NRC 0.85', 'Unit Mass: 3.4 kg', 'Suspension: Dual Steel Wire'), and an interactive 'Save to Spec Sheet' bookmark toggle; (2) 'Specifications' displays a clean 5-row tabular specification list (Dimensions, Primary Material, Surface Finish, Performance Index, Assembly Method — strictly zero dates/years); (3) 'Checklist' provides 4 interactive studio-readiness checkboxes unique to each module with live completion counter (e.g. '2 / 4 verified') and animated checkmark fill. A compact bottom bar inside the modal offers a 'Copy Spec Summary' micro-button with copied checkmark feedback and subtle 'Esc or click outside to collapse' affordance.
   Layout: Fixed full-viewport centered modal layer (fixed inset-0 z-40 flex items-center justify-center p-3 sm:p-6) containing the clickable frosted backdrop scrim and the morphing modal card (max-w-[640px] w-full max-h-[86vh] overflow-y-auto bg-white rounded-[24px] border border-[#DCE1E9] shadow-[0_28px_72px_-16px_rgba(15,23,42,0.18)]). Keyboard Escape key, Close button, or clicking outside the modal collapses back seamlessly and restores focus to the originating card.
   Motion: Shared layoutId slots (card-shell, card-artwork, card-eyebrow, card-title) interpolate geometry and border-radius smoothly using the active spring parameters. Modal-only body content enters with a gentle 140ms upward fade (translateY 8px -> 0) staggered slightly behind the shell expansion and exits rapidly (90ms) on close so reverse morphing never clips.
3. **Corner Floating Controls & Code Pill (Stage Chrome)** — Pinned strictly to the outer bottom-right corner inside a single wrapper element carrying the exact HTML attribute data-vf-stage-chrome. Renders a crisp frosted-white daylight floating pill with: (1) 'Controls' button (SlidersHorizontal icon) opening an upward-anchored 288px physics inspector popover with 3 spring presets ('Snappy', 'Silk', 'Bouncy'), live sliders for Spring Stiffness (160 to 460, default 340), Spring Damping (16 to 44, default 30), and Backdrop Blur (0px to 20px, default 12px), toggles for Slow Motion 0.4x (off) and Tactile Audio (on after user gesture), plus a 'Reset' button; (2) 'Code' button (Code2 icon) opening a clean daylight code modal showing a self-contained copyable React + TypeScript + Motion MorphingCardModal.tsx snippet with a 1-click 'Copy TSX' button and copied confirmation; (3) a tiny subtle muted credit link [CREDIT] separated by a 1px vertical hairline inside the exact same data-vf-stage-chrome pill.
   Layout: Wrapper uses fixed bottom-4 right-4 z-50 flex flex-col items-end gap-2 with data-vf-stage-chrome attribute. On 390px mobile viewports, the Controls popover constrains width to calc(100vw - 32px) max-w-[300px] and the Code sheet scrolls smoothly within max-h-[75vh] with Escape and backdrop dismissal.
   Motion: Controls popover springs cleanly from bottom-right origin (scale 0.96 -> 1, opacity 0 -> 1, 180ms ease-out); Code drawer lifts smoothly with zero shift on the 3-card strip.

## Assets
- image: Code-drawn inline SVG frosted-daylight architectural diagrams for all 3 modules (Vesper Acoustic Baffle, Solis Task Lamp, Kora Desk Mat) rendered in src/components/ModuleArtwork.tsx — zero external images or stock URLs.
- icon: Lucide React icons (ArrowUpRight, X, Check, Copy, Bookmark, SlidersHorizontal, Code2, RotateCcw, Volume2, VolumeX, Gauge) imported directly from lucide-react (ISC license).
- font: Self-hosted OFL fonts bundled via @fontsource/plus-jakarta-sans, @fontsource/inter, and @fontsource/jetbrains-mono imported in src/main.tsx — zero external CDN font stylesheets.

## Don'ts
- Do NOT add outer page headers, top navbars, marketing headlines, explanatory paragraphs, sidebars, or page footers — present ONLY the standalone 3-card Morphing Card-to-Modal Expander centered on the pure #F6F7F9 studio canvas.
- Do NOT display any dates, years, release dates, or timestamps anywhere on the cards, specifications, checklists, or modal.
- Do NOT use real brand names, real SaaS product names, commercial icons, or third-party photography anywhere in copy, titles, or code.
- Do NOT load external images, remote scripts, Google Fonts CDN links, or external audio files; all artwork is inline SVG and optional UI sound is synthesized locally with Web Audio API.
- Do NOT omit the data-vf-stage-chrome attribute on the fixed bottom-4 right-4 Controls/Code/Credit wrapper; keep all stage chrome strictly inside that wrapper.
- Do NOT cause grid reflow or layout jump when a card expands into the modal, and do NOT emit source maps (build.sourcemap = false) or horizontal overflow at 390x844 mobile or 1440x900 desktop.
- Do NOT mention VibeFather anywhere in the component UI except the tiny optional [CREDIT] link tucked inside the bottom-right data-vf-stage-chrome pill.

---
— Prompt by VibeFather · https://vibefather.ai/t/morphing-card-to-modal-expander · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
