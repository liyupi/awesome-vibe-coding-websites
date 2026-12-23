# Navigation Bars & Command Kit

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build an interactive **10-Component Web Navigation & Command Chrome Studio** for '[APP_NAME]' (primary action button '[NAV_CTA]', command search hint '[CMD_HINT]'). Top gallery bar provides Light/Dark theme switch, Width simulator (`Desktop 100% / Tablet 768px / Mobile 390px`), and category filter (`All 10 / Top Bars / Command & Search / Sidebars & Mobile`). Each component lives inside a crisp mini browser-chrome preview stage with LIVE interaction: (1) **Magnetic Sliding-Pill Top Nav** (hover/click indicator smoothly tracks active link with spring physics); (2) **Multi-Column Product Mega-Menu** (smooth height-morphing dropdown panel with icon links & featured card); (3) **Keyboard-First ⌘K Command Palette** (real fuzzy filter, arrow-key navigation, recent history, nested sub-actions); (4) **Collapsible Workspace Sidebar Rail** (smooth expand/collapse with tooltip labels and workspace dropdown); (5) **Interactive Breadcrumb & Path Switcher** (dropdown sibling switcher at each segment); (6) **Floating Glass Mobile Bottom Tab Bar** (spring indicator + badge pulse); (7) **Contextual Multi-Select Floating Action Bar** (checkbox demo triggering bottom batch-action bar); (8) **Dual-Row SaaS Sub-Nav Tabs** (underline slide with live view preview); (9) **Docs Scroll-Spy TOC Rail** (interactive active-heading tracker); (10) **Minimal Editorial Split Header** (clean brand center + drawer menu). Each stage offers `Copy TSX` and `Copy AI Prompt`.

- Audience: Frontend engineers and product designers crafting crisp application chrome and marketing headers.
- Goal: Provide 10 tested, keyboard-accessible navigation patterns users can resize, click through, and copy directly into React/Tailwind projects.
- Tone: Surgical developer-tool polish: crisp 1px borders, effortless keyboard navigation, smooth spring geometry.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/inter (OFL), @fontsource/jetbrains-mono (OFL)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build: { sourcemap: false }.
  - Self-host all @fontsource font packages imported in src/main.tsx; zero external font or CDN requests.
  - Architect 18+ modular files across src/components/navs/ (10 dedicated live interactive navigation components), src/data/ (navSnippets.ts clean TSX & prompt strings), and src/components/ (ChromeStage.tsx viewport-resizable stage frame, CodeSheet.tsx).
  - Feature Magnetic Pill Nav, Mega-Menu, and ⌘K Command Palette cleanly above the 1440x900 desktop fold.
  - In any copyable code snippet UI, always show clean npm/ESM imports (e.g. `import ... from 'react'`) and NEVER include external CDN URLs (no jsdelivr, unpkg, cdnjs, or fonts.googleapis strings anywhere in source).
  - Zero console errors, zero calendar years, zero trademarked brand names, and zero <a href='./'> links. Ensure clean responsive alignment on both 1440x900 desktop and 390x844 mobile viewports.

## Variables
- [APP_NAME] — Demo brand name (default: "NavCraft"). Shown as the logo inside navigation previews
- [NAV_CTA] — Header primary CTA (default: "Get Started"). Primary button inside top navigation bars
- [CMD_HINT] — Command palette placeholder (default: "Type a command or search docs..."). Search placeholder inside ⌘K demo
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/navigation-bars-command-kit in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

## Design
### Colors
- Canvas Light `#F8FAFC` — Light stage backdrop
- Obsidian Shell `#0A0E17` — Dark stage backdrop
- Ink Primary `#0F172A` — Primary navigation text and active states
- Indigo Focus `#4F46E5` — Active focus rings, badges, and command highlight
- Emerald Live `#10B981` — Status dots and confirmation highlights

### Typography
- Display: Inter (OFL), weights 600/700
- Body: Inter (OFL), weights 400/500
- Mono: JetBrains Mono (OFL), weights 400/500

### Layout & motion
- Spacing: 24px gap between preview stages, 20px chrome frame padding.
- Radius: 16px browser stage cards, 10px pills and dropdown menus.
- Motion: Spring sliding highlight pill tracking pointer hover and active tab
- Motion: Smooth 200ms fade-scale reveal on mega-menus and ⌘K dialog
- Imagery: Pure crisp SVG icons, clean monochrome chrome frames, and subtle keycap indicators.

## Pages & Sections
### Navigation Bars & Command Kit (`index.html`)
1. **Navigation Studio Toolbar** — Category filters, Desktop/Tablet/Mobile stage width simulator, and Light/Dark toggle.
   Layout: Sticky studio top bar
2. **10 Resizable Interactive Navigation Stages** — Grid and full-width preview frames for all 10 live interactive navigation components with Copy TSX & Prompt triggers.
   Layout: Responsive 2-column & full-width showcase grid
3. **TSX & AI Prompt Drawer** — Clean syntax-highlighted React/Tailwind source and reusable AI build prompt modal.
   Layout: Slide-over drawer

## Assets
- font: Self-hosted @fontsource OFL typefaces bundled locally via Vite.
- icon: Crisp lucide-react ISC vector icons plus custom inline procedural SVG filters and diagrams.

## Don'ts
- Never include external CDN links (no unpkg, jsdelivr, cdnjs, or Google Fonts URLs) even inside display-only code snippets.
- Never use real company, OS, or commercial hardware brand names or calendar years.
- Never emit <a href='./'> or broken relative routes; keep every interactive state self-contained.
- No broken links inside preview nav bars — clicking any preview link updates an inline route indicator inside that preview stage.

---
— Prompt by VibeFather · https://vibefather.ai/t/navigation-bars-command-kit · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
