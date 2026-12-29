# Realtime Feature Flag Experiment SaaS

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A high-conversion precision-dark developer SaaS landing page for [BRAND], a real-time feature flag, progressive canary rollout, and statistical A/B experimentation platform. Features an interactive above-the-fold rollout and kill-switch simulator with live telemetry charts, a deterministic targeting evaluator, Bayesian experiment explorer, multi-language SDK tabs, and an interactive MAU pricing calculator.

- Audience: VP of Engineering, staff platform engineers, product engineers, and DevOps leads shipping high-frequency web, mobile, and backend releases.
- Goal: Prove sub-millisecond evaluation speed, safe progressive rollouts, and rigorous experimentation through live interactive controls above the fold, converting engineering evaluators into sandbox signups or architecture reviews.
- Tone: Surgical, candid, developer-native, and telemetry-driven — zero fluff, concrete millisecond latency numbers, real hash math, and crisp code examples.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts so all bundled assets resolve via relative paths with zero source maps.
  - Import self-hosted weights from @fontsource/space-grotesk (500, 600, 700), @fontsource/inter (400, 500, 600, 700), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx.
  - Configure tailwind.config.js fontFamily tokens: display ('Space Grotesk', system-ui, sans-serif), sans ('Inter', system-ui, sans-serif), and mono ('JetBrains Mono', monospace).
  - Centralize all brand variables, flag console defaults, targeting rules, experiment datasets, multi-language SDK snippets (built dynamically from [BRAND_SLUG]), MAU pricing brackets, testimonials, and FAQs in src/content.ts.
  - Implement deterministic client-side hash bucketing (FNV-1a / Murmur-style 32-bit hash returning 0..999) so the Targeting Workbench produces authentic, reproducible flag evaluations on every attribute toggle.

## Variables
- [BRAND] — Brand name (default: "Switchboard Labs"). Fictional developer SaaS company name
- [BRAND_SLUG] — SDK package slug (default: "switchboard"). Lowercase identifier used inside CLI commands and SDK package imports
- [TAGLINE] — Hero subtitle (default: "Progressive feature flags, instant kill switches, and Bayesian A/B experiments at sub-millisecond edge latency."). Crisp technical value proposition under the main headline
- [PRIMARY_CTA] — Primary CTA button (default: "Start Free Sandbox"). Main developer conversion CTA
- [ENTERPRISE_CTA] — Secondary CTA button (default: "Book Architecture Review"). Secondary enterprise consultation CTA
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/realtime-feature-flag-experiment-saas in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/realtime-feature-flag-experiment-saas?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/realtime-feature-flag-experiment-saas · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
