# Collaborative Live Cursor Presence Pill

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A standalone pure-stage multiplayer workspace presence island paired with a compact live mini-canvas card centered on a calm warm-porcelain studio stage. Displays active teammate avatars with live pulse rings, smooth spring-interpolated named cursors with live typing bubbles, interactive reaction pings, and one-click spotlight-follow mode.

- Audience: Product engineers, design-system teams, and indie makers building collaborative editors, whiteboards, or real-time dashboards.
- Goal: Offer a serene, immediately recognizable multiplayer presence UI component with physically smooth cursor interpolation, zero external network dependencies, optional Web Audio micro-pops, and copyable React/Tailwind TSX.
- Tone: Calm editorial workspace craft: warm porcelain, crisp tactile elevation, joyful multi-hue cursor accents, and effortless clarity.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/dm-sans (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build.sourcemap: false in vite.config.ts so the static bundle serves cleanly from any subpath without source maps.
  - Import @fontsource/dm-sans (500, 600, 700), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (400, 500) directly in src/main.tsx.
  - Configure Tailwind fontFamily tokens (display: DM Sans, sans: Inter, mono: JetBrains Mono) and breathing presence pulse / ping ripple keyframes in src/index.css.
  - Centralize all collaborator profiles, cursor waypoint choreography, live typing phrases, schematic canvas cards, and copyable TSX code inside src/content.ts.
  - Implement src/audio.ts with Web Audio API synthesis for soft marimba-like ping pops, spotlight lock clicks, and reaction chimes (remains silent until first user interaction, with mute control).

## Variables
- [BRAND] — Workspace product name (default: "Canopy Board"). Fictional multiplayer workspace name displayed subtly in the mini-canvas document pill.
- [WORKSPACE_DOC] — Active document title (default: "Sprint Architecture Map"). Compact document label shown inside the mini workspace card header.
- [TEAM_LABEL] — Collaborator group name (default: "Product Core"). Team label shown in the presence overflow roster popover.
- [ACCENT_HEX] — Primary workspace accent (default: "#2563EB"). Primary highlight color for the spotlight badge and interactive focus states.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/collaborative-live-cursor-presence-pill in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

## Design
### Colors
- Warm Porcelain `#F7F6F2` — Flat uniform serene light studio canvas backdrop filling the viewport
- Pure Paper `#FFFFFF` — Floating presence island pill and compact mini-canvas card surface
- Linen Stone `#ECEAE4` — Crisp 1px structural borders, mini-canvas dot pattern, and subtle divider hairlines
- Charcoal Ink `#1C1B18` — Primary headlines, teammate names, and active pill controls
- Warm Slate `#6B675E` — Secondary role subtitles, status captions, and coordinate readouts
- Coral Cursor `#F43F5E` — Teammate 1 cursor, avatar ring, and live typing bubble accent
- Cobalt Focus `#2563EB` — Teammate 2 cursor, Spotlight Follow active badge, and selection outlines
- Emerald Live `#10B981` — Teammate 3 cursor and real-time online presence indicator dots
- Amber Spark `#D97706` — Teammate 4 cursor and interactive reaction ping highlight

### Typography
- Document header, spotlight banner, and block titles: DM Sans (OFL), weights 500/600/700
- Cursor tags, typing bubbles, and hover cards: Inter (OFL), weights 400/500/600
- Live coordinate badge, ping counter, and code drawer: JetBrains Mono (OFL), weights 400/500

### Layout & motion
- Spacing: Centered studio stage (min-h-screen flex items-center justify-center p-4 sm:p-8); single cohesive component stack capped at max-w-[640px] w-full with 16px vertical gap between the floating presence island pill and the integrated live mini-canvas card.
- Radius: Floating presence island pill 9999px, collaborator avatars 9999px, mini-canvas card 22px, inner schematic workspace blocks 14px, cursor name pills and typing bubbles 10px.
- Motion: Continuous requestAnimationFrame damped spring interpolation driving three live collaborator cursors along natural organic waypoint loops across the mini canvas at 60fps.
- Motion: Live animated typing bubble attached to the lead collaborator cursor cycling smoothly between three-dot typing cadence and concise constructive comments.
- Motion: Tactile avatar cluster hover spread (220ms cubic-bezier(0.22, 1, 0.36, 1)) lifting the hovered avatar 3px and revealing a crisp role/activity tooltip.
- Motion: Spotlight Follow camera-ring lock animating a soft color-matched halo and subtle canvas pan/focus ring around the followed collaborator's active target block.
- Motion: Expanding radial ripple ring + floating reaction bubble when the user clicks inside the mini canvas, degrading cleanly under prefers-reduced-motion to gentle static cursor markers.
- Imagery: 100% code-drawn vector craft: bespoke geometric SVG teammate portraits/monogram avatars with crisp tinted backgrounds (no remote photos), original sculpted SVG pointer cursor arrows, subtle dot-grid inside the mini-canvas card only, and Lucide icons (Crosshair, MessageSquare, Sparkles, Radio, Users, Play, Pause, Volume2, VolumeX, Code2, X).

## Pages & Sections
### [BRAND] — Collaborative Live Cursor Presence Pill (`index.html`)
1. **Pure Studio Stage Shell** — A completely uniform #F7F6F2 warm-porcelain studio backdrop with zero top app headers, zero sidebars, zero marketing paragraphs, and zero footers. Centers the single Collaborative Live Cursor Presence Pill & Mini-Canvas composition cleanly at realistic reusable proportions (max-w-[640px] w-full) with crisp mobile responsiveness at 390x844 and zero horizontal overflow.
   Layout: Full-viewport flexbox stage (min-h-screen w-full bg-[#F7F6F2] flex items-center justify-center p-4 sm:p-8) holding strictly the centered multiplayer presence component and the detached corner chrome pill.
   Motion: Quiet uniform warm-porcelain studio canvas letting the crisp white presence island and vibrant collaborator cursors shine.
2. **Floating Multiplayer Presence Island Pill** — Centered directly above the mini-canvas card: a sculpted white `#FFFFFF` pill (`rounded-full border border-[#ECEAE4] shadow-[0_8px_30px_rgba(28,27,24,0.06)] px-3 py-2`) featuring: (1) live emerald breathing dot + `'4 live'` status counter; (2) overlapping stack of 4 bespoke geometric SVG teammate avatars (`Mina Park` Coral `#F43F5E`, `Tomas Vega` Cobalt `#2563EB`, `Priya Nair` Emerald `#10B981`, `Owen Brooks` Amber `#D97706`) that smoothly fan apart on hover and display crisp activity hover cards (`Mina Park · Editing Onboarding`); (3) a clickable `+2` overflow chip opening a compact `[TEAM_LABEL]` roster popover; and (4) a tactile `'Spotlight'` toggle pill on the right. Clicking any teammate's avatar (or the Spotlight button) immediately locks Spotlight Follow mode onto that teammate, illuminating their avatar with a color-matched 2px ring and morphing the pill's right edge to show `'Following Mina · ×'` (pressing Escape or clicking `×` exits cleanly).
   Layout: Horizontal flex pill (`inline-flex items-center gap-2.5 max-w-full flex-wrap justify-center`) centered gracefully above the mini-canvas card; collapses cleanly onto 390px mobile without overflowing.
   Motion: Tactile avatar hover fan-out, breathing emerald live ring, spring-scaled popover reveal, and smooth Spotlight pill width morph.
3. **Live Mini Workspace Canvas & Cursor Choreography** — Directly paired 16px below the presence island (`w-full bg-[#FFFFFF] border border-[#ECEAE4] rounded-[22px] shadow-[0_14px_40px_rgba(28,27,24,0.05)] overflow-hidden`): a minimal 40px top bar with a subtle `[BRAND]` geometric mark, `[WORKSPACE_DOC]` title, and a live `'Click canvas to ping'` interactive hint. Below lies a 310px-tall (270px on mobile) interactive mini canvas with a faint `#E5E3DC` dot-matrix background containing three crisp schematic workspace blocks (`Onboarding Flow`, `Latency Budget`, and `Token Checklist`) rendered as realistic lightweight cards with colored selection outlines when a teammate cursor rests on them. Three spring-interpolated collaborator cursors glide smoothly between blocks: Mina Park (`#F43F5E`) opens directly with a live floating typing bubble (`"Tightening checkout to 2 steps..."` cycling smoothly with animated typing dots), Tomas Vega (`#2563EB`) highlights the `Latency Budget` card, and Priya Nair (`#10B981`) reviews `Token Checklist`. When Spotlight Follow is active, the followed teammate's cursor gains a soft pulsing tracking ring and the card they touch glows gently in their accent color. Clicking anywhere inside the mini canvas drops an instant user reaction ping (`+1`, `Looks sharp`, `Ship it`, or sparkle ripple) at the clicked coordinates with a gentle optional Web Audio pop, and a subtle mini reaction bar (`✨`, `👍`, `💬`) lets visitors choose their ping mode.
   Layout: Three schematic workspace blocks arranged cleanly inside a responsive CSS grid/canvas (`grid-cols-1 sm:grid-cols-3` or cleanly proportioned absolute/grid hybrid with safe padding) so nothing collides or clips at either 1440px or 390px.
   Motion: 60fps requestAnimationFrame damped spring cursor interpolation, smooth typing-dot bounce, live selection border color transitions, and expanding click-ripple pings.
4. **Corner Stage Chrome & TSX Code Drawer** — Pinned strictly to the outer bottom-right corner (`fixed bottom-4 right-4 z-40`) inside a single outer wrapper marked with `data-vf-stage-chrome`: a tiny frosted warm-white floating pill containing (1) a Web Audio mute/unmute icon button, (2) a Controls popover toggle to pause/resume live cursor choreography, cycle active Spotlight teammate, or toggle typing bubbles, and (3) a `'TSX'` button that opens a sleek slide-over drawer (also marked `data-vf-stage-chrome`) displaying clean, drop-in React + Tailwind `<LivePresencePill />` component code with one-click Copy TSX confirmation.
   Layout: Detached bottom-right floating pill (`h-9 rounded-full bg-white/90 backdrop-blur-md border border-[#E5E3DC] shadow-sm`) and closed-by-default right slide-over code drawer (`max-w-[520px] w-[calc(100vw-2rem)]`).
   Motion: 240ms spring drawer entrance; completely hidden during thumbnail and hover-video capture via `data-vf-stage-chrome`.

## Assets
- font: Self-hosted via npm packages @fontsource/dm-sans, @fontsource/inter, and @fontsource/jetbrains-mono (all OFL-1.1).
- icon: Vector icons from lucide-react (ISC license) plus bespoke inline geometric SVG teammate avatars and original sculpted cursor arrows.

## Don'ts
- Do not surround the presence pill and mini-canvas card with a full collaboration app sidebar, top menu bar, marketing copy, or footer.
- Do not omit the data-vf-stage-chrome attribute on the bottom-right floating corner pill wrapper or on the optional slide-over TSX code drawer.
- Do not reference any real design-tool brands, trademarked cursor assets, or real people names.
- Do not load remote avatars, remote fonts, CDN scripts, WebSockets, or external APIs.
- Do not include any calendar years or real-world dates anywhere in copy, comments, or metadata.
- Do not emit source maps in dist/ or cause horizontal overflow at 390x844 mobile viewport.
- Do not hide elements on load with clip-path or IntersectionObserver reveal gates.

---
— Prompt by VibeFather · https://vibefather.ai/t/collaborative-live-cursor-presence-pill · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
