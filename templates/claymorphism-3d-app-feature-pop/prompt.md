# Claymorphism 3D App Feature Pop

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A pure-stage, zero-chrome full-bleed warm matte cream (#FBF6F0) 60fps deterministic Claymorphism 3D consumer-app feature highlight reel for fictional app studio [BRAND] ('PEBBLE DAY'). Right at t = 0.00s, all three plush sculpted 3D matte clay feature cards—pistachio (#A7E3C2) for '[CARD_ONE]' ('Zero Setup'), coral (#FF9F89) for '[CARD_TWO]' ('Instant Sync'), and sky lilac (#C4B5FD) for '[CARD_THREE]' ('Works Offline')—are ALREADY floating cheerfully at >= 84% focal dominance with plump 32px radii, tactile dual upper-left inner highlights and lower-right clay rim shading, soft colored tabletop drop shadows, bespoke sculpted 3D clay icons, and oversized raised 3D checkmark badges. Across a seamless 6.8-second deterministic loop exposed via window.__vfSeek(t), the three clay cards levitate smoothly in staggered sinusoidal rhythms while sequentially executing bouncy elastic squash-and-stretch squishes that pop each card's oversized 3D matte checkmark orb outward alongside playful pastel clay bead bursts before resting together in joyful checked harmony and springing smoothly back to frame 0. On initial load, only the live 60fps claymorphism stage and ONE collapsed bottom-right floating capsule (<= 40px tall, carrying data-vf-stage-chrome) appear; Controls/Export popover and slide-over React/Motion, GSAP, and Plain HTML Code drawer open strictly on demand.

- Audience: Consumer app founders, mobile UX designers, indie SaaS makers, and product marketers creating warm, tactile 3D feature highlight clips.
- Goal: Deliver an irresistibly tactile, joyful 60fps Claymorphism 3D app feature highlight motion right from t = 0.00s with deterministic window.__vfSeek(t) seeking, authentic dual inner/outer sculpted matte clay lighting across pistachio, coral, and sky lilac cards, staggered spring squash-and-stretch checkmark pops ('Zero Setup', 'Instant Sync', 'Works Offline'), gesture-gated warm wooden marimba pop Web Audio toggle, live card copy editing, 3 pastel clay colorways, offline 60fps WebM and 2x PNG export, and synchronized React/Motion, GSAP, and Plain HTML code tabs with zero external network requests.
- Tone: Joyful sculpted tactile warmth — matte pastel polymer clay, soft sunlit cream studio lighting, juicy spring squash physics, and crisp playful clarity.

## Stack
- Framework: Vite 6 + React 19 + TypeScript
- Styling: Tailwind CSS 4
- Libraries: lucide-react (ISC), @tailwindcss/vite (MIT), @fontsource/nunito (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './', plugins: [react(), tailwindcss()], and build: { sourcemap: false, target: 'es2020', outDir: 'dist' } so dist/ deploys cleanly as static files with relative paths.
  - Import self-hosted Fontsource faces in src/main.tsx (@fontsource/nunito/600.css, 700.css, 800.css, 900.css; @fontsource/plus-jakarta-sans/400.css, 500.css, 600.css, 700.css; @fontsource/jetbrains-mono/400.css, 500.css) and configure display, sans, and mono tokens in src/index.css via @theme. Explicitly await document.fonts.ready before painting Canvas 2D rounded card titles and immediately repaint once ready so frame 0 renders crisp and centered.
  - Organize the project into clean modular TypeScript/TSX files: src/main.tsx, src/App.tsx, src/content.ts, src/types/clay.ts, src/engine/springPhysics.ts, src/engine/clayPrimitives.ts, src/engine/canvasRenderer.ts, src/engine/layers/creamBackdropLayer.ts, src/engine/layers/clayCardsLayer.ts, src/engine/layers/confettiBeadsLayer.ts, src/audio/marimbaPopSfx.ts, src/export/exporter.ts, src/export/codeGenerators.ts, src/components/ClayStage.tsx, src/components/FloatingActionCapsule.tsx, src/components/ControlsPopover.tsx, and src/components/CodeDrawer.tsx.
  - Implement a pure deterministic time engine renderClayFrame(ctx, width, height, elapsedSec, config) driven solely by elapsed seconds t in [0, 6.8) (408 frames = 6.8s seamless loop at 60fps, speed-scalable 0.5x–2.0x) using analytical underdamped spring equations in springPhysics.ts and layered soft clay bevel/inner-shadow/drop-shadow painters in clayPrimitives.ts so every card squish ratio, 3D checkmark orb overshoot bounce, and pastel clay bead arc is 100% pixel-reproducible via window.__vfSeek(t). Expose window.__vfSeek = (t: number) => void, window.__vfDuration = 6.8, and window.__vfPlay = () => void on window.
  - Centralize all default variables ([BRAND], [CARD_ONE], [CARD_TWO], [CARD_THREE]), 3 consumer-app presets ('Zero Setup · Instant Sync · Works Offline', 'Fast Scan · Cloud Vault · Family Share', 'No Ads · Daily Streak · Dark Mode'), 3 sculpted pastel clay palettes (Pastel Trio default #FBF6F0, Sorbet Peach & Mint #FDF7F2, Cloud Berry Studio #F6F5FB), aspect dimensions (16:9 1920x1080, 9:16 1080x1920, 1:1 1080x1080, Alpha 1920x1080), and export filename helpers in src/content.ts.

## Variables
- [BRAND] — Fictional consumer app name displayed softly in the small clay studio pill above the cards (default: "PEBBLE DAY"). Short invented friendly app name shown subtly above the trio and used as the exported WebM/PNG filename prefix.
- [CARD_ONE] — Feature headline on the pistachio (#A7E3C2) sculpted 3D matte clay card (default: "Zero Setup"). 2 to 3 crisp benefit words displayed boldly on the first plush clay card.
- [CARD_TWO] — Feature headline on the coral (#FF9F89) sculpted 3D matte clay card (default: "Instant Sync"). 2 to 3 crisp benefit words displayed boldly on the center plush clay card.
- [CARD_THREE] — Feature headline on the sky lilac (#C4B5FD) sculpted 3D matte clay card (default: "Works Offline"). 2 to 3 crisp benefit words displayed boldly on the third plush clay card.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/claymorphism-3d-app-feature-pop in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/claymorphism-3d-app-feature-pop?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/claymorphism-3d-app-feature-pop · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
