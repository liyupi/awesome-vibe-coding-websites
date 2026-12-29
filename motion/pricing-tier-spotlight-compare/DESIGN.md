---
name: "Pricing Tier Spotlight Compare"
rounded: "full"
colors:
  obsidian_luxury_ground: "#09090B"
  matte_onyx_card: "#121216"
  elevated_obsidian_gold: "#171512"
  architectural_hairline: "#27272A"
  brushed_champagne_gold: "#E5C07B"
  burnished_amber_gold: "#B88940"
  incandescent_gold_flash: "#FFF6E0"
  cascading_emerald_check: "#10B981"
  alabaster_luxury_ink: "#FAFAFA"
  muted_zinc_silver: "#A1A1AA"
typography:
  editorial_tier_prices_luxury_stage_title: { family: "Fraunces", weights: [500, 600, 700] }
  tier_names_feature_lists_ctas_popover_controls: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  tabular_rolling_digits_savings_badges_code_drawer: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Full-bleed 100vw x 100dvh deep obsidian-gold (#09090B) stage with zero page scroll and zero permanent headers/sidebars/footers. On 1440x900 desktop, a concise luxury header ([BRAND] subtle eyebrow + animated Monthly / Annual 'Save 30%' billing toggle pill) sits cleanly at upper-center above 3 horizontally balanced pricing cards (Starter $0 left, slightly elevated Pro $29 center, Team $79 right) spanning ~84% stage width with generous 24px inter-card gutters so the 3-tier comparison commands >= 82% focal dominance; on 9:16 and 390x844 mobile portrait, the billing toggle sits crisply above a tailored hero Pro card spotlight framed prominently in front with Starter ($0) and Team ($79) presented cleanly as compact flanking/stacked comparison summary strips above/below so all 3 prices remain 100% readable at >= 13px with >= 72px bottom safe clearance above the compact capsule. Single collapsed bottom-right floating capsule sits 16px inset from viewport edges (<= 40px tall)."
radius: "24px tailored architectural corners on the three pricing cards (20px on mobile); 999px full capsule on the Monthly/Annual billing toggle, 'Save 30%' emerald pill, 'Most Popular' champagne badge, primary CTA pills, and the bottom-right floating capsule; 16px on the Controls/Export popover; 10px on palette swatches, inputs, and code tabs."
---

# Pricing Tier Spotlight Compare — Design System

## Overview
A pure-stage, zero-chrome full-bleed deep obsidian-gold (#09090B) 60fps deterministic product-launch pricing reveal motion block for fictional software product [BRAND] ('Valence'). At t = 0.00s, the complete 3-tier pricing architecture—featuring a crisp Monthly / Annual ('[SAVINGS_BADGE]', 'Save 30%') billing switch perched cleanly above three sculpted dark luxury cards ([TIER_1_NAME] 'Starter' $0, centered hero [TIER_2_NAME] 'Pro' $29 with 'Most Popular' champagne badge, and [TIER_3_NAME] 'Team' $79)—stands immediately crisp, balanced, and fully readable. Across a seamless 8.0-second deterministic loop exposed via window.__vfSeek(t), the billing pill glides smoothly from Monthly to Annual ('Save 30%'), tabular odometer price digits roll silkily downward ($29 -> $20, $79 -> $55) with crisp savings micro-pills, and a warm champagne-gold Fresnel spotlight sweeps across the centered Pro card as it lifts forward with gilded rim sheen and cascading emerald checkmarks before transitioning smoothly back to t = 0.00s. On initial load, only the live 60fps pricing reveal stage occupying >= 82% focal dominance and ONE collapsed bottom-right floating capsule (<= 40px tall, carrying data-vf-stage-chrome) appear; Controls/Export popover and slide-over React/Motion, GSAP, and Plain HTML Code drawer open strictly on demand.

- Audience: SaaS founders, product marketers, design engineers, and launch filmmakers showcasing clear tiered pricing with luxury restraint and conversion energy.
- Tone: Quiet obsidian-gold luxury, architectural Swiss-minimal hierarchy, and high-converting clarity — matte obsidian cards elevated by brushed champagne gold Fresnel light and crisp emerald checkmarks.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Obsidian Luxury Ground** `#09090B` — Full-bleed 100dvh studio stage backdrop beneath the three floating pricing cards
- **Matte Onyx Card** `#121216` — Starter and Team flanking pricing tier card fill with understated matte depth
- **Elevated Obsidian Gold** `#171512` — Centered hero Pro card fill warmed delicately by the overhead champagne Fresnel spotlight
- **Architectural Hairline** `#27272A` — Crisp 1px borders on flanking cards, billing switch track, and collapsed action capsule
- **Brushed Champagne Gold** `#E5C07B` — Hero Pro card beveled rim glow, Fresnel spotlight sweep, active 'Most Popular' pill, and primary CTA sheen
- **Burnished Amber Gold** `#B88940` — Secondary warm metallic gradient stop along the lifted Pro card bevel and Fresnel light falloff
- **Incandescent Gold Flash** `#FFF6E0` — Razor-sharp specular edge gleam peak as the Fresnel beam sweeps across the Pro card rim
- **Cascading Emerald Check** `#10B981` — Crisp cascading feature checkmarks on Pro tier activation and 'Save 30%' annual discount pill glow
- **Alabaster Luxury Ink** `#FAFAFA` — High-contrast Fraunces display prices, tier names, and active billing switch text
- **Muted Zinc Silver** `#A1A1AA` — Feature list copy, per-month billing captions, and secondary Controls labels

## Typography
- **Editorial Tier Prices & Luxury Stage Title** — Fraunces (OFL), weights 500/600/700. Self-host the font files.
- **Tier Names, Feature Lists, CTAs & Popover Controls** — Plus Jakarta Sans (OFL), weights 400/500/600/700. Self-host the font files.
- **Tabular Rolling Digits, Savings Badges & Code Drawer** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Full-bleed 100vw x 100dvh deep obsidian-gold (#09090B) stage with zero page scroll and zero permanent headers/sidebars/footers. On 1440x900 desktop, a concise luxury header ([BRAND] subtle eyebrow + animated Monthly / Annual 'Save 30%' billing toggle pill) sits cleanly at upper-center above 3 horizontally balanced pricing cards (Starter $0 left, slightly elevated Pro $29 center, Team $79 right) spanning ~84% stage width with generous 24px inter-card gutters so the 3-tier comparison commands >= 82% focal dominance; on 9:16 and 390x844 mobile portrait, the billing toggle sits crisply above a tailored hero Pro card spotlight framed prominently in front with Starter ($0) and Team ($79) presented cleanly as compact flanking/stacked comparison summary strips above/below so all 3 prices remain 100% readable at >= 13px with >= 72px bottom safe clearance above the compact capsule. Single collapsed bottom-right floating capsule sits 16px inset from viewport edges (<= 40px tall).
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% procedural high-DPI HTML5 Canvas 2D luxury obsidian-gold pricing deck: deep obsidian backdrop with subtle overhead warm gallery pool, sleek animated pill billing switch with glowing 'Save 30%' emerald badge, three matte onyx cards with crisp 1px architectural borders, clipped vertical rolling tabular price drums, elevated hero Pro card with sweeping diagonal champagne-gold Fresnel rim and surface sheen, five crisp vector emerald checkmark badges, and subtle micro-grain luxury depth. Zero external photos, bitmaps, or real SaaS logos.

## Shapes
- Border radius: 24px tailored architectural corners on the three pricing cards (20px on mobile); 999px full capsule on the Monthly/Annual billing toggle, 'Save 30%' emerald pill, 'Most Popular' champagne badge, primary CTA pills, and the bottom-right floating capsule; 16px on the Controls/Export popover; 10px on palette swatches, inputs, and code tabs. (token: `full`)

## Components
- Full-Bleed Obsidian-Gold 60fps 3-Tier Pricing Reveal Stage (Fixed 100vw x 100dvh deep obsidian-gold (#09090B) container (overflow-hidden) centering the DPR-scaled HTML5 Canvas at >= 82% focal dominance across 1440x900 desktop (3 balanced side-by-side luxury tier cards) and 390x844 portrait mobile (prominent lifted Pro spotlight card paired cleanly with compact Starter $0 and Team $79 tier comparison bars so all 3 prices remain >= 13px legible with >= 72px bottom clearance above the compact capsule) and zero scroll.)
- Collapsed Bottom-Right Floating Action Capsule (Fixed bottom-4 right-4 z-30 wrapper with data-vf-stage-chrome, inline-flex items-center gap-1 h-9 sm:h-10 px-1.5 rounded-full, strictly <= 40px height and compact icon-only layout on 390x844 mobile with zero horizontal overflow.)
- On-Demand Tier Editor, Presets & Export Popover (Fixed bottom-16 right-4 z-40 dark obsidian-gold glass panel (bg-[#121216]/96 backdrop-blur-2xl border border-[#E5C07B]/22 rounded-2xl p-4 shadow-2xl) wrapped in data-vf-stage-chrome with >= 36px touch targets.)
- On-Demand Multi-Engine Slide-Over Code Drawer (Fixed inset-y-0 right-0 z-40 flex flex-col bg-[#0C0C0F]/96 backdrop-blur-2xl border-l border-[#E5C07B]/18 with sticky tab switcher header and independently scrollable JetBrains Mono code viewport.)

## Do's and Don'ts
- Don't: NO permanent top header, NO permanent sidebar, NO permanent heavy bottom timeline deck, and NO page footer on initial load; the full-bleed deep obsidian-gold (#09090B) 100dvh stage must center the 3-tier pricing reveal and billing toggle at >= 82% focal dominance with only ONE collapsed bottom-right floating capsule (<= 40px tall) tagged with data-vf-stage-chrome.
- Don't: NEVER open on blank space or unlit pricing cards during t = 0.00s–0.80s: at t = 0.00s, all three finely crafted pricing tiers (Starter $0, Pro $29, Team $79) and the Monthly/Annual ('Save 30%') toggle MUST already stand crisp, balanced, and 100% readable.
- Don't: Render ZERO 'VibeFather' or 'Template by VibeFather' strings anywhere in the UI, floating capsule, canvas, popover, or copyable code snippets (omit [CREDIT] visually in this pure motion stage), never mirror VibeFather's own pricing tiers, and never use the phrase 'Vibe Motion' anywhere.
- Don't: Never use real SaaS companies, payment processors, or trademarks (no Stripe, Linear, Vercel, Notion, Figma, Raycast, Loom, OpenAI, Anthropic), and never display any calendar dates or years anywhere.
- Don't: No backend, remote API endpoints, analytics scripts, or external HTTP requests at runtime.
- Don't: Never include external CDN URLs (no fonts.googleapis, fonts.gstatic, unpkg, jsdelivr, or cdnjs links) anywhere in index.html, TypeScript source, or the copyable React/Motion, GSAP, and Plain HTML code tabs.
- Don't: Never use href='./' or bare directory links anywhere; use button elements or href='#' only for interactive actions.
- Don't: No source maps in production builds (set build.sourcemap: false in vite.config.ts) and keep dist/ well under 20 MB.
- Don't: Never autoplay Web Audio on initial page load; initialize AudioContext strictly after an explicit user click on the Audio Mute/Unmute toggle, with zero external .mp3/.wav files.
- Don't: Never hide elements with clip-path: inset(...) paired with IntersectionObserver; guarantee zero console errors, crisp centered mobile framing at 390x844 showing all 3 tier prices legibly (>= 13px) with >= 72px bottom clearance above the compact capsule, and zero horizontal overflow.

## Motion
- Pure deterministic 60fps seamless 8.0-second cycle (480 frames, speed-scalable 0.5x–2.0x) computed strictly from elapsed seconds t via renderPricingFrame(ctx, w, h, t, config) and externally controllable via window.__vfSeek(t) so every billing toggle slide, rolling tabular price digit, Pro card elevation lift, champagne Fresnel beam angle, and emerald checkmark cascade is 100% pixel-reproducible.
- CRITICAL FRAME-0 PRESENCE (0.00s–0.80s): NEVER open on invisible cards or empty dark space! At t = 0.00s, all three finely crafted pricing tiers (Starter $0, Pro $29, Team $79) plus the Monthly / Annual ('Save 30%') switch are ALREADY standing crisp, balanced, and richly legible in full studio lighting, with a subtle warm champagne-gold rim accent already distinguishing the centered Pro card.
- Billing Switch Glide & Downward Tabular Price Roll (1.10s–2.65s): At t = 1.15s, the pill thumb glides smoothly from 'Monthly' to 'Annual' with crisp damped spring overshoot as the 'Save 30%' emerald-gold pill pulses into full luminescence; simultaneously, vertical clipped tabular odometer reels roll downward smoothly across Pro ($29 -> $20/mo) and Team ($79 -> $55/mo) while Starter ($0) holds steadily with a crisp micro-tick and strikethrough monthly anchor fades neatly beside the new annual rate.
- Champagne-Gold Fresnel Spotlight Lift & Cascading Emerald Checkmarks (2.65s–6.20s): From t = 2.65s, the centered Pro card lifts forward smoothly (+10px elevation, 1.045x scale, deepening warm floor ambient glow) as a wide diagonal Brushed Champagne Gold (#E5C07B) to Incandescent Gold Flash (#FFF6E0) Fresnel spotlight beam sweeps gracefully across its matte obsidian face and gilded 1px bevel rim; in direct sync, five Cascading Emerald Check (#10B981) badges draw and glow sequentially top-to-bottom down the Pro feature list at 120ms intervals, culminating in a warm specular gleam across the Pro CTA pill.
- Poised Showcase Hold & Seamless Reset (6.20s–8.00s): The Annual spotlight composition holds with gentle champagne rim breathing through t = 6.75s; from 6.75s–8.00s the billing switch glides gracefully back to Monthly, prices roll smoothly back to $29 / $79, and the Pro card settles cleanly to frame 0 for an invisible periodic loop. Under prefers-reduced-motion: reduce, pause deterministically at the iconic gleaming Annual spotlight frame (t = 4.60s, Annual active with 'Save 30%', Pro $20 lifted under the champagne Fresnel glow, and all 5 emerald checkmarks lit) while clicking the toggle, editing prices, scrubbing, and exports remain fully interactive.

## Imagery
100% procedural high-DPI HTML5 Canvas 2D luxury obsidian-gold pricing deck: deep obsidian backdrop with subtle overhead warm gallery pool, sleek animated pill billing switch with glowing 'Save 30%' emerald badge, three matte onyx cards with crisp 1px architectural borders, clipped vertical rolling tabular price drums, elevated hero Pro card with sweeping diagonal champagne-gold Fresnel rim and surface sheen, five crisp vector emerald checkmark badges, and subtle micro-grain luxury depth. Zero external photos, bitmaps, or real SaaS logos.

## Tone
Quiet obsidian-gold luxury, architectural Swiss-minimal hierarchy, and high-converting clarity — matte obsidian cards elevated by brushed champagne gold Fresnel light and crisp emerald checkmarks.

---
— Prompt by VibeFather · https://vibefather.ai/t/pricing-tier-spotlight-compare · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
