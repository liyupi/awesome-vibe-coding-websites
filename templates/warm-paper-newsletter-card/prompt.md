# Warm Paper Newsletter Card

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A Pure Studio Stage standalone UI component for [BRAND] centered on a uniform pure warm linen parchment solid canvas (#F5F1E8) with zero permanent headers, navbars, hero marketing copy, sidebars, or footers. Presents ONE high-conversion editorial newsletter subscription card resting on tactile ivory cotton stationery (#FCFBF7) with a handcrafted terracotta wax-seal SVG accent (#C2593F), refined serif heading '[NEWSLETTER_TITLE]', 3 selectable frequency/topic chips ('Weekly Essay', 'Design Tokens', 'Case Notes' — 2 selected by default so the state reads rich immediately), a smooth interactive email input with real-time format validation feedback (plus a subtle clickable sample-email helper pill so visitors can test in one click), and a gratifying stamped-envelope wax-seal confirmation animation upon submit displaying the embossed terracotta seal, subscribed email, active topics, and a clean 'Reset' button to replay — paired with soft gesture-gated Web Audio paper-stamp acoustics. Mute toggle, Controls popover (Wax Seal Motif style, Instant Sample Fill, Reset Card), and copyable shadcn/Tailwind + React TypeScript Code drawer sit neatly inside ONE collapsed bottom-right floating corner capsule carrying data-vf-stage-chrome on its outer fixed wrapper.

- Audience: Independent writers, design studios, editorial publications, and SaaS marketers seeking a high-conversion warm paper newsletter signup card in React and Tailwind CSS.
- Goal: Present one heirloom-quality editorial newsletter card centered on a pure #F5F1E8 warm linen stage where toggling topic chips, entering an email with live format validation, and triggering the terracotta wax-seal stamped confirmation with soft paper-stamp audio feels personal, memorable, and conversion-ready.
- Tone: Warm linen stationery craft, refined editorial minimalism, terracotta wax-seal warmth, and tactile print restraint.

## Stack
- Framework: Vite 6 + React 19 + TypeScript
- Styling: Tailwind CSS 4
- Libraries: react (MIT), react-dom (MIT), lucide-react (ISC), tailwindcss (MIT), @tailwindcss/vite (MIT), @fontsource/cormorant-garamond (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/ibm-plex-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './', plugins: [react(), tailwindcss()], and build: { sourcemap: false }.
  - Import self-hosted @fontsource/cormorant-garamond (500, 600, 700), @fontsource/inter (400, 500, 600), and @fontsource/ibm-plex-mono (400, 500) in src/main.tsx; zero external CDN links.
  - Structure into clean modular files: src/content.ts, src/types/newsletter.ts, src/lib/paperAudio.ts, src/lib/exportTsx.ts, src/hooks/useReducedMotion.ts, src/components/WaxSealEmblem.tsx, src/components/StampedConfirmationView.tsx, src/components/WarmPaperNewsletterCard.tsx, src/components/StageCornerChrome.tsx, src/components/ControlsPopover.tsx, src/components/CodeDrawer.tsx, src/App.tsx, src/main.tsx, and src/index.css.
  - CRITICAL: Pin the outer bottom-right floating corner chrome container (holding the Mute toggle, Controls trigger/popover, and Code drawer trigger/slide-over) at fixed bottom-4 right-4 (16px inset) and ALWAYS put the exact HTML attribute data-vf-stage-chrome on that outer fixed wrapper so thumbnails and hover videos cleanly hide corner chrome while keeping it 100% interactive in the live demo.
  - Keep the outer 100dvh studio canvas strictly pure uniform solid #F5F1E8 with zero viewport-wide paper grain borders, drop-shadow vignettes, or edge gradients.
  - Craft src/components/WaxSealEmblem.tsx as an original, organically sculpted terracotta wax-seal SVG medallion (#C2593F base with deep kiln shadow rim #9B3F28, subtle specular highlight rim #DC7D65, inner debossed ring, and minimal geometric monogram crest — zero trademarks). Display a tasteful compact 44px terracotta wax seal in the card's top-right corner during the form state, and expand it into a gratifying centerpiece 64px stamped wax seal locking an SVG stationery envelope flap during the confirmation state.
  - Include the 3 selectable frequency/topic chips directly inside the card: 'Weekly Essay' (cadence 'Sundays', active by default), 'Design Tokens' (cadence 'Bi-weekly', active by default), and 'Case Notes' (cadence 'Monthly', toggleable). At least one chip remains active (or graceful hint if all unchecked), and clicking any chip smoothly transitions its warm terracotta border/tint (`#C2593F` / `#FAF0EC`) with a tiny crisp paper-flick audio tick.
  - Implement smooth real-time email format validation on the input (`name@domain.tld`): neutral calm ink when empty, gentle terracotta outline + concise whisper note ('Enter a full email address') only after blur or incomplete attempt, and crisp sage-green check dot (`#3F6A52`) the moment a valid address is typed. Include a super subtle clickable quick-fill hint pill ('Try clare@monograph.studio') directly under the field so users and reviewers can test the wax-seal confirmation animation with one click (zero backend submission!).
  - On submit of a valid email, transition smoothly inside the SAME card footprint (no jarring layout jump!) into `StampedConfirmationView.tsx`: an SVG geometric stationery envelope flap closes downward gently over a warm cream letter slip while the sculpted terracotta `#C2593F` wax seal stamps down with a tactile spring overshoot (`scale 1.32 -> 0.96 -> 1.0` over 380ms) paired with a soft Web Audio paper-slide + muted wax-stamp thump. Display the confirmation heading ('Sealed for delivery'), subscribed email, selected topic pills, and a crisp 'Edit or reset' button to smoothly return to the subscription form.
  - Build src/lib/paperAudio.ts using pure Web Audio API (zero external audio files, strictly gesture-gated on first user interaction): synthesize a subtle crisp stationery-card click (bandpass-filtered short pink noise burst 18ms at 1800Hz) on topic chip toggles, and a warm two-part envelope-seal sound on submit (a gentle 90ms filtered paper fold swoosh followed 70ms later by a soft damped 140Hz terracotta wax-stamp thud).
  - Keep WarmPaperNewsletterCard.tsx cleanly decoupled from StageCornerChrome so the Code drawer exports a copy-ready standalone shadcn/Tailwind + React TypeScript snippet with 1-click Copy TSX.

## Variables
- [BRAND] — Fictional Editorial Publication Name (default: "Loom & Margin"). Invented independent press name used in the document title, card eyebrow, and exported TSX header.
- [NEWSLETTER_TITLE] — Newsletter Card Heading (default: "The Quiet Craft Dispatch"). Refined Cormorant Garamond serif headline at the top of the warm paper card.
- [DISPATCH_TAG] — Stationery Edition Tag (default: "LETTER NO. 18 · FREE"). Compact monospace stationery cadence note (zero calendar years).
- [CTA_LABEL] — Subscribe Action Button Copy (default: "Subscribe"). Primary terracotta button copy beside the email input.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/warm-paper-newsletter-card in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

## Design
### Colors
- Warm Linen Parchment `#F5F1E8` — Default uniform 100dvh pure solid studio stage canvas
- Cotton Rag Ivory `#FCFBF7` — Centered editorial stationery newsletter card and corner chrome capsule
- Pressed Flax Well `#F1ECE1` — Email input field fill, inactive topic chips, and envelope inner lining
- Deckle Hairline `#DFD7C8` — 1px stationery card border, editorial rule dividers, and input borders
- Espresso Letterpress Ink `#211B17` — Editorial serif heading, input text, and active chip copy (>14:1 contrast)
- Warm Umber Secondary `#6B5F54` — Subhead copy, reader cadence note, placeholders, and helper captions (>5.5:1 contrast)
- Terracotta Wax Seal `#C2593F` — Signature wax-seal SVG emblem, primary Subscribe CTA, active chip borders, and focus accent
- Kiln Seal Shadow `#9B3F28` — Wax-seal debossed rim depth and primary CTA hover shade
- Terracotta Blush Tint `#FAF0EC` — Soft warm fill inside selected frequency/topic chips
- Botanical Sage Valid `#3F6A52` — Real-time valid email indicator dot and quiet verified status cue

### Typography
- Newsletter editorial headline & sealed confirmation title: Cormorant Garamond (OFL), weights 500/600/700
- Topic chips, email input, Subscribe CTA & Controls UI: Inter (OFL), weights 400/500/600
- Letter number tag, reader count cadence, sample address & TSX code: IBM Plex Mono (OFL), weights 400/500

### Layout & motion
- Spacing: Full-bleed 100dvh centered flexbox studio stage presenting ONE heirloom warm paper newsletter card over generous #F5F1E8 linen parchment whitespace. Desktop card width clamp(440px, 40vw, 520px) with 28px stationery padding, subtle inner letterpress border frame, balanced top header paired with the 44px terracotta wax seal, 3 tactile topic chips with 8px gap, crisp inline email + Subscribe form row (>=46px touch height), and quiet cadence footer. Mobile 390x844 spans calc(100vw - 24px) with stacked full-width Subscribe button, wrapping chips, and 0px horizontal overflow. Outer bottom-right corner chrome pins strictly at 16px inset (bottom-4 right-4).
- Radius: 18px warm stationery card shell with 1px deckle hairline and whisper-soft warm gallery elevation shadow; 10px email input field and Subscribe CTA; 9999px selectable topic chips and bottom-right corner chrome capsule.
- Motion: Topic chip toggle: 180ms smooth terracotta tint & hairline transition paired with subtle crisp stationery audio tick.
- Motion: Real-time email validation: calm 160ms sage-green check badge reveal as soon as email format validates.
- Motion: Stamped-envelope wax-seal confirmation: upon submit, the SVG stationery flap folds smoothly over 280ms while the terracotta wax seal stamps onto the center with a 380ms physical spring overshoot (scale 1.32 -> 0.96 -> 1.0) and soft Web Audio paper-stamp thump.
- Motion: Reduced-motion compliance: under prefers-reduced-motion: reduce, form-to-confirmed swap renders cleanly without seal bounce or flap rotation.
- Imagery: 100% pure code custom terracotta wax-seal SVG medallion, geometric SVG envelope flap illustration, letterpress rules, and Lucide vector icons — zero external images or CDN requests.

## Pages & Sections
### [BRAND] — Warm Paper Newsletter Card (`index.html`)
1. **Warm Linen Parchment Studio Stage** — Full-viewport uniform solid warm linen parchment canvas (#F5F1E8) with zero permanent navbar, zero marketing hero copy, zero sidebar, zero footer, and zero VibeFather credit text. Centers the singular Warm Paper Newsletter Card gracefully with generous gallery whitespace.
   Layout: min-h-[100dvh] w-full bg-[#F5F1E8] flex items-center justify-center p-3 sm:p-8 overflow-x-hidden relative.
   Motion: Static uniform solid #F5F1E8 warm linen backdrop with zero edge textures or vignettes.
2. **Editorial Stationery Header & Terracotta Wax Seal** — Upper band inside the #FCFBF7 cotton-rag card pairing monospace '[BRAND] · [DISPATCH_TAG]' eyebrow, refined Cormorant Garamond serif title '[NEWSLETTER_TITLE]', and a crisp 2-line editorial invitation ('Notes on tactile interfaces, timeless type systems, and slow software — read by 14,800 makers.') alongside the handcrafted 44px terracotta `#C2593F` SVG wax-seal medallion.
   Layout: flex items-start justify-between gap-4 pb-5 border-b border-[#DFD7C8].
   Motion: Subtle hover tilt (3deg) on the embossed terracotta wax seal.
3. **Selectable Frequency & Topic Chips** — Interactive mid-card selector row labeled 'Choose your dispatches' displaying 3 tactile stationery chips: 'Weekly Essay' (checked by default), 'Design Tokens' (checked by default), and 'Case Notes' (toggleable). Selected chips illuminate with terracotta `#C2593F` border, warm blush fill `#FAF0EC`, and a fine check mark.
   Layout: my-5 flex flex-col gap-2.5; chips flex flex-wrap gap-2.
   Motion: 180ms smooth blush tint transition and subtle gesture-gated Web Audio paper click.
4. **Live-Validated Email Field & Stamped-Envelope Confirmation State** — Lower conversion zone hosting the smooth email input (with real-time format check dot in botanical sage `#3F6A52`, subtle error whisper only when invalid after touch, and a quiet one-click sample pill 'Try clare@monograph.studio') paired with the terracotta '[CTA_LABEL]' button. Submitting smoothly replaces the form inside the same stationery footprint with the stamped-envelope confirmation view: closed SVG linen envelope flap sealed by the stamped terracotta wax crest, confirmation headline, subscribed email + topics summary, and a crisp 'Reset form' button.
   Layout: flex flex-col gap-2.5; input+CTA flex flex-col sm:flex-row gap-2.5.
   Motion: 280ms SVG envelope flap fold + 380ms terracotta wax-seal spring stamp + soft Web Audio paper-stamp sound.
5. **Corner Stage Chrome Pill, Controls & Copyable TSX Drawer (data-vf-stage-chrome)** — Pinned strictly to fixed bottom-4 right-4 (16px inset) inside an outer fixed wrapper carrying the exact HTML attribute data-vf-stage-chrome. Collapsed by default as ONE minimal cotton-ivory capsule pill (height 38px, border #DFD7C8, bg-[#FCFBF7]/95 backdrop-blur-md) containing three triggers: Audio Mute/Unmute (Volume2/VolumeX), 'Controls' (SlidersHorizontal), and 'Code' (Code2). Clicking 'Controls' opens a refined stationery popover letting users toggle 'Preview Stamped State', choose Wax Seal Crest ('Monogram' / 'Botanical' / 'Star'), or 'Reset Card'. Clicking 'Code' slides open a right-edge drawer displaying a clean, copyable shadcn/Tailwind + React TypeScript snippet (WarmPaperNewsletterCard.tsx) with 1-click Copy TSX.
   Layout: Outer wrapper carries data-vf-stage-chrome with fixed bottom-4 right-4 z-30; Controls popover fixed bottom-[62px] right-4 w-[296px] max-w-[calc(100vw-24px)]; Code drawer fixed inset-y-0 right-0 w-full max-w-[540px] z-50.
   Motion: 180ms popover scale-fade and 240ms Code drawer slide-over; Escape and outside-click dismiss.

## Assets
- icon: lucide-react (ISC license) installed via npm for check marks, mail cue, reset, audio mute, and corner chrome (Check, Mail, Sparkles, RotateCcw, Volume2, VolumeX, SlidersHorizontal, Code2, Copy, X, ArrowRight).
- font: Self-hosted via @fontsource/cormorant-garamond (OFL-1.1), @fontsource/inter (OFL-1.1), and @fontsource/ibm-plex-mono (OFL-1.1) imported in src/main.tsx; zero external font requests.

## Don'ts
- Do NOT omit the exact HTML attribute data-vf-stage-chrome on the outer fixed bottom-right floating corner chrome wrapper (pinned at fixed bottom-4 right-4).
- Do NOT render any permanent top navbar, publication masthead, marketing hero copy, sidebar, or page footer outside the centered Warm Paper Newsletter Card.
- Do NOT paint viewport-wide paper grain borders, coffee stains, or dark vignettes touching the perimeter of the #F5F1E8 warm linen canvas; keep the outer viewport strictly uniform solid #F5F1E8.
- Do NOT render any 'VibeFather' or 'Template by VibeFather' credit text, badge, or link anywhere in the live UI — omit [CREDIT] rendering on this pure-stage standalone component.
- Do NOT display any calendar years (e.g. 2024, 2025, 2026) or absolute dates anywhere on the stationery card.
- Do NOT submit forms to any external backend or third-party newsletter endpoint; handle subscription state 100% locally in React.
- Do NOT load external audio files, images, CDN fonts, or external network requests; synthesize soft paper-stamp acoustics strictly via gesture-gated Web Audio API and bundle fonts locally with Vite base: './' and build.sourcemap: false.
- Do NOT allow horizontal overflow or clipped buttons at 390x844 mobile or 1440x900 desktop.
- Do NOT import demo chrome inside WarmPaperNewsletterCard.tsx or the exported Copy TSX snippet.

---
— Prompt by VibeFather · https://vibefather.ai/t/warm-paper-newsletter-card · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
