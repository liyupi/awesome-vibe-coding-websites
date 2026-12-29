# Pricing Tier Spotlight Compare

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A pure-stage, zero-chrome full-bleed deep obsidian-gold (#09090B) 60fps deterministic product-launch pricing reveal motion block for fictional software product [BRAND] ('Valence'). At t = 0.00s, the complete 3-tier pricing architecture—featuring a crisp Monthly / Annual ('[SAVINGS_BADGE]', 'Save 30%') billing switch perched cleanly above three sculpted dark luxury cards ([TIER_1_NAME] 'Starter' $0, centered hero [TIER_2_NAME] 'Pro' $29 with 'Most Popular' champagne badge, and [TIER_3_NAME] 'Team' $79)—stands immediately crisp, balanced, and fully readable. Across a seamless 8.0-second deterministic loop exposed via window.__vfSeek(t), the billing pill glides smoothly from Monthly to Annual ('Save 30%'), tabular odometer price digits roll silkily downward ($29 -> $20, $79 -> $55) with crisp savings micro-pills, and a warm champagne-gold Fresnel spotlight sweeps across the centered Pro card as it lifts forward with gilded rim sheen and cascading emerald checkmarks before transitioning smoothly back to t = 0.00s. On initial load, only the live 60fps pricing reveal stage occupying >= 82% focal dominance and ONE collapsed bottom-right floating capsule (<= 40px tall, carrying data-vf-stage-chrome) appear; Controls/Export popover and slide-over React/Motion, GSAP, and Plain HTML Code drawer open strictly on demand.

- Audience: SaaS founders, product marketers, design engineers, and launch filmmakers showcasing clear tiered pricing with luxury restraint and conversion energy.
- Goal: Deliver a museum-minimal, high-converting 60fps obsidian-gold 3-tier pricing reveal right from t = 0.00s with deterministic window.__vfSeek(t) seeking, smooth Monthly-to-Annual ('Save 30%') toggle animation, rolling downward price digits, warm champagne-gold Fresnel spotlight lift on the centered Pro tier, cascading emerald checkmarks, gesture-gated subtle shimmer Web Audio SFX with mute toggle, live tier and price editing, 3 pricing presets, 4 dark luxury palettes, offline 60fps WebM and 2x PNG export, and zero-CDN React/Motion, GSAP, and Plain HTML code tabs.
- Tone: Quiet obsidian-gold luxury, architectural Swiss-minimal hierarchy, and high-converting clarity — matte obsidian cards elevated by brushed champagne gold Fresnel light and crisp emerald checkmarks.

## Stack
- Framework: Vite 6 + React 19 + TypeScript
- Styling: Tailwind CSS 4
- Libraries: lucide-react (ISC), @tailwindcss/vite (MIT), @fontsource/fraunces (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './', plugins: [react(), tailwindcss()], and build: { sourcemap: false, target: 'es2020', outDir: 'dist' } so dist/ deploys cleanly as static files with relative paths.
  - Import self-hosted Fontsource faces in src/main.tsx (@fontsource/fraunces/500.css, 600.css, 700.css; @fontsource/plus-jakarta-sans/400.css, 500.css, 600.css, 700.css; @fontsource/jetbrains-mono/400.css, 500.css, 600.css) and configure serif, sans, and mono font tokens in src/index.css via @theme. Explicitly await document.fonts.ready before painting Canvas 2D tabular prices and headings and immediately repaint once ready so frame 0 renders crisp luxury typography.
  - Organize the project into clean modular TypeScript/TSX files: src/main.tsx, src/App.tsx, src/content.ts, src/types/pricing.ts, src/engine/easing.ts, src/engine/priceRollMath.ts, src/engine/canvasRenderer.ts, src/engine/layers/obsidianStageLayer.ts, src/engine/layers/billingToggleLayer.ts, src/engine/layers/pricingDeckLayer.ts, src/engine/layers/fresnelSpotlightLayer.ts, src/audio/goldShimmerSfx.ts, src/export/exporter.ts, src/export/codeGenerators.ts, src/components/PricingStage.tsx, src/components/FloatingActionCapsule.tsx, src/components/ControlsPopover.tsx, and src/components/CodeDrawer.tsx.
  - Implement a pure deterministic time engine renderPricingFrame(ctx, width, height, elapsedSec, config) driven solely by elapsed seconds t in [0, 8.0) (480 frames = 8.0s seamless loop at 60fps, speed-scalable 0.5x–2.0x) computing smooth Monthly-to-Annual switch kinematics, per-digit vertical rolling tabular prices ($0 -> $0, $29 -> $20, $79 -> $55 dynamically derived from monthly price and discount percent), centered Pro card 3D scale/elevation lift, diagonal champagne-gold Fresnel edge lighting & soft radial spotlight pool, and staggered emerald checkmark ignition, and expose window.__vfSeek = (t: number) => void, window.__vfDuration = 8.0, and window.__vfPlay = () => void on window.
  - Centralize all default variables ([BRAND], [TIER_1_NAME], [TIER_2_NAME], [TIER_3_NAME], [SAVINGS_BADGE]), default monthly prices ($0, $29, $79) and annual discount (30%), concise fictional tier feature bullets, 3 curated pricing presets ('SaaS Core $0/$29/$79', 'AI Workspace $0/$39/$99', 'Design Suite $12/$35/$89'), 4 dark luxury palettes (Obsidian Gold default, Midnight Platinum, Smoked Rose Gold, Emerald Noir), aspect dimensions (16:9 1920x1080, 9:16 1080x1920, 1:1 1080x1080, Alpha 1920x1080), and export filename helpers in src/content.ts.

## Variables
- [BRAND] — Fictional software product name shown subtly above the pricing deck (default: "Valence"). Short invented product name displayed in the minimal pricing header and used as the exported WebM/PNG filename prefix.
- [TIER_1_NAME] — Left entry-tier plan title ($0 default) (default: "Starter"). Concise 1–2 word entry tier name.
- [TIER_2_NAME] — Centered spotlight hero plan title ($29 default) (default: "Pro"). Concise 1–2 word recommended hero tier name.
- [TIER_3_NAME] — Right collaborative plan title ($79 default) (default: "Team"). Concise 1–2 word multi-seat tier name.
- [SAVINGS_BADGE] — Annual billing savings pill badge text (default: "Save 30%"). Short discount pill revealed beside the Annual toggle label.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/pricing-tier-spotlight-compare in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/pricing-tier-spotlight-compare?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/pricing-tier-spotlight-compare · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
