# Terminal CLI Command Builder Bar

> Developer CLI installer bar with pnpm/npm/bun/yarn switcher, interactive flag chips, burst copy, and live dry-run.

<a href="https://vibefather.ai/components/terminal-cli-command-builder-bar?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/terminal-cli-command-builder-bar/2d1cc2dc-8a38-46ed-b5be-326a7e1746bd/webp.651e914182.webp" width="100%" alt="Terminal CLI Command Builder Bar — Dark Terminal CLI Installer &amp; Flag Composer built by Claude Opus 5.6"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/components/terminal-cli-command-builder-bar?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

A Pure Studio Stage standalone developer tooling component built for open-source SDK docs, CLI launch heroes, framework onboarding sheets, and developer platform landing pages. Centered on a uniform deep terminal charcoal canvas with generous studio breathing room and zero surrounding page chrome, the crisp command composer bar unifies four everyday developer interactions in one compact, tactile card. Along the top bar sits a smooth segmented package manager switcher—pnpm, npm, bun, and yarn—with a gliding active capsule that immediately rewrites the execution prefix between pnpm dlx, npx, bunx, and yarn dlx. Below it, an elevated monospace command viewport renders the live syntax-highlighted CLI invocation with distinct color tokens for runner, package identifier, subcommand, and active flags, pulsing smoothly whenever any flag changes alongside a one-click Copy button that fires an animated checkmark burst with subtle radial spark ticks and a crisp gesture-gated Web Audio terminal chirp. Four toggleable interactive CLI option chips—--ts, --tailwind, --strict, and --edge—open with --ts and --tailwind pre-enabled for immediate visual density and update both the command string and the recessed live dry-run preview strip below. Inside the dry-run strip, developers see the live resolved scaffold manifest and bundle profile dynamically adapt to active flags, complete with an interactive Dry Run trigger that streams three realistic execution lines at 60fps. Sound mute, preset Controls, and a clean decoupled shadcn/Tailwind React TypeScript code drawer remain neatly collapsed inside a bottom-right floating corner pill tagged with data-vf-stage-chrome.

| | |
|---|---|
| Asset kind | [Standalone UI Component](../README.md) |
| Style | Terminal, Dark, Technical |
| Effects | Micro-interactions, Tactile Sound |
| Stack | Vite 6 + React 19 + TypeScript + Tailwind CSS 4 + lucide-react + @tailwindcss/vite |
| shadcn CLI | `npx shadcn@latest add https://vibefather.ai/r/terminal-cli-command-builder-bar.json` |
| Built with | <img src="https://vibefather.ai/icons/tools/claude.svg" width="13" height="13" alt=""> [Claude Opus 5.6](../../models/claude-opus-5-6.md) in Claude Code |
| Access | Free for personal and non-commercial use (CC BY-NC 4.0) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/components/terminal-cli-command-builder-bar?case=2d1cc2dc-8a38-46ed-b5be-326a7e1746bd&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/terminal-cli-command-builder-bar/2d1cc2dc-8a38-46ed-b5be-326a7e1746bd/shot_desktop.657859afe3.webp" width="100%" alt="Terminal CLI Command Builder Bar — Forgekit CLI Installer, built by Claude Opus 5.6 in Claude Code"></a><br>
<b>Forgekit CLI Installer</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/claude.svg" width="12" height="12" alt="">&nbsp;Claude Opus 5.6 in Claude Code · <a href="https://vibefather.ai/components/terminal-cli-command-builder-bar?case=2d1cc2dc-8a38-46ed-b5be-326a7e1746bd&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Fictional developer CLI brand name used in title and exported TSX comments | Forgekit CLI |
| `[CLI_PKG]` | Fictional npm package slug rendered in the live CLI command | forgekit |
| `[CLI_VERB]` | Default CLI subcommand action | init |
| `[APP_DIR]` | Target project directory argument in the command | my-app |

## How to use it

1. Install directly with `npx shadcn@latest add https://vibefather.ai/r/terminal-cli-command-builder-bar.json`, or copy [prompt.md](prompt.md) / run `npx vibefather add terminal-cli-command-builder-bar`.
2. Replace the `[VARIABLES]` with your own brand, labels and palette.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent to adapt to React, Vue, Svelte or plain HTML. [DESIGN.md](DESIGN.md) holds the standalone tokens.

## Make it yours

- An open-source CLI maintainer: set [BRAND] to your tool, [CLI_PKG] to your package, and [CLI_VERB] to init so the copy button hands visitors a working command.
- A framework docs team: change [APP_DIR] to a starter name and keep the --ts and --tailwind chips as the defaults your quickstart recommends, with --strict for teams.
- An indie hacker launching a developer tool: set [BRAND] and [CLI_PKG] to your product, then paste the exported TSX command bar into your landing hero above the install steps.
- A platform onboarding sheet: point [CLI_PKG] at your SDK, rename the subcommand to create, and adjust the dry-run lines to list the files your scaffold really writes.

## FAQ

### What does the Terminal CLI Command Builder Bar actually do?
The Terminal CLI Command Builder Bar is a standalone developer CLI installer and flag composer card on a plain charcoal stage. It shows a package manager switcher for pnpm, npm, bun and yarn, a syntax-highlighted command line, four toggleable option chips (--ts, --tailwind, --strict, --edge), a one-click Copy button with a checkmark burst, and a recessed dry-run strip that streams three terminal lines with the resolved scaffold manifest, runtime target and lockfile.

### How do I change the brand name, package slug and command in this CLI bar?
The Terminal CLI Command Builder Bar prompt has four variables to edit: [BRAND] sets the developer CLI brand name shown in the title and exported code comments, [CLI_PKG] sets the npm package slug in the live command, [CLI_VERB] sets the default subcommand such as init or create, and [APP_DIR] sets the target project directory. Change them in the content file and the command, dry-run preview and copy output follow.

### Is there a free CLI installer widget I can build with AI for my open-source docs?
Yes. The Terminal CLI Command Builder Bar is a free VibeFather template, and its prompt and DESIGN.md are free for personal, non-commercial use under CC BY-NC 4.0, so you can build it for your own open-source project and documentation. Commercial or client work needs Pro, which also unlocks the full prompt and the demo source code.

### Can I drop this command bar into an existing docs page instead of using it as a full site?
The Terminal CLI Command Builder Bar is built as one self-contained React and Tailwind CSS component on a uniform charcoal stage with no headers, navbars or footers, so it is meant to sit inside a docs page or launch hero rather than run as a full site. The prompt keeps the command builder, copy button, dry-run strip and audio separate from the corner chrome, and the collapsed code drawer exports a copyable TSX snippet you can paste into your own project.

### What happens when visitors toggle the --strict or --edge flag in the command bar?
Each chip in the Terminal CLI Command Builder Bar rewrites the command line immediately, with --ts and --tailwind active on load. Toggling --strict or --edge flashes the new token in its own color, updates the flag counter, and changes the dry-run strip below, which lists the resolved config files, runtime target and lockfile with a cold-boot estimate that differs for pnpm, npm, bun and yarn.

### How do I install or reuse the Terminal CLI Command Builder Bar UI component in my project?
Run npx shadcn@latest add https://vibefather.ai/r/terminal-cli-command-builder-bar.json for direct React + Tailwind integration, or copy the prompt (npx vibefather add terminal-cli-command-builder-bar) and replace [BRAND], [CLI_PKG], [CLI_VERB] and [APP_DIR] inside Claude Code, Cursor, or Codex.

### Does Terminal CLI Command Builder Bar work with Vue, Svelte, Ant Design, or non-shadcn apps?
Yes. Alongside React/Tailwind source and shadcn Registry JSON, Terminal CLI Command Builder Bar includes a framework-agnostic prompt and Google Labs DESIGN.md tokens so any AI coding agent can adapt the exact physics, surfaces, and states to your stack.

### Can I use Terminal CLI Command Builder Bar in personal and commercial projects?
Terminal CLI Command Builder Bar's live demo, prompt, DESIGN.md, and shadcn Registry endpoint are free for personal non-commercial projects under CC BY-NC 4.0. Commercial apps and client delivery require VibeFather Pro.

---

[← All assets](../../README.md) · [All UI components](../README.md) · [Terminal CLI Command Builder Bar on VibeFather](https://vibefather.ai/components/terminal-cli-command-builder-bar?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
