# Terminal CLI Command Card PNG Studio

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
An offline 2x PNG/SVG aesthetic terminal window & CLI command output graphic designer for [BRAND] ('[BADGE_NOTE]', starter window '[WINDOW_TITLE]', starter command '[DEFAULT_CMD]'). Renders razor-sharp monospace CLI demos across 6 themes and exports 2x Retina PNG, 1x PNG, and clean SVG locally.

- Audience: CLI tool makers, open-source maintainers, developer advocates, technical bloggers, and infrastructure startup founders.
- Goal: Turn boring raw terminal screenshots into crisp, typographically balanced launch visuals in 20 seconds offline — complete with semantic ANSI syntax colors, framing padding, and exact 2x Retina PNG/SVG export.
- Tone: Daylight Swiss developer craft — crisp drafting workspace framing rich, legible high-contrast terminal windows.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Always set base: './' and build.sourcemap: false in vite.config.ts so dist/index.html loads relative ./assets/... scripts and stylesheets (never absolute /assets/...).
  - Import @fontsource/space-grotesk (500, 600, 700), @fontsource/inter (400, 500, 600, 700), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx.
  - Render the exported terminal graphic through a deterministic pure-Canvas + pure-SVG dual renderer so 2x Retina PNG, 1x PNG, and standalone SVG match the live drafting stage pixel-for-pixel offline.

## Variables
- [BRAND] — Terminal demo studio name (default: "ShellFrame"). Invented dev-tool graphic studio name
- [DEFAULT_CMD] — Starter CLI command line (default: "npx forge-cli ship --prod --verify-edge"). Initial command line rendered inside terminal
- [WINDOW_TITLE] — Starter terminal titlebar label (default: "zsh — core-runtime"). Window bar title text
- [BADGE_NOTE] — Studio spec pill in header (default: "OFFLINE 2X PNG · VECTOR SVG"). Technical badge shown in studio toolbar
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/terminal-cli-command-card-png-studio in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/terminal-cli-command-card-png-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/terminal-cli-command-card-png-studio · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
