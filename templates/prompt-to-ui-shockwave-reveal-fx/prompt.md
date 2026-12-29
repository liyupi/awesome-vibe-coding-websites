# Prompt to UI Shockwave Reveal FX

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A pure full-viewport 60fps motion studio for [BRAND] executing the signature AI product launch promo shot: a crisp vector cursor types [PROMPT_TEXT] into a floating frosted-glass command bar and presses Enter, detonating a luminous radial shockwave ripple across a 3D perspective workspace plane that transforms architectural blueprint wireframes into a vibrant full-color living web interface, complete with editable prompt customization, optional Web Audio keystroke/shockwave synthesis, offline 60fps WebM and 2x PNG export, and copyable Web, HyperFrames, and Remotion code.

- Audience: AI startup founders, developer-tool teams, product marketers, and motion designers creating flagship launch trailers, hero embeds, and social release clips.
- Goal: Deliver a museum-grade, immediately recognizable prompt-to-UI shockwave reveal that opens on an electrifying mid-transformation frame at t=0, scales cleanly onto 390px mobile screens without tiny clutter, exports watermark-free 60fps WebM and 2x PNG locally, and ships ready-to-use Web, HyperFrames, and Remotion code.
- Tone: Calm workspace clarity meets luminous precision—serene porcelain-mist engineering canvas, crisp frosted glass optics, and satisfying chromatic shockwave physics.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/plus-jakarta-sans (OFL), @fontsource/inter (OFL), @fontsource/jetbrains-mono (OFL)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build.sourcemap: false in vite.config.ts so dist/ runs as clean static files from any subpath.
  - Import @fontsource/plus-jakarta-sans (500, 600, 700), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (400, 500) in src/main.tsx and re-render the canvas cleanly once document.fonts.ready resolves.
  - Keep default prompt string, workspace mock metrics, theme/accent presets, and multi-target code snippet templates centralized in src/content.ts.
  - Expose window.__vfRenderAt = (t: number) => void on mount to synchronously draw any timestamp t (seconds) on the Canvas 2D stage with zero frame lag.
  - Configure Tailwind font families: display ('Plus Jakarta Sans', sans-serif), sans ('Inter', sans-serif), and mono ('JetBrains Mono', monospace).

## Variables
- [BRAND] — Fictional workspace product name (default: "Clarion"). Original AI workspace or SaaS product name shown in the materialized 3D interface header.
- [PROMPT_TEXT] — Prompt typed in command bar (default: "Build a calm revenue workspace with live forecasts"). Concise natural-language AI prompt animated inside the floating frosted-glass command bar.
- [WORKSPACE_TITLE] — Materialized dashboard heading (default: "Revenue Forecast"). Short title inside the 3D materialized interface panel.
- [PRIMARY_METRIC] — Hero KPI figure inside UI (default: "$428.4K"). Concrete fictional KPI displayed cleanly on the materialized workspace card.
- [ACCENT_COLOR] — Shockwave & UI primary accent hex (default: "#4F46E5"). Luminous electric indigo hue driving the shockwave ring, Enter button glow, and live chart spline.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/prompt-to-ui-shockwave-reveal-fx in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/prompt-to-ui-shockwave-reveal-fx?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/prompt-to-ui-shockwave-reveal-fx · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
