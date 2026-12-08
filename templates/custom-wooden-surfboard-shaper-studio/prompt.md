# Custom Wooden Surfboard Shaper Studio

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A sunlit coastal craft website for [BRAND] ([COAST_LOCATION]), led by shapers [HEAD_SHAPER] building zero-foam hollow surfboards from [TIMBER_SOURCE] ([BUILD_LEAD]). Anchored by 4 real natural-light coastal studio photographs alongside an interactive Board Outline & Volume (Liters) Calculator, Hollow-Chamber Rib Anatomy interactive diagram, and Custom Shape Commission builder.

- Audience: Dedicated surfers, coastal architecture collectors, and eco-conscious watermen commissioning heirloom zero-foam wooden surfboards.
- Goal: Capture coastal timber warmth and shaper authenticity immediately above the fold while letting surfers calculate exact board length, liter volume, and timber inlay specs.
- Tone: Sun-bleached coastal craft — salty air, warm red cedar grain, deep Pacific teal, relaxed mastery.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/fraunces (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build.sourcemap: false in vite.config.ts so dist/index.html always emits relative ./assets/... paths
  - Download all 4 hosted real photography plates from https://media.vibefather.ai/assets/4728bc4a-97ba-4af2-8d79-ad11a6d422f6/ into public/images/ and reference via relative ./images/... paths
  - Import @fontsource/fraunces (400, 500, 600, 700), @fontsource/plus-jakarta-sans (400, 500, 600, 700), and @fontsource/jetbrains-mono (400, 500) in src/main.tsx
  - Store 4 board models, liter-volume calculator formulas, 3 timber strip layouts, and hollow-chamber anatomy specs in src/content.ts keyed off [BRAND], [COAST_LOCATION], [HEAD_SHAPER], [TIMBER_SOURCE], and [BUILD_LEAD], saving custom quiver configs in localStorage

## Variables
- [BRAND] — Surfboard studio name (default: "Saltgrain Boards"). Invented wooden surfboard shaper brand
- [COAST_LOCATION] — Coastal bay subtitle (default: "Mendocino Shaping Bay · Zero-Foam Craft"). Shown in masthead
- [HEAD_SHAPER] — Shaper founder names (default: "Caleb & Nora Reyes"). Fictional surfboard shapers
- [TIMBER_SOURCE] — Signature wood materials (default: "Western Red Cedar & Paulownia"). Displayed in hero and anatomy
- [BUILD_LEAD] — Custom build lead time (default: "8-Week Hand-Shaped Allocation"). Shown in commission summary
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/custom-wooden-surfboard-shaper-studio in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/custom-wooden-surfboard-shaper-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/custom-wooden-surfboard-shaper-studio · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
