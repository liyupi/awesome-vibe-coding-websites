# Browser Extension Landing Page

> Workshop-dark extension page with an animated code-drawn browser mockup, feature trio, privacy manifesto and drawn install buttons.

<a href="https://vibefather.ai/templates/browser-extension-landing-page?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/browser-extension-landing-page/6b408dfc-8074-4044-a6d6-ad77fbf9bb45/webp.aa2eb8d049.webp" width="100%" alt="Browser Extension Landing Page — Extension Page with Browser Mockup built by DeepSeek V4.1 Flash and GLM-5.3"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/browser-extension-landing-page?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

A single-page site that launches one browser extension: a hero anchored by a CSS browser-window mockup running a scripted animation of the extension at work (cluttered page, popup, clean page); a three-step 'how it works' rail synced to the mockup; a feature trio with drawn glyphs; a plain-language privacy manifesto; a review row; drawn generic install buttons with a manual-download note; and a short FAQ. The default content follows an invented extension, but the structure suits any extension, userscript or desktop tool. The look is workshop dark: graphite ground, warm paper text, one amber accent, everything code-drawn — no photographs, no browser-vendor marks. All copy lives in one content file; swapping the variables rewrites the page.

| | |
|---|---|
| Category | [SaaS, AI & App Sites](../../README.md#saas-ai--app-sites) |
| Site type | [Landing Page](../../types/landing-page.md) |
| Style | [Dark](../../styles/dark.md), [Minimal](../../styles/minimal.md) |
| Effects | Micro-interactions, Scroll Animation |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + motion + lucide-react |
| Pages | 1 |
| Built with | <img src="https://vibefather.ai/icons/tools/deepseek.svg" width="13" height="13" alt=""> [DeepSeek V4.1 Flash](../../models/deepseek-v4-1-flash.md) in DeepSeek Harness, <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/zcode.svg"><img src="https://vibefather.ai/icons/tools/zcode.svg" width="13" height="13" alt=""></picture> [GLM-5.3](../../models/glm-5-3.md) in ZCode |
| Access | Free for personal and non-commercial use (CC BY-NC 4.0) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/browser-extension-landing-page?case=6b408dfc-8074-4044-a6d6-ad77fbf9bb45&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/browser-extension-landing-page/6b408dfc-8074-4044-a6d6-ad77fbf9bb45/shot_desktop.617726b68c.webp" width="100%" alt="Browser Extension Landing Page — Tab manager extension, built by DeepSeek V4.1 Flash in DeepSeek Harness"></a><br>
<b>Tab manager extension</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/deepseek.svg" width="12" height="12" alt="">&nbsp;DeepSeek V4.1 Flash in DeepSeek Harness · <a href="https://vibefather.ai/templates/browser-extension-landing-page?case=6b408dfc-8074-4044-a6d6-ad77fbf9bb45&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/browser-extension-landing-page?case=40135812-f117-4a8b-8bea-6a9a5c2bc587&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/browser-extension-landing-page/40135812-f117-4a8b-8bea-6a9a5c2bc587/shot_desktop.73511c738f.webp" width="100%" alt="Browser Extension Landing Page — Reading-mode extension, built by GLM-5.3 in ZCode"></a><br>
<b>Reading-mode extension</b><br>
<sub>Built by <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/zcode.svg"><img src="https://vibefather.ai/icons/tools/zcode.svg" width="12" height="12" alt=""></picture>&nbsp;GLM-5.3 in ZCode · <a href="https://vibefather.ai/templates/browser-extension-landing-page?case=40135812-f117-4a8b-8bea-6a9a5c2bc587&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Extension name | Hushpage |
| `[JOB]` | What it does | strips clutter from any article and hands you clean, readable pages |
| `[SHORTCUT]` | Shortcut | Alt+Shift+H |

## How to use it

1. Copy [prompt.md](prompt.md), or run `npx vibefather add browser-extension-landing-page` in your project.
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- A tab manager extension: set BRAND to your name, JOB to closing duplicate tabs, and rewrite the popup toggle and slider to match your real controls.
- A developer tool or userscript: keep the workshop-dark look, set SHORTCUT to your binding and swap the feature trio for permission notes developers check first.
- An indie hacker launching a first extension: use the drawn install buttons and manual-download note, and point them at your own listing before launch.
- A writing or reading tool: set JOB to cleaning up pages, keep the reading-mode popup and rewrite the privacy manifesto around what data stays local.

## FAQ

### How do I change the extension name, job and shortcut in the Browser Extension Landing Page template?
The Browser Extension Landing Page template keeps every string in one content file, and the brief is driven by three variables: BRAND (the extension name), JOB (a lowercase verb-first phrase for what it does) and SHORTCUT (the keyboard binding shown in mono). Swap those three and rewrite each headline, paragraph, label and FAQ row to match, keeping the same length and tone. The layout, colors, type and motion stay as designed.

### What does the animated browser mockup in the Browser Extension Landing Page actually show?
The Browser Extension Landing Page hero contains a code-drawn browser window that runs a four-step scripted loop: a cluttered article page with pulsing ad blocks, the extension icon bouncing as a cursor dot moves to it, a paper popup card with a reading-mode toggle and width slider, then the page transforming into wider readable bars with a small amber done check on the toolbar icon. Hovering or focusing the mockup pauses the loop, and the four step dots are keyboard-focusable.

### Is the Browser Extension Landing Page free, and can I use it commercially?
The Browser Extension Landing Page is a free template. Its prompt and DESIGN.md are free for personal, non-commercial use under CC BY-NC 4.0. Commercial use, client work and the source code of the demos require Pro. Pro members also see the full prompt, while free templates show the brief, stack and variables publicly.

### How do the install buttons work if there is no backend?
The Browser Extension Landing Page uses drawn generic install buttons with a manual-download note rather than linking to a store listing. Nothing is submitted anywhere and no external APIs are called, so the page builds to static files. To go live you point the install buttons at your own download or listing URL and replace the invented brand slug and download name in the brand file.

### Which parts of the Browser Extension Landing Page should I edit first for my own extension?
Start with the content file: set BRAND, JOB and SHORTCUT, then rewrite the H1, the three-step rail, the feature trio and the privacy manifesto so they describe what your extension touches and never touches. The privacy section matters most for this audience, since the page is written for people who read permissions before installing. Finally update the review row and FAQ, and check the mockup labels still match.

### How do I build a browser extension landing page website template with AI?
Copy the prompt from this page or run npx vibefather add browser-extension-landing-page, replace [BRAND], [JOB] and [SHORTCUT] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demos were built from exactly that text.

### Which AI model built the Browser Extension Landing Page website template demo?
The Tab manager extension case was built by DeepSeek V4.1 Flash in DeepSeek Harness; the Reading-mode extension case was built by GLM-5.3 in ZCode. Each build used the published prompt with nothing added, so you can compare the models side by side.

### What tech stack and pages does the Browser Extension Landing Page website template use?
Browser Extension Landing Page is a single-page website template tailored for product launches and lead generation, built with React, Tailwind CSS and Motion and micro-interactions and scroll animation. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Can I use the Browser Extension Landing Page website template for a client or a business?
The Browser Extension Landing Page website template prompt and DESIGN.md are free for personal, non-commercial projects under CC BY-NC 4.0. Client work and commercial use need VibeFather Pro, which also includes the source code of the live demo.

### Does the Browser Extension Landing Page website template work on mobile?
Yes. Every Browser Extension Landing Page build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All templates](../../README.md) · [More SaaS, AI & App Sites](../../README.md#saas-ai--app-sites) · [Browser Extension Landing Page on VibeFather](https://vibefather.ai/templates/browser-extension-landing-page?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
