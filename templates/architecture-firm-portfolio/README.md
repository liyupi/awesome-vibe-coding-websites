# Architecture Firm Portfolio <sup>PRO</sup>

> Architecture practice site with studio photographs, a filterable project index, project pages with drawn SVG plans, awards and contact.

<a href="https://vibefather.ai/templates/architecture-firm-portfolio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/architecture-firm-portfolio/67943fdd-a9ae-4fcf-a72b-b152158ac07a/webp.13e9cc6524.webp" width="100%" alt="Architecture Firm Portfolio — Architecture Portfolio with Plans built by DeepSeek V4.1 Flash and GLM-5.3"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/architecture-firm-portfolio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文译文](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md)

A four-page website for an architecture practice: a home page with one large hero project and a three-project tease; a project index of twelve works filterable by typology (housing, cultural, education, retrofit) with a live count; project detail pages (query-driven, first project when opened without one) carrying large photographs, a facts block (location, area, span, status) and a floor plan drawn in SVG with room labels; a studio page with the practice's story, its approach in three points, people as initials cards, an awards strip and a contact block with a client-side inquiry line. The default content follows an invented seven-person practice, but the structure suits any architecture or interior practice: change the practice name, city and approach and every project, plan and award still reads true. The typographic system feels like a drawing set — numbered sections, hairline rules, uppercase labels — in pale concrete gray with near-black ink and one rust accent, Archivo wide-caps display over IBM Plex Sans. All twelve project photographs come from one consistent generated shoot: concrete, wood and light, no people. To adapt it, swap the variables and rewrite the copy in one content file; projects, plans and awards all read from it.

| | |
|---|---|
| Category | [Portfolios, Studios & Blogs](../../README.md#portfolios-studios--blogs) |
| Site type | [Portfolio](../../types/portfolio.md) |
| Style | [Swiss](../../styles/swiss.md), [Editorial](../../styles/editorial.md), [Minimal](../../styles/minimal.md) |
| Effects | Scroll Animation, Micro-interactions |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + motion + lucide-react |
| Pages | 4 |
| Built with | <img src="https://vibefather.ai/icons/tools/deepseek.svg" width="13" height="13" alt=""> [DeepSeek V4.1 Flash](../../models/deepseek-v4-1-flash.md) in DeepSeek Harness, <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/zcode.svg"><img src="https://vibefather.ai/icons/tools/zcode.svg" width="13" height="13" alt=""></picture> [GLM-5.3](../../models/glm-5-3.md) in ZCode |
| Access | Pro — brief, stack and variables are public; [full prompt with VibeFather Pro](https://vibefather.ai/templates/architecture-firm-portfolio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-access) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/architecture-firm-portfolio?case=67943fdd-a9ae-4fcf-a72b-b152158ac07a&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/architecture-firm-portfolio/67943fdd-a9ae-4fcf-a72b-b152158ac07a/shot_desktop.4697621ec9.webp" width="100%" alt="Architecture Firm Portfolio — Landscape architecture practice, built by DeepSeek V4.1 Flash in DeepSeek Harness"></a><br>
<b>Landscape architecture practice</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/deepseek.svg" width="12" height="12" alt="">&nbsp;DeepSeek V4.1 Flash in DeepSeek Harness · <a href="https://vibefather.ai/templates/architecture-firm-portfolio?case=67943fdd-a9ae-4fcf-a72b-b152158ac07a&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/architecture-firm-portfolio?case=c1a00070-1046-476e-83b6-0ffe310ea343&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/architecture-firm-portfolio/c1a00070-1046-476e-83b6-0ffe310ea343/shot_desktop.514934600e.webp" width="100%" alt="Architecture Firm Portfolio — Seven-person architecture practice, built by GLM-5.3 in ZCode"></a><br>
<b>Seven-person architecture practice</b><br>
<sub>Built by <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/zcode.svg"><img src="https://vibefather.ai/icons/tools/zcode.svg" width="12" height="12" alt=""></picture>&nbsp;GLM-5.3 in ZCode · <a href="https://vibefather.ai/templates/architecture-firm-portfolio?case=c1a00070-1046-476e-83b6-0ffe310ea343&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[PRACTICE]` | Practice name | Cardinal & Grid |
| `[CITY]` | City | Montreal, Quebec |
| `[APPROACH]` | Approach | long-life buildings from short-list materials |
| `[TYPOLOGIES]` | Typologies | Housing, cultural, education and retrofit |

## How to use it

1. Get the full prompt on the [template page](https://vibefather.ai/templates/architecture-firm-portfolio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-howto) (VibeFather Pro), or read the public part in [prompt.md](prompt.md).
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- An interior design studio: set PRACTICE and CITY to your studio, swap TYPOLOGIES for residential, hospitality, workplace and retail, and replace the project photographs with your own interiors.
- A landscape architecture practice: keep the index and facts block, change APPROACH to a phrase about planting and terrain, and redraw the SVG plans as site sections with planting labels.
- A sole practitioner: reduce the twelve projects to the ones you have built, set PEOPLE to a single initials card, and rewrite the studio story in first person.
- A developer-facing practice: keep the awards strip, add square meters and completion status to every facts block, and point the inquiry block at your project enquiries address.

## FAQ

### What should an architecture firm portfolio website include?
The Architecture Firm Portfolio template includes four pages: a home page with one hero project and a three-project tease, a project index of twelve works filterable by typology with a live count, project detail pages with large photographs, a facts block (location, area, span, status) and a floor plan drawn in SVG, and a studio page with the practice story, approach in three points, people as initials cards, an awards strip and a contact block. Potential clients see the quality bar immediately and can filter by the typology they build.

### How do I change the practice name, city and approach in this template?
The Architecture Firm Portfolio template keeps every string, project, fact, plan label, person, award and image path in one content file. Set PRACTICE to your practice name, CITY to your city and APPROACH to one lowercase phrase naming your method, then rewrite the copy in the same file. The practice slug, email domain and localStorage keys derive from PRACTICE, so the wordmark, titles, footer and inquiry line follow automatically.

### How does the filterable project index work on the Architecture Firm Portfolio?
The Architecture Firm Portfolio project index lists twelve works and filters them by typology using the TYPOLOGIES variable, which defaults to housing, cultural, education and retrofit. A live count shows how many projects match the current filter. Each project carries a typology tag, and the filter runs in the browser with no backend. To adapt it, keep exactly four typologies and set them in title case so the filter bar and every project tag stay consistent.

### Can I use the Architecture Firm Portfolio template for client work?
Commercial and client use of the Architecture Firm Portfolio template needs Pro. Pro templates show the brief, stack and variables publicly, and Pro members get the full prompt and the source code of the demos. Free templates' prompts and every DESIGN.md are free for personal, non-commercial use under CC BY-NC 4.0. The template is not free for a paid client site.

### What are good architecture office portfolio examples to model a site on?
The Architecture Firm Portfolio template ships with two live demos you can open: one built for a seven-person architecture practice by GLM-5.3 in ZCode, and one built for a landscape architecture practice by DeepSeek V4.1 Flash in DeepSeek Harness. Both follow the same structure: a hero project, a typology-filtered index, project pages with facts and drawn plans, and a studio page. Use them as working examples of how the prompt translates to a finished site.

### How do I build an architecture firm portfolio with AI?
Copy the full prompt (Pro) from this page or run npx vibefather add architecture-firm-portfolio, replace [PRACTICE], [CITY], [APPROACH] and [TYPOLOGIES] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demos were built from exactly that text.

### Which AI model built the Architecture Firm Portfolio demo?
The Landscape architecture practice case was built by DeepSeek V4.1 Flash in DeepSeek Harness; the Seven-person architecture practice case was built by GLM-5.3 in ZCode. Each build used the published prompt with nothing added, so you can compare the models side by side.

### What tech stack and pages does the Architecture Firm Portfolio template use?
Architecture Firm Portfolio is a 4-page site built with React, Tailwind CSS and Motion, with scroll animation and micro-interactions. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Is the Architecture Firm Portfolio template free to use?
Architecture Firm Portfolio is a Pro template: the brief, stack and variables are public, and the full prompt, the source code of the live demo and a commercial license come with VibeFather Pro. Its DESIGN.md is free for personal projects.

### Does the Architecture Firm Portfolio template work on mobile?
Yes. Every Architecture Firm Portfolio build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All templates](../../README.md) · [More Portfolios, Studios & Blogs](../../README.md#portfolios-studios--blogs) · [Architecture Firm Portfolio on VibeFather](https://vibefather.ai/templates/architecture-firm-portfolio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
