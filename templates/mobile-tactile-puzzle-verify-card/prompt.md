# Mobile Tactile Puzzle Verify Card

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A pure zero-chrome standalone Mobile Tactile Puzzle Verify Card UI component (pure interactive frontend demo widget, zero real security gate) centered cleanly on a bright frosted studio stage (#F5F7FA) for [BRAND]. Users drag a smooth tactile slider thumb to align a glowing frosted geometric jigsaw piece into its recessed cutout on an original procedural vector landscape (defaulting to [SCENE_NAME]), snapping flush with a diagonal light sheen, emerald '[VERIFIED_LABEL]' badge, Web Audio harmonic chime, and one-tap Shuffle control — accompanied by a compact corner Controls and Code pill at fixed bottom-4 right-4.

- Audience: Frontend engineers, design engineers, and mobile product teams building tactile drag-alignment confirmation primitives in React and TypeScript.
- Goal: Deliver a museum-grade, immediately interactive geometric puzzle-slider verify card with accurate SVG clip-path matching, pointer-capture 1:1 drag math, magnetic snap and spring rebound physics, synthesized Web Audio feedback, and a copyable TSX code drawer.
- Tone: Calm, crisp, frosted architectural clarity with tactile mechanical precision and zero marketing clutter.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build: { sourcemap: false } so all static assets resolve cleanly on any subpath with zero source maps.
  - Import @fontsource/plus-jakarta-sans (500, 600, 700) and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx and map them in tailwind.config.ts as sans and mono.
  - Centralize all default brand variables, prompt strings, 4 procedural SVG landscape palette configurations, and puzzle geometry definitions in src/content.ts.
  - Implement a pure Web Audio API synthesizer in src/lib/tactileAudio.ts that lazily activates on first user gesture, honors a visible mute button, and synthesizes soft slider detent ticks, a subtle error dull thud on miss, and a crisp harmonic chime on alignment lock.
  - Guard all CSS keyframes (slider text shimmer, verified sheen sweep, miss micro-shake, shuffle spin) cleanly under @media (prefers-reduced-motion: reduce).

## Variables
- [BRAND] — Fictional workspace or app name (default: "Vespera Verify"). Short invented product label shown in the compact card emblem; never use real security brands.
- [CARD_TITLE] — Verification card header label (default: "Tactile Puzzle Verify Card"). Concise component title shown at the top of the standalone card; never use trademarked security names.
- [PROMPT_LABEL] — Idle slider track instruction (default: "Slide to align puzzle piece"). Short imperative prompt centered inside the horizontal slider rail.
- [VERIFIED_LABEL] — Aligned confirmation badge copy (default: "Verified cleanly"). Short positive confirmation phrase displayed inside the emerald badge on lock.
- [SCENE_NAME] — Default procedural vector landscape (default: "Alpine Daylight Ridge"). Initial procedural SVG artwork theme displayed inside the puzzle viewport.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/mobile-tactile-puzzle-verify-card in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

## Design
### Colors
- Frosted Studio Backdrop `#F5F7FA` — Pure uniform zero-chrome full-viewport studio canvas
- Porcelain Verify Card `#FFFFFF` — Elevated standalone verify card body with crisp 1px slate hairline and layered studio shadow
- Recessed Rail Well `#EDF2F7` — Inset horizontal slider track channel and subtle pill backing
- Calm Slate Ink `#111C2D` — Primary card title, thumb icon contrast, and crisp code drawer headers
- Muted Workspace Slate `#64748B` — Secondary status hints, idle slider copy, and control labels
- Alignment Cobalt Accent `#2563EB` — Active slider drag trail, glowing frosted piece rim during movement, and focus rings
- Verified Emerald Accent `#059669` — Snapped alignment confirmation badge, emerald success track fill, and checkmark stroke
- Rebound Coral Accent `#E11D48` — Brief miss feedback rim and 'Almost — try again' micro-status pill before spring rebound

### Typography
- Card title, track prompt, badges, and drawer controls: Plus Jakarta Sans (OFL), weights 500/600/700
- Elapsed seconds, pixel offset telemetry, and TSX code inspector: JetBrains Mono (OFL), weights 400/500/600

### Layout & motion
- Spacing: Optically centered zero-chrome studio composition with zero page header or footer. The standalone card measures w-[min(396px,calc(100vw-32px))] with 18px internal card padding, 14px vertical rhythm between compact header, 16:9 procedural artwork stage, and 56px-tall tactile slider rail (4px track gutter around a 48px circular thumb).
- Radius: 28px standalone verify card shell, 18px inner procedural landscape artwork frame, 9999px full pill slider rail, circular drag thumb, and status pills, and 18px floating Controls/Code popovers.
- Motion: Pointer-captured slider thumb synchronizes 1:1 with the clipped floating jigsaw puzzle tile horizontally across the landscape with touch-action: none and zero lag.
- Motion: Idle track copy carries a subtle 2.4s horizontal frosted light shimmer; subtle Web Audio micro-ticks trigger smoothly as the user crosses drag progress milestones.
- Motion: Releasing within the alignment tolerance (default 8px) magnetically eases the puzzle piece flush into its recessed cutout in 180ms, sweeps a diagonal white specular sheen across the vector landscape in 520ms, illuminates the emerald verified pill with elapsed drag time (e.g. '0.9s'), and plays a gentle two-note chime.
- Motion: Releasing outside the tolerance triggers a crisp 240ms horizontal micro-shake on the card track and smoothly rebounds both thumb and tile back to x=0 via a requestAnimationFrame damped spring simulation.
- Motion: Tapping Shuffle spins the circular icon 180deg and cross-fades cleanly into the next original procedural SVG landscape and fresh cutout coordinates. All motion respects prefers-reduced-motion: reduce.
- Imagery: 100% pure code-drawn procedural SVG artwork and Lucide iconography with zero external image requests. Ships 4 distinct, luminous multi-layered vector landscapes (Alpine Daylight Ridge, Coastal Lighthouse Cove, Botanical Conservatory, Nordic Dune Horizon) rendered identically in both the main clipped artwork and the floating draggable jigsaw tile via shared SVG coordinate space and deterministic clip-path geometry (Classic Jigsaw, Hex Notch, Arch Tab).

## Pages & Sections
### [BRAND] — [CARD_TITLE] (`index.html`)
1. **Zero-Chrome Frosted Daylight Studio Stage** — A full-viewport pure frosted daylight studio canvas (#F5F7FA) containing ONLY the centered standalone Mobile Tactile Puzzle Verify Card component and the detached corner Controls/Code floating pill. There is strictly NO outer navbar, NO page headline, NO explanatory paragraph, NO feature bullets, and NO visible page footer outside the Controls drawer. At first paint, the standalone verify card sits optically centered at generous, authentic mobile-card scale with its signature jigsaw tile resting cleanly at the left edge and the recessed cutout unmistakably visible across the procedural landscape.
   Layout: min-h-screen w-full overflow-x-hidden bg-[#F5F7FA] flex items-center justify-center p-4 relative, with a whisper-subtle non-interactive cool-daylight radial glow strictly behind the card.
   Motion: Quiet, rock-steady studio stage with zero distracting floating particles or page scrollbars.
2. **Standalone Tactile Puzzle Verify Card** — A refined, tactile white porcelain card (w-[min(396px,calc(100vw-32px))]) structured into three tightly unified bands: (1) Compact Card Header showing a small geometric puzzle-shield SVG emblem for [BRAND], crisp '[CARD_TITLE]' label, dynamic micro-status pill ('Ready', 'Aligning...', '[VERIFIED_LABEL] · 0.9s', or 'Almost — try again' — zero calendar dates/years!), and a tactile 36px circular Shuffle button that loads a new landscape and fresh cutout coordinates; (2) Procedural Vector Landscape & Interactive Jigsaw Stage (responsive 16:9 SVG viewport) displaying the selected original layered landscape ([SCENE_NAME] by default), a cleanly rendered recessed jigsaw cutout socket at randomized (targetX, targetY) with inner depth shadow and subtle dashed frosted guide rim, and the matching glowing frosted floating puzzle piece clipped to the exact same landscape artwork slice and offset horizontally in real time as the slider moves — snapping flush with a diagonal light sheen and an emerald verified pill badge upon alignment; and (3) Tactile 56px Horizontal Slider Rail with a recessed track well (#EDF2F7), progressive cobalt-to-emerald fill bar behind the thumb, shimmering centered '[PROMPT_LABEL]' instruction that fades smoothly as drag begins, and a 48px brushed-porcelain circular drag thumb with tactile grip bars (plus full keyboard support using ArrowLeft/ArrowRight and Enter/Space to align, and a compact 'Shuffle Next' replay button once verified).
   Layout: w-[min(396px,calc(100vw-32px))] rounded-[28px] bg-white border border-[#E2E8F0] shadow-[0_24px_64px_-20px_rgba(15,23,42,0.12),0_4px_12px_-4px_rgba(15,23,42,0.05)] p-[18px] flex flex-col gap-[14px]. Artwork container has aspect-[16/9] rounded-[18px] overflow-hidden relative select-none. Slider rail is h-[56px] rounded-full bg-[#EDF2F7] p-1 border border-[#DCE4EE] relative overflow-hidden touch-none select-none.
   Motion: 1:1 pointer-capture synchronization between slider thumb and clipped SVG jigsaw tile, magnetic snap within tolerance, diagonal specular sweep on verified state, spring-damper rebound on miss, and subtle Web Audio feedback.
3. **Floating Corner Controls & Code Chrome** — A single detached floating frosted pill wrapper fixed strictly at bottom-4 right-4 with the mandatory HTML attribute data-vf-stage-chrome so automated thumbnail and hover-video capture hides it cleanly while live visitors enjoy full interactivity. The pill contains three compact controls: (1) Audio mute/unmute icon button, (2) 'Controls' toggle opening a compact frosted popover anchored above the pill with 4 procedural landscape scene chips ('Alpine Ridge', 'Coastal Cove', 'Conservatory', 'Nordic Dunes'), puzzle piece shape switcher ('Classic Jigsaw', 'Hex Notch', 'Arch Tab'), alignment tolerance slider (4px to 14px, default 8px), 'Auto-Align Demo' and 'Shuffle Puzzle' action buttons, and a subtle muted [CREDIT] attribution line tucked cleanly at the bottom inside the Controls drawer; and (3) 'Code' toggle opening a crisp floating code panel presenting clean, self-contained React + TypeScript source code for the TactilePuzzleVerifyCard component with a one-click 'Copy TSX' button.
   Layout: fixed bottom-4 right-4 z-50 flex flex-col items-end gap-2 with data-vf-stage-chrome on the outer wrapper. Popover drawers constrain width to min(340px, calc(100vw - 32px)) and max-h-[70vh] overflow-y-auto for 0px horizontal overflow at 390x844 mobile.
   Motion: Crisp 160ms opacity and 6px upward translate entrance on open, dismissing cleanly on Escape or click-outside.

## Assets
- font: Self-host Plus Jakarta Sans via @fontsource/plus-jakarta-sans (OFL-1.1) imported directly in src/main.tsx.
- font: Self-host JetBrains Mono via @fontsource/jetbrains-mono (OFL-1.1) imported directly in src/main.tsx.
- icon: Use lucide-react (ISC) for UI icons (RotateCw, Check, SlidersHorizontal, Code2, Volume2, VolumeX, Copy, Sparkles, ArrowRight) and hand-coded SVG paths for the 4 procedural vector landscapes and deterministic jigsaw clip-paths.

## Don'ts
- Do NOT render any outer page navbar, hero heading, description paragraph, marketing cards, or visible page footer outside the standalone verify card; keep the full studio canvas pure #F5F7FA.
- Do NOT forget the data-vf-stage-chrome attribute on the fixed bottom-4 right-4 Controls/Code floating wrapper (and keep the subtle [CREDIT] link strictly inside the Controls drawer).
- Do NOT use the word 'CAPTCHA' or any real security/anti-bot vendor brand names anywhere in the visible title, copy, code labels, or badges — always call it a Tactile Puzzle Verify Card.
- Do NOT draw a fake commercial smartphone bezel, notch, Dynamic Island, or OS status bar around the component.
- Do NOT display any calendar years, full dates, or copyright years anywhere in the UI (only elapsed alignment seconds like '0.9s').
- Do NOT make any external network requests, external image URLs, CDN font loads, or real security backend API calls; render all 4 landscapes and jigsaw cutouts purely in deterministic SVG code and synthesize audio via Web Audio API.
- Do NOT emit source maps in dist/ or cause horizontal overflow at 390x844 mobile or 1440x900 desktop.

---
— Prompt by VibeFather · https://vibefather.ai/t/mobile-tactile-puzzle-verify-card · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
