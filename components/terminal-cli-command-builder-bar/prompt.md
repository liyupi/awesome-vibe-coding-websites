# Terminal CLI Command Builder Bar

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A Pure Studio Stage standalone UI component for [BRAND] centered on a uniform deep terminal charcoal solid canvas (#080B11) with zero permanent headers, navbars, marketing paragraphs, sidebars, or footers. Presents a razor-sharp developer CLI installer and flag composer bar featuring: (1) a compact top header bar with a 4-option segmented package manager switcher ('pnpm', 'npm', 'bun', 'yarn') featuring a gliding active background pill that updates the runner prefix live (pnpm dlx / npx / bunx / yarn dlx), plus a subtle live flag counter badge; (2) a recessed dark-terminal live syntax-highlighted command line viewport rendering the full composed command (e.g. 'pnpm dlx [CLI_PKG]@latest [CLI_VERB] [APP_DIR] --ts --tailwind') with color-coded tokens, smooth character/token highlight flash animations on every change, and a high-contrast 1-click Copy button that triggers an animated checkmark burst with SVG micro-spark ticks and a 'Copied' confirmation badge; (3) four toggleable interactive CLI option chips ('--ts', '--tailwind', '--strict', '--edge') with '--ts' and '--tailwind' pre-active on load so the resting state looks rich and authentic, updating the command and manifest immediately on click; (4) an integrated recessed live dry-run preview strip inside the card bottom displaying live computed scaffold telemetry (active module list, estimated install speed tailored to pnpm/npm/bun/yarn, target runtime badge) plus a clickable 'Dry Run' micro-button that animates 3 crisp terminal output lines with zero dates/years; and (5) subtle gesture-gated Web Audio terminal chirp and tactile key-click synthesis, with Mute, Controls popover, and copyable shadcn/Tailwind React TypeScript Code drawer folded inside a bottom-right corner pill tagged with data-vf-stage-chrome.

- Audience: Developer-tools founders, open-source maintainers, documentation engineers, and frontend designers building high-conversion CLI quickstart widgets.
- Goal: Present one ultra-crisp, tactile dark terminal CLI command builder bar at realistic reusable dimensions on a uniform charcoal studio stage, allowing visitors to switch package managers, toggle CLI flags, run a live dry-run preview, copy the generated command with joyful micro-feedback, and grab clean TSX code.
- Tone: Razor-sharp dark terminal engineering craft — crisp tabular geometry, high-contrast syntax tokens, snappy tactile detents, and zero clutter.

## Stack
- Framework: Vite 6 + React 19 + TypeScript
- Styling: Tailwind CSS 4
- Libraries: react (MIT), react-dom (MIT), lucide-react (ISC), tailwindcss (MIT), @tailwindcss/vite (MIT), @fontsource/space-grotesk (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './', plugins: [react(), tailwindcss()], and build: { sourcemap: false, minify: 'esbuild' }.
  - Import self-hosted @fontsource/space-grotesk (500, 600, 700), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx with zero external CDN links.
  - Organize cleanly across modular files: src/content.ts, src/types/cli.ts, src/lib/cliBuilder.ts, src/lib/terminalAudio.ts, src/lib/codeExport.ts, src/hooks/useReducedMotion.ts, src/components/CliCommandBuilder.tsx, src/components/CopyBurstButton.tsx, src/components/DryRunStrip.tsx, src/components/StageCornerChrome.tsx, src/components/ControlsPopover.tsx, src/components/CodeDrawer.tsx, src/App.tsx, src/main.tsx, and src/index.css.
  - Pin the outer bottom-right floating corner chrome container (holding Sound mute toggle, Controls button/popover, and Code drawer trigger/slide-over) at fixed bottom-4 right-4 (16px inset) and ALWAYS add the exact HTML attribute data-vf-stage-chrome on that outer fixed wrapper so automated card thumbnails and hover videos cleanly hide corner chrome while keeping it 100% interactive in the live demo.
  - Implement accurate package manager runner mappings in src/lib/cliBuilder.ts: pnpm -> 'pnpm dlx', npm -> 'npx', bun -> 'bunx', yarn -> 'yarn dlx', each paired with realistic deterministic dry-run timing metrics (pnpm ~1.4s, npm ~2.6s, bun ~0.5s, yarn ~1.8s) and exact lockfile names (pnpm-lock.yaml, package-lock.json, bun.lock, yarn.lock). Never include calendar dates or years anywhere.
  - Render the live syntax-highlighted command line as structured interactive token spans: muted prompt '$' (#64748B), runner prefix in bright sky cyan (#38BDF8), package name [CLI_PKG]@latest in warm frost white (#F8FAFC), subcommand [CLI_VERB] in amber gold (#FBBF24), target directory [APP_DIR] in crisp slate (#CBD5E1), and each active CLI flag ('--ts' #38BDF8, '--tailwind' #2DD4BF, '--strict' #A78BFA, '--edge' #34D399) with a crisp 280ms CSS character-highlight shimmer / key-keyed pop animation whenever toggled or switched.
  - Implement CopyBurstButton.tsx with clipboard copy (plus clean fallback if Clipboard API is unavailable), morphing the Copy icon into an emerald Check icon surrounded by an 8-ray animated SVG spark burst over 420ms and displaying 'Copied' for 1800ms before resetting cleanly.
  - Implement DryRunStrip.tsx right inside the bottom band of the CLI card: on resting load, display a live 3-line dry-run preview reflecting the currently active package manager and flags (e.g. resolved config files like tsconfig.json + tailwind.config.ts, runtime target Node/Edge, and lockfile + cold-boot speed), plus an interactive 'Dry Run' button that re-streams the 3 concise terminal lines sequentially with a live progress pulse over ~950ms.
  - Synthesize subtle procedural Web Audio terminal feedback in src/lib/terminalAudio.ts (zero external audio files, initialized strictly inside direct user pointer/keyboard gestures): crisp soft mechanical switch tick when toggling flags or switching package managers, a pleasant ascending dual-tone terminal chirp on Copy success, and a subtle completion ping at the end of Dry Run, honoring the mute toggle inside data-vf-stage-chrome.
  - Keep src/components/CliCommandBuilder.tsx, CopyBurstButton.tsx, DryRunStrip.tsx, cliBuilder.ts, and terminalAudio.ts cleanly decoupled from StageCornerChrome so the Code drawer exports a clean, self-contained, zero-CDN shadcn/Tailwind + React TypeScript snippet (CliCommandBuilder.tsx) with 1-click Copy TSX.

## Variables
- [BRAND] — Fictional developer CLI brand name used in title and exported TSX comments (default: "Forgekit CLI"). Short invented developer tooling brand, never a real framework trademark.
- [CLI_PKG] — Fictional npm package slug rendered in the live CLI command (default: "forgekit"). Lowercase hyphenated package name without real trademarks.
- [CLI_VERB] — Default CLI subcommand action (default: "init"). Short CLI verb such as init, create, or scaffold.
- [APP_DIR] — Target project directory argument in the command (default: "my-app"). Short directory slug shown after the subcommand.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/terminal-cli-command-builder-bar in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

## Design
### Colors
- Deep Terminal Charcoal `#080B11` — Full-bleed 100dvh uniform solid studio backdrop canvas with zero gradients or grid patterns
- Console Surface Slate `#0E131D` — Primary centered CLI command builder card container with hairline top sheen
- Recessed Shell Well `#090D14` — Live command input viewport, segmented switcher track, and dry-run terminal strip bed
- Technical Hairline Border `#1E2738` — Crisp 1px card outline, section dividers, inactive chip border, and chrome pill edge
- Terminal Frost White `#F8FAFC` — Package identifier token, active package manager label, and Copy button text
- Shell Muted Slate `#8B98AE` — Inactive package manager labels, prompt glyph, helper counts, and secondary dry-run text
- Runner Sky Cyan `#38BDF8` — Package runner prefix (pnpm dlx / npx / bunx / yarn dlx), --ts active chip, and focus ring
- Tailwind Teal Spark `#2DD4BF` — --tailwind active chip accent and live command highlight shimmer
- Strict Iris Violet `#A78BFA` — --strict active chip accent and dry-run type-check tag
- Copy Success Emerald `#10B981` — Animated Copy check burst, --edge active chip, and dry-run ready status indicator

### Typography
- Card status headers, Dry Run badge & Controls titles: Space Grotesk (OFL), weights 500/600/700
- Segmented package manager tabs, Copy label & stage chrome: Inter (OFL), weights 400/500/600
- Live CLI command line, flag chips, dry-run terminal lines & TSX code: JetBrains Mono (OFL), weights 400/500/600

### Layout & motion
- Spacing: Full-viewport 100dvh centered flexbox studio stage positioning ONE sleek developer CLI command builder card dead-center on uniform #080B11 with generous deep terminal charcoal breathing room on all four sides. At 1440x900 desktop, the centered card uses authentic reusable developer-docs width: max-w-[660px] w-full, structured cleanly into four crisp horizontal bands — 52px package manager header bar, 72px live syntax-highlighted command line + Copy button well, 54px interactive CLI flag chips bar, and ~122px recessed live dry-run preview strip (total resting height ~320px) so the component commands crisp focus and frames cleanly under smart camera. At 390x844 mobile, the card fits cleanly inside calc(100vw - 24px), the command viewport scrolls horizontally internally without wrapping awkwardly, the 4 option chips wrap smoothly in a clean 2x2 or flex-wrap row, and outer horizontal overflow remains strictly 0px. Outer bottom-right corner chrome pins strictly at 16px inset (bottom-4 right-4).
- Radius: 18px main CLI builder card container, 12px recessed command line viewport and dry-run output well, 10px segmented package manager track and Copy button, 9999px interactive CLI flag chips, status dots, and bottom-right corner chrome pill, 16px Controls popover, 14px left radius on Code drawer.
- Motion: Gliding segmented manager switch: switching pnpm / npm / bun / yarn glides the active indicator pill over 200ms cubic-bezier(0.22, 1, 0.36, 1) and flashes the updated runner prefix token.
- Motion: Token highlight flash on flag toggle: clicking --ts, --tailwind, --strict, or --edge smoothly pops the flag token into or out of the live command string with a subtle 280ms luminous underline sweep.
- Motion: Copy checkmark burst: clicking Copy morphs the icon to a crisp emerald checkmark with an 8-ray animated SVG spark burst over 420ms and smooth 'Copied' pill state.
- Motion: Interactive Dry Run stream: clicking 'Dry Run' sequentially reveals 3 realistic scaffold preview lines over ~950ms with a subtle pulsing emerald terminal indicator.
- Motion: Gesture-gated Web Audio terminal chirp: soft tactile switch ticks on manager/flag clicks and a crisp dual-tone chime on Copy, obeying mute and prefers-reduced-motion.
- Imagery: 100% precision code-rendered dark terminal interface geometry, custom tokenized command syntax highlighting, animated inline SVG copy spark burst, and Lucide vector icons (zero photographs, zero third-party logos, zero external network assets).

## Pages & Sections
### [BRAND] — Terminal CLI Command Builder Bar (`index.html`)
1. **Pure Terminal Charcoal Studio Stage** — Full-viewport uniform pure deep terminal charcoal solid studio canvas (#080B11) with zero top navbar, zero hero title or marketing copy, zero sidebars, and zero page footer. Centers ONE razor-sharp developer CLI installer and flag composer bar in the optical middle of the viewport.
   Layout: min-h-[100dvh] w-full bg-[#080B11] flex items-center justify-center p-3 sm:p-8 overflow-x-hidden relative.
   Motion: Static uniform pure solid #080B11 backdrop canvas with zero background gradients or ambient noise.
2. **Package Manager Switcher & Command Bar Header** — Sleek top chrome row inside the card (#0E131D surface, 1px #1E2738 bottom hairline) featuring a compact terminal chevron badge on the left, a 4-way segmented package manager control ('pnpm', 'npm', 'bun', 'yarn') with a smoothly animated active background pill, and a subtle tabular active-flag count pill ('2 flags' updating dynamically as options toggle) on the right.
   Layout: Card wrapper: w-full max-w-[660px] rounded-[18px] border border-[#1E2738] bg-[#0E131D] shadow-[0_28px_68px_-20px_rgba(0,0,0,0.88),inset_0_1px_0_rgba(255,255,255,0.05)] overflow-hidden. Header row: flex flex-wrap items-center justify-between gap-2 px-4 py-3 border-b border-[#1E2738].
   Motion: 200ms cubic-bezier(0.22, 1, 0.36, 1) gliding active pill across pnpm / npm / bun / yarn.
3. **Live Syntax-Highlighted Command Line & Copy Burst** — Primary focal strip rendering a recessed dark-shell command box (#090D14, 1px #1E2738 border, rounded-[12px]) with monospace syntax-highlighted command tokens: muted '$' prompt, sky-cyan runner prefix ('pnpm dlx' / 'npx' / 'bunx' / 'yarn dlx'), crisp frost package slug ('[CLI_PKG]@latest'), amber verb ('[CLI_VERB]'), target dir ('[APP_DIR]'), and live color-coded flag tokens ('--ts', '--tailwind', etc.) that flash smoothly on toggle. Anchored at the right end sits a tactile 'Copy' button (Copy icon + 'Copy' label) that copies the full command string and triggers an animated emerald checkmark burst with 8 crisp SVG micro-spark ticks and a soft Web Audio chirp.
   Layout: Px-4 pt-4 pb-3; inner well flex items-center justify-between gap-3 rounded-[12px] border border-[#1E2738] bg-[#090D14] pl-4 pr-2.5 py-2.5; command line container uses flex-1 min-w-0 overflow-x-auto whitespace-nowrap font-mono text-[13px] sm:text-[14px].
   Motion: 280ms token highlight flash on every command mutation and 420ms emerald SVG spark burst on Copy.
4. **Toggleable Interactive CLI Option Chips** — Clean horizontal strip beneath the command box presenting four tactile toggleable option chips: '--ts' (TypeScript config, active by default), '--tailwind' (Tailwind CSS v4 preset, active by default), '--strict' (Strict lint & type guard), and '--edge' (Edge runtime bundle). Each chip shows an indicator dot or check mark, monospace flag label, and crisp active border/tint color when enabled, plus a subtle 'Reset' micro-link when modified from defaults.
   Layout: Px-4 pb-4 flex flex-wrap items-center justify-between gap-2; chips sit in flex flex-wrap items-center gap-2.
   Motion: 140ms tactile border glow, dot illumination, and 0.97 press detent on toggle.
5. **Live Dry-Run Preview Strip** — Recessed footer strip inside the card (#090D14 bed separated by 1px #1E2738 top hairline) showing an instant live dry-run manifest that dynamically recomputes from the selected package manager and active flags: a compact header line ('DRY-RUN PREVIEW' with emerald live dot, estimated install time like '~1.4s · pnpm-lock.yaml', and a clickable 'Dry Run' button) followed by 3 crisp monospace preview lines listing resolved files (e.g. 'package.json, tsconfig.json, tailwind.config.ts'), active runtime profile ('Node 22' or 'Edge Worker'), and zero-date completion summary ('Ready to scaffold · 4 modules'). Clicking 'Dry Run' smoothly replays the 3-line terminal sequence.
   Layout: Border-t border-[#1E2738] bg-[#090D14] px-4 py-3.5 font-mono text-[12px] leading-[1.6].
   Motion: Sequential 3-line terminal reveal with live emerald status dot on 'Dry Run' click.
6. **Corner Stage Chrome Pill (data-vf-stage-chrome)** — Pinned strictly to the outer bottom-right corner inside an outer fixed wrapper carrying the exact HTML attribute data-vf-stage-chrome. Renders ONE minimal smoked-charcoal capsule pill (height 38px, 1px #1E2738 border, bg-[#0E131D]/95 backdrop-blur-md) containing three triggers separated by 1px dividers: (1) Sound mute/unmute icon button (Volume2/VolumeX synced to Web Audio); (2) 'Controls' button (SlidersHorizontal icon); and (3) 'Code' button (Code2 icon). Collapsed by default on load and automatically hidden in card thumbnails and hover preview videos via data-vf-stage-chrome.
   Layout: Outer wrapper carries data-vf-stage-chrome and pins fixed bottom-4 right-4 z-30.
   Motion: Crisp 140ms hover tint and press scale detent.
7. **Floating Controls Popover & Copyable TSX Code Drawer** — Both panels live inside the data-vf-stage-chrome wrapper and stay collapsed on initial load. Clicking 'Controls' opens a compact dark popover above the corner pill offering: (1) Command Verb preset ('init', 'add', 'upgrade'); (2) Quick Flag Presets ('Default', 'All Flags', 'Minimal'); (3) Syntax Accent Theme ('Cyan Technical', 'Emerald Matrix', 'Amber Phosphor'); and (4) Stage Canvas swatch ('Terminal #080B11', 'Pitch #04060A', 'Slate #0E131D'). Clicking 'Code' opens a sleek right slide-over drawer displaying the clean, decoupled, self-contained, zero-CDN shadcn/Tailwind + React TypeScript snippet (CliCommandBuilder.tsx) reflecting the active CLI configuration, with a 1-click 'Copy TSX' button and instant 'Copied TSX' confirmation.
   Layout: Controls popover: fixed bottom-[64px] right-4 z-40 w-[296px] max-w-[calc(100vw-24px)] rounded-[16px] border border-[#1E2738] bg-[#0E131D] p-4 shadow-[0_24px_60px_-14px_rgba(0,0,0,0.88)]. Code drawer: fixed right-0 top-0 bottom-0 z-50 w-full max-w-[560px] flex flex-col border-l border-[#1E2738] bg-[#070A10] text-[#F8FAFC]; both close on Escape or outside click.
   Motion: Controls popover fades/scales cleanly over 180ms; Code drawer slides from right over 240ms.

## Assets
- icon: lucide-react (ISC license) installed locally via npm for terminal, copy, dry-run, and stage chrome icons (Terminal, Copy, Check, Play, RotateCcw, Sparkles, Volume2, VolumeX, SlidersHorizontal, Code2, X), paired with custom inline SVG copy burst spark rays.
- font: Self-hosted via @fontsource/space-grotesk (OFL-1.1), @fontsource/inter (OFL-1.1), and @fontsource/jetbrains-mono (OFL-1.1) imported in src/main.tsx; zero external CDN links.

## Don'ts
- Do NOT omit the exact HTML attribute data-vf-stage-chrome on the outer fixed bottom-right floating corner chrome wrapper (pinned at 16px inset via bottom-4 right-4).
- Do NOT render any permanent top navbar, page heading, marketing paragraph, sidebar, open toolbar, or page footer anywhere on the studio stage.
- Do NOT add background gradients, spotlights, grid patterns, or ambient radial glows across the default #080B11 deep terminal charcoal studio canvas; keep the outer studio backdrop strictly uniform pure solid #080B11.
- Do NOT render any 'VibeFather' or 'Template by VibeFather' credit text, badge, or link anywhere in the live UI — omit [CREDIT] rendering on this pure-stage standalone component.
- Do NOT include any calendar years or date strings anywhere in the CLI command, dry-run preview lines, or exported code comments.
- Do NOT use real framework, cloud host, or SaaS trademarks in the fictional CLI package slug or dry-run output (only standard package managers pnpm, npm, bun, yarn).
- Do NOT include external CDN URLs, Google Fonts links, third-party script URLs, or external audio files anywhere in HTML, CSS, JS, or inside the Code drawer's exported TSX string.
- Do NOT initialize or play Web Audio before the first direct user pointer or keyboard gesture.
- Do NOT allow horizontal overflow at 390x844 mobile or 1440x900 desktop, and never gate initial visibility behind scroll or IntersectionObserver opacity-0.

---
— Prompt by VibeFather · https://vibefather.ai/t/terminal-cli-command-builder-bar · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
