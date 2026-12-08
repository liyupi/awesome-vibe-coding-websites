# Feature Release Announcement Card Studio

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A fast, practical offline release-announcement and changelog graphic studio with split live editor, 6 curated studio backdrops, 3 code-drawn product mockup frames (Browser UI / Terminal CLI / Speed Benchmark), 16:9 and 4:5 aspect toggles, localStorage preset library, and genuine 2x high-DPI PNG export rendered via HTML5 Canvas 2D.

- Audience: Indie hackers, technical founders, developer advocates, and product marketers who publish frequent feature drops and want clean launch graphics in seconds.
- Goal: Let anyone customize a sharp, designer-grade product release card and export a crisp 2x PNG completely offline without opening heavy design software.
- Tone: Crisp, maker-focused, energetic, and ultra-functional—every control directly changes the artboard with immediate visual clarity.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist`. No backend, no server code, no external APIs.
- Setup:
  - npm install

## Variables
- [BRAND] — Product name (default: "OrbitShip"). Invented SaaS or developer tool name shown on card
- [DEFAULT_VERSION] — Default version badge (default: "v2.4 SHIP LOG"). Release pill label
- [DEFAULT_HEADLINE] — Starter headline (default: "Zero-Config Preview Environments"). Bold launch headline shown on artboard
- [DEFAULT_HANDLE] — Footer URL or handle (default: "orbitship.io/releases"). Bottom card URL label
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/feature-release-announcement-card-studio in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

## Design
### Colors
- studio-shell `#0D0F13` — Dark studio workspace frame emphasizing the live card
- panel-surface `#151821` — Left editor panel & toolbar background
- border-subtle `#262B38` — Hairline studio chrome separators
- text-bright `#F8FAFC` — Primary editor typography
- electric-indigo `#6366F1` — Primary studio export CTA & default card accent
- acid-emerald `#10B981` — Speed delta metrics & terminal success status

### Typography
- Card display headlines & studio title: Space Grotesk (OFL), weights 600/700
- Editor controls & card feature bullets: Plus Jakarta Sans (OFL), weights 400/500/600
- Version pills, CLI terminal mockup & telemetry numbers: JetBrains Mono (OFL), weights 400/500/600

### Layout & motion
- Spacing: Zero-bloat full-viewport studio chrome on 1440x900 desktop (380px scrollable editor rail left + generous centered artboard canvas right with subtle dot-grid stage), stacking cleanly artboard-top / controls-below on 390x844 mobile.
- Radius: 10px on studio cards/buttons, customizable corner framing on the exported announcement graphic.
- Motion: Instant smooth transitions when switching aspect ratio (16:9 <-> 4:5), backdrop theme, or mockup frame
- Motion: Subtle tactile confirmation state when copying card config or triggering 2x PNG download
- Imagery: 100% vector & HTML5 Canvas 2D artboard rendering (crisp procedural mesh gradients, blueprint grid lines, code-drawn Browser UI window, Terminal CLI deploy output, and Speed Benchmark comparison bars). Zero external bitmaps so canvas.toDataURL('image/png') never taints.

## Pages & Sections
### OrbitShip — Feature Release Announcement Card Studio (`index.html`)
1. **Top Studio Toolbar** — Studio wordmark ('ReleaseForge Studio'), quick starter template switcher (3 built-in release presets: 'Major Launch', 'CLI Speed Drop', 'Editorial Light'), Aspect Ratio segmented toggle ('16:9 Social / Changelog' 1600x900 vs '4:5 Portrait Feed' 1080x1350), Save Preset button, and primary high-contrast 'Export 2x PNG' button.
   Layout: Compact 60px top dark toolbar keeping the entire studio workspace immediately usable above the fold.
2. **Left Live Editor Rail** — Organized into crisp compact sections: (1) Copy: Product Brand ([BRAND]), Version Pill ([DEFAULT_VERSION]), Headline ([DEFAULT_HEADLINE]), Footer URL ([DEFAULT_HANDLE]), and 3 editable Feature Highlight bullets; (2) Mockup Frame Selector: toggle between 'Browser UI' (mini analytics/deploy dashboard preview), 'Terminal CLI' (command line ship output with timing bars), and 'Speed Benchmark' (Before vs After ms bar comparison with customizable metric labels); (3) Visual Style: 6 curated studio backdrops (Obsidian Indigo Mesh, Emerald Terminal Dark, Swiss Paper Grid, Warm Sunset Gradient, Midnight Slate Blueprint, Crimson Mono Editorial), Brand Accent color swatches, and Grid Texture / Subtle Glow toggles.
   Layout: 380px fixed scrollable control column on desktop with clean grouped controls and live character clarity.
3. **Right Live Artboard Stage & 2x Canvas Exporter** — Centered live preview stage rendering the exact announcement graphic inside a clean dotted workbench backdrop, paired with dimension readout ('1600 x 900 px @ 2x' or '1080 x 1350 px @ 2x') and quick action bar ('Export 2x PNG', 'Copy Highlights Markdown', 'Reset Starter'). The PNG export draws the complete graphic deterministically onto an offscreen high-DPI HTML5 Canvas 2D matching the live preview (backdrop gradient, optional blueprint grid, brand pill, wrapped headline, 3 bullet highlights, selected code-drawn mockup frame, and footer URL) and triggers an immediate file download.
   Layout: Flexible right stage centering the proportioned card with clean zoom-to-fit padding on desktop and responsive full-width stage on 390px mobile.
4. **Saved Release Presets Strip** — Compact localStorage-backed preset drawer/strip allowing users to save custom release configurations, reload them in one click, or delete saved drafts.
   Layout: Clean compact bar anchored below the live stage.

## Assets
- font: Self-host @fontsource/space-grotesk, @fontsource/plus-jakarta-sans, and @fontsource/jetbrains-mono via npm imports in src/main.tsx
- icon: Use lucide-react icons for Download, Terminal, Monitor, Gauge, Sparkles, Copy, Save, Trash2, and Check

## Don'ts
- Do not display any real SaaS brands or platform logos (no Linear, Vercel, Raycast, X/Twitter, GitHub, Product Hunt).
- Do not put specific calendar years anywhere on the starter release cards, changelog labels, or UI chrome (use 'v2.4 SHIP LOG', 'Release 14').
- Do not draw external or cross-origin images onto the Canvas; keep all card visuals 100% procedural Canvas 2D / local fonts so 2x PNG download works cleanly offline without SecurityError.
- Do not make the exported PNG blank or misaligned—verify font loading via document.fonts.ready and exact line-wrapping inside the Canvas renderer.
- Do not bury the live artboard below a marketing hero—open immediately into the split card studio.

---
— Prompt by VibeFather · https://vibefather.ai/t/feature-release-announcement-card-studio · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
