# Minimal Developer Portfolio

> Minimal one-page developer portfolio with a portrait, a night-desk shot, projects, writing and open source — light and dark.

<a href="https://vibefather.ai/templates/minimal-developer-portfolio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/minimal-developer-portfolio/3409412e-3611-41e2-8584-a66e6901e5d4/webp.9a8e6162ee.webp" width="100%" alt="Minimal Developer Portfolio — Minimal Developer Portfolio built by DeepSeek V4.1 Flash and GLM-5.3"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/minimal-developer-portfolio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

A single-page portfolio for a developer: an intro with name, role, a two-sentence bio and a location-with-availability line; four selected projects as quiet rows with one-line what-and-whys and stack tags; a writing list of three posts with read times; three open-source repo cards with language dots and clearly-sample stars; and a contact block with a 'now' line saying what they're currently building. The differentiator is the theme system: a light/dark toggle persisted in localStorage that follows prefers-color-scheme on first visit, with both themes designed rather than inverted — the dark mode is the primary design, not an afterthought. The look is true minimal: paper white and near-black binaries with one burnt-orange accent, IBM Plex Mono for names, tags and code glyphs, Schibsted Grotesk for prose, list-driven layout with generous line spacing. Two made-for-template photographs humanize the page: a low-key professional portrait beside the name (the avatar users will swap for their own) and one wide night-desk shot — twin monitors in terminal green — anchoring the middle of the page. Everything else stays code-drawn, with no platform brand marks. To adapt it, swap the variables and rewrite the copy in one content file; projects, posts and repos all read from it.

| | |
|---|---|
| Category | [Portfolios, Studios & Blogs](../../README.md#portfolios-studios--blogs) |
| Site type | [Portfolio](../../types/portfolio.md) |
| Style | [Minimal](../../styles/minimal.md), [Terminal](../../styles/terminal.md) |
| Effects | Micro-interactions |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + motion + lucide-react |
| Pages | 1 |
| Built with | <img src="https://vibefather.ai/icons/tools/deepseek.svg" width="13" height="13" alt=""> [DeepSeek V4.1 Flash](../../models/deepseek-v4-1-flash.md) in DeepSeek Harness, <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/zcode.svg"><img src="https://vibefather.ai/icons/tools/zcode.svg" width="13" height="13" alt=""></picture> [GLM-5.3](../../models/glm-5-3.md) in ZCode |
| Access | Free for personal and non-commercial use (CC BY-NC 4.0) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/minimal-developer-portfolio?case=3409412e-3611-41e2-8584-a66e6901e5d4&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/minimal-developer-portfolio/3409412e-3611-41e2-8584-a66e6901e5d4/shot_desktop.54a249b474.webp" width="100%" alt="Minimal Developer Portfolio — Frontend developer portfolio, built by DeepSeek V4.1 Flash in DeepSeek Harness"></a><br>
<b>Frontend developer portfolio</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/deepseek.svg" width="12" height="12" alt="">&nbsp;DeepSeek V4.1 Flash in DeepSeek Harness · <a href="https://vibefather.ai/templates/minimal-developer-portfolio?case=3409412e-3611-41e2-8584-a66e6901e5d4&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/minimal-developer-portfolio?case=72edddbc-bb3f-4ba6-866f-e5c2cd78e606&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/minimal-developer-portfolio/72edddbc-bb3f-4ba6-866f-e5c2cd78e606/shot_desktop.82491e27fc.webp" width="100%" alt="Minimal Developer Portfolio — Backend developer portfolio, built by GLM-5.3 in ZCode"></a><br>
<b>Backend developer portfolio</b><br>
<sub>Built by <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/zcode.svg"><img src="https://vibefather.ai/icons/tools/zcode.svg" width="12" height="12" alt=""></picture>&nbsp;GLM-5.3 in ZCode · <a href="https://vibefather.ai/templates/minimal-developer-portfolio?case=72edddbc-bb3f-4ba6-866f-e5c2cd78e606&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[NAME]` | Name | Noor Alami |
| `[ROLE]` | Role | Backend Engineer |
| `[FOCUS]` | Focus | Databases and developer tooling |
| `[LOCATION]` | Location | Toronto, Canada |

## How to use it

1. Copy [prompt.md](prompt.md), or run `npx vibefather add minimal-developer-portfolio` in your project.
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- A backend engineer job hunting: set NAME and ROLE to your own, point the four project rows at production systems you ran and link the contact block to your email.
- A frontend developer building a personal brand: set FOCUS to interface work, swap the repo cards for component libraries and rewrite the now-line to name what you are shipping.
- A data engineer new to open source: keep the repo cards but point them at your own repositories, set the language dots to match and rewrite the writing list with your own notes.
- A design-minded developer: replace the night-desk shot with your own workspace photo, keep the burnt-orange accent and rewrite the project lines in plain verbs-first sentences.

## FAQ

### What does the Minimal Developer Portfolio template include?
The Minimal Developer Portfolio template is one page with an intro, four selected projects as quiet rows with stack tags, three writing entries with read times, three open-source repo cards with language dots and sample stars, and a contact block with a now-line. It also has a light/dark toggle that persists and follows the system preference on first visit. Two photographs, a portrait and a night-desk shot, humanize the page.

### How do I make the Minimal Developer Portfolio my own with my name, role and location?
The Minimal Developer Portfolio template reads every string from one content file, and four variables drive the copy: NAME, ROLE, FOCUS and LOCATION. Set them in the content file and the intro, page title, footer, email address and the bio's second sentence update together. Projects, posts, repos and the now-line live in the same file, so you rewrite them in one pass without touching components.

### Is there a free minimalist developer portfolio template I can build with AI?
Yes. The Minimal Developer Portfolio template is free, and its prompt and DESIGN.md are free for personal, non-commercial use under CC BY-NC 4.0. You can paste the prompt into an AI coding agent and get the full one-page site. Commercial and client use needs Pro, which also gives you the source code of the demos.

### Can I swap in my own photo and change the light and dark themes?
The Minimal Developer Portfolio template ships with two photographs: a portrait shown as an 88px circle in the intro and a wide night-desk shot in the middle of the page. Replace the portrait with your own headshot and the desk shot with your own workspace. Both themes are designed rather than inverted, so if you change the accent color, update it in both light and dark. The dark mode is the primary design.

### How do I add a new project or blog post to the Minimal Developer Portfolio?
The Minimal Developer Portfolio template lists projects, posts and repos from one content file, so adding an entry means adding an object with a title, a one-line what-and-why, stack tags and a link. Writing entries take a title, a short description, a read time and a link. Repo cards take a name, a blurb, a language dot and a star count. Keep the counts consistent with the sections that show them.

### How do I build a minimal developer portfolio website template with AI?
Copy the prompt from this page or run npx vibefather add minimal-developer-portfolio, replace [NAME], [ROLE], [FOCUS] and [LOCATION] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demos were built from exactly that text.

### Which AI model built the Minimal Developer Portfolio website template demo?
The Frontend developer portfolio case was built by DeepSeek V4.1 Flash in DeepSeek Harness; the Backend developer portfolio case was built by GLM-5.3 in ZCode. Each build used the published prompt with nothing added, so you can compare the models side by side.

### What tech stack and pages does the Minimal Developer Portfolio website template use?
Minimal Developer Portfolio is a single-page website template tailored for showcasing work and personal branding, built with React, Tailwind CSS and Motion and micro-interactions. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Can I use the Minimal Developer Portfolio website template for a client or a business?
The Minimal Developer Portfolio website template prompt and DESIGN.md are free for personal, non-commercial projects under CC BY-NC 4.0. Client work and commercial use need VibeFather Pro, which also includes the source code of the live demo.

### Does the Minimal Developer Portfolio website template work on mobile?
Yes. Every Minimal Developer Portfolio build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All templates](../../README.md) · [More Portfolios, Studios & Blogs](../../README.md#portfolios-studios--blogs) · [Minimal Developer Portfolio on VibeFather](https://vibefather.ai/templates/minimal-developer-portfolio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
