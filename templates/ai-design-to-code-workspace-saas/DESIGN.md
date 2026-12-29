---
name: "AI Design-to-Code Workspace SaaS"
rounded: "full"
colors:
  void_obsidian: "#07090F"
  deep_slate_surface: "#0D111C"
  frosted_glass_panel: "#131929"
  luminous_hairline: "#232D45"
  pure_signal_ink: "#F4F7FC"
  cool_slate_text: "#94A3B8"
  electric_indigo: "#6366F1"
  optical_cyan: "#22D3EE"
  emerald_verified: "#10B981"
  amber_token_signal: "#F59E0B"
typography:
  hero_section_display_headings: { family: "Space Grotesk", weights: [500, 600, 700] }
  ui_controls_bento_descriptions_pricing_copy: { family: "Inter", weights: [400, 500, 600] }
  generated_tsx_tailwind_code_design_tokens_telemetry: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Crisp precision-dark SaaS grid centered within max-w-[1280px], 24px–32px desktop container gutters, generous section rhythm (84px–104px desktop, 56px mobile), 1px luminous borders (`#232D45`), and zero horizontal overflow at both 1440x900 desktop and 390x844 mobile. Hero split workbench uses a 55%/45% visual-to-code split on desktop and clean tabbed full-width stacking on 390px mobile."
radius: "16px outer hero workbench frame and bento glass modules, 12px inner preview cards and code panels, 8px toolbar buttons and token swatches, 9999px status pills and framework badges."
---

# AI Design-to-Code Workspace SaaS — Design System

## Overview
A high-conversion precision-dark glass developer SaaS landing page for [BRAND] ('LoomFrame AI' — fictional), an AI visual canvas-to-production-React builder headquartered in [CITY]. An interactive split hero workbench lets visitors toggle live between Wireframe Layout, Polished Glass UI, and Clean TSX/Tailwind Code Output with an instant design-token switcher, framework export tabs, interactive component-tree pipeline inspector, and transparent team plan pricing with a live seat estimator.

- Audience: Frontend engineers, design engineers, product designers, and developer-tool startup founders evaluating visual canvas-to-code workflows.
- Tone: Precision dark-mode instrument engineering, crystalline frosted-glass depth, razor-sharp 1px hairlines, crisp syntax clarity, and restrained technical authority.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Void Obsidian** `#07090F` — Primary precision dark SaaS page canvas with subtle top atmospheric radial glow
- **Deep Slate Surface** `#0D111C` — Elevated glass workbench shell, code editor gutter, and pricing card base
- **Frosted Glass Panel** `#131929` — Translucent glassmorphic bento cards (`rgba(19, 25, 41, 0.72)` with backdrop-blur) and active toolbar tabs
- **Luminous Hairline** `#232D45` — Crisp 1px precision borders, wireframe blueprint guides, and table rules
- **Pure Signal Ink** `#F4F7FC` — Primary crisp white display headings, active code identifiers, and high-contrast values
- **Cool Slate Text** `#94A3B8` — Secondary technical descriptions, code comments, and muted toolbar metadata
- **Electric Indigo** `#6366F1` — Default primary accent for active workbench pills, primary CTA buttons, and focus rings
- **Optical Cyan** `#22D3EE` — Secondary optical token highlight, JSX attribute syntax tint, and wireframe spacing guides
- **Emerald Verified** `#10B981` — Passing accessibility/type-check indicators, live AST sync dot, and annual savings badge
- **Amber Token Signal** `#F59E0B` — Optional warm accent token preset and TSX string-literal syntax highlight

## Typography
- **Hero & Section Display Headings** — Space Grotesk (OFL), weights 500/600/700. Self-host the font files.
- **UI Controls, Bento Descriptions & Pricing Copy** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **Generated TSX/Tailwind Code, Design Tokens & Telemetry** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Crisp precision-dark SaaS grid centered within max-w-[1280px], 24px–32px desktop container gutters, generous section rhythm (84px–104px desktop, 56px mobile), 1px luminous borders (`#232D45`), and zero horizontal overflow at both 1440x900 desktop and 390x844 mobile. Hero split workbench uses a 55%/45% visual-to-code split on desktop and clean tabbed full-width stacking on 390px mobile.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% live interactive HTML/CSS glassmorphic UI surfaces, crisp procedural SVG wireframe dimension rulers and AST node diagrams, and syntax-highlighted code panes. Zero external stock photography, zero CDN images, and zero third-party product logos.

## Shapes
- Border radius: 16px outer hero workbench frame and bento glass modules, 12px inner preview cards and code panels, 8px toolbar buttons and token swatches, 9999px status pills and framework badges. (token: `full`)

## Components
- Sticky Precision Glass Navigation Bar (Sticky `top-0 z-40 h-16` bar inside `max-w-[1280px] mx-auto px-4 sm:px-6 flex items-center justify-between`.)
- Interactive Split Design-to-Code Hero Workbench (`#workbench`) (Centered hero header (`max-w-3xl mx-auto text-center pt-10 sm:pt-14 pb-8`) above full-width `max-w-[1280px]` split workbench card (`grid-cols-1 lg:grid-cols-12` with `lg:col-span-6` visual canvas and `lg:col-span-6` code pane; on 390x844 mobile clean single-column view tabs switch effortlessly between Wireframe, Glass UI, and Code with zero horizontal overflow).)
- Three-Pillar Glass Capability Bento (`#features`) (`grid-cols-1 lg:grid-cols-12 gap-5` inside `max-w-[1280px]` (`lg:col-span-6`, `lg:col-span-3`, `lg:col-span-3` or balanced 2+1 bento) with `rounded-2xl border border-[#232D45] bg-[#131929]/70 backdrop-blur-md p-6`.)
- Interactive Component Tree & Multi-Framework AST Pipeline (`#pipeline`) (`grid-cols-1 lg:grid-cols-12 gap-6` bordered dark glass inspector panel inside `max-w-[1280px]` (`lg:col-span-5` layer tree, `lg:col-span-7` tabbed code output).)
- Transparent Team Pricing & Live Seat Estimator (`#pricing`) (Centered billing + seat-estimator glass bar above `grid-cols-1 md:grid-cols-3 gap-6` inside `max-w-[1280px]`.)
- Developer FAQ Accordion & Precision Dark Footer (`#faq`) (Centered `max-w-3xl` FAQ accordion above full-width `max-w-[1280px]` 4-column footer with clean mobile stacking.)

## Do's and Don'ts
- Don't: Do not include any backend, server routes, real API calls, CDN fonts, CDN scripts, or external image URLs.
- Don't: Do not mention, imitate, or display any real design software, AI code generator, cloud hosting, or SaaS brand names anywhere in copy, code, or testimonials.
- Don't: Do not display any calendar dates, copyright years (e.g. 2024–2027), or dated release timestamps anywhere on the page.
- Don't: Do not hide above-the-fold sections or scroll sections with opacity-0 / clip-path waiting on IntersectionObserver; keep all content visible by default.
- Don't: Do not make the hero workbench a static screenshot or non-functional mockup; toggling Wireframe / Glass UI / Code, changing tokens, and switching framework tabs must genuinely update both the live UI and the generated code.
- Don't: Do not auto-play Web Audio sounds before a user gesture; start muted by default with a clear header toggle.
- Don't: Do not ship source maps (`build.sourcemap: false`) or break relative paths (`base: './'`).
- Don't: Do not allow horizontal overflow, clipped code blocks, or cramped toolbar controls on 390x844 mobile or 1440x900 desktop.

## Motion
- Instant 180ms cubic-bezier(0.22, 1, 0.36, 1) mode transitions inside the Hero Split Workbench when toggling between Split View, Wireframe Blueprint, Polished Glass UI, and Clean Code, with live dimension guide overlays fading smoothly onto the wireframe canvas.
- Zero-latency reactive code diff glow: switching accent tokens, radius scale, spacing density, or framework tabs highlights modified token lines briefly in the syntax-highlighted code pane so visitors immediately see the 1:1 canvas-to-code coupling.
- Smooth 220ms responsive container width interpolation inside the Capability Bento when clicking Desktop (100%), Tablet (68%), or Mobile (42%) layout preview pills.
- Crisp hover border illumination (`border-white/10 -> border-indigo-400/40`) and subtle press scale (`0.98`) on glass panels and pill buttons.
- Respect prefers-reduced-motion by disabling ambient glow drift and shortening state transitions to crisp instant swaps while keeping all sections 100% visible by default.

## Imagery
100% live interactive HTML/CSS glassmorphic UI surfaces, crisp procedural SVG wireframe dimension rulers and AST node diagrams, and syntax-highlighted code panes. Zero external stock photography, zero CDN images, and zero third-party product logos.

## Tone
Precision dark-mode instrument engineering, crystalline frosted-glass depth, razor-sharp 1px hairlines, crisp syntax clarity, and restrained technical authority.

---
— Prompt by VibeFather · https://vibefather.ai/t/ai-design-to-code-workspace-saas · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
