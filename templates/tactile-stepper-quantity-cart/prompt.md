# Tactile Stepper Quantity Cart

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A Pure Studio Stage standalone UI component for [BRAND] centered on a uniform warm stone paper solid canvas (#F4F2ED) with zero permanent headers, navbars, storefront chrome, marketing hero copy, sidebars, or footers. Presents ONE tactile e-commerce mini item & checkout summary card featuring a bespoke custom-drawn vector studio object badge, clickable size/finish pills ('Small', 'Studio', 'Grand'), a smooth vertical rolling odometer quantity stepper ('− / 2 / +'), a collapsible inline promo code pill ('[PROMO_CODE]' applying '-20%' smoothly), live animated subtotal & total update, and physical gesture-gated Web Audio mechanical click acoustics. Audio mute, Controls popover (Pre-Apply CRAFT20 toggle, Reset Cart to Qty 2, Currency Format), and a copyable shadcn/Tailwind + React TypeScript Code drawer sit neatly inside ONE collapsed bottom-right floating corner capsule carrying data-vf-stage-chrome on its outer fixed wrapper.

- Audience: Direct-to-consumer craft brands, design-led e-commerce teams, and frontend engineers building tactile mini-cart and checkout summary widgets in React and Tailwind CSS.
- Goal: Present one heirloom-tactile warm stone paper quantity cart card centered on a pure #F4F2ED studio canvas where clicking Small/Studio/Grand, stepping the vertical rolling odometer quantity drum (− / 2 / +), and expanding/applying the CRAFT20 promo code feel physically mechanical, crisp, and effortlessly clear.
- Tone: Warm stone-paper minimalism, physical craft tactility, calm editorial restraint, and mechanical precision.

## Stack
- Framework: Vite 6 + React 19 + TypeScript
- Styling: Tailwind CSS 4
- Libraries: react (MIT), react-dom (MIT), lucide-react (ISC), tailwindcss (MIT), @tailwindcss/vite (MIT), @fontsource/newsreader (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './', plugins: [react(), tailwindcss()], and build: { sourcemap: false }.
  - Import self-hosted @fontsource/newsreader (400, 500, 600), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx; zero external CDN links.
  - Structure into clean modular files: src/content.ts, src/types/cart.ts, src/lib/mechanicalAudio.ts, src/lib/exportTsx.ts, src/hooks/useReducedMotion.ts, src/components/StudioObjectBadgeSvg.tsx, src/components/OdometerNumber.tsx, src/components/QuantityCartCard.tsx, src/components/StageCornerChrome.tsx, src/components/ControlsPopover.tsx, src/components/CodeDrawer.tsx, src/App.tsx, src/main.tsx, and src/index.css.
  - CRITICAL: Pin the outer bottom-right floating corner chrome container (holding the Mute toggle, Controls trigger/popover, and Code drawer trigger/slide-over) at fixed bottom-4 right-4 (16px inset) and ALWAYS put the exact HTML attribute data-vf-stage-chrome on that outer fixed wrapper so thumbnails and hover videos cleanly hide corner chrome while keeping it 100% interactive in the live demo.
  - Keep the outer 100dvh studio backdrop strictly pure uniform solid #F4F2ED with zero viewport-wide paper grain overlays touching edges, radial gradients, or vignette borders.
  - Render StudioObjectBadgeSvg.tsx as a bespoke, 100% original inline SVG studio vessel illustration inside a warm 72px×72px rounded-[16px] recessed stone tile (#EFECE4 border #E2DDD2): an architectural fluted matte-stoneware pour-over carafe with delicate warm stoneware highlights, subtle terracotta clay rim ring, and soft studio contact shadow — scaling subtly (0.90x / 1.00x / 1.08x) and shifting subtle glaze accent tone cleanly when toggling between 'Small', 'Studio', and 'Grand'.
  - Define the 3 clickable size/finish pills in src/content.ts: (1) 'Small' (unitPrice 68, detail '240 ml · Chalk Matte'), (2) 'Studio' (default active on load — unitPrice 94, detail '480 ml · Limestone Glaze'), and (3) 'Grand' (unitPrice 128, detail '820 ml · Smoked Stone'). Clicking any pill snaps an espresso-charcoal active detent (#1D1B18 fill, #FCFBF8 text) and smoothly updates the live subtotal and total.
  - Engineer OdometerNumber.tsx as a genuine vertical rolling mechanical digit odometer used BOTH for the central quantity stepper ('− / 2 / +', initialized to quantity = 2, range 1–99) AND for the live animated subtotal & total currency figures! Each numeric digit renders a crisp vertical 0–9 reel inside an overflow-hidden masked column that translates smoothly along translateY with cubic-bezier(0.22, 1, 0.36, 1) (260ms) so increments and decrements roll physically like a precision mechanical counter (reverting cleanly to instant crisp digits under prefers-reduced-motion).
  - Design the tactile quantity stepper pill ('− / 2 / +') with tactile circular press buttons (34px–36px inside a recessed #F2EFE8 border #DDD7CB pill, physical translate-y-[1px] + scale(0.95) press detent) flanking the rolling odometer readout, with clean min=1 boundary feedback and full keyboard +/− support.
  - Implement the collapsible inline promo code pill cleanly beneath the quantity row: starts in a sleek resting pill row ('Add promo code' + subtle clickable hint chip '[PROMO_CODE]' that expands and pre-fills or applies with one click!). Clicking expands a smooth inline horizontal tray with a crisp monospace text input (placeholder 'Enter CRAFT20') and 'Apply' button; submitting '[PROMO_CODE]' (case-insensitive 'CRAFT20') morphs cleanly into an active sage-emerald savings pill ('CRAFT20 · −20% applied' + clear '×' button), reveals a crisp animated discount line showing exact −20% savings, and rolls the live Total smoothly down; invalid codes show a gentle inline terracotta helper ('Try CRAFT20 for 20% off') with subtle shake.
  - Include a clean bottom summary block inside the card: tabular Subtotal, conditional −20% Promo Savings row, complimentary Studio Packaging row ('Included'), hairline divider, large editorial Total with rolling OdometerNumber digits, and a tactile charcoal 'Confirm Order' button that toggles cleanly into an inline quiet 'Order Reserved · Summary Ready' confirmation state without leaving the stage or submitting to any backend.
  - Build src/lib/mechanicalAudio.ts using pure Web Audio API (zero external audio files, strictly gesture-gated on first user interaction): synthesize realistic soft tactile mechanical switches — crisp filtered 18ms wood/brass detent click on +/− stepper press (slightly brighter pitch on +, deeper on −), soft ceramic tap on Small/Studio/Grand size pills, quiet crisp paper-unfold tick on opening the promo tray, and a warm two-note sage chime on applying CRAFT20 or confirming the order.
  - Keep QuantityCartCard.tsx cleanly decoupled from StageCornerChrome so the Code drawer exports a copy-ready standalone shadcn/Tailwind + React TypeScript component snippet.

## Variables
- [BRAND] — Fictional Craft Atelier Brand (default: "Loom & Kiln"). Invented ceramics or architectural homeware studio displayed above the item name.
- [PRODUCT_NAME] — Studio Object Title (default: "Fluted Stoneware Carafe"). Editorial serif product headline displayed beside the bespoke vector object badge.
- [FINISH_SUBTITLE] — Default Craft Material Note (default: "Hand-Cast Matte Stoneware"). Concise tactile material description shown under the product name.
- [PROMO_CODE] — Active 20% Off Promo Code (default: "CRAFT20"). Uppercase promotional code string that applies the −20% cart discount smoothly.
- [CURRENCY_SYMBOL] — Price Currency Prefix (default: "$"). Single currency glyph prefixed to unit price, subtotal, savings, and total.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/tactile-stepper-quantity-cart in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

## Design
### Colors
- Warm Stone Paper `#F4F2ED` — Uniform 100dvh pure solid studio stage canvas
- Alabaster Card Sheet `#FCFBF8` — Centered tactile checkout card shell and corner chrome capsule
- Recessed Clay Tray `#EFECE4` — Vector object badge tile, stepper pill track, and inactive size pills
- Pressed Paper Hairline `#E1DBD0` — 1px outer card border, divider rules, and promo input outline
- Espresso Charcoal Ink `#1C1917` — Product title, active size pill fill, odometer digits, and primary CTA (>15:1 contrast)
- Warm Umber Secondary `#6B645A` — Studio eyebrow, finish captions, subtotal labels, and promo prompt (>5.4:1 contrast)
- Kiln Terracotta Accent `#B55D3C` — Bespoke vector vessel glaze highlight, micro accent dot, and gentle validation note
- Botanical Sage Discount `#2E6F52` — Applied CRAFT20 promo pill text, −20% savings line, and order confirmation check

### Typography
- Product item title & editorial checkout total accent: Newsreader (OFL), weights 400/500/600
- Size/finish pills, promo labels, summary lines, CTA & Controls UI: Inter (OFL), weights 400/500/600
- Vertical rolling odometer digits, CRAFT20 code chip, prices & TSX code: JetBrains Mono (OFL), weights 400/500/600

### Layout & motion
- Spacing: Full-bleed 100dvh centered flexbox studio stage displaying ONE compact tactile checkout cart card (width clamp(360px, 34vw, 456px), padding 22px–24px) centered over generous #F4F2ED warm stone paper whitespace. Clear 16px–18px vertical rhythm separates the bespoke vector object row, clickable size/finish pills, vertical rolling odometer stepper row, collapsible inline promo code pill, and animated subtotal/total checkout footer, with >=40px comfortable touch targets. Mobile 390x844 spans calc(100vw - 24px) cleanly with 0px horizontal overflow. Outer bottom-right corner chrome pins strictly at 16px inset (bottom-4 right-4).
- Radius: 24px warm alabaster outer card shell with 1px pressed-paper border and soft studio shadow; 16px recessed vector object badge frame; 12px expanded inline promo tray; 9999px size/finish pills, circular stepper buttons, odometer capsule, CRAFT20 active savings pill, primary CTA, and bottom-right corner chrome capsule.
- Motion: Vertical rolling odometer stepper: 260ms cubic-bezier(0.22, 1, 0.36, 1) per-digit vertical reel slide animating both quantity (− / 2 / +) and currency totals smoothly without width jump.
- Motion: Tactile mechanical press detents: 120ms physical scale(0.95) + 1px downward press feedback on stepper buttons and Small/Studio/Grand size pills paired with synthesized Web Audio mechanical clicks.
- Motion: Collapsible promo code tray: 240ms smooth height/opacity inline reveal expanding the CRAFT20 input and morphing cleanly into a botanical sage −20% badge on apply.
- Motion: Object badge proportion shift: 280ms smooth scale & glaze accent interpolation on the bespoke SVG studio vessel when changing sizes.
- Motion: Reduced-motion compliance: under prefers-reduced-motion: reduce, odometer rolls and promo transitions update crisply without continuous motion.
- Imagery: 100% pure code bespoke inline SVG studio stoneware vessel object badge, crisp Lucide vector icons, and zero external images or CDN assets.

## Pages & Sections
### [BRAND] — Tactile Stepper Quantity Cart (`index.html`)
1. **Warm Stone Paper Pure Studio Stage** — Full-viewport uniform solid warm stone paper canvas (#F4F2ED) with zero permanent navbar, zero storefront header, zero marketing hero copy, zero sidebar, zero footer, and zero VibeFather credit text. Centers the singular Tactile Stepper Quantity Cart card cleanly.
   Layout: min-h-[100dvh] w-full bg-[#F4F2ED] flex items-center justify-center p-3 sm:p-8 overflow-x-hidden relative.
   Motion: Static uniform solid #F4F2ED studio canvas with zero viewport-wide gradients or textured edge borders.
2. **Bespoke Vector Object Header & Size/Finish Pill Selector** — Upper zone of the centered #FCFBF8 alabaster card displaying the bespoke inline SVG studio stoneware vessel badge inside a warm #EFECE4 recessed square beside '[BRAND]', Newsreader serif '[PRODUCT_NAME]', '[FINISH_SUBTITLE]', and live unit price. Directly beneath sits the clickable 3-option size/finish pill selector ('Small', 'Studio', 'Grand') with crisp dimension hints and active espresso-charcoal detent.
   Layout: flex flex-col gap-4; header flex items-center gap-3.5; size pills grid grid-cols-3 gap-2.
   Motion: 280ms SVG studio object scale & glaze shift and 140ms tactile size pill snap.
3. **Vertical Rolling Odometer Quantity Stepper & Collapsible Promo Pill** — Middle tactile row pairing the 'Quantity' label with the centered mechanical stepper pill ('− / 2 / +') driven by a true vertical rolling digit odometer drum, followed by the collapsible inline promo code pill ('Have a promo code?' + quick-fill '[PROMO_CODE]' chip) that smoothly expands an inline input + 'Apply' trigger and applies −20% with a botanical sage savings pill when '[PROMO_CODE]' is submitted.
   Layout: mt-4 pt-4 border-t border-[#E1DBD0] flex flex-col gap-3.5.
   Motion: 260ms vertical rolling odometer digit reels, 120ms physical mechanical press clicks, and 240ms smooth inline promo expansion & −20% badge morph.
4. **Live Animated Subtotal, Discount Breakdown & Confirm Footer** — Bottom checkout summary showing live animated Subtotal, conditional botanical sage −20% CRAFT20 discount row, complimentary studio packaging note, bold rolling OdometerNumber Total, and the tactile charcoal 'Confirm Order' pill button transitioning smoothly to a quiet inline confirmation pill.
   Layout: mt-4 pt-4 border-t border-[#E1DBD0] flex flex-col gap-2.5.
   Motion: 260ms synchronized rolling currency digits on Subtotal, Savings, and Total plus crisp order confirmation feedback.
5. **Corner Stage Chrome Pill, Controls & Copyable TSX Drawer (data-vf-stage-chrome)** — Pinned strictly to fixed bottom-4 right-4 (16px inset) inside an outer fixed wrapper carrying the exact HTML attribute data-vf-stage-chrome. Collapsed by default as ONE minimal alabaster capsule pill (height 38px, border #E1DBD0, bg-[#FCFBF8]/95 backdrop-blur-md) containing three triggers: Audio Mute/Unmute (Volume2/VolumeX), 'Controls' (SlidersHorizontal), and 'Code' (Code2). Clicking 'Controls' opens a refined warm stone popover allowing toggling 'Apply CRAFT20', jumping quantity presets ('Qty 1', 'Qty 2', 'Qty 10'), and 'Reset Cart'. Clicking 'Code' opens a right-edge slide-over drawer displaying a clean, copyable shadcn/Tailwind + React TypeScript snippet (QuantityCartCard.tsx) with 1-click Copy TSX.
   Layout: Outer wrapper carries data-vf-stage-chrome with fixed bottom-4 right-4 z-30; Controls popover fixed bottom-[62px] right-4 w-[296px] max-w-[calc(100vw-24px)]; Code drawer fixed inset-y-0 right-0 w-full max-w-[540px] z-50.
   Motion: 180ms popover scale-fade and 240ms Code drawer slide-over; Escape and outside-click dismiss.

## Assets
- icon: lucide-react (ISC license) installed via npm for stepper controls, promo badge, order confirmation, and corner chrome (Minus, Plus, Tag, Sparkles, Check, ShoppingBag, SlidersHorizontal, Volume2, VolumeX, Code2, Copy, RotateCcw, X).
- font: Self-hosted via @fontsource/newsreader (OFL-1.1), @fontsource/inter (OFL-1.1), and @fontsource/jetbrains-mono (OFL-1.1) imported in src/main.tsx; zero external font requests.

## Don'ts
- Do NOT omit the exact HTML attribute data-vf-stage-chrome on the outer fixed bottom-right floating corner chrome wrapper (pinned at fixed bottom-4 right-4).
- Do NOT render any permanent top navbar, e-commerce storefront header, marketing hero copy, sidebar, or page footer outside the centered quantity cart card.
- Do NOT paint viewport-wide radial gradients, textured noise edges, or dark vignettes touching the perimeter of the #F4F2ED warm stone paper stage; keep the outer viewport strictly uniform solid #F4F2ED.
- Do NOT render any 'VibeFather' or 'Template by VibeFather' credit text, badge, or link anywhere in the live UI — omit [CREDIT] rendering on this pure-stage standalone component.
- Do NOT display any calendar years (e.g. 2024, 2025, 2026) or absolute delivery dates anywhere in shipping or receipt copy.
- Do NOT draw recognizable commercial hardware or branded product silhouettes in the studio object badge; draw an original fluted stoneware carafe.
- Do NOT make external network requests, load external product photos or CDN fonts, or import external audio files; render the vector object in inline SVG, synthesize mechanical clicks via gesture-gated Web Audio API, and bundle fonts locally with Vite base: './' and build.sourcemap: false.
- Do NOT allow jumpy digit widths or horizontal overflow at 390x844 mobile or 1440x900 desktop.
- Do NOT import demo chrome inside QuantityCartCard.tsx or the exported Copy TSX snippet.

---
— Prompt by VibeFather · https://vibefather.ai/t/tactile-stepper-quantity-cart · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
