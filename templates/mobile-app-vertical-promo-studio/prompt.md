# Mobile App Vertical Promo Studio

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build an extraordinarily polished, conversion-focused Mobile App Vertical Promo Studio for [STUDIO_NAME], preloaded with the invented flagship app '[APP_NAME]' ('[APP_TAGLINE]', '[FORMAT_SPEC]'). Styled like a crisp Scandinavian creative-production tool (`#0F1117` sleek studio dark shell with warm frosted glass inspector panels, showcasing luminous vibrant vertical & widescreen promo canvases in the center): (1) **5 Complete Procedural Mobile App Showcase Kits (Zero External Images!)** — `Solis Pay` (modern multi-currency wealth & card app with animated balance ring, live spending sparkline, metal virtual card, instant transfer pills), `Tempo Flow` (kinetic AI training & recovery ring coach with heart-rate curve & workout cards), `Atlas Trip` (minimalist boarding pass, flight gate timeline & live map pin cards), `Echo Note` (voice-to-summary workspace with animated audio bars & structured action checklist), and `Botanica Home` (smart ambient thermostat dial & lighting scene tiles) — every screen is rendered crisp and live at 2x DPI directly inside realistic beveled titanium phone frames with dynamic island pill, soft realistic studio drop shadow, and subtle animated screen glint; (2) **6 Dynamic Choreographed Commercial Scenes (00:00 → 00:15)** — `Scene 1: Hero 3D Tilt Reveal`, `Scene 2: Three-Phone Fan-Out Stack`, `Scene 3: Floating Live Notification Burst` (glass notification banners popping smoothly off the bezel with spring bounce!), `Scene 4: 1.8x Feature Spotlight Zoom` (magnifying the interactive dashboard card), `Scene 5: Diagonal Light-to-Dark Theme Sweep`, and `Scene 6: Brand Mark & Download CTA Closer`; (3) **Real-Time Brand, Hardware & Scene Editor** — edit App Name, Scene Headlines, Subtitles, Primary Accent Hue, Hardware Finish (`Natural Titanium`, `Obsidian Matte`, `Alpine Copper`, `Ceramic Silver`), Studio Backdrop (`Soft Daylight Gradient`, `Obsidian Mesh`, `Warm Editorial Sand`, `Cobalt Glow`), and reorder/toggle scenes; (4) **Instant `9:16 Vertical Reels` ↔ `16:9 Widescreen Showcase` Reflow** — cleanly re-choreographs phone scale, multi-phone spread, and kinetic typography for both vertical mobile ads and landscape launch pages; (5) **Tactile Web Audio Promo Sound Design** — snappy swoosh transitions, glass notification pop chimes, subtle sub-bass rhythm pulse, and bright closer chord (with Mute toggle); and (6) **Real Offline Export** — genuine `MediaRecorder` `.webm` promo trailer (with synced audio!), 2x High-DPI App Store Feature Frame `.png`, and JSON project export.

- Audience: Indie mobile app founders, product marketers, UI/UX designers, and creative agencies.
- Goal: Make visitors immediately see how effortlessly they can turn a mobile app concept into a studio-grade 9:16 or 16:9 launch commercial and export a real WebM file.
- Tone: High-converting flagship product marketing: gleaming hardware craft, crisp animated UI screens, kinetic modern energy.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build: { sourcemap: false }.
  - Bundle @fontsource/plus-jakarta-sans (500, 600, 700, 800), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (400, 500) locally in src/main.tsx.
  - Architect 14+ modular TypeScript files across src/promo/ (phoneDevice.ts photorealistic Canvas2D titanium smartphone chassis with dynamic bezel glint, reflections & shadows, appScreens.ts 5 distinct high-DPI live-animated procedural mobile UI screen renderers, scenes.ts 6 choreographed camera/multi-phone/notification/dark-sweep scene engines, promoDirector.ts 60fps timeline & 9:16/16:9 adaptive composer), src/audio/ (promoAudio.ts Web Audio swoosh, glass pop & sub-groove synthesizer with MediaStreamDestination), src/presets/ (appKits.ts 5 complete original app kits), src/exporters/ (webmExporter.ts), and src/components/ (TopBar.tsx, PromoStage.tsx, SceneList.tsx, AppInspector.tsx, PromoTimeline.tsx, ExportModal.tsx).
  - Open pre-scrubbed to Scene 3 / Scene 2 highlight frame (e.g. t=4.8s in sleek 16:9 showcase OR 9:16 vertical framed sharply in the center) showing a dramatic angled titanium phone + fanned secondary cards + floating translucent notification pill + razor-sharp kinetic headline so the hero capture looks like a real commercial!
  - Verify all 5 app kits, all 6 scenes, all 4 hardware finishes, 9:16 ↔ 16:9 toggle, inline headline editing, Play/Scrub transport, and Export modal across 1440x900, 1920x1080, and 390x844 mobile in Playwright.

## Variables
- [STUDIO_NAME] — Studio brand name (default: "ReelMock"). Invented mobile promo studio name
- [APP_NAME] — Default showcase app (default: "Solis Pay"). Invented mobile app name
- [APP_TAGLINE] — Default app tagline (default: "Effortless Multi-Currency Treasury"). Short app value proposition
- [FORMAT_SPEC] — Supported video formats (default: "9:16 Reels · 16:9 Trailer"). Aspect ratio spec label
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/mobile-app-vertical-promo-studio in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/mobile-app-vertical-promo-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/mobile-app-vertical-promo-studio · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
