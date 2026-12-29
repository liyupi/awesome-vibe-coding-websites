---
name: "Mobile Tear-Off Coupon Voucher Card"
rounded: "full"
colors:
  warm_ivory_stage: "#F6F2EA"
  cotton_ticket_paper: "#FFFDF8"
  burnt_vermilion: "#C8432A"
  brushed_gold_foil: "#C9963B"
  espresso_ink: "#1C1917"
  warm_stone: "#78716C"
  parchment_hairline: "#E5DDD0"
  deep_forest_foil: "#1E4D3B"
  midnight_slate_foil: "#1E293B"
typography:
  headline_discount_figure_editorial_offer_title: { family: "Fraunces", weights: [600, 700] }
  redemption_copy_action_controls_popover_labels: { family: "Inter", weights: [400, 500, 600] }
  serial_numbers_promo_code_stub_label_tsx_snippet: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Full-viewport centered warm ivory studio stage (min-h-screen w-full bg-[#F6F2EA] flex flex-col items-center justify-center px-4 py-8 overflow-x-hidden) with ZERO outer headers, navbars, or footers. Standalone scalloped voucher card spans w-full max-w-[448px] (scaling seamlessly to 358px on 390px mobile with 0px horizontal overflow) and approximately 204px–216px height, split 70% main ticket body / 30% tear-off right stub, followed by a tidy 44px action slot 16px below for Reset Voucher and Copy Code."
radius: "Ticket outer edges use authentic precision SVG semicircular scallops and top/bottom circular perforation notches (12px corner shoulders), revealed promo code pill 10px, CLAIMED stamp double-ring seal 12px, bottom-right Controls & Code pills 9999px, Code modal 18px."
---

# Mobile Tear-Off Coupon Voucher Card — Design System

## Overview
Build a standalone, zero-chrome Mobile Tear-Off Coupon Voucher Card UI component for [BRAND] centered on a pure solid warm ivory studio backdrop (#F6F2EA). The centerpiece is an authentic scalloped-edge letterpress voucher showcasing [OFFER_AMOUNT] on [OFFER_TITLE] with a razor-crisp vertical dashed perforation seam and twin circular notches joining a warm cotton main ticket to a burnt vermilion and brushed gold foil tear-off right stub. Dragging or clicking tears off the right claim stub with realistic paper-angle hinge rotation, subtle geometric confetti spark burst, angled 'CLAIMED' rubber ink stamp reveal, copyable [PROMO_CODE], and an instant Reset Voucher button. Includes a compact floating Controls & Code pill strictly at fixed bottom-4 right-4 tagged with data-vf-stage-chrome.

- Audience: E-commerce product designers, creative frontend engineers, and mobile web teams wanting a memorable physical-feeling voucher claim interaction without heavy graphics libraries.
- Tone: Artisanal letterpress warmth — cotton ivory paper, burnt vermilion ink, brushed gold foil accents, and crisp tactile perforation craft.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Warm Ivory Stage** `#F6F2EA` — Pure solid full-viewport zero-chrome warm paper studio canvas backdrop
- **Cotton Ticket Paper** `#FFFDF8` — Main left voucher card surface, Controls popover, and crisp letterpress base
- **Burnt Vermilion** `#C8432A` — Right tear-off claim stub surface, bold discount headline, and CLAIMED ink stamp
- **Brushed Gold Foil** `#C9963B` — Fine double-rule foil borders, shimmer highlights, revealed promo badge rim, and confetti sparks
- **Espresso Ink** `#1C1917` — Primary ticket typography, serial barcode stripes, and high-contrast interactive controls
- **Warm Stone** `#78716C` — Secondary redemption terms, perforation cue copy, and serial metadata
- **Parchment Hairline** `#E5DDD0` — Dashed perforation seam, subtle paper rule lines, and resting code capsule border
- **Deep Forest Foil** `#1E4D3B` — Alternate Forest & Brass foil theme stub surface available inside Controls
- **Midnight Slate Foil** `#1E293B` — Alternate Midnight & Copper foil theme stub surface available inside Controls

## Typography
- **Headline discount figure & editorial offer title** — Fraunces (OFL), weights 600/700. Self-host the font files.
- **Redemption copy, action controls & popover labels** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **Serial numbers, promo code, stub label & TSX snippet** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Full-viewport centered warm ivory studio stage (min-h-screen w-full bg-[#F6F2EA] flex flex-col items-center justify-center px-4 py-8 overflow-x-hidden) with ZERO outer headers, navbars, or footers. Standalone scalloped voucher card spans w-full max-w-[448px] (scaling seamlessly to 358px on 390px mobile with 0px horizontal overflow) and approximately 204px–216px height, split 70% main ticket body / 30% tear-off right stub, followed by a tidy 44px action slot 16px below for Reset Voucher and Copy Code.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% code-drawn SVG scalloped voucher silhouette, subtle fractalNoise paper texture, inline SVG serial barcode, distressed SVG rubber ink stamp, brushed metallic CSS sheen, and Lucide vector icons—zero external images or CDN requests.

## Shapes
- Border radius: Ticket outer edges use authentic precision SVG semicircular scallops and top/bottom circular perforation notches (12px corner shoulders), revealed promo code pill 10px, CLAIMED stamp double-ring seal 12px, bottom-right Controls & Code pills 9999px, Code modal 18px. (token: `full`)

## Components
- Zero-Chrome Warm Ivory Studio Stage (Full-viewport centered flex column (min-h-screen w-full bg-[#F6F2EA] flex flex-col items-center justify-center px-4 py-8 overflow-x-hidden) fitting cleanly at 1440x900 desktop and 390x844 mobile with 0px horizontal overflow.)
- Scalloped Perforated Tear-Off Voucher Card (Centered relative w-full max-w-[448px] wrapper with generous invisible vertical room for the stub rotation and confetti particles while enforcing overflow-x-hidden on the stage so 390px mobile never scrolls horizontally.)
- Inline Tear Prompt & Post-Claim Reset Strip (Centered w-full max-w-[448px] h-10 mt-4 flex items-center justify-center gap-2.5.)
- Floating Bottom-Right Controls & Code Pill (Fixed bottom-4 right-4 z-50 flex items-center gap-2 container tagged with data-vf-stage-chrome; Controls popover and Code modal remain cleanly within 390px mobile viewport width.)

## Do's and Don'ts
- Don't: Do NOT render any outer page header, hero title, description text, navigation bar, sidebar, or visible page footer outside the standalone voucher card—keep the #F6F2EA warm ivory studio canvas 100% zero-chrome.
- Don't: Do NOT forget the exact attribute data-vf-stage-chrome on the fixed bottom-4 right-4 Controls & Code pill wrapper, and keep the optional [CREDIT] link inside the Controls popover rather than floating directly on the stage.
- Don't: Do NOT draw fake phone hardware bezels, notches, wallet app headers, or mobile OS frames around the voucher.
- Don't: Do NOT mention real coffee chains, retail stores, transit agencies, or mobile wallet brands anywhere in copy, codes, or comments.
- Don't: Do NOT print any calendar dates, expiration months/days, or years anywhere on the voucher—use timeless copy like 'Single-use studio pass · No expiry' and serial numbers like 'NO. 0842-K'.
- Don't: Do NOT allow the rotating/detaching tear-off stub or confetti particles to cause horizontal page overflow on 390x844 mobile viewports; clip outer stage overflow-x-hidden cleanly.
- Don't: Do NOT start in the already-torn claimed state on initial paint—open intact with crisp scalloped edges, twin perforation notches, scissors cue, and brushed gold foil stub so the tear-off invitation is unmistakable on first glance.
- Don't: Do NOT load external CDN fonts, images, or audio files; synthesize paper-rip and stamp audio via Web Audio API, bundle fonts via Fontsource, set base: './' and sourcemap: false in vite.config.ts, and list dependencies in ASSETS.md.

## Motion
- Real-time pointer-tracked tearing: dragging the right stub downward or outward pivots it smoothly around its top perforation hinge (0deg to 22deg rotation), opens a tactile split gap revealing tiny sawtooth paper teeth, glides a miniature scissors icon downward along the dashed seam, and emits soft Web Audio perforation ticks.
- Threshold snap (> 54% drag progress or single tap): cleanly detaches the claim stub with a realistic 480ms parabolic gravity tumble and rotation fade, triggers a filtered-noise paper-rip sound, and launches 18 geometric brushed-gold and vermilion confetti sparks from the seam.
- Rubber-stamp reveal: 120ms after detachment, the angled burnt-vermilion 'CLAIMED' ink seal slams cleanly onto the upper-right main ticket (scale 1.65 -> 1.0, opacity 0 -> 1, rotate -11deg) while the masked foil strip smoothly flips open to unveil [PROMO_CODE] ready for one-click copying.
- Reset Voucher smoothly slides and snaps the right stub back onto the perforated seam with spring elasticity and fades away the CLAIMED stamp; all motion degrades gracefully under prefers-reduced-motion.

## Imagery
100% code-drawn SVG scalloped voucher silhouette, subtle fractalNoise paper texture, inline SVG serial barcode, distressed SVG rubber ink stamp, brushed metallic CSS sheen, and Lucide vector icons—zero external images or CDN requests.

## Tone
Artisanal letterpress warmth — cotton ivory paper, burnt vermilion ink, brushed gold foil accents, and crisp tactile perforation craft.

---
— Prompt by VibeFather · https://vibefather.ai/t/mobile-tear-off-coupon-voucher-card · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
