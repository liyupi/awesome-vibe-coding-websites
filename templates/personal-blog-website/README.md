# Personal Blog Website

> A typography-first Markdown personal blog with reading themes, auto TOC, footnotes, pull quotes, and 12 seeded essays.

<a href="https://vibefather.ai/templates/personal-blog-website?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/personal-blog-website/20aab8fd-b9ef-4201-af69-0f086f3dfe42/webp.f18a4d5428.webp" width="100%" alt="Personal Blog Website — Typography-First Personal Markdown Blog Site built by GPT-6.2 Sol and Gemini 4 Neon"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/personal-blog-website?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

Personal Blog Website is a calm, reader-first literary journal and developer notebook built around timeless serif typography and plain Markdown files. Seeded with 12 essays on craft, train travel, and small software, every post lives as a real Markdown file with front matter inside the project so writers can drop in their own work with zero CMS lock-in. The home screen opens with a crisp editorial intro, a featured essay spotlight anchored by an original linocut-style SVG figure, and the latest writings. Clicking into any essay reveals a complete long-form reading environment: estimated reading time, a scroll-tracking reading progress bar, an automatic table of contents, highlighted code blocks with one-click copy, clickable inline footnotes, captioned SVG figures, pull quotes, multi-part series navigation, and related essays. Dedicated hash routes provide a searchable archive filtered by tag and volume, individual tag collections, an About page, and a Now page, alongside a local RSS feed inspector and browser-saved newsletter subscription form. Readers can switch instantly between Warm Paper (#FBF8F1), Charcoal Dark, and Sepia themes and adjust body font size (Small, Medium, Large) with preferences persisted in localStorage. Paired with Newsreader serif, Inter UI labels, JetBrains Mono code, deep ink (#1B1B1B), and a tomato editorial accent (#E5533D), the template adapts gracefully across desktop and 390px phones.

| | |
|---|---|
| Category | [Portfolios, Studios & Blogs](../../README.md#portfolios-studios--blogs) |
| Site type | [Blog](../../types/blog.md), [Personal Site](../../types/personal.md) |
| Style | [Editorial](../../styles/editorial.md), [Minimal](../../styles/minimal.md) |
| Effects | Micro-interactions, Page Transitions |
| Stack | Vite 6 + React 18 + TypeScript + Tailwind CSS 4 + lucide-react |
| Pages | 6 |
| Built with | <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/chatgpt.svg"><img src="https://vibefather.ai/icons/tools/chatgpt.svg" width="13" height="13" alt=""></picture> [GPT-6.2 Sol](../../models/gpt-6-2-sol.md) in Codex, <img src="https://vibefather.ai/icons/tools/gemini.svg" width="13" height="13" alt=""> [Gemini 4 Neon](../../models/gemini-4-neon.md) in Antigravity |
| Access | Free for personal and non-commercial use (CC BY-NC 4.0) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/personal-blog-website?case=20aab8fd-b9ef-4201-af69-0f086f3dfe42&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/personal-blog-website/20aab8fd-b9ef-4201-af69-0f086f3dfe42/shot_desktop.d20042b4b9.webp" width="100%" alt="Personal Blog Website — Type &amp; cycling notebook, built by GPT-6.2 Sol in Codex"></a><br>
<b>Type &amp; cycling notebook</b><br>
<sub>Built by <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/chatgpt.svg"><img src="https://vibefather.ai/icons/tools/chatgpt.svg" width="12" height="12" alt=""></picture>&nbsp;GPT-6.2 Sol in Codex · <a href="https://vibefather.ai/templates/personal-blog-website?case=20aab8fd-b9ef-4201-af69-0f086f3dfe42&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/personal-blog-website?case=5cf741d3-443c-4b19-85b8-a2351d79e9f0&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/personal-blog-website/5cf741d3-443c-4b19-85b8-a2351d79e9f0/shot_desktop.b22e916e7a.webp" width="100%" alt="Personal Blog Website — Craft &amp; small-software journal, built by Gemini 4 Neon in Antigravity"></a><br>
<b>Craft &amp; small-software journal</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/gemini.svg" width="12" height="12" alt="">&nbsp;Gemini 4 Neon in Antigravity · <a href="https://vibefather.ai/templates/personal-blog-website?case=5cf741d3-443c-4b19-85b8-a2351d79e9f0&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Publication Title | Fieldwork & Fold |
| `[AUTHOR_NAME]` | Writer Name | Clara Lindqvist |
| `[LOCATION]` | Writer City | Gothenburg, Sweden |
| `[BIO_LINE]` | Short Author Intro | Writer-developer crafting small local-first software, riding slow night trains, and documenting bookbinding workshops. |

## How to use it

1. Copy [prompt.md](prompt.md), or run `npx vibefather add personal-blog-website` in your project.
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- A developer writing a technical notebook: set BRAND to your handle, keep the code blocks and footnotes, and replace the seeded essays with your own build notes and small-software write-ups.
- A travel writer documenting slow journeys: set BIO_LINE to your route, swap the linocut figures for your own captioned illustrations, and tag every post under travel.
- A bookbinder or print maker: use the Now page for workshop notes and the reading shelf, and rename the craft tag to your material or trade.
- A teacher publishing long-form explainers: use series navigation for multi-part lessons, keep the auto table of contents, and set font size defaults so readers can enlarge body text.

## FAQ

### How do I add my own essays to the Personal Blog Website template?
The Personal Blog Website template stores every essay as a plain Markdown file with front matter inside the project. Each file carries a slug, title, volume, issue number, reading time, tags, series, series part, figure key and excerpt. Add your own Markdown files with the same front matter and the home page, archive, tag collections and series navigation pick them up. The template ships with 12 seeded essays you can replace one by one.

### Is there a free personal blog website template I can build with AI?
Yes. The Personal Blog Website template is free on VibeFather, and its prompt and DESIGN.md are free for personal, non-commercial use under CC BY-NC 4.0. You can read the brief, stack and variables publicly and run the prompt in an AI coding agent to get the full site. Commercial or client work needs Pro, which also includes the source code of the demos.

### What do the reading themes and font-size controls actually change?
The Personal Blog Website template has three reading themes: Warm Paper, Charcoal Dark and Sepia. Readers switch them from a segmented pill in the top bar, and a separate control sets body text to Small, Medium or Large. Both preferences are saved in the browser, so a returning reader gets the same theme and size. The controls sit beside the masthead on desktop and stay reachable on phones.

### Can I get the Personal Blog Website template from GitHub or install it with a command?
The Personal Blog Website template is not distributed as a public GitHub repository. You add it to a project with the command npx vibefather add personal-blog-website, or you copy the published prompt into an AI coding agent and let it build the site. The prompt and DESIGN.md are free for personal, non-commercial use. Pro members also get the source code of the live demos.

### What should I change first after building the Personal Blog Website template?
Start with the four variables: set BRAND to your publication name, AUTHOR_NAME to your name, LOCATION to your city and BIO_LINE to your one-sentence introduction. Then replace the 12 seeded Markdown essays with your own writing and update the About and Now pages. The default copy is written for a fictional writer in Gothenburg, so every headline, caption and excerpt needs rewriting for your voice.

### How do I build a personal blog website template with AI?
Copy the prompt from this page or run npx vibefather add personal-blog-website, replace [BRAND], [AUTHOR_NAME], [LOCATION] and [BIO_LINE] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demos were built from exactly that text.

### Which AI model built the Personal Blog Website template demo?
The Type & cycling notebook case was built by GPT-6.2 Sol in Codex; the Craft & small-software journal case was built by Gemini 4 Neon in Antigravity. Each build used the published prompt with nothing added, so you can compare the models side by side.

### What tech stack and pages does the Personal Blog Website template use?
Personal Blog Website is a 6-page website template tailored for personal branding and teaching & explaining, built with React and Tailwind CSS and micro-interactions and page transitions. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Can I use the Personal Blog Website template for a client or a business?
The Personal Blog Website template prompt and DESIGN.md are free for personal, non-commercial projects under CC BY-NC 4.0. Client work and commercial use need VibeFather Pro, which also includes the source code of the live demo.

### Does the Personal Blog Website template work on mobile?
Yes. Every Personal Blog Website build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All templates](../../README.md) · [More Portfolios, Studios & Blogs](../../README.md#portfolios-studios--blogs) · [Personal Blog Website on VibeFather](https://vibefather.ai/templates/personal-blog-website?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
