# Mobile Tear-Off Coupon Voucher Card

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build a standalone, zero-chrome Mobile Tear-Off Coupon Voucher Card UI component for [BRAND] centered on a pure solid warm ivory studio backdrop (#F6F2EA). The centerpiece is an authentic scalloped-edge letterpress voucher showcasing [OFFER_AMOUNT] on [OFFER_TITLE] with a razor-crisp vertical dashed perforation seam and twin circular notches joining a warm cotton main ticket to a burnt vermilion and brushed gold foil tear-off right stub. Dragging or clicking tears off the right claim stub with realistic paper-angle hinge rotation, subtle geometric confetti spark burst, angled 'CLAIMED' rubber ink stamp reveal, copyable [PROMO_CODE], and an instant Reset Voucher button. Includes a compact floating Controls & Code pill strictly at fixed bottom-4 right-4 tagged with data-vf-stage-chrome.

- Audience: E-commerce product designers, creative frontend engineers, and mobile web teams wanting a memorable physical-feeling voucher claim interaction without heavy graphics libraries.
- Goal: Showcase a museum-grade scalloped perforated paper voucher on a pure warm ivory zero-chrome studio stage with authentic drag-to-tear paper physics, synthesized Web Audio paper-rip feedback, ink-stamp reveal choreography, foil theme presets, and one-click TSX export.
- Tone: Artisanal letterpress warmth — cotton ivory paper, burnt vermilion ink, brushed gold foil accents, and crisp tactile perforation craft.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/fraunces (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts so dist/ runs cleanly as static files from any subpath.
  - Import @fontsource/fraunces (600, 700), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (400, 500, 600) directly in src/main.tsx.
  - Centralize ticket copy, serial code, variable bindings ([BRAND], [OFFER_AMOUNT], [OFFER_TITLE], [PROMO_CODE]), and 3 foil color presets (Vermilion & Gold, Forest & Brass, Midnight & Copper) in src/content.ts.
  - Implement the standalone reusable component in src/components/TearOffVoucherCard.tsx using razor-crisp inline SVG scalloped edge paths, twin circular perforation notches, fine paper grain texture, unified Pointer Events for realistic drag-to-tear hinge rotation and snap detachment, a geometric confetti spark burst particle layer, angled SVG 'CLAIMED' ink stamp reveal, and one-click promo code copy.
  - Synthesize authentic short filtered white-noise paper-rip sound, micro perforation ratchet ticks while dragging, and a warm rubber-stamp thump via Web Audio API in src/audio.ts (starts only after user gesture, toggleable in Controls).
  - Provide a clean copyable standalone TearOffVoucherCard.tsx source snippet in src/codeSnippet.ts for the bottom-right Code drawer.

## Variables
- [BRAND] — Fictional shop or studio issuer name (default: "Saffron Roastery"). Printed on the top letterpress strip of the voucher and inside the page <title>.
- [OFFER_AMOUNT] — Headline discount or credit figure (default: "30% OFF"). Short bold display figure anchored on the left main voucher body.
- [OFFER_TITLE] — Redeemable product or pass title (default: "Single-Origin Reserve"). Concise 2-4 word description directly beneath the discount figure.
- [PROMO_CODE] — Copyable voucher code unveiled after tearing (default: "ROAST-30K"). Short monospace alphanumeric code revealed once the stub detaches.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/mobile-tear-off-coupon-voucher-card in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

## Design
### Colors
- Warm Ivory Stage `#F6F2EA` — Pure solid full-viewport zero-chrome warm paper studio canvas backdrop
- Cotton Ticket Paper `#FFFDF8` — Main left voucher card surface, Controls popover, and crisp letterpress base
- Burnt Vermilion `#C8432A` — Right tear-off claim stub surface, bold discount headline, and CLAIMED ink stamp
- Brushed Gold Foil `#C9963B` — Fine double-rule foil borders, shimmer highlights, revealed promo badge rim, and confetti sparks
- Espresso Ink `#1C1917` — Primary ticket typography, serial barcode stripes, and high-contrast interactive controls
- Warm Stone `#78716C` — Secondary redemption terms, perforation cue copy, and serial metadata
- Parchment Hairline `#E5DDD0` — Dashed perforation seam, subtle paper rule lines, and resting code capsule border
- Deep Forest Foil `#1E4D3B` — Alternate Forest & Brass foil theme stub surface available inside Controls
- Midnight Slate Foil `#1E293B` — Alternate Midnight & Copper foil theme stub surface available inside Controls

### Typography
- Headline discount figure & editorial offer title: Fraunces (OFL), weights 600/700
- Redemption copy, action controls & popover labels: Inter (OFL), weights 400/500/600
- Serial numbers, promo code, stub label & TSX snippet: JetBrains Mono (OFL), weights 400/500/600

### Layout & motion
- Spacing: Full-viewport centered warm ivory studio stage (min-h-screen w-full bg-[#F6F2EA] flex flex-col items-center justify-center px-4 py-8 overflow-x-hidden) with ZERO outer headers, navbars, or footers. Standalone scalloped voucher card spans w-full max-w-[448px] (scaling seamlessly to 358px on 390px mobile with 0px horizontal overflow) and approximately 204px–216px height, split 70% main ticket body / 30% tear-off right stub, followed by a tidy 44px action slot 16px below for Reset Voucher and Copy Code.
- Radius: Ticket outer edges use authentic precision SVG semicircular scallops and top/bottom circular perforation notches (12px corner shoulders), revealed promo code pill 10px, CLAIMED stamp double-ring seal 12px, bottom-right Controls & Code pills 9999px, Code modal 18px.
- Motion: Real-time pointer-tracked tearing: dragging the right stub downward or outward pivots it smoothly around its top perforation hinge (0deg to 22deg rotation), opens a tactile split gap revealing tiny sawtooth paper teeth, glides a miniature scissors icon downward along the dashed seam, and emits soft Web Audio perforation ticks.
- Motion: Threshold snap (> 54% drag progress or single tap): cleanly detaches the claim stub with a realistic 480ms parabolic gravity tumble and rotation fade, triggers a filtered-noise paper-rip sound, and launches 18 geometric brushed-gold and vermilion confetti sparks from the seam.
- Motion: Rubber-stamp reveal: 120ms after detachment, the angled burnt-vermilion 'CLAIMED' ink seal slams cleanly onto the upper-right main ticket (scale 1.65 -> 1.0, opacity 0 -> 1, rotate -11deg) while the masked foil strip smoothly flips open to unveil [PROMO_CODE] ready for one-click copying.
- Motion: Reset Voucher smoothly slides and snaps the right stub back onto the perforated seam with spring elasticity and fades away the CLAIMED stamp; all motion degrades gracefully under prefers-reduced-motion.
- Imagery: 100% code-drawn SVG scalloped voucher silhouette, subtle fractalNoise paper texture, inline SVG serial barcode, distressed SVG rubber ink stamp, brushed metallic CSS sheen, and Lucide vector icons—zero external images or CDN requests.

## Pages & Sections
### [BRAND] — Mobile Tear-Off Coupon Voucher Card (`index.html`)
1. **Zero-Chrome Warm Ivory Studio Stage** — A pure solid warm ivory studio backdrop (#F6F2EA) filling the full viewport with generous tactile breathing room around the standalone paper voucher. Contains ZERO outer page header, marketing headline, description paragraph, navbar, fake phone bezel, or footer—strictly framing only the interactive tear-off coupon component centered on stage.
   Layout: Full-viewport centered flex column (min-h-screen w-full bg-[#F6F2EA] flex flex-col items-center justify-center px-4 py-8 overflow-x-hidden) fitting cleanly at 1440x900 desktop and 390x844 mobile with 0px horizontal overflow.
   Motion: Quiet warm paper canvas so all physical movement belongs solely to the hinged tear-off stub, gold confetti sparks, and ink-stamp reveal.
2. **Scalloped Perforated Tear-Off Voucher Card** — A tactile two-piece artisanal letterpress voucher (w-full max-w-[448px], ~210px tall, crisp multi-layer paper contact shadow) built with authentic scalloped vertical outer edges and twin circular top/bottom notches along the vertical dashed perforation seam separating the left main body (70%) from the right claim stub (30%). Left Main Body (#FFFDF8 cotton paper with subtle SVG paper grain and fine #C9963B brushed-gold inner border frame): displays a compact top strip with geometric emblem, [BRAND] ('Saffron Roastery'), and monospace serial 'NO. 0842-K' (strictly zero calendar dates or years); centerpiece display offer [OFFER_AMOUNT] ('30% OFF' in bold Fraunces #C8432A) and [OFFER_TITLE] ('Single-Origin Reserve'); bottom strip holding redemption note ('Single-use studio pass · No expiry') and a tactile code box that starts foil-sealed ('••••-•••• · Tear stub to reveal') and flips cleanly on tear to unveil copyable [PROMO_CODE] ('ROAST-30K') with an inline Copy button. Right Tear-Off Claim Stub (#C8432A burnt vermilion with brushed-gold #C9963B hairline framing, fine inline SVG vertical barcode stripes, rotated monospace 'TEAR TO CLAIM' cue, scalloped outer edge, and a miniature Scissors icon poised at the perforation top notch): responds to mouse/touch dragging with realistic hinge rotation, widening tooth gap, and sliding scissors progress, or single-click auto-tear. Once torn past 54%, the stub tumbles away cleanly inside safe viewport bounds, 18 geometric gold & vermilion confetti sparks burst from the seam, and a rotated double-ring burnt-vermilion 'CLAIMED' rubber ink stamp slams neatly onto the ticket.
   Layout: Centered relative w-full max-w-[448px] wrapper with generous invisible vertical room for the stub rotation and confetti particles while enforcing overflow-x-hidden on the stage so 390px mobile never scrolls horizontally.
   Motion: 1:1 drag hinge rotation, progressive scissors travel along the dashed seam, parabolic detachment tumble, 18-particle confetti burst, rubber-stamp slam, and smooth foil-to-code flip.
3. **Inline Tear Prompt & Post-Claim Reset Strip** — Directly beneath the voucher (16px gap) sits a minimalist 40px strip that adapts quietly to ticket state: while intact, displays a whisper-quiet tactile hint ('Drag right stub or click to tear') with a subtle one-click 'Tear Stub' ghost trigger for keyboard/accessibility users; once claimed, displays a warm-ink 'Copy [PROMO_CODE]' pill (switching to 'Copied!' with emerald check) alongside a crisp 'Reset Voucher' button (RotateCcw icon) that reattaches the perforated stub smoothly.
   Layout: Centered w-full max-w-[448px] h-10 mt-4 flex items-center justify-center gap-2.5.
   Motion: 180ms smooth cross-fade between intact hint and post-claim Copy/Reset pills.
4. **Floating Bottom-Right Controls & Code Pill** — Minimal warm-paper studio chrome strictly pinned to fixed bottom-4 right-4 and wrapped in a single element carrying the exact attribute data-vf-stage-chrome so thumbnail and hover-video capture automatically hides it. Contains ONLY two compact warm-ivory pills (bg-[#FFFDF8]/92 backdrop-blur-md border border-[#1C1917]/12 text-[#1C1917]): (1) 'Controls' (SlidersHorizontal icon) opening an upward warm-paper popover with Foil Theme switcher ('Vermilion & Gold' / 'Forest & Brass' / 'Midnight & Copper'), Paper Resistance toggle ('Crisp Paper' / 'Heavy Cardstock'), Web Audio paper-rip sound toggle, quick demo triggers ('Tear & Claim' / 'Reset Voucher'), and a quiet 11px [CREDIT] link tucked cleanly inside the bottom of the Controls popover; (2) 'Code' (Code2 icon) opening a clean modal showing copyable standalone TearOffVoucherCard.tsx React + TypeScript + Tailwind source with one-click Copy confirmation.
   Layout: Fixed bottom-4 right-4 z-50 flex items-center gap-2 container tagged with data-vf-stage-chrome; Controls popover and Code modal remain cleanly within 390px mobile viewport width.
   Motion: 160ms upward scale-fade popover entrance and checkmark confirmation swap on code copy.

## Assets
- icon: Installed via lucide-react (ISC): Scissors, Copy, Check, RotateCcw, Sparkles, SlidersHorizontal, Code2, X, Volume2, VolumeX, Ticket.
- font: Self-hosted OFL fonts bundled via @fontsource/fraunces, @fontsource/inter, and @fontsource/jetbrains-mono; zero external font CDN calls.

## Don'ts
- Do NOT render any outer page header, hero title, description text, navigation bar, sidebar, or visible page footer outside the standalone voucher card—keep the #F6F2EA warm ivory studio canvas 100% zero-chrome.
- Do NOT forget the exact attribute data-vf-stage-chrome on the fixed bottom-4 right-4 Controls & Code pill wrapper, and keep the optional [CREDIT] link inside the Controls popover rather than floating directly on the stage.
- Do NOT draw fake phone hardware bezels, notches, wallet app headers, or mobile OS frames around the voucher.
- Do NOT mention real coffee chains, retail stores, transit agencies, or mobile wallet brands anywhere in copy, codes, or comments.
- Do NOT print any calendar dates, expiration months/days, or years anywhere on the voucher—use timeless copy like 'Single-use studio pass · No expiry' and serial numbers like 'NO. 0842-K'.
- Do NOT allow the rotating/detaching tear-off stub or confetti particles to cause horizontal page overflow on 390x844 mobile viewports; clip outer stage overflow-x-hidden cleanly.
- Do NOT start in the already-torn claimed state on initial paint—open intact with crisp scalloped edges, twin perforation notches, scissors cue, and brushed gold foil stub so the tear-off invitation is unmistakable on first glance.
- Do NOT load external CDN fonts, images, or audio files; synthesize paper-rip and stamp audio via Web Audio API, bundle fonts via Fontsource, set base: './' and sourcemap: false in vite.config.ts, and list dependencies in ASSETS.md.

---
— Prompt by VibeFather · https://vibefather.ai/t/mobile-tear-off-coupon-voucher-card · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
