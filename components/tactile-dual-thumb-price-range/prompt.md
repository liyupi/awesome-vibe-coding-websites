# Tactile Dual-Thumb Price Range

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A Pure Studio Stage standalone UI component for [BRAND] centered on a uniform warm archival linen solid canvas (#F7F4EE) with zero permanent headers, navbars, hero marketing copy, sidebars, or footers. Presents ONE industrial-precision dual-thumb price range filter widget featuring a 28-bar live distribution histogram seated directly above the slider track (bars smoothly highlight inside the selected min-max bracket and reveal exact bucket tooltips on hover), draggable dual machined tactile handles with radial knurling and magnetic snap ticks, bidirectionally synchronized currency input pills opening at [CURRENCY_SYMBOL]120 to [CURRENCY_SYMBOL]640, quick budget presets ('Starter', 'Studio', 'Flagship'), live matched inventory count, and crisp gesture-gated Web Audio mechanical detent ticks. Mute toggle, Controls popover, and copyable shadcn/Tailwind React TypeScript Code drawer sit neatly inside ONE collapsed bottom-right floating corner capsule carrying data-vf-stage-chrome on its outer fixed wrapper.

- Audience: Design engineers, e-commerce teams, and frontend craftspeople building tactile precision price filters and interactive range histograms in React and Tailwind CSS.
- Goal: Present one heirloom-grade tactile dual-thumb price range filter centered on a warm archival linen stage where the 28-bar live histogram, machined tactile handles with magnetic snap ticks, synchronized $120-$640 currency pills, quick budget presets, and crisp mechanical detent audio feel physically calibrated and immediately satisfying.
- Tone: Warm archival linen, machined industrial minimalism, tactile analog precision, and calm editorial clarity.

## Stack
- Framework: Vite 6 + React 19 + TypeScript
- Styling: Tailwind CSS 4
- Libraries: react (MIT), react-dom (MIT), lucide-react (ISC), tailwindcss (MIT), @fontsource/space-grotesk (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './', plugins: [react(), tailwindcss()], and build: { sourcemap: false }.
  - Import self-hosted @fontsource/space-grotesk (500, 600, 700), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx; zero external CDN links.
  - Organize cleanly into modular files: src/content.ts, src/types/range.ts, src/lib/detentAudio.ts, src/lib/exportTsx.ts, src/hooks/useReducedMotion.ts, src/components/DistributionHistogram.tsx, src/components/DualThumbTrack.tsx, src/components/TactilePriceRange.tsx, src/components/StageCornerChrome.tsx, src/components/ControlsPopover.tsx, src/components/CodeDrawer.tsx, src/App.tsx, src/main.tsx, and src/index.css.
  - CRITICAL: Pin the outer bottom-right floating corner chrome container (holding the Mute toggle, Controls trigger/popover, and Code drawer trigger/slide-over) at fixed bottom-4 right-4 (16px inset) and ALWAYS put the exact HTML attribute data-vf-stage-chrome on that outer fixed wrapper so thumbnails and hover videos cleanly hide corner chrome while keeping it 100% interactive in the live demo.
  - Keep the outer 100dvh studio backdrop strictly pure uniform solid #F7F4EE with zero viewport-wide radial gradients, paper noise overlays touching edges, or vignette borders!
  - Define 28 deterministic histogram buckets spanning 0 to 1000 in src/content.ts across 3 selectable distribution curves ('Artisan Bell' default, 'Bimodal Boutique', 'Entry Heavy'), each bucket holding its exact item count so the header badge dynamically sums and displays matched '[ITEMS_NOUN] in range' whenever the bracket moves.
  - Open strictly at the signature default bracket: min = 120, max = 640 (displaying [CURRENCY_SYMBOL]120 and [CURRENCY_SYMBOL]640 in the synchronized currency pills and 'Studio' active in the preset row) with snap step = 20 and min gap = 40.
  - Build src/components/DistributionHistogram.tsx directly above the track: render 28 crisp vertical rounded-top bars aligned edge-to-edge with the slider rail. Bars whose midpoint falls inside [min, max] illuminate smoothly in warm kiln terracotta (#C85A32), while out-of-range bars recede in soft archival sand (#DDD5C7). Hovering, focusing, or tapping any bar illuminates it in #E27A53 and reveals a horizontally clamped floating bucket tooltip showing its exact price span and item count.
  - Build src/components/DualThumbTrack.tsx with a recessed instrument slider groove (#EFEAE0), glowing terracotta active span bar, subtle magnetic snap tick marks along the underside plus clean scale labels ($0, $250, $500, $750, $1,000), and two machined circular tactile handles (28px-30px sculpted metallic dial with >=44px accessible touch target, subtle radial bevel, 3 center machined grip ridges, pointer capture dragging, click-on-track nearest-thumb jump, non-crossing guard, and full ARIA keyboard ArrowLeft/ArrowRight/Home/End support).
  - Include two editable synchronized currency input pills ('Min' and 'Max', pre-filled with 120 and 640 and currency symbol prefix) formatted in tabular JetBrains Mono plus three quick budget preset pills: 'Starter' ($80-$240), 'Studio' ($120-$640), and 'Flagship' ($480-$960). Clicking a preset smoothly animates both thumbs and highlights the active preset pill.
  - Build src/lib/detentAudio.ts using pure Web Audio API (zero external audio files, strictly gesture-gated on first user interaction): synthesize a crisp, tactile mechanical vernier detent tick (bandpass-filtered micro-impulse + ultra-short damped resonant click whose pitch subtly tracks handle position) each time a thumb crosses a snap tick, plus a clean warm double-detent chime on preset selection.
  - Keep TactilePriceRange.tsx cleanly decoupled from StageCornerChrome so the Code drawer's 1-click Copy TSX exports a clean standalone shadcn/Tailwind + React TypeScript snippet.

## Variables
- [BRAND] — Fictional Industrial Design Store (default: "Atelier Kova"). Invented design goods brand used in page title and exported TSX header.
- [WIDGET_TITLE] — Filter Widget Heading (default: "Price Range"). Concise title shown at the top-left of the tactile price range card.
- [CATALOG_LABEL] — Filtered Collection Caption (default: "Modular Desk Objects"). Short secondary collection caption directly beneath the widget title.
- [CURRENCY_SYMBOL] — Currency Prefix Symbol (default: "$"). Single currency glyph displayed inside inputs, presets, and histogram tooltips.
- [ITEMS_NOUN] — Matched Catalog Item Noun (default: "pieces"). Plural noun used in the live matched-count pill (e.g. '168 pieces').
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/tactile-dual-thumb-price-range in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/components/tactile-dual-thumb-price-range?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/tactile-dual-thumb-price-range · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
