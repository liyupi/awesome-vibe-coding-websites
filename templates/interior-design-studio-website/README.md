# Interior Design Studio Website

> Interior studio site with draggable before/after sliders, services, a five-step process, gallery of four rooms and a consultation form.

<a href="https://vibefather.ai/templates/interior-design-studio-website?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/interior-design-studio-website/e267fc4d-035c-40ac-aff4-c26848a85227/webp.daba10e016.webp" width="100%" alt="Interior Design Studio Website — Interior Studio with Before/After built by DeepSeek V4.1 Flash and GLM-5.3"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/interior-design-studio-website?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

A single-page site for an interior design studio: a finished-room hero, two draggable before/after sliders on signature rooms (arrow keys work too), three services with plain deliverables, a five-step process timeline from listen to style, a four-room gallery with scope and one line each, a materials palette strip drawn in CSS swatches, and a consultation request form (room, budget band, timeline, contact) that confirms client-side. The default content follows an invented two-woman studio, but the structure suits any design practice — staging, landscape, renovation: change the studio name, city, style words and services and every section still reads true. The before/after slider is hand-rolled: a centered handle, pointer drag, keyboard arrows and ARIA labeling, with both images generated in matched pairs so the reveal is believable. The look is warm modern editorial: greige and bone surfaces, espresso ink, one bronze accent, Fraunces headlines over Albert Sans, with full-width photography and unhurried reveals. To adapt it, swap the variables and rewrite the copy in one content file; projects, services and process all read from it.

| | |
|---|---|
| Category | [Portfolios, Studios & Blogs](../../README.md#portfolios-studios--blogs) |
| Site type | [Portfolio](../../types/portfolio.md) |
| Style | [Editorial](../../styles/editorial.md), [Luxury](../../styles/luxury.md) |
| Effects | Scroll Animation, Micro-interactions, Drag & Physics |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + motion + lucide-react |
| Pages | 1 |
| Built with | <img src="https://vibefather.ai/icons/tools/deepseek.svg" width="13" height="13" alt=""> [DeepSeek V4.1 Flash](../../models/deepseek-v4-1-flash.md) in DeepSeek Harness, <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/zcode.svg"><img src="https://vibefather.ai/icons/tools/zcode.svg" width="13" height="13" alt=""></picture> [GLM-5.3](../../models/glm-5-3.md) in ZCode |
| Access | Free for personal and non-commercial use (CC BY-NC 4.0) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/interior-design-studio-website?case=e267fc4d-035c-40ac-aff4-c26848a85227&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/interior-design-studio-website/e267fc4d-035c-40ac-aff4-c26848a85227/shot_desktop.542ad50b7e.webp" width="100%" alt="Interior Design Studio Website — Hospitality design studio, built by DeepSeek V4.1 Flash in DeepSeek Harness"></a><br>
<b>Hospitality design studio</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/deepseek.svg" width="12" height="12" alt="">&nbsp;DeepSeek V4.1 Flash in DeepSeek Harness · <a href="https://vibefather.ai/templates/interior-design-studio-website?case=e267fc4d-035c-40ac-aff4-c26848a85227&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/interior-design-studio-website?case=06740e7f-e14f-4a49-a3fc-0dea0da94798&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/interior-design-studio-website/06740e7f-e14f-4a49-a3fc-0dea0da94798/shot_desktop.114b5341a6.webp" width="100%" alt="Interior Design Studio Website — Residential design studio, built by GLM-5.3 in ZCode"></a><br>
<b>Residential design studio</b><br>
<sub>Built by <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/zcode.svg"><img src="https://vibefather.ai/icons/tools/zcode.svg" width="12" height="12" alt=""></picture>&nbsp;GLM-5.3 in ZCode · <a href="https://vibefather.ai/templates/interior-design-studio-website?case=06740e7f-e14f-4a49-a3fc-0dea0da94798&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[STUDIO]` | Studio name | Fieldhouse & Vale |
| `[CITY]` | City | Portland, Oregon |
| `[STYLE_WORDS]` | Style words | warm, quiet and collected |
| `[SCOPES]` | Scope of work | whole homes and single rooms |

## How to use it

1. Copy [prompt.md](prompt.md), or run `npx vibefather add interior-design-studio-website` in your project.
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- A landscape design practice: set SCOPES to gardens and terraces, swap the room gallery for outdoor projects and keep the before/after sliders for planted borders.
- A home staging company: point STYLE_WORDS at buyer-ready interiors, retitle the five process steps around listing timelines and keep the consultation form's budget bands.
- A small hotel or restaurant owner: set SCOPES to inns and dining rooms, rewrite the four gallery rooms as hospitality spaces and adjust the form's room options.
- A solo designer starting out: use your own name as STUDIO, set CITY to where you work and cut the services to the two or three you actually deliver.

## FAQ

### How do I add a wine club signup to a winery website built with AI?
The Interior Design Studio Website template does not include a wine club signup; its only form is a consultation request that collects room, budget band, timeline and contact details and confirms in the browser. To add a wine club, ask your AI agent to place a second form near the gallery or footer, then point it at your email list tool. The template's form pattern gives the agent a working starting point for fields, focus states and a confirmation card.

### What is the interior design fee structure template in this site?
The Interior Design Studio Website template does not publish a fee structure. Instead, its services section lists three services with plain deliverables, and the consultation form asks for a budget band rather than a price. Studios using the template usually rewrite those three service descriptions to name their own deliverables and keep the budget bands as ranges in the form, so visitors self-qualify before they get in touch.

### Where do I get interior design website ideas and examples I can actually build?
The Interior Design Studio Website page shows two live demos built from the same prompt: a residential design studio by GLM-5.3 in ZCode and a hospitality design studio by DeepSeek V4.1 Flash in DeepSeek Harness. Both are full single-page sites you can open and drag through. They show two readings of one brief, which is a faster way to find ideas than browsing screenshots, because you can see the before/after sliders, process and gallery working.

### How do I write the interior design description for the studio on this template?
The Interior Design Studio Website template keeps every string in one content file, so the studio description lives in the hero line and the services intro. Rewrite those two passages first, using the studio name, city and style words as your anchors, then adjust the four gallery room descriptions and the five process steps to match. The default copy describes an invented two-woman studio, so nothing needs to be kept except the length and calm tone.

### Which parts of the Interior Design Studio Website template should I change first?
Change the four variables first: studio name, city, style words and scope of work. The Interior Design Studio Website template drives the wordmark, page title, hero line, services intro, gallery project types and consultation room options from those values, so setting them makes the whole page read correctly. After that, replace the two before/after image pairs with your own matched photos, since the reveal only feels believable when both images show the same room from the same angle.

### How do I build an interior design studio website template with AI?
Copy the prompt from this page or run npx vibefather add interior-design-studio-website, replace [STUDIO], [CITY], [STYLE_WORDS] and [SCOPES] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demos were built from exactly that text.

### Which AI model built the Interior Design Studio Website template demo?
The Hospitality design studio case was built by DeepSeek V4.1 Flash in DeepSeek Harness; the Residential design studio case was built by GLM-5.3 in ZCode. Each build used the published prompt with nothing added, so you can compare the models side by side.

### What tech stack and pages does the Interior Design Studio Website template use?
Interior Design Studio Website is a single-page website template tailored for showcasing work and lead generation, built with React, Tailwind CSS and Motion and scroll animation, micro-interactions and drag & physics. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Can I use the Interior Design Studio Website template for a client or a business?
The Interior Design Studio Website template prompt and DESIGN.md are free for personal, non-commercial projects under CC BY-NC 4.0. Client work and commercial use need VibeFather Pro, which also includes the source code of the live demo.

### Does the Interior Design Studio Website template work on mobile?
Yes. Every Interior Design Studio Website build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All templates](../../README.md) · [More Portfolios, Studios & Blogs](../../README.md#portfolios-studios--blogs) · [Interior Design Studio Website on VibeFather](https://vibefather.ai/templates/interior-design-studio-website?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
