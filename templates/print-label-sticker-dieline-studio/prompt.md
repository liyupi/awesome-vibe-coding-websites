# Print Label Sticker Dieline Studio

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build an ultra-crisp, tactile Commercial Print Label, Sticker Sheet & Prepress Dieline Studio for [BRAND] preloaded with '[PRODUCT_NAME]' ('[FORMAT_LABEL]', [CURRENCY]). Styled like a precision print-house proofing desk in warm archival grey-linen (`#EFECE6`), pressroom charcoal (`#171716`), prepress dieline magenta (`#E11D74`), metallic gold foil (`#C49A45`), and cyan registration marks, it combines three deeply interconnected prepress views: (1) Precision Vector Label & Sticker Composer (mm/inch rulers, 3mm red bleed guide, green safe zone, magenta kiss-cut/die-cut contour, crop marks & CMYK registration crosshairs; click-to-edit brand wordmark, product title, tasting/spec notes, net weight, origin seal, color palette, substrate texture — Uncoated Cotton, Kraft Paper, Matte Vinyl, Brushed Metallic, Clear Film — corner radius & die-cut silhouette, plus a genuine **Code128 Barcode & Matrix QR Code** live generator bound to editable SKU/URL strings!); (2) Prepress Separation & Foil Proof Inspector (toggle individual print plates: `Composite Proof`, `CMYK Ink Only`, `Magenta Die-Cut Path`, `Gold Hot-Foil Mask`, `Spot-UV Gloss Plate`, with realistic metallic foil shimmer reflection in Proof Mode and live Ink Coverage % + Prepress Preflight Checks verifying bleed, min font pt, and barcode quiet zone!); and (3) **Gang-Run Press Sheet Imposition & Print Quote Studio** (automatically nests your exact label dimensions onto selectable press sheets — `SRA3 320×450mm`, `12×18 in Digital`, `Roll 330mm Flexo` — allowing gap/gutter & rotation optimization while visualizing every nested copy live with exact `Labels/Sheet`, `Material Yield %`, `Waste %`, and a live volume Print Quote Calculator from `250` to `50,000` labels across substrate, hot-foil, and spot-UV options!). Preloaded with 5 museum-grade CPG label/sticker templates, 50-step Undo/Redo, and true offline exports (press-ready multi-group `.svg` with separate `#art`, `#dieline`, `#foil`, `#bleed` SVG layers!, 2x High-DPI `.png` proof, Imposition Sheet `.svg`, JSON project save/load, and `@media print` Press Proof PDF).

- Audience: Packaging designers, CPG/coffee/cosmetics founders, indie sticker makers, and commercial digital print studios.
- Goal: Deliver a genuine prepress-accurate label & dieline workbench with gorgeous tactile craft on frame 1 and immediately usable layered SVG/PNG/quote outputs.
- Tone: Tactile printmaker precision meets Swiss editorial packaging craft: sharp crop marks, warm substrates, zero gimmicks.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/cormorant-garamond (OFL-1.1), @fontsource/space-grotesk (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build: { sourcemap: false }.
  - Bundle pure-Latin @fontsource/cormorant-garamond (500, 600, 700), @fontsource/space-grotesk (500, 600, 700), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (400, 500) locally in src/main.tsx.
  - Architect 13+ modular TypeScript files across src/engine/ (barcodeQr.ts generating real Code128B bar sequences & deterministic Reed-Solomon-structured Version-2 QR matrix SVGs, imposition.ts computing optimal 0°/90° gang-run press-sheet packing count, sheet yield %, waste %, and multi-tier print pricing, preflight.ts checking 3mm bleed, barcode quiet zone, min 6pt type & foil stroke width), src/presets/ (labels.ts with 5 richly authored CPG label & sticker sheet designs with distinct silhouettes: Rounded Coffee Bag, Arch Cosmetic Bottle, 6-Sticker Kiss-Cut Vinyl Sheet, Scalloped Estate Olive Oil, Circular Tamper Seal), src/store/ (labelStore.ts with 50-step undo/redo & localStorage), src/components/ (TopBar.tsx, PresetSubstrateRail.tsx, LabelProofCanvas.tsx, ImpositionSheetView.tsx, InspectorPreflightPanel.tsx), and src/exporters/ (exportLabel.ts).
  - In LabelProofCanvas.tsx, render crisp millimeter rulers, CMYK registration marks, optional 3mm bleed border, safe-zone hairline, magenta die-cut contour, gold metallic foil sheen overlay, and live interactive SVG rendering of all label copy, seals, custom vector ornament, and live Code128/QR codes.
  - In src/exporters/exportLabel.ts, export a genuinely structured press-ready `.svg` with explicit `<g id="layer-bleed">`, `<g id="layer-artwork">`, `<g id="layer-foil-mask">`, and `<g id="layer-dieline-magenta">` layers plus clean 2x Canvas PNG rendering and `@media print` Press Approval Sheet.
  - Verify thoroughly in Playwright at 1440x900, 1920x1080, 390x844 mobile, and prefers-reduced-motion across all 5 CPG templates, Separation Plate toggles, Barcode/QR text editing, Gang-Run Imposition view, Quote slider, and SVG/PNG exports with zero console errors.

## Variables
- [BRAND] — Print studio name (default: "PressCut"). Invented print & packaging studio tool name
- [PRODUCT_NAME] — Default label product name (default: "Kivu Washed Bourbon"). Main headline printed on the default label
- [FORMAT_LABEL] — Label size & die badge (default: "90 × 125 mm · Rounded Die"). Physical print dimensions badge
- [CURRENCY] — Quote currency code (default: "USD"). Currency for print run pricing calculator
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/print-label-sticker-dieline-studio in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/print-label-sticker-dieline-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/print-label-sticker-dieline-studio · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
