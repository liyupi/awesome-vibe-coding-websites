# Feature Flag Rollout Control Console

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A high-density B2B feature flag and progressive rollout console named [BRAND] managing release flags for [ORG_NAME] / `[PROJECT_NAME]`. Gives engineers instant environment switching (Production, Staging, Development), guarded kill-switch toggles, percentage rollout sliders, conditional targeting rules, a live SDK Evaluation Sandbox returning exact JSON variation traces, and a persisted audit trail.

- Audience: Backend engineers, SREs, release managers, and product leads managing progressive rollouts and operational kill switches.
- Goal: Provide unmistakable clarity around Production safety — making it effortless to inspect targeting rules, simulate user contexts before toggling, and audit every flag mutation.
- Tone: Mission-critical developer precision — crisp tabular clarity, unambiguous safety cues, zero visual clutter.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build.sourcemap: false in vite.config.ts so dist/index.html always emits relative ./assets/... paths
  - Import @fontsource/plus-jakarta-sans (500, 600, 700), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx
  - Pre-populate 8 realistic feature flags across Production, Staging, and Development environments plus starter targeting rules and audit events in src/content.ts keyed off [BRAND], [BRAND_SLUG], [PROJECT_NAME], [ORG_NAME], and [SDK_KEY_PREFIX], persisting all mutations in localStorage via src/storage.ts

## Variables
- [BRAND] — Control plane product name (default: "ToggleGrid"). Invented feature-flag SaaS brand
- [BRAND_SLUG] — Lowercase CLI/SDK package name (default: "togglegrid"). Used in SDK snippet
- [PROJECT_NAME] — Active repository/project slug (default: "core-billing-web"). Displayed in header breadcrumb
- [ORG_NAME] — Customer workspace org name (default: "Vektor Cloud"). Shown in sidebar workspace badge
- [SDK_KEY_PREFIX] — Fictional SDK key prefix (default: "tg_prod_"). Used in mock SDK snippet
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/feature-flag-rollout-control-console in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/feature-flag-rollout-control-console?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/feature-flag-rollout-control-console · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
