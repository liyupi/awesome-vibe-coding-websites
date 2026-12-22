# Personal Resume Website

> One-page resume site with a professional portrait, timeline, leveled skills and a print stylesheet for a designed A4 PDF.

<a href="https://vibefather.ai/templates/personal-resume-website?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/personal-resume-website/a25cff32-5889-4ec4-942b-8e5af032e403/webp.4aa786f8ff.webp" width="100%" alt="Personal Resume Website — One-Page Resume Site with PDF built by DeepSeek V4.1 Flash and GLM-5.3"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/personal-resume-website?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

A single-page resume site: a masthead with the name, title, contact links and a Download PDF button; a summary that reads like a person; an experience timeline with a rail, year spans and two achievement bullets each; skills grouped and leveled in plain words instead of logo walls; three projects with what/why/why-it-mattered lines; compact education and certification rows; and a screen-only availability footer. The differentiating feature is the dedicated print stylesheet: one A4 page, real margins, links expanded as URLs, motion gone and sections reflowed — so the browser's print dialog produces a designed PDF, and the Download PDF button simply calls it. The default content follows an invented staff backend engineer in Berlin, but the page suits any profession: change the name, role, field and base city and every line still reads true. The look is clean editorial: white paper, ink text, one cobalt accent, Source Serif 4 headings over Sora, and Spline Sans Mono year spans. A professional AI-generated portrait anchors the masthead (a placeholder users swap for their own photo), and the print stylesheet places it in the header. To adapt it, swap the variables and rewrite the copy in one content file.

| | |
|---|---|
| Category | [Portfolios, Studios & Blogs](../../README.md#portfolios-studios--blogs) |
| Site type | [Personal Site](../../types/personal.md), [Resume & CV](../../types/resume.md) |
| Style | [Editorial](../../styles/editorial.md), [Minimal](../../styles/minimal.md) |
| Effects | Scroll Animation, Micro-interactions |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + motion + lucide-react |
| Pages | 1 |
| Built with | <img src="https://vibefather.ai/icons/tools/deepseek.svg" width="13" height="13" alt=""> [DeepSeek V4.1 Flash](../../models/deepseek-v4-1-flash.md) in DeepSeek Harness, <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/zcode.svg"><img src="https://vibefather.ai/icons/tools/zcode.svg" width="13" height="13" alt=""></picture> [GLM-5.3](../../models/glm-5-3.md) in ZCode |
| Access | Free for personal and non-commercial use (CC BY-NC 4.0) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/personal-resume-website?case=a25cff32-5889-4ec4-942b-8e5af032e403&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/personal-resume-website/a25cff32-5889-4ec4-942b-8e5af032e403/shot_desktop.7ddc6e122c.webp" width="100%" alt="Personal Resume Website — Product designer resume, built by DeepSeek V4.1 Flash in DeepSeek Harness"></a><br>
<b>Product designer resume</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/deepseek.svg" width="12" height="12" alt="">&nbsp;DeepSeek V4.1 Flash in DeepSeek Harness · <a href="https://vibefather.ai/templates/personal-resume-website?case=a25cff32-5889-4ec4-942b-8e5af032e403&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/personal-resume-website?case=45bc3866-5fe3-47bd-b9fd-7eae07434fb6&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/personal-resume-website/45bc3866-5fe3-47bd-b9fd-7eae07434fb6/shot_desktop.f0fd67e96d.webp" width="100%" alt="Personal Resume Website — Backend engineer resume, built by GLM-5.3 in ZCode"></a><br>
<b>Backend engineer resume</b><br>
<sub>Built by <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/zcode.svg"><img src="https://vibefather.ai/icons/tools/zcode.svg" width="12" height="12" alt=""></picture>&nbsp;GLM-5.3 in ZCode · <a href="https://vibefather.ai/templates/personal-resume-website?case=45bc3866-5fe3-47bd-b9fd-7eae07434fb6&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[NAME]` | Name | Rowan Ademola |
| `[ROLE]` | Role | Staff Backend Engineer |
| `[FIELD]` | Field | payments infrastructure |
| `[BASE]` | Base city | Berlin, Germany |

## How to use it

1. Copy [prompt.md](prompt.md), or run `npx vibefather add personal-resume-website` in your project.
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- A product designer: set ROLE to Product Designer and FIELD to design systems, then swap the backend bullets for shipped flows and measured outcomes in the projects section.
- A new graduate: keep the timeline short, lead with education and certifications, and rewrite the summary to name the field you are entering and the work you have already done.
- A freelance consultant: change ROLE to your discipline, use the projects section for client engagements, and point the availability footer at your booking link.
- A career changer: set FIELD to the domain you are moving into, rewrite each bullet to show transferable results, and use the summary to explain the switch in plain first person.

## FAQ

### Is there a free personal CV website template I can build with AI?
The Personal Resume Website template on VibeFather is free. Its prompt and DESIGN.md are free for personal, non-commercial use under CC BY-NC 4.0, so you can build your own CV site at no cost. Commercial or client work needs Pro, and Pro members also get the full prompt and the source code of the demos. The template is a single page and runs entirely in the browser.

### How does the Download PDF button turn my resume into a designed A4 page?
The Personal Resume Website template's Download PDF button calls the browser's print dialog, and a dedicated print stylesheet takes over from there. It sets one A4 page with real margins, expands links into visible URLs, removes motion and reflows the sections, and places the portrait in the print header. The result is a designed PDF rather than a screenshot, with no PDF library involved.

### What do I need to change to make this resume template mine?
Set the four variables in the Personal Resume Website template: NAME, ROLE, FIELD and BASE. Then rewrite the copy in the single content file, covering the summary, the experience bullets, the leveled skills, the three projects, education and certifications. The default content follows an invented staff backend engineer in Berlin, but the layout and tone hold for any profession once the name, role, field and city are yours.

### What does a personal resume website example like this one include?
The Personal Resume Website template includes a masthead with your name, role, contact links and a Download PDF button, a first-person summary, an experience timeline with year spans and two achievement bullets per role, skills grouped and leveled in plain words, three projects with what and why lines, compact education and certification rows, and a screen-only availability footer. A professional portrait anchors the masthead and is replaced with your own photo.

### How do I swap the placeholder portrait for my own photo?
Replace the portrait image file in the Personal Resume Website template with your own photograph, keeping the same path so the masthead and the print header both pick it up. The default portrait is an AI-generated placeholder, so a real headshot is the better choice for recruiters. Keep the image dimensions close to the original so the masthead and the A4 print layout stay balanced.

### How do I build a personal resume website template with AI?
Copy the prompt from this page or run npx vibefather add personal-resume-website, replace [NAME], [ROLE], [FIELD] and [BASE] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demos were built from exactly that text.

### Which AI model built the Personal Resume Website template demo?
The Product designer resume case was built by DeepSeek V4.1 Flash in DeepSeek Harness; the Backend engineer resume case was built by GLM-5.3 in ZCode. Each build used the published prompt with nothing added, so you can compare the models side by side.

### What tech stack and pages does the Personal Resume Website template use?
Personal Resume Website is a single-page website template tailored for personal branding, built with React, Tailwind CSS and Motion and scroll animation and micro-interactions. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Can I use the Personal Resume Website template for a client or a business?
The Personal Resume Website template prompt and DESIGN.md are free for personal, non-commercial projects under CC BY-NC 4.0. Client work and commercial use need VibeFather Pro, which also includes the source code of the live demo.

### Does the Personal Resume Website template work on mobile?
Yes. Every Personal Resume Website build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All templates](../../README.md) · [More Portfolios, Studios & Blogs](../../README.md#portfolios-studios--blogs) · [Personal Resume Website on VibeFather](https://vibefather.ai/templates/personal-resume-website?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
