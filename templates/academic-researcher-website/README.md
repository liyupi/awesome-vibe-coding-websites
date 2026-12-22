# Academic Researcher Website

> Professor's homepage with filterable publications, copy-BibTeX, teaching, talks, a printable CV and the lab.

<a href="https://vibefather.ai/templates/academic-researcher-website?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/academic-researcher-website/a761e99d-209a-412a-aa33-dbf549fc1c43/webp.4cb0405461.webp" width="100%" alt="Academic Researcher Website — Professor's Homepage with Publications built by GLM-5.4 and Kimi K3.1 Pro"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/academic-researcher-website?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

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

- A postdoctoral researcher on the job market: set BRAND to your name, trim the publications to your own, and keep the CV page as the link you send to search committees.
- A teaching-focused lecturer: set FIELD to your subject, replace the three projects with course materials, and put the week-by-week syllabi on each course page.
- A small research group with open roles: set LAB_NAME to the group, list the PhD and assistant positions on the People page, and point the hero's Open positions button there.
- A conference speaker: keep the talks page and slide viewer, replace the invented talks with your own, and link each one to the slides you presented.

## FAQ

### How do I add my own publications and make the BibTeX copy button work?
The Academic Researcher Website template keeps every publication as a typed object in one content file, with title, authors, venue, year, topic, type and abstract. Replace the twelve sample entries with your own and the filters, the author line and the copy-BibTeX button all read from that data. The BibTeX entry is built from the same fields, so a correct author list and venue are all it needs.

### Is there an academic research group website template I can build with AI?
Yes. The Academic Researcher Website template on VibeFather is a free academic research group template: a professor's homepage with selected publications, three projects with figures drawn in code, news, teaching with course pages, talks with a slide viewer, lab members and open positions, and a CV page that prints to PDF from the browser. It is seven pages, built with React, Tailwind CSS and Motion, and runs as static files with no backend.

### What should I change first to turn this into my own professor homepage?
Set the four variables first: BRAND to your name and title, FIELD to your field in lower case, UNIVERSITY to your institution and LAB_NAME to your lab. Then replace the content file with your publications, courses, talks, members and news, and swap the portrait and lab photographs under the same file names. The layout, navy and burgundy palette and motion stay as they are.

### Can students find a supervisor or an open position through this site?
The Academic Researcher Website template is organised for exactly that: the home page states what the lab works on and lists research interests as chips, the People page shows members, alumni and open positions, and the hero has an Open positions button that goes straight there. A prospective student can reach a paper, a course or a position in two clicks, as the brief intends.

### How does the printable CV work and can I edit the entries?
The CV page in the Academic Researcher Website template has a print stylesheet that hides the navigation and footer, sets black text on white and removes margins, so the browser's print dialog saves a clean PDF. Every CV entry lives in the content file with the rest of the copy, so you edit education, positions, grants and teaching there rather than on the page itself.

### How do I build an academic researcher website template with AI?
Copy the prompt from this page or run npx vibefather add academic-researcher-website, replace [BRAND], [FIELD], [UNIVERSITY] and [LAB_NAME] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demos were built from exactly that text.

### Which AI model built the Academic Researcher Website template demo?
The Computational ecology professor case was built by GLM-5.4 in ZCode; the Urban ecology professor case was built by Kimi K3.1 Pro in Kimi Code. Each build used the published prompt with nothing added, so you can compare the models side by side.

### What tech stack and pages does the Academic Researcher Website template use?
Academic Researcher Website is a 7-page website template tailored for personal branding and teaching & explaining, built with React, Tailwind CSS and Motion and micro-interactions. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Can I use the Academic Researcher Website template for a client or a business?
The Academic Researcher Website template prompt and DESIGN.md are free for personal, non-commercial projects under CC BY-NC 4.0. Client work and commercial use need VibeFather Pro, which also includes the source code of the live demo.

### Does the Academic Researcher Website template work on mobile?
Yes. Every Academic Researcher Website build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All templates](../../README.md) · [More SaaS, AI & App Sites](../../README.md#saas-ai--app-sites) · [Academic Researcher Website on VibeFather](https://vibefather.ai/templates/academic-researcher-website?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
