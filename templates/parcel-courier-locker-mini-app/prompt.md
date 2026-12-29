# Parcel Courier Locker Mini-App

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
An interactive mobile-first parcel delivery, smart pickup locker, and express shipping calculator mini-app for [BRAND] ([HUB_CITY]), serving recipient [RECIPIENT_NAME] at [LOCKER_STATION]. Users unlock smart locker compartments with bold tabular pickup codes, watch live multi-stop courier progress on a custom vector SVG map, inspect doorstep drop-off proof modals, and calculate shipping rates to generate instant barcode waybills.

- Audience: Apartment residents, office commuters, and online shoppers picking up or sending parcels from mobile devices, plus logistics product teams previewing the end-to-end courier flow on desktop.
- Goal: Make smart locker collection, real-time shipment tracking, doorstep verification, and express rate quoting effortless and scannable in bright daylight with zero backend dependencies.
- Tone: Calm, crisp, punctual, and precision-engineered — like modern Nordic transit signage paired with an airy frosted utility workspace.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build.sourcemap: false in vite.config.ts so static hosting under any subpath produces clean minified output without source maps.
  - Import @fontsource/space-grotesk (500, 600, 700), @fontsource/plus-jakarta-sans (400, 500, 600, 700), and @fontsource/jetbrains-mono (400, 500, 600, 700) in src/main.tsx.
  - Define frosted daylight glass tokens, locker latch spring keyframes (--ease-tactile: cubic-bezier(0.22, 1, 0.36, 1)), and prefers-reduced-motion rules in src/index.css.
  - Centralize brand metadata, locker stations, 4 initial parcels (2 ready in locker, 1 live in transit, 1 delivered with doorstep proof), vector map coordinates, shipping rate matrix, and scenario presets in src/content.ts.
  - Persist unlocked locker states, collected flags, confirmed doorstep receipts, courier stop progress, and newly booked shipments in localStorage under a brand-derived key, with a one-click Reset Demo action.
  - Synchronize hash routes (#/, #/track, #/send) with React state so tab switches and desktop scenario triggers update the URL hash cleanly.

## Variables
- [BRAND] — Courier brand name (default: "SwiftDrop Post"). Fictional parcel carrier and smart locker network name.
- [HUB_CITY] — Metro network label (default: "Seattle Metro Network"). Regional delivery network subtitle shown in the app header and waybills.
- [LOCKER_STATION] — Default locker station (default: "Station B2 · Harbor Lobby"). Smart parcel locker bank location for ready pickups.
- [RECIPIENT_NAME] — Recipient name (default: "Claire Novak"). Fictional resident name shown on pickup passes and booking forms.
- [CURRENCY] — Currency symbol (default: "$"). Currency prefix used with tabular-nums shipping rate breakdowns.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/parcel-courier-locker-mini-app in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

## Design
### Colors
- Daylight Cloud Canvas `#F7FAFD` — Primary mini-app scrollable surface and daylight interior background
- Frosted Studio Backdrop `#E6EEF7` — Desktop (>640px) outer frosted daylight stage backdrop behind the centered interactive mobile viewport and control rail
- Pure Daylight Card `#FFFFFF` — Smart locker code cards, parcel list rows, rate calculator panels, and doorstep proof modal
- Cobalt Courier Primary `#1D5BFF` — Primary CTA buttons, locker unlock trigger, active map transit route, active bottom tab highlight, and primary hero accent
- Sky Frost Tint `#EAF1FF` — Subtle frosted cobalt washes for selected size cards, QR pass badges, and station chips
- Emerald Delivered `#0F9D6E` — Unlocked bay door glow, delivered status tags, doorstep verified stamp, and secondary hero accent
- Amber Transit Signal `#D97706` — Out-for-delivery live pulse indicator, express rush tag, and storage time countdown
- Deep Slate Ink `#0F172A` — Primary headings, giant 6-digit tabular pickup codes, and WCAG AA primary text
- Cool Slate Muted `#52627A` — Sender details, parcel dimensions, relative time labels, and secondary metadata
- Frost Hairline `#DCE5F1` — 1px architectural card borders, locker grid dividers, and input strokes

### Typography
- Display Headings & Station Titles: Space Grotesk (OFL), weights 500/600/700
- UI Controls & Body Text: Plus Jakarta Sans (OFL), weights 400/500/600/700
- Pickup Codes, Waybills & Pricing: JetBrains Mono (OFL), weights 400/500/600/700

### Layout & motion
- Spacing: Crisp 4px/8px mobile layout grid: 16px screen padding, 12px card rhythm, >=44px touch targets on all unlock triggers, filters, sliders, and bottom navigation items, with 76px bottom clearance above the sticky 3-tab mobile navigation bar. On desktop (>640px), centered balanced two-column daylight stage (max-w-5xl, gap-10, 24px outer padding) placing a clean 402px x min(820px, calc(100vh - 48px)) interactive mobile viewport beside a 340px scenario & courier studio panel.
- Radius: Parcel & locker cards 20px, compact badges & status pills 9999px, inputs & parcel tier tiles 14px, modal sheets 24px, desktop interactive mobile viewport 28px with 1px #CFDCEB border and crisp daylight shadow (0 24px 60px -22px rgba(15,23,42,0.14)).
- Motion: Tapping 'Unlock Bay' triggers a 320ms tactile spring progress sweep on the button followed by a 420ms locker bay door swing-open animation in the inline SVG locker matrix and an emerald glow confirmation.
- Motion: Live transit map animates the courier marker smoothly along the SVG route path (450ms ease-out) whenever the user advances a delivery stop or switches tracked parcels.
- Motion: Shipping rate calculator updates total price and volumetric breakdown smoothly on every weight slider drag or dimension tweak with zero layout jitter.
- Motion: Doorstep photo proof modal enters with a 240ms cubic-bezier(0.22, 1, 0.36, 1) scale-fade transition over a frosted slate scrim.
- Motion: All motion respects prefers-reduced-motion: reduce by switching to crisp instant transitions and static indicators.
- Imagery: Zero external images, map tiles, or CDN requests. All visuals are precision code-drawn inline SVG artwork inside src/components/CourierArt.tsx: a clean architectural smart locker bank diagram highlighting the active compartment door, crisp deterministic SVG QR passes and barcode waybills, an editorial metropolitan vector transit map with river/roads/hub nodes/animated courier van, isometric parcel box tier diagrams, and a sunlit architectural doorstep-and-parcel delivery proof illustration.

## Pages & Sections
### [BRAND] — Smart Locker & Pickup Hub (`index.html`)
1. **Responsive Mini-App Shell & Frosted Daylight Stage** — On viewports <=640px (390x844 mobile), renders strictly edge-to-edge full-viewport native mini-app shell with fixed bottom tab bar ('Pickup', 'Track', 'Send') and zero horizontal overflow. On viewports >640px (1440x900 desktop), displays a cool frosted daylight stage (#E6EEF7 with soft sky-white radial luminosity) centering the clean 402px interactive mobile viewport (hairline border, zero fake commercial phone hardware bezel, zero notch, zero fake OS status bar) beside a 340px Scenario & Carrier Control column featuring: [BRAND] mark + [HUB_CITY] badge, 4 Scenario Quick-Switchers ('Ready in Locker', 'Live Route Map', 'Send Parcel Estimator', 'Doorstep Proof Modal'), Locker Station switcher ('Station B2 · Harbor Lobby', 'Station A4 · Cedar Atrium'), 'Simulate Courier Stop' & 'Reset Demo' quick controls, and a subtle [CREDIT] link anchored cleanly at the bottom of the desktop panel.
   Layout: Mobile <=640px: 100vw x 100dvh flex-col overflow-hidden shell with sticky top header, scrollable content well, and sticky 64px frosted bottom tab bar. Desktop >640px: min-h-screen centered flex row (gap-10) uniting the live 402px mobile viewport and the 340px frosted daylight control panel.
   Motion: Active scenario pill slides cleanly with 180ms cobalt highlight; clicking any desktop scenario button immediately switches the live route or opens the doorstep proof modal.
2. **High-Contrast Smart Locker Pickup Card & One-Tap Unlock** — Top header inside the mobile viewport displays [BRAND] in Space Grotesk 700, [LOCKER_STATION] chip, and recipient greeting for [RECIPIENT_NAME] plus an expandable tracking-number quick search input. Immediately below sits the signature Hero Smart Locker Card for parcel '#SD-8419' ('Kindred Home Goods · Ceramic Pour-Over Set · 1.4 kg'): bold emerald 'Ready for Pickup' badge, oversized high-contrast JetBrains Mono tabular pickup code '482 916' (32px tracking-widest), Locker Compartment 'Bay B-14 · Medium Door', inline scannable SVG QR code toggle, and an interactive inline SVG Locker Bank Diagram showing a 3x4 compartment wall with Bay B-14 highlighted in cobalt. Tapping the full-width cobalt 'One-Tap Unlock Bay B-14' button runs a crisp tactile unlock animation, swings Bay B-14 open in emerald with 'Bay B-14 Open — Grab Your Parcel', and reveals a 'Confirm Collected' button.
   Layout: Full-width elevated daylight card (#FFFFFF, 1px #DCE5F1 border, top 3px cobalt-to-emerald accent bar) containing split pickup-code & SVG QR block, compact SVG locker bank visualization, and >=48px full-width unlock CTA.
   Motion: Unlock triggers a brief button detent + 320ms latch release pulse, shifting the SVG compartment door open with emerald highlight and toast confirmation.
3. **Parcel Activity Feed & Status Filters** — Horizontal filter pill strip ('All 4', 'Locker Ready 2', 'In Transit 1', 'Delivered 1') over a scannable parcel list pre-populated with 4 realistic shipments: '#SD-8419' (Kindred Home Goods, Ready in Bay B-14, code '482 916', arrived 18 min ago), '#SD-8405' (Loom & Linen Studio, Ready in Bay A-06, code '739 204', arrived 2 hrs ago), '#SD-8512' (Arcadia Audio Lab, Out for Delivery · 2 stops away, ETA 14 min), and '#SD-7902' (Bramble Bookshop, Delivered to Front Door · 42 min ago, with 'Doorstep Proof' button). Tapping any Ready parcel elevates it into the Hero Locker Unlock Card; tapping an In Transit parcel routes directly to #/track; tapping Delivered opens the Doorstep Photo Proof Modal.
   Layout: Scrollable vertical card stack (10px gap) with status color dots, monospace parcel IDs, relative time metadata (zero calendar years/dates), and crisp inline action chips.
   Motion: Filter pills crossfade the parcel list smoothly; selecting a second ready parcel smoothly updates the Hero Locker Card code and active SVG locker bay.
4. **Doorstep Delivery Proof Modal** — Triggered from any delivered parcel's 'View Proof' button or desktop scenario switcher. Displays a high-craft bespoke inline SVG architectural delivery scene (sunlit matte-slate apartment entrance 'Apt 408', textured coir mat, neatly placed kraft parcel sealed with cobalt security tape, emerald 'Verified Drop-Off' corner stamp), alongside structured proof details: Waybill '#SD-7902', Delivery Location 'Front Door · Apt 408', Completed '42 min ago · 14:12', Courier 'Hannah Lin · Electric Van #12', Seal Integrity 'Intact · Tamper-Free', an interactive 'Confirm Safe Receipt' toggle button that marks the parcel verified in emerald, and a 'Flag Missing / Damaged' toggle panel with simulated support ticket feedback.
   Layout: Centered frosted modal sheet constrained cleanly inside the mobile viewport (rounded-[24px], 20px padding, 16:10 SVG proof frame, structured 2-column detail grid, pinned action row).
   Motion: Scales in gently (0.96 -> 1) over 240ms with frosted slate backdrop; closes via X button, backdrop tap, or Escape key.

### [BRAND] — Live Multi-Stop Route Map (`#/track`)
1. **Interactive Vector Transit Map & Multi-Stop Timeline** — Live tracking screen anchored on '#SD-8512' ('Arcadia Audio Lab · Studio Headphones · 0.9 kg') plus any newly booked shipments. Top half features a custom light-mode vector SVG metropolitan transit map (crisp daylight grid, subtle harbor bay curve, 4 route checkpoints: 'North Sort Hub', 'Midtown Cross-Dock', 'Harbor Dispatch', and '[LOCKER_STATION]'), a bold cobalt completed route curve, dashed remaining trajectory, animated pulsing courier van marker, and floating frosted ETA pill ('14 min away · 2 stops left · Courier Devon Park'). Includes a tactile 'Simulate Next Stop' button that advances the van along the SVG route until it arrives at the locker and automatically unlocks a fresh pickup code! Lower half shows the reverse-chronological multi-stop checkpoint timeline with tabular relative times ('14:26 · 6 min ago', '13:45 · Departed Midtown Cross-Dock', '11:10 · Sorted at North Hub' — zero calendar years/dates) and a 'Hold at Smart Locker' preference toggle.
   Layout: Split vertical view inside the mobile viewport: sticky top 230px vector SVG map frame with overlaid frosted status pill + bottom scrollable checkpoint card with vertical cobalt progress rail.
   Motion: Advancing a stop smoothly interpolates the courier van icon along the vector route over 450ms and checks off the matching milestone node.

### [BRAND] — Quick Send Parcel Calculator (`#/send`)
1. **Weight, Dimension & Express Shipping Estimator** — Fast parcel quoting and pickup booking flow inside the mobile viewport. Includes: Origin & Destination compact route block ('From: 408 Harbor Terrace' -> 'To: 880 Pinewood Ave' with quick swap button and city zone selector 'Intra-City' / 'Regional' / 'Coast-to-Coast'), 4 Package Tier tiles with custom SVG box illustrations ('Envelope', 'Small Box', 'Medium Box', 'Large Crate'), an interactive Weight Slider (0.5 kg to 20.0 kg with 0.5 kg steps and crisp JetBrains Mono weight readout), compact L x W x H cm inputs that automatically calculate volumetric weight and billable weight, 3 Service Speed cards ('Standard Ground · 2–3 days', 'Next-Morning · By 10:30', 'Same-Day Express · 3 hrs') with live dynamic fare calculation in [CURRENCY], optional 'Fragile Care (+$2.50)' and 'Signature Proof (+$1.50)' switches, and a full-width cobalt 'Book Pickup & Generate Label · $XX.XX' CTA. Submitting generates a live printable-style SVG Barcode Waybill card ('#SD-9XXX'), persists the new shipment in localStorage, and adds it straight into the active Parcel Feed.
   Layout: Scrollable daylight form with 2x2 package tier grid, tactile custom range slider, 3-column dimension row, stacked speed tier radio cards, and pinned bottom live fare summary + booking CTA.
   Motion: Fare numbers update instantaneously with subtle tabular highlight pulse; booking smoothly reveals the generated SVG barcode waybill sheet.

## Assets
- icon: Install lucide-react (ISC license) for crisp 1.75px stroke logistics icons (package, lock, unlock, map-pin, truck, qr-code, scan, clock, check-circle, shield-check, arrow-up-down, scale).
- image: Precision code-drawn inline SVG artwork inside src/components/CourierArt.tsx for the interactive 3x4 smart locker bank diagram, deterministic SVG QR passes & waybill barcodes, custom daylight vector metropolitan transit map, parcel box tier illustrations, and architectural doorstep delivery proof scene — zero external URLs.
- font: Self-hosted via @fontsource/space-grotesk, @fontsource/plus-jakarta-sans, and @fontsource/jetbrains-mono (OFL-1.1); zero external font CDNs.

## Don'ts
- Never mention any real-world courier, postal, e-commerce, or logistics company brands, or real messaging super-apps anywhere in UI, copy, code, or comments.
- Never draw a recognizable commercial smartphone hardware silhouette, camera notch, dynamic island, or fake real-world OS status bar.
- Never display calendar years (such as 2025 or 2026), copyright years, or calendar dates anywhere in the UI, waybills, checkpoint feeds, or proof modals; use relative minutes or clock times only.
- Never make external network requests: zero external map tiles, zero CDN fonts, zero external image URLs, zero backend APIs.
- Never produce horizontal overflow at 390x844 mobile or 1440x900 desktop; at <=640px the mini-app must render edge-to-edge native full-viewport without outer desktop studio framing.
- Never show an empty parcel list on load: pre-populate 4 realistic fictional shipments spanning locker-ready, in-transit, and delivered-with-proof states.
- Never output source maps in dist/ (build.sourcemap must be false) and always use relative Vite paths (base: './').
- Never use VibeFather as the courier brand or anywhere inside the site except the optional subtle [CREDIT] link.

---
— Prompt by VibeFather · https://vibefather.ai/t/parcel-courier-locker-mini-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
