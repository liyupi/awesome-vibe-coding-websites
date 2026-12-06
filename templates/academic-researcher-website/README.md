# Academic Researcher Website

> Professor's homepage with filterable publications, copy-BibTeX, teaching, talks, a printable CV and the lab.

<a href="https://vibefather.ai/templates/academic-researcher-website?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/academic-researcher-website/a761e99d-209a-412a-aa33-dbf549fc1c43/webp.4cb0405461.webp" width="100%" alt="Academic Researcher Website — Professor's Homepage with Publications built by GLM-5.4 and Kimi K3.1 Pro"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/academic-researcher-website?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文译文](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md)

A homepage for a professor and her lab, organised the way academics actually look for information. It opens on a portrait and a short statement of what the lab works on, with the research interests as chips, then gives selected publications, three projects with figures drawn in code, news, teaching, talks and the lab members. The publications page is a dense, well-set list with filters by topic, year and type, a copy-BibTeX button on every entry and a PDF button that opens the abstract, since the papers are invented. Each course has its own page with a week-by-week syllabus, each talk a small slide viewer with code-drawn slides. The CV page prints cleanly to PDF from the browser, and the lab page shows members with portraits, alumni and open positions. Paper white, university navy and one burgundy accent, with a scholarly serif and a mono for citation details. Every publication, course and person is invented, and the portraits are generated fictional people. Replace the content file with your own publications, courses and people and swap the photographs under the same file names; layout, palette and motion stay as described.

| | |
|---|---|
| Category | [SaaS, AI & App Sites](../../README.md#saas-ai--app-sites) |
| Site type | [Personal Site](../../types/personal.md), [Docs](../../types/docs.md) |
| Style | [Editorial](../../styles/editorial.md), [Minimal](../../styles/minimal.md) |
| Effects | Micro-interactions |
| Stack | Vite 6 + React 18 + TypeScript + Tailwind CSS 3.4 + motion + lucide-react |
| Pages | 7 |
| Built with | <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/zcode.svg"><img src="https://vibefather.ai/icons/tools/zcode.svg" width="13" height="13" alt=""></picture> [GLM-5.4](../../models/glm-5-4.md) in ZCode, <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/kimi.svg"><img src="https://vibefather.ai/icons/tools/kimi.svg" width="13" height="13" alt=""></picture> [Kimi K3.1 Pro](../../models/kimi-k3-1-pro.md) in Kimi Code |
| Access | Free for personal and non-commercial use (CC BY-NC 4.0) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/academic-researcher-website?case=a761e99d-209a-412a-aa33-dbf549fc1c43&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/academic-researcher-website/a761e99d-209a-412a-aa33-dbf549fc1c43/shot_desktop.c42d9daf32.webp" width="100%" alt="Academic Researcher Website — Computational ecology professor, built by GLM-5.4 in ZCode"></a><br>
<b>Computational ecology professor</b><br>
<sub>Built by <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/zcode.svg"><img src="https://vibefather.ai/icons/tools/zcode.svg" width="12" height="12" alt=""></picture>&nbsp;GLM-5.4 in ZCode · <a href="https://vibefather.ai/templates/academic-researcher-website?case=a761e99d-209a-412a-aa33-dbf549fc1c43&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/academic-researcher-website?case=6e679c88-f528-4da0-9c06-95d53730949d&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/academic-researcher-website/6e679c88-f528-4da0-9c06-95d53730949d/shot_desktop.b7936ed8ae.webp" width="100%" alt="Academic Researcher Website — Urban ecology professor, built by Kimi K3.1 Pro in Kimi Code"></a><br>
<b>Urban ecology professor</b><br>
<sub>Built by <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/kimi.svg"><img src="https://vibefather.ai/icons/tools/kimi.svg" width="12" height="12" alt=""></picture>&nbsp;Kimi K3.1 Pro in Kimi Code · <a href="https://vibefather.ai/templates/academic-researcher-website?case=6e679c88-f528-4da0-9c06-95d53730949d&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Professor's name and title | Dr. Sofia Anastasi |
| `[FIELD]` | Field, in lower case | computational ecology |
| `[UNIVERSITY]` | Institution | Halloran University |
| `[LAB_NAME]` | Lab name | Anastasi Lab |

## How to use it

1. Copy [prompt.md](prompt.md), or run `npx vibefather add academic-researcher-website` in your project.
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- A postdoctoral researcher on the job market: set BRAND to your name, trim the lab sections, and lead with selected publications and a clean printable CV.
- A teaching-focused lecturer: rewrite the hero statement around courses, expand each course page with a weekly syllabus, and keep talks as a short list.
- A small research group: set LAB_NAME and UNIVERSITY, fill the people page with members and alumni, and list open studentships under positions.
- A methods researcher: keep the projects section and its code-drawn figures, and replace the three projects with your software, datasets and toolkits.

## FAQ

### How do I add my own publications and make the copy-BibTeX button work for them?
The Academic Researcher Website template keeps every publication in one content file, so you replace the invented entries with your own titles, authors, venues, years and topics. The copy-BibTeX button builds a citation from the same entry data, so once your details are in, the citation follows. Keep the topic, type and year values consistent with the filter pills so the publications page filters correctly.

### Can I print the CV page to PDF and send it to a hiring or promotion committee?
Yes. The Academic Researcher Website template includes a CV page with a print stylesheet that hides the navigation and footer, sets black text on white and removes margins when you print from the browser. The Download CV button on the home page opens that page and triggers print. Replace the sample CV entries in the content file with your own degrees, appointments, grants and service before printing.

### How do I turn this into a homepage for my own lab with open positions?
Set the BRAND, FIELD, LAB_NAME and UNIVERSITY variables to your own name, field, lab and institution, then rewrite the hero statement and research interest chips for your work. The people page holds members, alumni and open positions, so list your vacancies there and point the Open positions button at it. Swap the portraits and lab photograph under the same file names and the layout stays as built.

### Are the papers, courses and people in the demo real?
No. Every publication, course, talk and person in the Academic Researcher Website template is invented, and the portraits are generated fictional people. The PDF button opens an abstract panel that says the paper is a sample and no PDF file exists. Replace the content file with your real publications, courses and people, and swap the photographs under the same file names before publishing.

### How do the publication filters and the abstract panel behave when someone clicks a paper?
The publications page on the Academic Researcher Website template filters by topic, type and year using pills, with a live count of results and rows that fade as they enter and leave. Each row has a BibTeX button that copies the entry and shows a Copied label for two seconds, and a PDF button that slides down an abstract panel under the row. The sample papers have no PDF file, so the panel shows the abstract and a note instead.

### How do I build an academic researcher website with AI?
Copy the prompt from this page or run npx vibefather add academic-researcher-website, replace [BRAND], [FIELD], [UNIVERSITY] and [LAB_NAME] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demos were built from exactly that text.

### Which AI model built the Academic Researcher Website demo?
The Computational ecology professor case was built by GLM-5.4 in ZCode; the Urban ecology professor case was built by Kimi K3.1 Pro in Kimi Code. Each build used the published prompt with nothing added, so you can compare the models side by side.

### What tech stack and pages does the Academic Researcher Website template use?
Academic Researcher Website is a 7-page site built with React, Tailwind CSS and Motion, with micro-interactions. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Can I use the Academic Researcher Website template for a client or a business?
The Academic Researcher Website prompt and DESIGN.md are free for personal, non-commercial projects under CC BY-NC 4.0. Client work and commercial use need VibeFather Pro, which also includes the source code of the live demo.

### Does the Academic Researcher Website template work on mobile?
Yes. Every Academic Researcher Website build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All templates](../../README.md) · [More SaaS, AI & App Sites](../../README.md#saas-ai--app-sites) · [Academic Researcher Website on VibeFather](https://vibefather.ai/templates/academic-researcher-website?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
