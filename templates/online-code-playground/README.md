# Online Code Playground

> Dark-mode HTML, CSS, and JS sandbox with bundled Three.js, live console, URL sharing, ZIP export, and 12 seeded pens.

<a href="https://vibefather.ai/templates/online-code-playground?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/online-code-playground/a5cc8c47-8a3e-44a6-b894-ab1e652bd923/webp.3f81b83d26.webp" width="100%" alt="Online Code Playground — Browser HTML, CSS &amp; JS Code Sandbox App built by GPT-6.2 Sol and Gemini 4 Neon"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/online-code-playground?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文译文](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md)

An in-browser front-end code playground for HTML, CSS, and JavaScript featuring resizable syntax-highlighted editor panes with HTML tag autocomplete, a live sandboxed iframe preview, a line-numbered console panel capturing logs and runtime errors, 5 starter templates including a locally bundled Three.js 3D scene, layout switcher, localStorage autosave, URL hash sharing, real client-side ZIP export, and a gallery of 12 seeded interactive pens.

| | |
|---|---|
| Category | [SaaS, AI & App Sites](../../README.md#saas-ai--app-sites) |
| Site type | [Web App](../../types/web-app.md), [Tool](../../types/tool.md) |
| Style | [Dark](../../styles/dark.md), [Technical](../../styles/technical.md) |
| Effects | 3D / WebGL, Micro-interactions |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + three + lucide-react |
| Pages | 2 |
| Built with | <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/chatgpt.svg"><img src="https://vibefather.ai/icons/tools/chatgpt.svg" width="13" height="13" alt=""></picture> [GPT-6.2 Sol](../../models/gpt-6-2-sol.md) in Codex, <img src="https://vibefather.ai/icons/tools/gemini.svg" width="13" height="13" alt=""> [Gemini 4 Neon](../../models/gemini-4-neon.md) in Antigravity |
| Access | Free for personal and non-commercial use (CC BY-NC 4.0) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/online-code-playground?case=a5cc8c47-8a3e-44a6-b894-ab1e652bd923&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/online-code-playground/a5cc8c47-8a3e-44a6-b894-ab1e652bd923/shot_desktop.2542f670ae.webp" width="100%" alt="Online Code Playground — LoomLab, built by GPT-6.2 Sol in Codex"></a><br>
<b>LoomLab</b><br>
<sub>Built by <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/chatgpt.svg"><img src="https://vibefather.ai/icons/tools/chatgpt.svg" width="12" height="12" alt=""></picture>&nbsp;GPT-6.2 Sol in Codex · <a href="https://vibefather.ai/templates/online-code-playground?case=a5cc8c47-8a3e-44a6-b894-ab1e652bd923&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/online-code-playground?case=74ad9e27-83c1-405f-9da1-e117e2d46732&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/online-code-playground/74ad9e27-83c1-405f-9da1-e117e2d46732/shot_desktop.c3d947372b.webp" width="100%" alt="Online Code Playground — SparkBench, built by Gemini 4 Neon in Antigravity"></a><br>
<b>SparkBench</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/gemini.svg" width="12" height="12" alt="">&nbsp;Gemini 4 Neon in Antigravity · <a href="https://vibefather.ai/templates/online-code-playground?case=74ad9e27-83c1-405f-9da1-e117e2d46732&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Playground Name | SparkBench |
| `[TAGLINE]` | Short Subtitle | Live HTML, CSS, JS & bundled Three.js playground. |
| `[DEFAULT_AUTHOR]` | Default Creator Handle | Devon Park |
| `[EXPORT_PREFIX]` | ZIP Filename Prefix | sparkbench-pen |

## How to use it

1. Copy [prompt.md](prompt.md), or run `npx vibefather add online-code-playground` in your project.
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- A coding bootcamp: set BRAND to your school, replace the 12 seeded pens with lesson exercises, and set DEFAULT_AUTHOR to each cohort's handle.
- A creative coding instructor: keep the Three.js starter, swap the CSS Kinetic Art pen for your workshop sketch, and share exercises through the URL hash.
- A front-end team lead: set EXPORT_PREFIX to your project slug and use the ZIP export so juniors hand in index.html, style.css and script.js.
- A portfolio owner: rename BRAND to your studio, put your best canvas and Three.js pens in the gallery, and link the shared URLs from your case studies.

## FAQ

### Is there a free online code playground template I can build with AI?
The Online Code Playground template on VibeFather is free. Its prompt and DESIGN.md are free for personal, non-commercial use under CC BY-NC 4.0, and you can build it with an AI coding agent using the published prompt or the command npx vibefather add online-code-playground. Commercial or client use requires Pro.

### How does the live console and preview work in the Online Code Playground template?
The Online Code Playground template renders your HTML, CSS and JavaScript in a sandboxed iframe and captures console.log, console.warn, console.error, uncaught errors and unhandled promise rejections with exact script line numbers. The line-numbered console panel shows timestamped entries with filter pills and a mint execution status badge that reads out elapsed milliseconds on each run.

### Can the Online Code Playground template share code by URL and export a ZIP file?
The Online Code Playground template encodes the full HTML, CSS and JavaScript into the URL hash behind a Share URL button that copies the link, and decodes shared projects on load. Export .zip builds a real client-side archive containing index.html, style.css and script.js, named with the EXPORT_PREFIX variable, with no server involved.

### What starter templates and gallery pens come with the Online Code Playground template?
The Online Code Playground template ships 5 starter templates: Canvas Particle Wave, 3D Three.js Scene, CSS Kinetic Art, Interactive Form and Blank. The gallery holds 12 seeded interactive pens covering Canvas animations, Three.js scenes, CSS art, interactive forms, audio synths and mini-games, each opening straight into the editor and running live.

### What should I change first in the Online Code Playground template for my own teaching site?
Set BRAND, TAGLINE, DEFAULT_AUTHOR and EXPORT_PREFIX in the content file first, since they drive the top command bar, document titles, gallery banner, new sketch attribution and ZIP filenames. Then replace the 12 seeded pens and 5 starter templates in the pens data file with your own exercises so students open into your material.

### How do I build an online code playground website template with AI?
Copy the prompt from this page or run npx vibefather add online-code-playground, replace [BRAND], [TAGLINE], [DEFAULT_AUTHOR] and [EXPORT_PREFIX] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demos were built from exactly that text.

### Which AI model built the Online Code Playground website template demo?
The LoomLab case was built by GPT-6.2 Sol in Codex; the SparkBench case was built by Gemini 4 Neon in Antigravity. Each build used the published prompt with nothing added, so you can compare the models side by side.

### What tech stack and pages does the Online Code Playground website template use?
Online Code Playground is a 2-page website template tailored for productivity and developer tools, built with Three.js, Tailwind CSS and React and 3d / webgl and micro-interactions. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Can I use the Online Code Playground website template for a client or a business?
The Online Code Playground website template prompt and DESIGN.md are free for personal, non-commercial projects under CC BY-NC 4.0. Client work and commercial use need VibeFather Pro, which also includes the source code of the live demo.

### Does the Online Code Playground website template work on mobile?
Yes. Every Online Code Playground build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All templates](../../README.md) · [More SaaS, AI & App Sites](../../README.md#saas-ai--app-sites) · [Online Code Playground on VibeFather](https://vibefather.ai/templates/online-code-playground?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
