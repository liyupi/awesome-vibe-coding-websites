# Glass Chat Typing Reply Demo FX

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A full-viewport 60fps deterministic motion studio occupying 85%+ of the viewport, presenting a frosted-glass dark SaaS AI chat prompt-and-streaming-reply demo over a deep precision obsidian canvas (#06070B) with true alpha-transparent toggle. Choreographs user prompt keystroke typing into a glowing glass composer, message submit transition, three pulsing thinking dots, and token-by-token structured answer streaming with glowing key metric pills, mini latency bars, and tactile synthesized Web Audio keystrokes. Includes compact bottom-right Play/Pause, timeline scrubber, live prompt/reply Controls drawer, watermark-free 60fps WebM and 2x PNG export, and tabbed Web / HyperFrames / Remotion code export.

- Audience: AI SaaS founders, developer-tool marketers, motion designers, and product teams crafting crisp assistant workflow demo clips.
- Goal: Provide an instant, editable 60fps AI chat motion studio whose real-time stage, 2x PNG capture, 60fps WebM export, and HyperFrames/Remotion snippets stay 100% deterministic and visually identical.
- Tone: Precision dark SaaS engineering, luminous optical glass, crisp and focused.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build.sourcemap: false in vite.config.ts so dist/ runs cleanly as static files from any subpath.
  - Import @fontsource/plus-jakarta-sans (400/500/600/700) and @fontsource/jetbrains-mono (400/500/600) in src/main.tsx and wait for document.fonts.ready before snapshot/video exports so Canvas text metrics match precisely.
  - Render the entire frosted-glass chat workspace, glowing composer, typed prompt cursor, user bubble, three pulsing thinking dots, token-by-token streaming reply card, animated mini bar chart, and key metric pills inside a single deterministic high-DPI 2D Canvas renderer src/engine/chatDemoScene.ts exposing renderAt(ctx, width, height, timeSec, config) so live 60fps playback, 2x PNG export, and 60fps WebM recording are 100% synchronized and support true alpha transparency.
  - Store default copy, accent presets, and synchronized Web/HyperFrames/Remotion code generators in src/content.ts; isolate MediaRecorder/PNG export in src/lib/exporter.ts and Web Audio keystroke/chime synthesis in src/lib/sound.ts.

## Variables
- [BRAND] — Fictional AI workspace name (default: "Vela Ops"). Invented SaaS or developer copilot name shown beside a geometric emblem in the frosted chat header.
- [USER_PROMPT] — User prompt typed into composer (default: "Audit checkout latency and isolate top p95 bottleneck"). Concise 6–12 word prompt typed live in the composer and lifted into the user message bubble.
- [AI_HEADLINE] — Structured AI answer headline (default: "Regional edge cache miss drives 62% of p95 checkout tail latency."). Crisp lead sentence streamed at the top of the structured reply card.
- [AI_BODY] — Streaming AI answer detail (default: "Switching edge-pricing-v2 to stale-while-revalidate trims p95 response time to 142ms while keeping inventory locks strictly consistent across all active regions."). Concise technical answer paragraph streamed token-by-token beneath the headline.
- [METRIC_PILLS] — Three key metric pills (Label: Value | ...) (default: "p95 Latency: 142ms | Delta: -38% | Availability: 99.94%"). Three pipe-separated key metrics rendered as glowing tabular pills inside the reply card.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/glass-chat-typing-reply-demo-fx in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

## Design
### Colors
- Obsidian Stage `#06070B` — Deep precision dark solid background behind subtle atmospheric radial glow; cleared to true alpha in Transparent mode.
- Frosted Slate Glass `#101420` — Primary translucent smoked-glass chat stage container with crisp top specular rim bevel.
- Elevated Panel Glass `#181F30` — Nested frosted surfaces for the structured AI answer card, key metric pills, and glowing prompt composer.
- Electric Cyan `#38BDF8` — Signature composer active halo, live streaming token caret beam, and primary technical focus accent.
- Signal Indigo `#818CF8` — Luminous user message bubble gradient tint, pulsing thinking dots highlight, and sparkline chart bar accent.
- Telemetry Emerald `#34D399` — Positive delta metric pill glow (-38%), live engine status beacon, and verified completion chip.
- Porcelain Text `#F3F6FB` — High-contrast crisp typography for user prompt, answer headline, and tabular metric values.
- Cool Slate `#94A3B8` — Secondary captions, model engine pill, reasoning telemetry, and subtle composer hint text.

### Typography
- UI & Streaming Copy Sans: Plus Jakarta Sans (OFL), weights 400/500/600/700
- Metrics & Timecode Mono: JetBrains Mono (OFL), weights 400/500/600

### Layout & motion
- Spacing: Full-viewport 100vw x 100svh motion stage occupying 90%+ of viewport area; centered frosted-glass chat workspace sized cleanly up to 740px wide on desktop and dynamically inset with 16px horizontal safe margins on 390px mobile and 9:16 vertical reels so wrapped prompt lines, reply copy, and metric pills never clip.
- Radius: 24px outer frosted glass workspace shell, 18px user bubble and structured AI reply card, 16px glowing prompt composer, 999px key metric pills and compact bottom-right floating control bar.
- Motion: Seamless 9.0-second 60fps deterministic loop driven purely by renderAt(t): fast crisp keystroke typing into glowing composer (t=0.0s–0.85s), tactile Send detent and user bubble lift (t=0.85s–1.10s), three pulsing glass thinking dots with spectral reasoning shimmer (t=0.95s–1.65s), token-by-token structured answer card streaming with glowing caret, animated 4-bar sparkline, and spring-popped metric pills (t=1.55s–6.85s), and editorial specular sheen hold (t=6.85s–9.0s) wrapping cleanly back to t=0.0s.
- Motion: Clearly composed hero composition already vivid at t=0.8s–1.5s: the full smoked-glass dark SaaS stage, glowing composer, submitted indigo-glass user bubble, animated three-dot thinking pulse, and opening structured reply shimmer are immediately legible with zero blank canvas.
- Motion: Elastic spring overshoot easing on user bubble entrance, thinking dot wave oscillation (120deg phase offsets), smooth cubic-out bar chart growth, and subtle diagonal specular reflection sweep across the glass card surface.
- Motion: Optional Web Audio API synthesizes subtle tactile mechanical keystrokes synced to character indices during typing, a soft crisp send chime at t=0.85s, and delicate micro-ticks as key metric pills pop in (muted until user click).
- Imagery: 100% deterministic high-DPI Canvas craftsmanship: layered frosted dark-glass surfaces with translucent inner bevel gradients, subtle ambient sapphire/cyan radial depth aura, custom geometric workspace emblem (zero commercial OS window traffic-light dots), glowing composer border beam, animated 4-bar latency mini visualization, and fine architectural dot matrix at 4% opacity. Zero external images or audio files.

## Pages & Sections
### [BRAND] — Glass Chat Typing Reply Demo FX (`index.html`)
1. **Full-Viewport 60fps Glass Chat Motion Stage** — Edge-to-edge full-viewport motion stage occupying 85%+ of the screen, centering one sleek frosted-glass precision dark SaaS AI chat demo card over deep obsidian (#06070B) with atmospheric cyan-indigo radial glow and optional hairline dot grid (switching cleanly to subtle checkerboard preview and true transparent alpha channel in Transparent mode). Inside the frosted glass card (with zero fake OS traffic-light dots): Top Strip displays a crisp original geometric emblem + [BRAND] ('Vela Ops') + model badge pill ('Core-v4') + glowing Telemetry Emerald 'LIVE' status dot and compact latency indicator ('0.42s' — strictly zero calendar years or dates). Main Transcript Area choreographs: (1) Right-aligned luminous indigo-tinted glass User Prompt Bubble ([USER_PROMPT]) gliding in cleanly after composer submission; (2) Three pulsing frosted-glass Thinking Dots oscillating in smooth phase beside an animated shimmer status chip ('Correlating edge traces...'); (3) Left-aligned Structured AI Answer Card expanding smoothly and streaming token-by-token with a glowing Electric Cyan caret bar, revealing [AI_HEADLINE], wrapped [AI_BODY] with highlighted inline monospace metrics, an animated 4-bar comparative latency mini sparkline, and three crisp glowing Key Metric Pills ([METRIC_PILLS]) popping in with spring precision. Bottom Glowing Composer Bar renders the live character-by-character typing animation, glowing cyan border energy, animated Send button detent, and subtle follow-up prompt hint during the end hold. Responsive typography and clean multi-line word wrapping guarantee zero cropped text or clipped pills on 390x844 mobile and 9:16 portrait frames.
   Layout: Fixed full-viewport container `fixed inset-0 w-screen h-svh overflow-hidden flex items-center justify-center` housing the responsive high-DPI `<canvas>` filling the stage (or cleanly letterboxed to 16:9 / 1:1 / 9:16 when an explicit export aspect preset is selected in Controls).
   Motion: Runs automatically at 60fps via deterministic `renderAt(t)` loop (`duration = 9.0s`), with vivid composed hero frame already visible at t=0.8s–1.5s, pauseable and scrubbable to any exact millisecond; under `prefers-reduced-motion`, pauses gracefully on a crisp completed mid-stream hero frame (`t = 4.6s`) until the user presses Play or scrubs.
2. **Compact Bottom-Right Studio Transport, Controls, Export & Code Chrome** — One compact dark-glass floating studio bar pinned strictly to the bottom-right corner (`fixed bottom-4 right-4 left-4 sm:left-auto z-40`) with the mandatory `data-vf-stage-chrome` attribute so automated thumbnail and hover-video captures hide chrome cleanly while live visitors get full creative control. Packs neatly without crowding: (1) Play/Pause button (Spacebar shortcut), (2) compact interactive timeline scrubber with 3 clickable beat markers ('Type' / 'Think' / 'Stream') and tabular mono timecode (`01.2s / 09.0s`), (3) Web Audio tactile keystroke/chime toggle, (4) Solid Dark / Alpha Transparent background toggle, and (5) three collapsible drawer toggles closed by default: 'Controls', 'Export', and 'Code'. Controls drawer: live editable fields for [BRAND], [USER_PROMPT], [AI_HEADLINE], [AI_BODY], and [METRIC_PILLS]; dark-glass accent theme presets (Electric Cyan #38BDF8, Signal Indigo #818CF8, Telemetry Emerald #34D399, Warm Amber #F59E0B); Frame Aspect switcher (Full Stage / 16:9 / 1:1 / 9:16); Playback Speed (0.75x / 1x / 1.25x); Ambient Glow toggle; and a quiet hairline divider at the bottom holding the [CREDIT] link ('Template by VibeFather'). Export drawer: (a) 'Export 2x PNG' button capturing the exact current frame at 2x resolution with solid obsidian or true alpha transparency, and (b) 'Export 60fps WebM' button recording a watermark-free full 9.0s 60fps deterministic loop via canvas.captureStream(60) + MediaRecorder with live percentage progress bar and instant download. Code drawer: tabbed code inspector with three synchronized copyable tabs—'Web', 'HyperFrames', and 'Remotion'—dynamically updated with the user's edited prompt, reply, metrics, and colors, each featuring a one-click Copy button.
   Layout: Floating bottom-right bar `fixed bottom-4 right-4 left-4 sm:left-auto z-40` with `data-vf-stage-chrome`, sleek single-row dark frosted pill on desktop and clean compact wrap on 390px mobile with zero horizontal overflow; popover drawers anchored `fixed bottom-[72px] right-4` with `max-w-[min(420px,calc(100vw-32px))]` (`min(560px, calc(100vw - 32px))` for Code) and `max-h-[70vh] overflow-y-auto`.
   Motion: Popovers rise 6px with a 200ms cubic-bezier(0.16, 1, 0.3, 1) ease-out fade; pressing Escape or clicking outside closes cleanly.

## Assets
- icon: Install lucide-react (ISC) for crisp 1.5px stroke icons (Play, Pause, Volume2, VolumeX, Layers, SlidersHorizontal, Download, Code2, Copy, Check, RotateCcw, Sparkles, Send, X).
- image: All frosted-glass card layers, ambient radial glows, geometric brand emblem, pulsing thinking dots, animated sparkline bars, and glowing metric pills are rendered procedurally in HTML5 Canvas with zero external images or video files.
- font: Self-host Plus Jakarta Sans and JetBrains Mono via @fontsource npm packages (OFL-1.1) imported in src/main.tsx. Record all packages and licenses in ASSETS.md.

## Don'ts
- Never use any real AI lab, chatbot, model provider, or SaaS brand names or logos anywhere in copy, code, or sample prompts.
- Never draw recognizable desktop OS window traffic-light buttons or commercial phone/laptop device bezels around the chat card.
- Never surround the motion stage with permanent marketing hero copy, top navigation bars, sidebars, or visible page footers; place the [CREDIT] link strictly inside the collapsible Controls drawer.
- Always include the attribute data-vf-stage-chrome on the fixed bottom-right floating transport/Controls/Export/Code wrapper so automated thumbnail and hover-video capture stays 100% pure.
- Never leave the canvas blank or faded out during t=0.0s–1.5s; ensure a clearly composed, high-contrast frosted-glass chat hero frame is visibly active at t=0.8s–1.5s.
- Never allow wrapped prompt text, streaming reply copy, or metric pills to clip off-screen on 390x844 mobile or 9:16 portrait frames.
- Never display any calendar date or four-digit year anywhere in chat headers, timestamps, telemetry, or controls.
- Never mention any competitor names anywhere in copy, tabs, or source files.
- No backend, no external APIs, no CDN scripts or remote fonts, no source maps in dist/, and zero console errors on desktop 1440x900 and mobile 390x844.

---
— Prompt by VibeFather · https://vibefather.ai/t/glass-chat-typing-reply-demo-fx · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
