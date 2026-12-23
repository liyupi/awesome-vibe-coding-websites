# Social Reels Hooks Motion Kit

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build a punchy **14-Block Vertical 9:16 Short-Form Video Hook & Caption Studio** for '[STUDIO_NAME]' starring '[HOOK_TEXT]' and handle '[CREATOR_HANDLE]'. Center stage showcases a crisp **9:16 Vertical Phone Monitor** (plus optional `16:9` switch and toggleable **Reels/Shorts Safe-Zone Overlay** showing where platform buttons sit so text never gets covered!). Left rail lists **14 deterministic 60fps vertical motion hooks**: (1) **Karaoke Word-Pop Captions** (active word scales + highlights with spring punch); (2) **Split-Screen Before / After Wipe** (animated divider bar comparing Old vs New); (3) **3-Second Attention Hook Stamp** (`[HOOK_TEXT]` high-contrast impact card); (4) **3-Point Rapid Checklist Pop** (staggered checkmark chimes); (5) **Editorial Quote & Waveform Card**; (6) **Stat Shock Counter** (`0 → 10,000+` vertical punch); (7) **Side-by-Side A/B Verdict Card**; (8) **Floating Notification Hook Stack** (3 rapid message alerts); (9) **Countdown Timer Opener (`3 · 2 · 1 · GO`)**; (10) **Myth vs Reality Flip Split**; (11) **Step-by-Step Progress Bar Overlay**; (12) **Highlight Marker Underline Reveal**; (13) **Clean Product Callout Pill**; (14) **Creator Follow & Link End-Card** (`[CREATOR_HANDLE]`). Right inspector supports live Hook/Caption editing, Color Theme presets (`Neon Mint / Kinetic Amber / Editorial Paper / Cyber Cobalt`), optional Web Audio pop SFX, **Export 9:16 60fps WebM**, **Export 2x PNG**, and **HTML+GSAP / Remotion TSX / AI Prompt** code copy.

- Audience: Short-form video creators, indie hackers posting build-in-public clips, and social growth marketers.
- Goal: Produce scroll-stopping vertical 9:16 video hooks and captions in seconds with safe-zone guides and deterministic code export.
- Tone: High-energy kinetic editorial punch: bold high-contrast typography, zero cluttered clutter, safe-zone aware.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/plus-jakarta-sans (OFL), @fontsource/space-grotesk (OFL), @fontsource/jetbrains-mono (OFL)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build: { sourcemap: false }.
  - Self-host all @fontsource font packages imported in src/main.tsx; zero external font or CDN requests.
  - Architect 18+ modular files across src/motion/ (reelHooks.ts 14 deterministic `renderReelAt(ctx, w, h, t, cfg)` vertical Canvas renderers, codeExport.ts GSAP/Remotion builders), src/audio/ (popSfx.ts), src/export/ (reelExport.ts 1080x1920 scaled WebM & PNG), and src/components/ (HookSidebar.tsx, VerticalStage.tsx, ReelInspector.tsx).
  - Keep the 9:16 vertical stage comfortably sized inside the 1440x900 desktop viewport with zero clipping and safe-zone overlay toggleable.
  - In any copyable code snippet (HTML+GSAP / Remotion TSX / CSS), ALWAYS write clean ESM package imports (e.g. `import gsap from 'gsap'` or `import { useCurrentFrame, interpolate } from 'remotion'`) and NEVER write external CDN URLs (no jsdelivr, unpkg, cdnjs, or fonts.googleapis strings anywhere in source).
  - Zero console errors, zero calendar years, zero trademarked brand names, and zero <a href='./'> links. Ensure crisp responsive layout on both 1440x900 desktop and 390x844 mobile viewports.

## Variables
- [STUDIO_NAME] — Studio brand name (default: "HookReel"). Studio wordmark
- [HOOK_TEXT] — Default viral hook line (default: "3 UI tricks in 15 seconds"). Main hook text displayed on vertical canvas
- [CREATOR_HANDLE] — Creator handle (default: "@studioflow"). Shown on creator badge and end-card
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/social-reels-hooks-motion-kit in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/social-reels-hooks-motion-kit?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/social-reels-hooks-motion-kit · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
