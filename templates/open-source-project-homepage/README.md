# Open Source Project Homepage

> Homepage for an open-source library: copyable install command, tabbed code example, feature grid, contributors and sponsor tiers.

<a href="https://vibefather.ai/templates/open-source-project-homepage?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/open-source-project-homepage/db168576-8894-4359-a96e-b8cecc8bf5dc/webp.d99c3e7b22.webp" width="100%" alt="Open Source Project Homepage — Open Source Library Homepage built by DeepSeek V4.1 Flash and GLM-5.3"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/open-source-project-homepage?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

A single-page homepage for an open-source library: the name and one-line pitch over a copyable install command, a tabbed code example (JavaScript and TypeScript) that shows the library's core call in a statically highlighted panel, a six-card feature grid, a counters row with clearly-sample stars and downloads, a humans strip with contributors as initials avatars, a docs card with a small table-of-contents mock, a sponsor card with drawn tiers, and a changelog teaser of three semver entries. The default content documents an invented zero-dependency validation library, but the structure suits any small open-source package: change the project name, package name, description and star figure and every section — including both code samples and the changelog verbs — still reads true. The look is terminal-warm: a paper canvas, ink text, one terminal-green accent, JetBrains Mono for code, names and counters, Overpass for prose; the code panel's window chrome, all avatars, badges and community glyphs are drawn in code, with no real platform marks anywhere. To adapt it, swap the variables and rewrite the copy in one content file; features, docs mock, changelog and tiers all read from it.

| | |
|---|---|
| Category | [SaaS, AI & App Sites](../../README.md#saas-ai--app-sites) |
| Site type | [Docs](../../types/docs.md) |
| Style | [Terminal](../../styles/terminal.md), [Minimal](../../styles/minimal.md) |
| Effects | Micro-interactions |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + motion + lucide-react |
| Pages | 1 |
| Built with | <img src="https://vibefather.ai/icons/tools/deepseek.svg" width="13" height="13" alt=""> [DeepSeek V4.1 Flash](../../models/deepseek-v4-1-flash.md) in DeepSeek Harness, <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/zcode.svg"><img src="https://vibefather.ai/icons/tools/zcode.svg" width="13" height="13" alt=""></picture> [GLM-5.3](../../models/glm-5-3.md) in ZCode |
| Access | Free for personal and non-commercial use (CC BY-NC 4.0) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/open-source-project-homepage?case=db168576-8894-4359-a96e-b8cecc8bf5dc&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/open-source-project-homepage/db168576-8894-4359-a96e-b8cecc8bf5dc/shot_desktop.3da2f52492.webp" width="100%" alt="Open Source Project Homepage — Cron scheduler library, built by DeepSeek V4.1 Flash in DeepSeek Harness"></a><br>
<b>Cron scheduler library</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/deepseek.svg" width="12" height="12" alt="">&nbsp;DeepSeek V4.1 Flash in DeepSeek Harness · <a href="https://vibefather.ai/templates/open-source-project-homepage?case=db168576-8894-4359-a96e-b8cecc8bf5dc&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/open-source-project-homepage?case=8a911742-c560-4e29-ad52-8c3a8fa8760e&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/open-source-project-homepage/8a911742-c560-4e29-ad52-8c3a8fa8760e/shot_desktop.24a3cbc8c5.webp" width="100%" alt="Open Source Project Homepage — Config validation library, built by GLM-5.3 in ZCode"></a><br>
<b>Config validation library</b><br>
<sub>Built by <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/zcode.svg"><img src="https://vibefather.ai/icons/tools/zcode.svg" width="12" height="12" alt=""></picture>&nbsp;GLM-5.3 in ZCode · <a href="https://vibefather.ai/templates/open-source-project-homepage?case=8a911742-c560-4e29-ad52-8c3a8fa8760e&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Project name | Figleaf |
| `[PKG]` | Package name | figleaf |
| `[WHAT]` | What it is | zero-dependency schema validation for configs and forms |
| `[STARS]` | Star figure | 8.4k |

## How to use it

1. Copy [prompt.md](prompt.md), or run `npx vibefather add open-source-project-homepage` in your project.
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- A CLI tool maintainer: set BRAND and PKG to your binary, rewrite the code sample to show one real command, and swap the features for install, config and flag handling.
- A design-system library: point WHAT at your component package, put the import and one component call in the tabbed sample, and list components in the docs card.
- An indie hacker shipping a paid plugin: keep the free homepage, change the sponsor tiers to licence levels and link the changelog to your release notes.
- A developer-tools team: set STARS to your real figure, replace the initials avatars with your maintainers and rewrite the three changelog entries as semver releases.

## FAQ

### What sections are included in the Open Source Project Homepage template?
The Open Source Project Homepage template is one page with a sticky header chip, a hero with a copyable install command, a tabbed JavaScript and TypeScript code sample with window chrome, a six-card feature grid, a counters row for stars and downloads, a contributors strip with initials avatars, a docs card with a table-of-contents mock, a sponsor card with drawn tiers and a three-entry changelog teaser.

### How do I change the project name, package name and star count?
Four variables drive the whole page: set BRAND to your project name, PKG to the lowercase package name used in the install command and import lines, WHAT to a lowercase phrase describing the library, and STARS to a sample star figure like 8.4k. Every section reads from the content file, so the code samples, features and changelog follow the same values.

### Can I use the Open Source Project Homepage template for free?
The Open Source Project Homepage template is free. Its prompt and DESIGN.md are free for personal, non-commercial use under CC BY-NC 4.0. Commercial use, client work and the source code of the demos need Pro. You can add it to a project with the command npx vibefather add open-source-project-homepage.

### Are the star counts and contributors on the page real?
No. The stars, downloads and contributors are sample content drawn in code, and the template asks you to keep the sample caption near the counters. Contributor avatars are initials circles, and the community glyphs are generic drawings rather than real platform marks. Replace them with your own figures and people, or link the counters to your repository.

### How do I adapt this homepage for my own open-source library?
Rewrite the copy in the single content file: the hero pitch, the six feature lines, both code samples with their highlighted tokens, the docs table-of-contents mock, the sponsor tiers and the three changelog entries. Keep the terminal-warm palette and JetBrains Mono type, then replace every placeholder link with your repository, docs and sponsor pages.

### How do I build an open source project homepage website template with AI?
Copy the prompt from this page or run npx vibefather add open-source-project-homepage, replace [BRAND], [PKG], [WHAT] and [STARS] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demos were built from exactly that text.

### Which AI model built the Open Source Project Homepage website template demo?
The Cron scheduler library case was built by DeepSeek V4.1 Flash in DeepSeek Harness; the Config validation library case was built by GLM-5.3 in ZCode. Each build used the published prompt with nothing added, so you can compare the models side by side.

### What tech stack and pages does the Open Source Project Homepage website template use?
Open Source Project Homepage is a single-page website template tailored for product launches and developer tools, built with React, Tailwind CSS and Motion and micro-interactions. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Can I use the Open Source Project Homepage website template for a client or a business?
The Open Source Project Homepage website template prompt and DESIGN.md are free for personal, non-commercial projects under CC BY-NC 4.0. Client work and commercial use need VibeFather Pro, which also includes the source code of the live demo.

### Does the Open Source Project Homepage website template work on mobile?
Yes. Every Open Source Project Homepage build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All templates](../../README.md) · [More SaaS, AI & App Sites](../../README.md#saas-ai--app-sites) · [Open Source Project Homepage on VibeFather](https://vibefather.ai/templates/open-source-project-homepage?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
