# Browser Regex Railroad Visual Debugger

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A flagship, zero-backend browser regular expression railroad syntax diagram visualizer, real-time match and replace inspector, step-count ReDoS backtracking risk analyzer, 12-recipe production library, and one-click TypeScript/Python/Go/Rust validator exporter for [BRAND].

- Audience: Software engineers, security auditors, platform developers, and computer science instructors debugging, explaining, and hardening regular expressions.
- Goal: Let developers visually inspect complex regex structure as crisp interactive SVG railroad flowcharts, verify matches and substitutions in real time, detect catastrophic backtracking traps before shipping, and export idiomatic validator code in one click.
- Tone: Precision optical instrument — crisp, technical, focused, calm under high information density, with zero marketing fluff.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build.sourcemap: false in vite.config.ts so all assets resolve relatively under static hosting with zero source maps.
  - Import @fontsource/space-grotesk (500, 600, 700), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (400, 500, 600, 700) in src/main.tsx.
  - Configure Tailwind custom colors and fontFamily tokens (display: Space Grotesk, sans: Inter, mono: JetBrains Mono) in tailwind.config.ts.
  - Keep all brand metadata, UI strings, 12 curated production recipes, test corpora, cheat-sheet items, and export metadata in one single file: src/content.ts.
  - Implement pure zero-dependency TypeScript modules under src/engine/ for recursive-descent regex AST parsing (parser.ts), hierarchical bottom-up SVG railroad layout (layout.ts), safe step-bounded NFA execution tracing and ReDoS static/dynamic analysis (redos.ts), match/replace evaluation (matcher.ts), and multi-language code generation (exporter.ts).
  - Synthesize subtle optional mechanical click feedback via the Web Audio API in src/engine/sound.ts after the first user gesture, controlled by a visible mute/unmute toggle in the top command bar.

## Variables
- [BRAND] — Workbench brand name (default: "RailRegex Lab"). Displayed in the top command bar, page title, exported snippet comments, and footer.
- [TAGLINE] — Short subtitle shown in header tooltip and code export header (default: "Zero-backend railroad diagrammer & ReDoS backtracking auditor"). Keep under 68 characters.
- [DEFAULT_DOMAIN] — Fictional domain used inside sample URL, email, and log test payloads (default: "api.kestrel-grid.example"). Always use a fictional .example or .invalid domain, never a real vendor.
- [DEFAULT_NAMESPACE] — Identifier prefix used in generated TS/Python/Go/Rust validator exports (default: "rail_validator"). Lowercase snake_case identifier derived from the product.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/browser-regex-railroad-visual-debugger in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/browser-regex-visual-railroad-debugger?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/browser-regex-visual-railroad-debugger · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
