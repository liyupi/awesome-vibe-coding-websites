## PURE MINIMALIST STUDIO STAGE (HIGHEST-PRIORITY VISUAL & ARCHITECTURE DIRECTIVE)
- **Full-Viewport Pure Gallery Presentation**: On initial load (both 1440×900 desktop and 390×844 mobile), render a calm, full-bleed 100dvh canvas in pure crisp studio white (#FFFFFF) with a whisper-soft optical refraction shadow beneath the floating navbar pill.
- **Hero Focal Component Only (Zero Workbench Clutter)**: Center ONLY the single interactive component itself dead-center in the viewport at generous, sculptural hero scale (~55–68% visual dominance with abundant breathing room). Do NOT render a full-width top navigation header, do NOT render open multi-row preset/slider control panels below the stage, do NOT render an open code bar, and do NOT render any footer or "Template by VibeFather" text on the canvas.
- **Ultra-Clean Collapsible Floating Corner Pill**: Place ONE compact, refined floating translucent capsule in the bottom-right corner (`Controls` + `Code` icon buttons, <= 40px tall, collapsed by default on load). Clicking `Controls` opens a sleek floating glass popover with the unified finish/theme switcher, live parameters, and gesture-gated SFX toggle; clicking `Code` opens a sleek slide-over drawer with 1-click `Copy TSX` (self-contained React 19 + Tailwind CSS v4 code with ZERO external CDN links).

---

# Magnetic Floating Navbar

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
An atomic single-component interactive studio showcasing a generously scaled, centered Magnetic Floating Navbar for [BRAND] on a full-bleed atmospheric canvas, paired with minimal theme and preset controls, a live responsive width slider, procedural Web Audio ticks, and a dynamic copyable React + Tailwind TSX drawer.

- Audience: Frontend developers, design engineers, and UI craftsmen auditioning and copying a tactile floating navigation component for modern React web apps.
- Goal: Let visitors immediately play with the floating navbar above the fold—testing cursor-following magnetic highlight pills, morphing spring dropdown drawers, responsive width collapse, keyboard shortcuts, and visual variants—then copy clean, zero-CDN TSX code in one click.
- Tone: Precision instrument studio: tactile, crisp, atmospheric, and stripped of marketing clutter so every pixel serves the interactive component.

## Stack
- Framework: Vite 6 + React 19 + TypeScript
- Styling: Tailwind CSS 4
- Libraries: motion (MIT), lucide-react (ISC), @tailwindcss/vite (MIT), @fontsource/space-grotesk (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './', plugins: [react(), tailwindcss()], and build: { sourcemap: false }.
  - Import @tailwindcss/vite in Vite and declare @import "tailwindcss"; plus CSS custom properties for Dark, Light, and Glass studio themes and prefers-reduced-motion overrides in src/styles/studio.css.
  - Import @fontsource/space-grotesk (500, 600, 700), @fontsource/plus-jakarta-sans (400, 500, 600, 700), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx so all fonts bundle locally with zero external requests.
  - Organize the application as a genuine modular multi-file architecture (15+ files): src/content.ts (all brand copy, nav panels, command items, preset definitions), src/types/studio.ts, src/lib/sound.ts (lazy Web Audio API mechanical tick/snap synthesizer), src/lib/physics.ts (spring preset configs and magnetic vector clamping), src/lib/code-generator.ts (dynamic React/Tailwind TSX and usage string builder), src/lib/syntax-highlight.ts (pure TS token highlighter), src/hooks/useMagneticOffset.ts, src/hooks/useReducedMotion.ts, src/hooks/useKeyboardShortcuts.ts, src/components/StudioHeader.tsx, src/components/StudioStage.tsx, src/components/MagneticNavbar.tsx, src/components/NavDropdownPanel.tsx, src/components/MobileNavSheet.tsx, src/components/CommandPaletteModal.tsx, src/components/ControlDock.tsx, src/components/CodeDrawer.tsx, and src/components/BrandMark.tsx.
  - Keep all demo copy, dropdown links, command palette entries, and code-example identifiers centralized in src/content.ts so changing the prompt variables rewrites the entire demo consistently.
  - Use href="#" with e.preventDefault() on every interactive navigation link inside the demo so clicking updates an unobtrusive interaction status pill rather than navigating away or reloading.

## Variables
- [BRAND] — Product brand name shown in the floating navbar and generated TSX (default: "Kestrel"). Short invented product name, 1–2 words
- [BRAND_TAGLINE] — Short product descriptor shown inside the featured dropdown card (default: "Spatial compute fabric"). 2–4 words describing the product domain
- [NAV_ITEMS] — Comma-separated list of 4 top-level navbar links (first two open spring dropdown panels) (default: "Platform, Modules, Pricing, Changelog"). Exactly 4 concise labels separated by commas
- [PRIMARY_CTA] — Right-side action button label inside the floating navbar (default: "Launch Console"). 2-word verb phrase
- [ACCENT_COLOR] — Primary luminous accent hex color for the magnetic highlight rim and active indicators (default: "#4F46E5"). Saturated hex color with strong contrast against obsidian dark surfaces
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/magnetic-floating-navbar in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

## Design
### Colors
- Obsidian Canvas `#090B11` — Default dark studio canvas background with subtle technical grid
- Elevated Graphite `#121622` — Floating navbar capsule shell, dropdown drawer surface, and control dock background
- Electric Indigo `#4F46E5` — Primary accent ([ACCENT_COLOR]) powering the magnetic highlight aura, primary CTA pill, and focus rings
- Solar Amber `#F59E0B` — Secondary warm chromatic counterpart for ambient stage glow, active status dot, and highlight telemetry accents
- Porcelain Studio `#F4F6FB` — Light backdrop mode canvas surface paired with #0F172A primary ink
- Ice Ink `#F1F5F9` — High-contrast primary typography on dark and glass studio surfaces
- Slate Muted `#94A3B8` — Secondary descriptions, keyboard shortcut hints, and mono telemetry labels
- Hairline Rim `#23293A` — 1px precision borders on floating capsules, panels, and sliders

### Typography
- display: Space Grotesk (OFL), weights 500/600/700
- body: Plus Jakarta Sans (OFL), weights 400/500/600/700
- mono: JetBrains Mono (OFL), weights 400/500/600

### Layout & motion
- Spacing: Tight architectural studio rhythm: 56px top bar, centered interactive canvas occupying 58–64% of desktop viewport height (min-h-[440px] on desktop, compact min-h-[380px] on 390px mobile), 16px–20px internal dock padding, max-w-[1120px] studio container with generous breathing room around the floating navbar.
- Radius: Full pill capsules (9999px) for the floating navbar shell, magnetic highlight indicator, and CTA buttons; 20px–24px for the morphing mega-dropdown drawer, command modal, and studio stage frame; 12px for preset chips and code drawer inner blocks.
- Motion: Shared layoutId spring pill glides smoothly across hovered or focused nav items using configurable stiffness/damping (Soft: 260/28, Crisp: 420/32, Hyper: 620/34)
- Motion: Continuous pointer-tracking magnetic offset subtly pulls the active highlight pill (up to ±7px X, ±3px Y) and CTA button toward cursor position, scaled live by the Magnetic Pull slider
- Motion: Morphing dropdown drawer animates smoothly in container height/width and cross-slides tab contents horizontally according to panel index without unmounting between Platform and Modules
- Motion: Viewport width simulation smoothly interpolates frame width and springs cleanly between horizontal pill mode (>= 640px) and compact mobile menu capsule (< 640px)
- Motion: Optional procedural Web Audio API clicks synthesize soft filtered impulse ticks on hover detents, crisp low-pass snaps on dropdown open, and subtle chime on copy confirmation, strictly gated behind user gesture and mute toggle
- Motion: Global prefers-reduced-motion check replaces spring travel and ambient drift with instant, crisp opacity/state transitions
- Imagery: 100% code-drawn vector craft: geometric inline SVG [BRAND] emblem, crisp Lucide icons (1.75px stroke), subtle CSS radial chromatic halos and 24px technical dot-grid pattern, plus an animated abstract SVG signal/latency card inside the Platform dropdown panel. Zero bitmap photos or external image URLs.

## Pages & Sections
### [BRAND] — Magnetic Floating Navbar Studio (`index.html`)
1. **Minimal Studio Header Bar** — Left side displays a crisp 20px geometric inline SVG icon, the title "Magnetic Floating Navbar", and a subtle monospace badge "Atomic UI". Right side houses three minimal studio utilities: a 3-way Backdrop Theme segmented switcher ("Dark", "Light", "Glass"), a Web Audio Sound toggle button ("Sound On" / "Muted" with volume icon and warm amber active dot), and a "Copy TSX" toggle pill that smoothly opens and scrolls to the code drawer.
   Layout: Full-width sticky single-row studio header (h-14, px-4 sm:px-6, max-w-[1160px] mx-auto) with hairline bottom divider. On 390px mobile, labels compact cleanly to icons + short pills with zero wrapping or overflow.
   Motion: Segmented backdrop switcher uses a shared layoutId sliding thumb; sound button gives a subtle scale press detent (0.95) and emits a soft confirmation tick when unmuted.
2. **Interactive Studio Canvas & Centered Floating Navbar** — The primary above-the-fold focal arena centering a single generously scaled Magnetic Floating Navbar built for [BRAND] (default "Kestrel"). Above the navbar sits a subtle viewport ruler bar displaying the simulated frame width in monospace (e.g., "920px · Desktop Pill" or "390px · Compact Mobile") alongside quick snap badges (390, 720, 920). Inside the floating navbar: Left holds the [BRAND] geometric SVG emblem and Space Grotesk wordmark; Center holds the 4 [NAV_ITEMS] links (default: "Platform", "Modules", "Pricing", "Changelog") where hovering or focusing "Platform" opens a 2-column spring dropdown featuring 4 rich feature rows ("Compute Mesh", "Zero-Cold Workers", "Edge State Sync", "Live Telemetry") plus a featured [BRAND_TAGLINE] ("Spatial compute fabric") dark visual card with animated SVG latency waveform bars, and "Modules" morphs the same drawer smoothly into a 6-tile modular grid ("Queue Engine", "Trace Inspector", "Vault Keys", "Schema Diff", "Replay Sandbox", "Policy Guard"); Right holds the toggleable "⌘K" command shortcut pill and the magnetic [PRIMARY_CTA] button (default "Launch Console"). Below the navbar inside the stage sits a quiet translucent status pill echoing the last clicked item or shortcut (e.g., "Ready — hover links, open a drawer, or press ⌘K" -> "Opened Platform · Live Telemetry"), plus a centered backdrop watermark hint only for atmospheric depth—no fake landing-page headlines or marketing copy.
   Layout: Centered rounded-3xl studio canvas (max-w-[1120px] mx-auto, min-h-[430px] sm:min-h-[470px], p-4 sm:p-8) with layered background switching cleanly across Dark (#090B11 obsidian + dual #4F46E5 indigo & #F59E0B amber radial glows + 24px dot matrix), Light (#F4F6FB porcelain grid + soft cobalt tint), and Glass (deep indigo-violet-teal atmospheric mesh gradient so real backdrop-blur refraction is unmistakable). Inside sits a centered resizable frame whose CSS max-width follows the Viewport Width slider (360px–960px, clamped gracefully to viewport width on mobile screens). Below 640px simulated width, the floating navbar switches to its compact mobile layout with [BRAND] emblem, compact CTA, and animated hamburger menu trigger that opens a spring-animated mobile navigation sheet directly inside the stage.
   Motion: Cursor movement over any nav link drives both a shared layoutId magnetic highlight pill and continuous pointer-offset micro-pull (scaled by the Magnetic Pull slider). Switching between Platform and Modules morphs the open dropdown's width, height, and content slide direction seamlessly via spring physics. Hovering the CTA triggers magnetic pull and specular sheen sweep; clicking emits a crisp press detent and optional Web Audio tick.
3. **Command Palette Overlay (Cmd/Ctrl+K)** — Invoked by clicking the navbar's "⌘K" shortcut pill or pressing Cmd+K / Ctrl+K anywhere on the page. Features a live search input ("Search [BRAND] actions, routes, or docs..."), 8 realistic grouped entries across Navigation ("Platform Overview", "Compute Mesh", "Trace Inspector", "Pricing Calculator") and Quick Actions ("Launch Console", "Switch Backdrop Theme", "Toggle Sound Feedback", "Copy Component TSX"), live fuzzy filtering, keyboard hints (↑↓ Navigate · ↵ Select · Esc Close), and immediate execution feedback.
   Layout: Centered modal dialog anchored inside the viewport with dimmed blurred backdrop, max-w-[520px] w-[calc(100%-2rem)], rounded-2xl surface matching the active studio theme, clean hairline dividers, and visible keyboard shortcut pills.
   Motion: Enters with crisp spring scale (0.94 -> 1) and subtle opacity fade; highlighted row uses a gliding layoutId selection bar as users move with pointer or ArrowUp/ArrowDown keys.
4. **Tactile Preset & Live Prop Control Dock** — Sleek compact two-row control dock positioned directly below the interactive stage. Row 1 offers 4 visual style presets with miniature color swatch dots: "Obsidian Pill" (carbon glass + electric indigo magnetic highlight), "Frosted Capsule" (translucent icy glass + specular top rim), "Editorial Ink" (high-contrast monochrome pill + solar amber indicator dot), and "Electric Rim" (luminous indigo-to-amber hairline border glow). Row 2 offers 4 live interactive prop controls: (1) "Viewport Width" slider (360px–960px) with live px readout, (2) "Magnetic Pull" slider (0%–100%), (3) "Spring Feel" segmented selector ("Soft", "Crisp", "Hyper" with live stiffness/damping badge), and (4) "Shortcut Badge" toggle switch plus a one-click "Reset" button.
   Layout: Centered architectural toolbar (max-w-[1120px] mx-auto, mt-4, rounded-2xl, p-4) using a responsive flex/grid layout (4 columns for controls on desktop, clean 2-column or stacked grid on 390px mobile with >= 40px touch targets and zero horizontal overflow).
   Motion: Preset pills animate their active outline with shared layoutId spring gliding; range sliders feature custom crisp thumbs with tactile hover scale and optional subtle tick audio on stepped increments.
5. **Collapsible Copyable Code & TSX Studio Drawer** — Clean bottom code drawer directly below the control dock with an always-visible header bar ("React + Tailwind TSX" label, live summary badge of active variant/physics, "Expand Code" / "Hide Code" chevron toggle, and quick "Copy TSX" button). When expanded, shows three tabs: (1) "MagneticNavbar.tsx" containing clean, self-contained, drop-in React + TypeScript + Tailwind CSS + Motion component code that dynamically reflects the currently selected preset, spring stiffness/damping, magnetic pull intensity, shortcut badge toggle, and [BRAND] accent color; (2) "Usage.tsx" showing a minimal host-page mount with [BRAND] nav items; (3) "Install & Tokens" showing local package installation ("npm install motion lucide-react") and CSS custom property tokens. Zero external CDN links appear anywhere inside the code snippets.
   Layout: Max-w-[1120px] mx-auto, mt-4, rounded-2xl code workbench panel with dark obsidian code well (#0B0E17), line numbers gutter, horizontal scroll containment inside the code block (never overflowing the outer page), and crisp syntax token coloring built purely in TypeScript.
   Motion: Drawer expands and collapses smoothly with spring height/opacity transition; "Copy Code" swaps to a green emerald checkmark badge ("Copied!") with a gentle spring pop and soft harmonic Web Audio chime.
6. **Minimal Studio Micro-Footer** — Quiet single-row footer bar displaying keyboard shortcut reminders ("Hover · Magnetic Pull", "⌘K · Command Palette", "Tab · Focus Ring", "Esc · Dismiss") on the left and the optional [CREDIT] link on the right. No dates, no copyright years, and no extra columns.
   Layout: Max-w-[1120px] mx-auto, py-6 px-2 flex flex-wrap items-center justify-between gap-3 text-xs muted monospace.
   Motion: Subtle opacity hover transition on the optional credit link only.

## Assets
- font: Install @fontsource/space-grotesk, @fontsource/plus-jakarta-sans, and @fontsource/jetbrains-mono via npm and import weights directly in src/main.tsx. Never load fonts from any external CDN.
- icon: Install lucide-react (ISC license) for crisp 1.75px stroke UI icons inside dropdown items, command palette, theme switcher, sound toggle, and copy controls.
- image: Draw the geometric [BRAND] emblem and the animated latency telemetry graphic inside the Platform dropdown panel directly as inline React SVG components. Zero external bitmaps or hotlinked assets.

## Don'ts
- Do NOT build a multi-section marketing website, landing page hero copy, pricing table, testimonials, or unrelated UI cards—keep the page strictly an atomic single-component interactive studio centered on the Magnetic Floating Navbar.
- Do NOT include any external CDN URLs (cdn.jsdelivr.net, unpkg.com, cdnjs.cloudflare.com, esm.sh, fonts.googleapis.com, fonts.gstatic.com) anywhere in HTML, CSS, JS, comments, or even inside the copyable TSX code strings.
- Do NOT use href="./" on interactive demo links; use href="#" with event.preventDefault() so clicking nav links triggers in-studio feedback without reloading or leaving the page.
- Do NOT mention VibeFather, any competitor, or any real tech company brand names inside the demo UI, copy, navigation items, or generated TSX code (except the optional [CREDIT] footer slot).
- Do NOT include any calendar years, dates, timestamps, or copyright years anywhere on the page.
- Do NOT ship external MP3/WAV audio files; synthesize all optional mechanical ticks and chimes purely with the browser Web Audio API, initialized only after the first user gesture and paired with a clear mute toggle.
- Do NOT use restricted component library source code (Aceternity UI, Tailwind Plus, etc.) or commercial fonts.
- Do NOT use clip-path or opacity:0 intersection traps that can leave content blank; every primary studio element must be immediately visible and interactive on load.
- Do NOT emit source maps in production builds (build.sourcemap: false) and ensure zero console errors and zero horizontal overflow at both 1440×900 desktop and 390×844 mobile.

---
— Prompt by VibeFather · https://vibefather.ai/t/magnetic-floating-navbar · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
