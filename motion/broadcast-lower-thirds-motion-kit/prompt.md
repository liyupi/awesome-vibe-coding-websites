# Broadcast Lower Thirds Motion Kit

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build an interactive **14-Style Broadcast & Creator Lower-Thirds Motion Workbench** for '[STUDIO_NAME]' displaying live customizable nameplate '[SPEAKER_NAME]' / '[SPEAKER_ROLE]'. Features a 3-pane studio layout: left catalog of **14 deterministic lower-third templates** (`Editorial Accent Bar`, `Glass Floating Pill`, `Documentary Serif Slate`, `Tech Telemetry HUD`, `Split Two-Tone Ribbon`, `Minimalist Swiss Rule`, `Social Handle Callout`, `Live Chapter Index Card`, `Podcast Quote Overlay`, `Breaking Ticker Strip`, `Kinetic Bracket Frame`, `Warm Film Sub-Plate`, `Vertical Creator Tag`, `Dual-Speaker Interview Split`), centered **60fps Deterministic Canvas Monitor** with Backdrop switcher (`Studio Gradient / Dark Keynote / Warm Desk / Transparent Alpha Grid`), Safe-Zone Title Guides toggle (`Action/Title Safe`), `16:9 / 9:16` toggle, and scrubbable 4-second In → Hold → Out timeline; right inspector with Name/Role/Badge inputs, Position corner picker (`Bottom-Left / Bottom-Center / Bottom-Right`), Color swatch bar, **Export 60fps WebM**, **Export Transparent 2x PNG**, and **HTML+GSAP / Remotion TSX / AI Prompt** copy tabs.

- Audience: YouTube creators, documentary editors, livestreamers, and AI video pipeline builders.
- Goal: Enable instant customization, alpha PNG/WebM export, and deterministic GSAP/Remotion code reuse for 14 broadcast lower-thirds.
- Tone: Broadcast graphics deck: crisp title-safe alignment, smooth In/Hold/Out easing curves, zero visual clutter.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/plus-jakarta-sans (OFL), @fontsource/inter (OFL), @fontsource/jetbrains-mono (OFL)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build: { sourcemap: false }.
  - Self-host all @fontsource font packages imported in src/main.tsx; zero external font or CDN requests.
  - Architect 16+ modular files across src/motion/ (lowerThirdRenderers.ts 14 pure deterministic `renderAt(ctx, w, h, t, params)` functions with crisp enter 0–0.22, hold 0.22–0.78, exit 0.78–1.0 choreography, codeSnippets.ts GSAP/Remotion generators), src/export/ (exportMedia.ts transparent PNG & WebM), and src/components/ (PresetGrid.tsx, MonitorStage.tsx, Inspector.tsx).
  - Default playhead starts in the Hold phase (`t = 0.45`) with Title-Safe guides toggleable so the initial render shows a razor-sharp nameplate immediately.
  - In any copyable code snippet (HTML+GSAP / Remotion TSX / CSS), ALWAYS write clean ESM package imports (e.g. `import gsap from 'gsap'` or `import { useCurrentFrame, interpolate } from 'remotion'`) and NEVER write external CDN URLs (no jsdelivr, unpkg, cdnjs, or fonts.googleapis strings anywhere in source).
  - Zero console errors, zero calendar years, zero trademarked brand names, and zero <a href='./'> links. Ensure crisp responsive layout on both 1440x900 desktop and 390x844 mobile viewports.

## Variables
- [STUDIO_NAME] — Tool brand name (default: "ChromaThird"). Studio name in header
- [SPEAKER_NAME] — Demo speaker name (default: "Elena Rostova"). Primary line on lower-third overlay
- [SPEAKER_ROLE] — Demo speaker title (default: "Staff Design Engineer"). Subtitle on lower-third overlay
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/broadcast-lower-thirds-motion-kit in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

## Design
### Colors
- Broadcast Dark `#0A0E15` — Monitor frame and control panels
- Panel Slate `#131A26` — Inspector cards and preset tiles
- Crisp White `#F8FAFC` — Primary lower-third text
- Broadcast Emerald `#10B981` — Default accent stripe and live badge
- Cobalt Key `#3B82F6` — Secondary accent preset

### Typography
- Display: Plus Jakarta Sans (OFL), weights 600/700
- Body: Inter (OFL), weights 400/500/600
- Mono: JetBrains Mono (OFL), weights 400/500

### Layout & motion
- Spacing: Clean 3-pane broadcast workstation with generous monitor viewport and crisp 12px control spacing.
- Radius: 12px monitor bezel, 8px controls and nameplate corners.
- Motion: Asymmetric In (exponential ease-out), steady Hold, and crisp Exit choreography driven purely by normalized time `t`
- Imagery: Procedural studio backdrop scenes + true transparent alpha checkerboard + crisp vector lower-third plates.

## Pages & Sections
### Broadcast Lower Thirds Motion Kit (`index.html`)
1. **14-Template Lower-Third Rail** — Searchable and filterable list of all 14 broadcast nameplate & chapter overlays.
   Layout: 260px left rail
2. **Broadcast Monitor & Safe-Zone Scrubber** — Centered 16:9/9:16 canvas with transparent alpha mode, title-safe guide toggle, and In/Hold/Out playhead.
   Layout: Fluid center stage
3. **Live Copy, Export & GSAP/Remotion Panel** — Speaker text inputs, position picker, transparent 2x PNG & WebM exports, and deterministic code copy.
   Layout: 300px right inspector

## Assets
- font: Self-hosted @fontsource OFL typefaces bundled locally via Vite.
- icon: Crisp lucide-react ISC vector icons plus pure procedural Canvas/WebGL/SVG motion rendering.

## Don'ts
- Never include external CDN URLs (jsdelivr, unpkg, cdnjs, fonts.googleapis) even inside copyable code strings.
- Never use real trademarked company/product names or calendar years.
- Never use unseeded Math.random() inside frame rendering; all motion blocks must be pure deterministic functions of time t.
- Never leak external CDN links inside exported snippets.

---
— Prompt by VibeFather · https://vibefather.ai/t/broadcast-lower-thirds-motion-kit · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
