# Brand Identity System Playbook Deck

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A 10-slide 16:9 neo-Swiss brand architecture and design-system playbook presentation created by [BRAND] for [CLIENT_NAME] ('[EDITION_TAG]', '[SYSTEM_SCOPE]'). Pairs gallery-grade Swiss editorial typography with live interactive Brand Voice sliders, a real WCAG contrast ratio matrix tester, orthographic logo grid diagrams, and keyboard/grid slide controls.

- Audience: Brand agencies, founding product designers, CMOs, and creative directors presenting visual identity systems to executive stakeholders.
- Goal: Turn a static brand PDF into a tactile interactive 16:9 presentation where executives experience voice shifts, accessibility contrast rules, and logo geometry live during the review meeting.
- Tone: Neo-Swiss graphic authority — disciplined grids, sharp typographic scale contrast, bold Signal Vermilion punctuation, and zero clutter.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/inter (OFL-1.1), @fontsource/fraunces (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Always set base: './' and build.sourcemap: false in vite.config.ts so dist/index.html loads relative ./assets/... scripts and stylesheets (never absolute /assets/...).
  - Import @fontsource/inter (400, 500, 600, 700), @fontsource/fraunces (500, 600, 700), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx.
  - Lock desktop 1440x900 viewport cleanly into a strict zero-overflow 16:9 stage supporting Left/Right/Space/Home/End keys, Slide Overview Grid ('G'), Presenter Notes ('N'), and responsive vertical slide stack on 390x844 mobile.
  - Compute genuine WCAG 2.1 relative luminance contrast ratios (`(L1 + 0.05) / (L2 + 0.05)`) live on Slide 05 so clicking any foreground/background token pairing displays exact `12.4:1 AAA` / `4.8:1 AA` / `Fail` badges.

## Variables
- [BRAND] — Design agency or studio name (default: "Formwerk"). Invented Swiss brand design studio
- [BRAND_SLUG] — Lowercase domain handle (default: "formwerk"). Used in studio closing contact
- [CLIENT_NAME] — Client company being rebranded (default: "Vektor Mobility Systems"). Invented client identity subject
- [EDITION_TAG] — Playbook header edition label (default: "Brand Identity Playbook · Rev. 03"). Slide header badge without years
- [SYSTEM_SCOPE] — Deliverable scope summary (default: "Geometric Mark · Type Scale · 42 Design Tokens"). Cover metadata line
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/brand-identity-system-playbook-deck in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/brand-identity-system-playbook-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/brand-identity-system-playbook-deck · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
