## PURE MINIMALIST STUDIO STAGE (HIGHEST-PRIORITY VISUAL & ARCHITECTURE DIRECTIVE)
- **Full-Viewport Pure Gallery Presentation**: On initial load (both 1440×900 desktop and 390×844 mobile), render a calm, full-bleed 100dvh canvas in pure crisp studio white (#FFFFFF) with an ultra-subtle radial ambient glow beneath the focal component.
- **Hero Focal Component Only (Zero Workbench Clutter)**: Center ONLY the single interactive component itself dead-center in the viewport at generous, sculptural hero scale (~55–68% visual dominance with abundant breathing room). Do NOT render a full-width top navigation header, do NOT render open multi-row preset/slider control panels below the stage, do NOT render an open code bar, and do NOT render any footer or "Template by VibeFather" text on the canvas.
- **Ultra-Clean Collapsible Floating Corner Pill**: Place ONE compact, refined floating translucent capsule in the bottom-right corner (`Controls` + `Code` icon buttons, <= 40px tall, collapsed by default on load). Clicking `Controls` opens a sleek floating glass popover with the unified finish/theme switcher, live parameters, and gesture-gated SFX toggle; clicking `Code` opens a sleek slide-over drawer with 1-click `Copy TSX` (self-contained React 19 + Tailwind CSS v4 code with ZERO external CDN links).
- **Drop-In Reusable Code First**: Keep the standalone component cleanly isolated in its own exported module so developers and AI agents can drop it straight into any codebase without ripping out demo scaffolding.

---

# Morphing Pricing Tier Toggle

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A standalone atomic UI component studio presenting one generously scaled, centered interactive pricing component for [BRAND]: a spring-animated Monthly / Annual / Lifetime billing cadence toggle linked to a rolling mechanical odometer price card with live savings badges, instant USD / EUR / GBP currency switching, seat scaling, subtle Web Audio tactile clicks, one unified 4-finish material bar, and a 1-click Copy TSX drawer outputting clean self-contained React + Tailwind code.

- Audience: [AUDIENCE] and frontend engineers inspecting, testing, and copying high-craft pricing primitives into React and Tailwind applications.
- Goal: Let visitors immediately feel the spring physics, rolling odometer transitions, and exact financial math of the single hero component above the fold on desktop and mobile, test finishes and currencies live, and copy clean self-contained TSX source in one click.
- Tone: Architectural, tactile, restrained, and mathematically precise — like a Swiss industrial component instrument rather than a noisy marketing page.

## Stack
- Framework: Vite 6 + React 19 + TypeScript
- Styling: Tailwind CSS 4
- Libraries: lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './', @tailwindcss/vite plugin, and build.sourcemap: false so all assets resolve relatively under static hosting with zero source maps.
  - Import @fontsource/space-grotesk (500, 600, 700), @fontsource/plus-jakarta-sans (400, 500, 600, 700), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx; never add remote font links to index.html.
  - Structure the project into at least 15 modular TypeScript source files: src/content.ts, src/types/pricing.ts, src/lib/pricingMath.ts, src/lib/themes.ts, src/lib/soundEngine.ts, src/lib/exportTsx.ts, src/hooks/useReducedMotion.ts, src/hooks/useMeasuredPill.ts, src/components/StudioHeader.tsx, src/components/FinishBar.tsx, src/components/MorphingCadenceToggle.tsx, src/components/RollingOdometer.tsx, src/components/PricingCard.tsx, src/components/ControlDock.tsx, src/components/CodeDrawer.tsx, src/components/MathReconciliationTable.tsx, src/App.tsx, src/main.tsx, and src/index.css.
  - Define CSS custom properties in src/index.css for all four studio finishes (obsidian, porcelain, forest, warm-stone) on a root [data-finish] attribute so switching the single finish bar updates canvas, card, recessed track, border, ink, and accent tokens simultaneously.
  - Include a @media (hover: none), (pointer: coarse) rule in src/index.css that hides all keyboard shortcut keycap hints (.kbd-hint) on touch devices, plus full @media (prefers-reduced-motion: reduce) fallbacks.
  - Keep every brand string, feature bullet, currency label, and default configuration in src/content.ts so swapping variables updates the entire studio and the generated Copy TSX output consistently.

## Variables
- [BRAND] — Studio / Product Brand Name (default: "Kestrel Relay"). Invented SaaS product name shown in the studio header and pricing card context.
- [PRODUCT_PLAN] — Featured Plan Name (default: "Studio Pro"). Name of the single highlighted pricing tier inside the interactive odometer card.
- [BILLING_TAGLINE] — Plan Positioning Subline (default: "Predictable billing for high-throughput event pipelines"). Concise single-line subtitle under the featured plan title.
- [PRIMARY_CTA] — Primary Card CTA Label (default: "Start Studio Pro"). Action label on the card's primary button.
- [AUDIENCE] — Target Builder Audience (default: "Engineering teams and SaaS founders"). Describes who uses the product in supporting copy.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/morphing-pricing-tier-toggle in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

## Design
### Colors
- Obsidian Stage `#0B0D12` — Default studio background canvas with ultra-subtle 28px architectural dot matrix and restrained 6% top radial lift
- Graphite Card Surface `#131722` — Primary elevated pricing card body with 1px #252C3D hairline border and delicate inset top specular highlight
- Recessed Track Well `#0D1018` — Sunken segmented pill container housing the Monthly / Annual / Lifetime switcher
- Electric Amber `#F59E0B` — Active morphing toggle highlight accent, Lifetime value glow ring, and tactile focus halo
- Signal Mint `#10B981` — Live savings pill badge (Save 25% / Save 50%), verified feature checkmarks, and cadence confirmation pulse
- Cobalt Indigo `#4F6BFF` — Primary CTA button fill (paired with #FFFFFF text) and subtle transient spring border glow on cadence change
- Crisp Chalk Ink `#F4F6FA` — Primary headings, rolling odometer numerals, and active segment labels on dark finishes
- Slate Muted Ink `#94A0B8` — Secondary descriptors, billing math footnotes, and studio metadata (>5.5:1 WCAG AA contrast)
- Studio Porcelain `#F6F7FA` — Porcelain light finish canvas paired with #FFFFFF card surface, #111827 ink, #4B5563 subtext, and #047857 deep emerald savings badge

### Typography
- Display & Odometer Numerals: Space Grotesk (OFL), weights 500/600/700
- UI Body & Feature Copy: Plus Jakarta Sans (OFL), weights 400/500/600/700
- Telemetry, Math & TSX Code: JetBrains Mono (OFL), weights 400/500/600

### Layout & motion
- Spacing: Calm studio grid centered within max-w-5xl; minimal top bar 56px tall desktop (52px mobile); hero stage centers the 460px-max-width pricing card with 24px–32px internal padding, 16px mobile outer margin, and balanced whitespace so the toggle, rolling odometer card, CTA, and 1-click Copy TSX action sit cleanly above the fold on both 1440x900 desktop and 390x844 mobile.
- Radius: Card shell 24px (rounded-3xl), recessed toggle track 999px (rounded-full) with 4px inner inset, morphing active pill 999px (dynamically pinching slightly during travel), CTA button 14px, control chips 10px, savings pills 999px.
- Motion: Morphing cadence capsule slides across measured segment bounds using spring-like cubic-bezier(0.22, 1.24, 0.36, 1) over 360ms (adjustable via Snappy 240ms / Silky 440ms / Crisp 320ms physics presets), with a brief horizontal stretch and tactile press detent (scale 0.97) on pointer down.
- Motion: Rolling mechanical odometer translates each individual 0–9 digit reel vertically inside an overflow-hidden tabular-nums mask with staggered per-column durations (320ms + 45ms per digit column from left to right) so multi-digit transitions cascade smoothly without layout shift.
- Motion: Switching billing cadence triggers a restrained 520ms radial border glow bloom around the pricing card edge in Signal Mint (Annual), Electric Amber (Lifetime), or Cobalt Indigo (Monthly) at <= 32% peak opacity.
- Motion: Savings pill cross-fades and springs vertically (translateY 6px to 0, 260ms) when changing between Monthly, Annual, and Lifetime, while never clipping or shifting the card header height.
- Motion: Synthesized Web Audio API mechanical switch click (short filtered triangle + high-pass noise transient at 18ms) on toggle press and crisp softer detent ticks on currency/seat/finish change; initialized strictly after first user gesture and controlled by a top-bar mute button.
- Motion: All motion respects prefers-reduced-motion: reduce by disabling spring overshoot, digit reel vertical travel, and ambient glow animations in favor of crisp 120ms opacity transitions.
- Imagery: 100% code-drawn architectural vector craft: custom geometric SVG emblem for [BRAND] in the header, crisp hairline grid background (CSS radial dot matrix at 3.5% opacity), refined low-opacity top studio lamp wash (<= 6% opacity — zero hard-edged gradient ribbons or giant glowing spheres), and Lucide SVG icons.

## Pages & Sections
### [BRAND] — Morphing Pricing Tier Toggle Studio (`index.html`)
1. **Minimal Studio Top Bar** — Left side displays a crisp 24px geometric SVG brand mark (interlocking twin prism nodes) beside [BRAND] and a muted mono chip reading 'Pricing Primitive'. Right side houses the ONLY theme/finish switcher on the page — a single compact 4-swatch FinishBar pill ('Obsidian' #0B0D12, 'Porcelain' #F6F7FA, 'Deep Forest' #0B1512, 'Warm Stone' #191613) with tooltips and accessible aria-pressed states — alongside a tactile Web Audio mute/unmute icon button (Volume2/VolumeX) and a primary 1-click 'Copy TSX' button that immediately copies the standalone component code and swaps to a Signal Mint 'Copied' confirmation for 1.8s.
   Layout: Sticky top bar, 56px height on desktop and 52px on mobile, max-w-5xl centered container with 16px–24px horizontal padding, subtle 1px bottom hairline divider, single horizontal row that never wraps into two cramped lines on 390px mobile (on mobile, finish swatches render as crisp 22px tactile color dots inside one compact pill so brand, finishes, mute, and Copy TSX stay aligned on one clean bar).
   Motion: Finish swatch ring slides smoothly across active selection in 220ms; Copy TSX button compresses to scale(0.96) on press and flashes a subtle mint check icon.
2. **Centered Atomic Pricing Stage** — The main above-the-fold showcase centering one generously scaled interactive component on the calm architectural stage. A concise single-line mono eyebrow ('Interactive Billing Toggle · Rolling Odometer') introduces the centered MorphingCadenceToggle with three segments: 'Monthly', 'Annual' (with an inline compact mint badge '-25%'), and 'Lifetime'. Immediately below sits the single elevated PricingCard for [PRODUCT_PLAN] ('Studio Pro' by default) featuring: (1) Card Header with plan name, [BILLING_TAGLINE], live reconciled Savings Pill ('Flexible · Cancel anytime' on Monthly, 'Save 25% · $144/yr' on Annual, 'Save 50% · 18-mo payoff' on Lifetime — scaling dynamically with currency and seat count), and an inline compact Currency Switcher ('USD $' / 'EUR €' / 'GBP £') tucked cleanly at top-right; (2) Rolling Odometer Price Display showing the currency symbol, individual vertical 0–9 digit reels formatted with tabular numerals and animated comma separators, billing cadence suffix ('/ month' for Monthly and Annual, 'one-time' for Lifetime), crossed-out baseline comparison figure ('$48' on Annual, '$1,728' 3-yr monthly equivalent on Lifetime), and exact single-line billing reconciliation ('Billed $432 annually · Saves $144 vs monthly' on Annual; 'One-time license · Pays off in 18 months' on Lifetime; 'Billed monthly · $576 annualized' on Monthly); (3) Crisp 4-item feature list tailored to [BRAND] (e.g., '2.5M verified webhook deliveries / mo', 'Sub-50ms multi-region replay queue', 'Deterministic HMAC signing & audit trails', 'Priority SLA & lifetime schema upgrades' highlighted subtly on Lifetime); and (4) Full-width tactile CTA button ([PRIMARY_CTA]) that triggers an inline confirmation bar showing the exact selected configuration ('Studio Pro · Annual · $432/yr · 1 seat selected') without navigating away or calling a backend. All prices come from one pure pricingMath.ts module with exact integer math across all currencies: USD ($48/mo, $36/mo billed $432/yr saving $144/yr = 25%, $864 Lifetime = 18-mo payback & 50% off 3-yr monthly $1,728), EUR (€44/mo, €33/mo billed €396/yr saving €132/yr = 25%, €792 Lifetime = 18-mo payback & 50% off 3-yr monthly €1,584), GBP (£40/mo, £30/mo billed £360/yr saving £120/yr = 25%, £720 Lifetime = 18-mo payback & 50% off 3-yr monthly £1,440). Seat multiplier (1, 3, or 5 seats) scales every unit and total linearly so 25% and 50% savings remain mathematically exact in every combination.
   Layout: Centered flex column taking min-h-[calc(100svh-140px)] on desktop with comfortable vertical centering and compact mobile padding (pt-4 pb-6 on 390px) so the cadence toggle, entire rolling odometer price card, CTA, and Copy TSX header button all fit cleanly above the fold at 390x844 with zero overflow. PricingCard max-width 460px on desktop, 100% width with 16px gutters on mobile.
   Motion: Morphing toggle capsule tracks exact DOM button bounds via ResizeObserver; odometer digits roll vertically per column with staggered spring easing; card border emits a refined transient radial glow pulse keyed to active cadence; keyboard shortcuts 1/2/3 switch cadences and Left/Right arrow keys move focus when inside the tablist (desktop-only keycap hints hidden on touch devices).
3. **Compact Studio Control Dock** — A sleek single-row tactile toolbar directly beneath the pricing card giving developers live playground controls without clutter: (1) Team Seats segmented micro-toggle ('1 seat', '3 seats', '5 seats') that rolls the odometer live and updates all totals; (2) Spring Physics preset pill ('Snappy', 'Silky', 'Crisp') that adjusts live CSS spring duration and overshoot variables on the toggle and odometer; (3) 'Inspect TSX' button that opens the CodeDrawer slide-over showing the clean, ready-to-paste React + TypeScript + Tailwind v4 component synchronized to the currently selected finish, currency, cadence, and physics preset. Desktop displays subtle muted .kbd-hint badges ('1–3 Cadence · C Copy TSX · M Mute') strictly hidden on touch screens.
   Layout: Centered pill dock (max-w-[540px], flex-wrap on narrow screens with comfortable 44px touch targets on mobile) resting 20px below the PricingCard inside the hero viewport on 1440x900 and neatly tucked right below the CTA on mobile.
   Motion: Buttons give a 120ms tactile detent press; switching seats or physics plays a soft synthesized Web Audio click if unmuted.
4. **Reconciled Math & Props Specification Strip** — A calm, scannable below-the-fold developer reference section containing two tidy cards side-by-side on desktop (stacked on mobile): (1) Live Billing Math Ledger — a 3-row tabular table showing exact live values for Monthly, Annual, and Lifetime in the active currency and seat count (Columns: Cadence, Effective / Mo, Total Billed, Exact Savings vs Monthly), proving 100% mathematical consistency at a glance; and (2) Component Props & Tokens Summary — concise rows documenting the exported component API (defaultCadence, currency, seats, finish, springPreset, soundEnabled, onSelectPlan) plus a secondary 'Open Code Drawer' button. Followed by a minimal white-label footer showing only [BRAND], 'MIT Component Spec', and three placeholder anchor links (href='#' for 'Pricing Math', 'Props API', 'Accessibility').
   Layout: Max-w-5xl centered section separated by subtle 1px hairline border, 2-column grid on md+ (gap-6) collapsing to single column on mobile, generous breathing room, and compact 1-row footer with zero dates or third-party credits.
   Motion: Active cadence row inside the Live Billing Math Ledger subtly highlights with a 2px accent bar and smooth background transition when toggled.
5. **Interactive Copy TSX Code Drawer** — An accessible slide-over drawer (dialog role, Escape to close, backdrop click to close) toggled by 'Inspect TSX' or a keyboard shortcut, offering two clean tabs: 'MorphingPricingCard.tsx' (complete, self-contained React + TypeScript + Tailwind CSS v4 component with zero external CDN imports, zero third-party branding, and clean CSS variables) and 'tokens.css' (the exact finish custom properties and reduced-motion rules). Includes a 1-click 'Copy Code' button with animated confirmation and a line-count / file-size badge.
   Layout: Right-aligned slide-over panel (max-w-2xl desktop, full-height bottom/side sheet on 390px mobile) with sticky drawer header, syntax-tinted JetBrains Mono scrollable code pane, and zero horizontal page bleed.
   Motion: Slides in cleanly over 260ms with cubic-bezier(0.16, 1, 0.3, 1) and fades backdrop to rgba(5, 7, 11, 0.65); respects prefers-reduced-motion.

## Assets
- icon: Install lucide-react (ISC license) for crisp 16px–20px UI icons (Check, Copy, Code2, Volume2, VolumeX, Sparkles, SlidersHorizontal, X, ArrowRight, Layers) and draw a custom 24px geometric inline SVG brand emblem for [BRAND] in StudioHeader.tsx.
- font: Self-host Space Grotesk (weights 500, 600, 700), Plus Jakarta Sans (weights 400, 500, 600, 700), and JetBrains Mono (weights 400, 500, 600) via @fontsource packages (OFL-1.1), imported in src/main.tsx with zero CDN stylesheet requests.
- image: Zero external bitmaps or stock photos needed; render the architectural dot matrix background, restrained radial studio lighting, morphing pill geometry, and odometer mask purely in local CSS and inline SVG.

## Don'ts
- Do NOT display 'VibeFather', 'Template by VibeFather', or any third-party template marketplace credit anywhere in the visible UI, header, footer, or exported TSX code (omit the optional [CREDIT] footer link so the demo stays 100% white-label for [BRAND]).
- Do NOT include any calendar dates, copyright years, release timestamps, or real-world brand names anywhere in the visible UI, sample data, or copyable TSX strings.
- Do NOT include any external CDN URLs (no fonts.googleapis.com, unpkg, jsdelivr, external images, or remote script links) in index.html, CSS, TypeScript, OR inside the copyable TSX code drawer strings.
- Do NOT render duplicate theme/dark-light switchers: provide ONLY the single unified 4-finish FinishBar in the top bar.
- Do NOT place hard-edged blue-purple gradient ribbons, loud neon streaks, or giant competing glowing background spheres behind the component; keep studio lighting calm and <= 6–8% opacity.
- Do NOT leave any financial rounding discrepancy: Monthly, Annual (exact 25% off), and Lifetime (exact 18-month payback / 50% off 3-year monthly) must reconcile 100% across USD, EUR, GBP, and 1/3/5 seats from src/lib/pricingMath.ts.
- Do NOT show keyboard shortcut keycaps (<kbd>) on touch devices: hide all .kbd-hint elements under @media (hover: none), (pointer: coarse).
- Do NOT crowd mobile 390x844 viewports with tall hero marketing prose or multi-row stacked control bars that push the pricing card or Copy TSX button below the fold.
- Do NOT use bare directory links or external URLs for placeholder navigation; use href='#' only, zero backend/API calls, zero source maps in dist/, and keep base: './' in vite.config.ts.
- Do NOT copy source code or animations from restricted UI kits (such as Aceternity UI or Tailwind Plus); implement every spring, odometer strip, and Web Audio synthesizer cleanly from scratch.

---
— Prompt by VibeFather · https://vibefather.ai/t/morphing-pricing-tier-toggle · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
