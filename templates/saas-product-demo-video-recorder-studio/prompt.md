# SaaS Product Demo Video Studio

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build a high-conversion, zero-backend browser SaaS product demo cinema and smooth auto-zoom video studio for [BRAND] featuring [DEMO_PROJECT]. The application runs a true 60fps deterministic HTML5 Canvas compositor preloaded with 4 crisp procedural SaaS UI mock-scenes (Analytics Dashboard, AI Code Workspace, Billing Checkout, Mobile CRM) plus drag-and-drop custom PNG/JPG screenshot upload. Users choreograph spring-eased zoom-spotlight keyframes on a multi-track timeline or directly on the stage, animate physics-smoothed cursor trajectories with click ripple shockwaves, dial in subtle 3D perspective window tilt, desktop window chrome, studio backdrops, and 16:9 / 9:16 / 1:1 framing, audition procedural Web Audio UI click foley, and export real 60fps MediaRecorder .webm video or crisp 2x PNG frames completely offline in the browser.

- Audience: SaaS founders, indie hackers, product marketers, developer-tool teams, and UI designers creating launch trailers, changelog clips, and feature spotlights.
- Goal: Open immediately into a dramatic, dark-glass cinema demo studio running an active smooth auto-zoom product walkthrough so visitors experience tactile choreography within seconds and can customize or export locally in one click.
- Tone: Cinematic, precision-crafted, creator-studio technical, and high-contrast—like a modern motion-grading desk built for makers shipping flagship launches.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build.sourcemap: false in vite.config.ts so static hosting works cleanly under any subpath with zero source maps.
  - Configure Tailwind theme tokens for obsidian ground (#07090E), frosted carbon glass (#111520), titanium ink (#F1F4FA), slate mist (#8B95AB), electric cyan spotlight (#22D3EE), cinema amber coral (#F97316), and render-ready emerald (#10B981).
  - Import @fontsource/space-grotesk (500, 600, 700), @fontsource/plus-jakarta-sans (400, 500, 600), and @fontsource/jetbrains-mono (400, 500) directly in src/main.tsx—zero external font CDN requests.
  - Centralize all studio copy, variable defaults, backdrop recipes, choreography templates, default keyframe sequences, mock-scene data, and shortcut hints inside src/content.ts.
  - Architect the cinema engine cleanly into modular TypeScript engines: src/studio/spring.ts (deterministic spring-physics easing curves, Catmull-Rom cursor spline, velocity lean calculation), src/studio/mockScenes.ts (4 razor-sharp 2x high-DPI procedural offscreen Canvas SaaS UI renderers with rich fictional metrics, syntax-colored code, checkout flows, and mobile CRM cards), src/studio/compositor.ts (deterministic 60fps Canvas2D renderer with animated mesh/desk backdrops, projective 3D perspective window tilt with specular glass sheen, sleek desktop window chrome, smooth zoom-spotlight camera & radial vignette dimmer, physics cursor + dual-ring click ripples, and toggleable lower-third captions), src/studio/audioFoley.ts (Web Audio API procedural tactile click, zoom-whoosh, and export-chime synthesizer initialized strictly on user gesture), and src/studio/exporter.ts (offline 60fps MediaRecorder WebM captureStream recorder with codec fallback + 2x high-DPI PNG still exporter).
  - Ensure uploaded custom screenshots (via file picker or drag-and-drop onto the stage) load through FileReader/Image data URLs onto same-origin memory so Canvas2D export (both WebM and 2x PNG) never taints or throws security errors.
  - Ensure MediaRecorder WebM export gracefully negotiates MIME types ('video/webm;codecs=vp9', 'video/webm;codecs=vp8', 'video/webm') and renders a live non-blocking progress bar while capturing a complete deterministic playback pass from t=0 to duration, cleanly restoring prior playback state afterward.

## Variables
- [BRAND] — Studio brand name (default: "FrameGlide Studio"). Fictional browser demo video studio brand shown in the top deck, recipe cards, and footer.
- [DEMO_PROJECT] — Active demo project title (default: "Kestrel Metrics Launch Cut"). Name of the active product demo sequence displayed in the studio header and timeline.
- [STUDIO_TAGLINE] — Studio positioning line (default: "Zero-Backend 60fps Product Demo Cinema"). Short descriptive subtitle shown in the studio colophon and feature showcase.
- [DEFAULT_SCENE_URL] — Mock window address bar (default: "app.kestrelmetrics.io/telemetry"). Fictional SaaS product URL rendered inside the sleek desktop window chrome bar.
- [EXPORT_FILENAME_PREFIX] — Exported file prefix (default: "frameglide-launch-demo"). Filename prefix used when downloading local .webm videos and 2x .png frames.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/saas-product-demo-video-studio in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/saas-product-demo-video-recorder-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/saas-product-demo-video-recorder-studio · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
