# Mobile Warranty Receipt Vault App

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build [BRAND], a mobile-first electronics, appliance, and personal gear warranty and receipt vault app for [OWNER_NAME] organizing [VAULT_SPACE] with [COVERAGE_TERM] tracking and [CURRENCY_SYMBOL] resale estimates. At viewports <=640px it renders 100% edge-to-edge as a native mobile app with zero outer bezel; on desktop (>640px) it presents a clean minimalist frosted-daylight architectural mobile viewport showcase beside a synchronized vault overview rail. Core workflows include visual remaining warranty coverage progress bars filterable across Audio, Laptop, and Home gear (with an interactive Add Gear drawer), a serial-number & vector digital receipt drawer with one-tap copy, a one-tap warranty claim readiness checklist per device, and an estimated resale value summary with live Mint/Good/Fair condition math — all persisted to localStorage with zero backend calls and zero calendar dates.

- Audience: Tech enthusiasts, remote professionals, and households organizing electronics warranties, serial numbers, digital receipts, and resale equity, plus calm minimal mobile UI builders.
- Goal: Let users verify remaining warranty coverage across all personal electronics at a glance, copy serial numbers and receipts in one tap, complete a claim checklist, and track estimated resale value effortlessly.
- Tone: Calm workspace clarity and frosted-daylight minimalism: quiet Scandinavian utility, crisp tabular precision, gentle elevation, zero visual noise.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts so relative static asset paths resolve cleanly without source maps.
  - Import @fontsource/plus-jakarta-sans (500, 600, 700, 800), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (500, 600, 700) in src/main.tsx and map them in tailwind.config.ts as display, sans, and mono.
  - Centralize all brand variables ([BRAND], [VAULT_SPACE], [OWNER_NAME], [COVERAGE_TERM], [CURRENCY_SYMBOL]), 6 original fictional gear records spanning Audio, Laptop, and Home categories (each with relative months remaining, total term months, serial number, receipt code, fictional merchant, original price, base resale estimate, and claim notes), 5 claim checklist steps, and 3 resale condition grade multipliers in src/content.ts.
  - Persist the gear vault list (including user-added items), active category filter, currently inspected item ID for the receipt drawer and claim desk, per-item completed claim checklist states, care plan toggle, and selected resale condition grade (Mint/Good/Fair) in localStorage keyed by [BRAND].
  - Synchronize the 4 screens via hash routes (#/vault, #/receipts, #/claims, #/value), defaulting cleanly to #/vault when opened with no hash.

## Variables
- [BRAND] — Warranty vault app name (default: "KeepSafe Box"). Fictional personal electronics warranty and receipt vault brand shown in header and receipt stamp.
- [VAULT_SPACE] — Personal vault workspace label (default: "Personal Gear · Main Vault"). Short workspace subtitle shown in the sticky header and desktop overview rail.
- [OWNER_NAME] — Vault owner profile name (default: "Daniel Park"). Fictional vault holder name displayed on digital receipt cards and claim dossiers.
- [COVERAGE_TERM] — Default warranty care tier label (default: "24-Mo Protection"). Compact default coverage label displayed when registering new gear in the vault.
- [CURRENCY_SYMBOL] — Currency prefix symbol (default: "$"). Currency prefix used across original purchase prices and live resale equity summaries.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/mobile-warranty-receipt-vault-app in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

## Design
### Colors
- Daylight Mist Canvas `#F4F6F9` — Primary calm-workspace frosted-daylight background for the mobile canvas and desktop stage
- Frosted Paper Glass `#FFFFFF` — Clean elevated gear cards, serial receipt drawer, claim cards, and resale summary sheet (92-98% opacity)
- Porcelain Hairline `#E2E8F0` — Crisp 1px calm workspace card borders, recessed coverage progress tracks, and receipt perforation rules
- Charcoal Slate Ink `#111827` — Primary headings, gear titles, serial codes, resale totals, and WCAG AAA minimal body text
- Muted Workspace Slate `#5B6778` — Secondary store labels, relative coverage subtitles, depreciation captions, and inactive tab labels
- Calm Cobalt Focus `#2563EB` — Primary action CTAs, active tab highlight, Add Gear button, and Laptop category indicator
- Coverage Safe Emerald `#0F9D76` — Healthy warranty remaining progress bars (>30% left), verified receipt badges, and completed claim steps
- Expiring Soon Amber `#D97706` — Expiring warranty alert pills (<=30% remaining) and Home appliance renewal attention badges
- Quiet Studio Violet `#7C3AED` — Audio gear category pills, extended care badges, and delicate frosted daylight tint

### Typography
- Vault wordmark, screen headings, gear model names, and primary action buttons: Plus Jakarta Sans (OFL), weights 500/600/700/800
- Claim readiness checklist items, merchant specs, resale descriptions, and form helper text: Inter (OFL), weights 400/500/600
- Serial numbers (NB14-8842-KX9), receipt IDs (#KS-4918), months remaining, and estimated resale values: JetBrains Mono (OFL), weights 500/600/700

### Layout & motion
- Spacing: Tranquil 4px calm-workspace grid inside the 390px viewport: 16px horizontal padding, 12px vertical card spacing, 14px frosted card padding, and >=44px touch targets on every category filter pill, gear card, Add Gear button, serial copy action, claim checkbox, condition toggle, and bottom nav tab. On desktop (>640px), serene 40px breathing room centering a 410px synchronized vault overview rail and a 390px minimalist frosted architectural mobile viewport shell separated by 52px.
- Radius: 20px on frosted vault summary cards and digital receipt cards, 14px on gear warranty rows, claim steps, and resale breakdown cards, 9999px on category pills, status badges, and condition capsules, 24px top radius on the Add Gear sheet, and 34px clean outer corner radius on the desktop architectural mobile shell.
- Motion: Filtering between All, Audio, Laptop, and Home smoothly animates the active capsule and refines the gear warranty cards in 180ms.
- Motion: Opening the Serial-Number & Receipt Drawer slides the clean frosted paper receipt sheet upward with subtle elevation over 220ms.
- Motion: Tapping any warranty claim checklist row smoothly fills the Coverage Safe Emerald checkmark and updates the radial readiness ring in 200ms.
- Motion: Switching Resale Condition Grade between Mint, Good, and Fair smoothly updates estimated portfolio equity and category retention bars in 200ms.
- Motion: All sheet slides and progress transitions strictly respect prefers-reduced-motion: reduce.
- Imagery: 100% custom code-drawn calm-workspace frosted SVG artwork and Lucide icons with zero external image fetches. Includes a minimalist interlocked vault-shield emblem for [BRAND], clean vector category illustrations for Laptop, Audio, and Home appliances, a crisp SVG thermal/digital receipt header with deterministic verification barcode and stamp emblem, radial claim-readiness SVG ring, and horizontal category resale retention bar chart.

## Pages & Sections
### [BRAND] — Electronics Warranty, Receipt Vault & Resale App (`index.html`)
1. **Responsive Mobile Shell & Desktop Frosted Vault Stage** — At viewports <=640px (390x844 mobile), render [BRAND] 100% edge-to-edge filling 100vw x 100dvh with zero outer bezel, zero extra chrome, and zero horizontal overflow. At viewports >640px (1440x900 desktop), render a serene Daylight Mist stage (#EBF0F6 washed with subtle frosted daylight glass gradients and ultra-light 1px workspace grid accents) framing two synchronized columns: on the left, a minimalist Vault Overview Rail showing [BRAND]'s shield-box mark, [VAULT_SPACE], owner badge ('[OWNER_NAME] · Local Vault'), four synchronized view-switcher pills (Coverage Vault, Receipts, Claim Desk, Resale Value), three live state telemetry cards mirroring total protected gear count + expiring-soon alert count, active inspected serial code + receipt ID, and live estimated resale portfolio equity, a Reset Demo button, and a single restrained [CREDIT] link; on the right, a clean minimalist frosted-daylight architectural mobile viewport shell (390px wide, max-height 820px, crisp 1px #DCE4EE translucent border, airy daylight shadow, strictly no fake commercial smartphone notch, Dynamic Island, or hardware brand silhouette) hosting the complete interactive mobile app.
   Layout: Mobile <=640px: full-viewport flex column with sticky 58px frosted minimal header, independently scrollable view area, and fixed 68px frosted bottom tab bar. Desktop >640px: centered max-w-[980px] min-h-screen flex items-center justify-center gap-12 px-8 py-6 comfortably fitting within 1440x900.
   Motion: Desktop overview navigation pills and vault telemetry readouts mirror mobile mutations smoothly in 200ms.
2. **Sticky Frosted Vault Header & Quick Add Trigger** — Calm frosted-daylight top bar inside the mobile viewport displaying [BRAND]'s shield-box emblem, '[VAULT_SPACE]' subtitle, and a crisp Calm Cobalt '+ Add Gear' capsule button that opens a local slide-up Add Gear sheet allowing users to add new Audio, Laptop, or Home gear with original price and relative months remaining (zero calendar dates).
   Layout: 58px sticky frosted header (bg-white/90 backdrop-blur-md border-b border-[#E2E8F0]) with clean spacing and zero text wrapping at 390px.
   Motion: Crisp tactile press detent on '+ Add Gear' capsule.
3. **Visual Coverage Remaining Progress Vault (#/vault)** — Signature landing screen opening on a tranquil **Frosted Coverage Overview Card** displaying `6 Items Covered`, `1 Expiring Soon`, and live portfolio retention (`[CURRENCY_SYMBOL]3,035 Est. Resale · 71% Retained`). Directly underneath sit tactile **Category Filter Capsules** (`All · 6` pre-selected, `Laptop · 2`, `Audio · 2`, `Home · 2`). Below renders the pre-populated **Visual Warranty Progress Deck** featuring 6 original fictional devices with crisp SVG category icons, fictional merchant tags, color-coded remaining coverage progress bars, and relative duration chips (strictly ZERO calendar dates or years!): `NordBook Pro 14` (`Laptop · 16 mos left of 24-mo · 67% · Safe`), `Sonora Quiet ANC` (`Audio · 19 mos left of 24-mo · 79% · Safe`), `AeroBrew Espresso Dual` (`Home · 2 mos left of 12-mo · 17% · Renew Soon` highlighted in Expiring Amber), `LumenDesk 5K Monitor` (`Laptop · 28 mos left of 36-mo · 78% · Safe`), `VeloVac Cordless S4` (`Home · 11 mos left of 24-mo · 46% · Safe`), and `PulseMic Studio USB` (`Audio · 8 mos left of 12-mo · 67% · Safe`). Tapping any gear card opens its **Slide-Up Serial-Number & Receipt Quick Drawer** with one-tap `Copy Serial`, `Open Full Receipt ->`, and `Start Claim Checklist ->`.
   Layout: Compact 3-stat frosted summary card, horizontal category pills, stacked 12px-spaced warranty cards (rounded-[16px], p-3.5) with crisp 6px rounded progress tracks, and smooth slide-up quick drawer.
   Motion: Progress bars animate cleanly on filter change; tapping a card lifts the serial/receipt quick drawer in 220ms.
4. **Serial-Number & Digital Receipt Drawer (#/receipts)** — Dedicated proof-of-purchase hub opening with a horizontal scrollable **Gear Switcher Pill Strip** (pre-selected on `NordBook Pro 14`). Below sits a crisp minimalist **Digital Receipt & Serial Proof Sheet** featuring subtle archival top/bottom edge rules, `[BRAND] Verified Proof` emerald badge, fictional merchant (`Harbor Tech Direct`), tabular Receipt Code (`#KS-4918`), Coverage Term (`24-Month Plan · 16 mos left`), Purchase Amount (`[CURRENCY_SYMBOL]1,690`), and a highlighted **Serial Number Vault Box (`NB14-8842-KX9`)** with both a privacy mask toggle (`Show/Hide`) and one-tap **`Copy Serial`** button with clean confirmation toast. Directly beneath the serial box renders a deterministic crisp **SVG Verification Barcode**, quick proof tags (`Invoice PDF Archived`, `Box Photo Saved`, `Retailer Verified`), and a Calm Cobalt **`Open Claim Checklist for This Item ->`** CTA routing to `#/claims`.
   Layout: Horizontal item selector strip, elevated crisp white receipt proof sheet (rounded-[20px], border-[#E2E8F0]) with tabular JetBrains Mono fields, SVG barcode, and primary action button.
   Motion: Switching items smoothly refreshes receipt metadata and barcode matrix in 180ms; Copy Serial flashes an emerald check badge.
5. **One-Tap Warranty Claim Readiness Checklist (#/claims)** — Calm guided repair and warranty claim desk synced to the currently selected item (defaulting to expiring-soon `AeroBrew Espresso Dual · 2 mos left` or any user-picked item via top compact selector). Features a frosted **Claim Readiness Header Card** with an SVG radial progress ring (`3 / 5 Ready · 60%`), Care Plan toggle (`Standard 12-Mo` vs `Extended Care+`), and quick action **`Mark All Ready`**. Underneath sits the interactive **5-Step One-Tap Claim Checklist** persisted per device: `1. Verify Proof-of-Purchase Receipt (#KS-2204)` (checked), `2. Confirm Hardware Serial Code (AB2-6619-HT1)` (checked), `3. Record Symptom Note ('Steam pressure drops mid-pull')` (checked — editable inline note!), `4. Photograph Device Condition & Ports`, and `5. Pack Original Power Cord & Box Sleeve`. At the bottom sits a bold Calm Cobalt **`Copy Ready Claim Dossier`** CTA that copies a complete clean plain-text claim summary (device, serial, receipt ID, symptom note, zero dates) with a confirmation toast.
   Layout: Compact device picker, radial SVG progress summary banner, 5 tactile >=52px checklist rows with emerald check circles, editable symptom note field, and full-width Cobalt CTA.
   Motion: Checking any item smoothly sweeps the SVG readiness ring over 200ms and unlocks a 'Ready to Submit' emerald banner at 5/5.
6. **Estimated Resale Value Portfolio Summary (#/value)** — Clean financial clarity view anchored by a **Frosted Resale Equity Hero Card** displaying Total Original Value (`[CURRENCY_SYMBOL]4,300`), Live Estimated Resale Value (`[CURRENCY_SYMBOL]3,035`), and Retention Rate (`71% Value Retained`). Directly inside the card sits a tactile 3-segment **Gear Condition Selector** (`Mint +8%`, `Good · Base` pre-selected, `Fair -12%`) that recalculates portfolio totals and every item's payout immediately. Beneath sits a custom **SVG Category Resale Breakdown Bar Chart** comparing `Laptop` (`[CURRENCY_SYMBOL]1,880 · 73%`), `Home` (`[CURRENCY_SYMBOL]750 · 64%`), and `Audio` (`[CURRENCY_SYMBOL]405 · 74%`), followed by a ranked **Itemized Resale Leaderboard** listing each gear piece's original cost, live condition-adjusted resale figure, and net value delta badge, closing with a single restrained `[CREDIT]` attribution link.
   Layout: Frosted hero valuation card with 3-pill condition toggle, horizontal SVG category bar chart, ranked tabular resale rows with zero wrapping at 390px, and clean footer credit.
   Motion: Toggling Mint/Good/Fair smoothly animates the category retention bars and updates tabular currency numbers in 200ms.
7. **Calm Frosted Bottom Navigation Bar** — Fixed 4-tab serene frosted-daylight bottom navigation bar inside the mobile viewport: 'Vault', 'Receipts', 'Claims', and 'Resale', with crisp Lucide icons, active Calm Cobalt pill highlight, and a subtle Expiring Amber alert dot on 'Vault' when any item has <=30% warranty left.
   Layout: 68px fixed frosted bottom bar (bg-white/94 backdrop-blur-lg border-t border-[#E2E8F0]) with 4 equal >=44px touch targets and strict 0px horizontal overflow at 390px.
   Motion: Active Cobalt indicator capsule glides smoothly in 200ms.

## Assets
- icon: Use lucide-react (ISC license) for crisp 1.75px stroke shield-check, laptop, headphones, home, receipt, clipboard-check, trending-up, plus, copy, check, eye, eye-off, alert-circle, and x icons.
- image: Draw the [BRAND] interlocked vault-shield emblem, clean minimalist SVG category badges (Laptop, Audio, Home), deterministic SVG verification barcode on digital receipts, radial SVG claim-readiness ring, and horizontal SVG category resale retention bars purely in React/SVG code with zero external image URLs.
- font: Self-host Plus Jakarta Sans, Inter, and JetBrains Mono via @fontsource npm packages bundled directly into dist/.

## Don'ts
- Do NOT use any real consumer electronics, laptop, headphone, smartphone, or home appliance brands or real retail chain names; keep every device, merchant, and vault brand 100% fictional.
- Do NOT draw a fake commercial smartphone bezel, notch, Dynamic Island, or hardware brand silhouette on the desktop showcase container; keep desktop framing a clean minimalist frosted-daylight architectural viewport shell, and render 100% edge-to-edge with zero outer chrome at <=640px.
- Do NOT display any calendar years, calendar purchase/expiry dates, or copyright years anywhere in the UI (including inside digital receipts — use strictly relative durations like '16 mos left of 24-mo', '2 mos left', 'Purchased 8 mos ago').
- Do NOT make any external network requests, CDN font links, external image fetches, or backend API calls; bundle everything locally and persist state in localStorage.
- Do NOT emit source maps in dist/ or cause any horizontal overflow at 390x844 mobile or 1440x900 desktop.
- Do NOT mention VibeFather anywhere inside the app content other than the optional [CREDIT] attribution.

---
— Prompt by VibeFather · https://vibefather.ai/t/mobile-warranty-receipt-vault-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
