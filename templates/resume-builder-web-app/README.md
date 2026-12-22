# Resume Builder Web App

> Edit your experience beside the printed page, check its reading order, and save a copy to take with you.

<a href="https://vibefather.ai/templates/resume-builder-web-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/resume-builder-web-app/3b5a0820-594d-48f7-bc52-d273200581dc/webp.3ddc219e7c.webp" width="100%" alt="Resume Builder Web App — Live Resume Editor with Print Preview built by Gemini 4 Neon and GPT-6 Astra"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/resume-builder-web-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

A resume can look finished until one extra bullet pushes an education entry onto a second page. This workspace puts the editor and the actual sheet of paper side by side. The opening sample belongs to an exhibit designer who turns museum research into rooms people can explore. Expand Experience and change the number of listening stations in one of her installations. The same sentence changes on the sheet as you type.

Three layouts give the material different priorities. Classic leaves a generous measure for a narrative application, Sidebar groups supporting details into a narrow column, and Technical packs short roles and projects close together. Each works on Letter or A4 paper. You can hide an unfinished section, move a project ahead of employment, or add a custom section for a fellowship. The page indicator tells you when the content crosses a sheet boundary. The plain-text view lets you read every visible section in sequence before you print.

Career coaches can replace the sample with a recent graduate’s coursework and campus responsibilities. An independent designer could start with installations, fabrication skills, and short contracts. The sample identity, working history, and project vocabulary can all change while the editor keeps its forest-green drawing board and warm paper controls. On a phone, switching between Edit and Preview keeps each field and each sheet within reach. Changes save in the browser on the current device. Exporting a JSON copy preserves the editable sections and layout settings for another session, while the print action opens a clean copy of the selected paper layout for saving as a PDF.

| | |
|---|---|
| Category | [SaaS, AI & App Sites](../../README.md#saas-ai--app-sites) |
| Site type | [Web App](../../types/web-app.md), [Resume & CV](../../types/resume.md) |
| Style | [Editorial](../../styles/editorial.md), [Minimal](../../styles/minimal.md) |
| Effects | Drag & Physics, Micro-interactions |
| Stack | Vite 5 + React 18 + TypeScript + Vanilla CSS |
| Pages | 1 |
| Built with | <img src="https://vibefather.ai/icons/tools/gemini.svg" width="13" height="13" alt=""> [Gemini 4 Neon](../../models/gemini-4-neon.md) in Antigravity, <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/chatgpt.svg"><img src="https://vibefather.ai/icons/tools/chatgpt.svg" width="13" height="13" alt=""></picture> [GPT-6 Astra](../../models/gpt-6-astra.md) in Codex |
| Access | Free for personal and non-commercial use (CC BY-NC 4.0) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/resume-builder-web-app?case=3b5a0820-594d-48f7-bc52-d273200581dc&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/resume-builder-web-app/3b5a0820-594d-48f7-bc52-d273200581dc/shot_desktop.2b334e68af.webp" width="100%" alt="Resume Builder Web App — Food program coordinator, built by Gemini 4 Neon in Antigravity"></a><br>
<b>Food program coordinator</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/gemini.svg" width="12" height="12" alt="">&nbsp;Gemini 4 Neon in Antigravity · <a href="https://vibefather.ai/templates/resume-builder-web-app?case=3b5a0820-594d-48f7-bc52-d273200581dc&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/resume-builder-web-app?case=8aa9cb28-cf3b-4f29-b071-e107bc0ca7d4&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/resume-builder-web-app/8aa9cb28-cf3b-4f29-b071-e107bc0ca7d4/shot_desktop.161ce28382.webp" width="100%" alt="Resume Builder Web App — Museum exhibit designer, built by GPT-6 Astra in Codex"></a><br>
<b>Museum exhibit designer</b><br>
<sub>Built by <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/chatgpt.svg"><img src="https://vibefather.ai/icons/tools/chatgpt.svg" width="12" height="12" alt=""></picture>&nbsp;GPT-6 Astra in Codex · <a href="https://vibefather.ai/templates/resume-builder-web-app?case=8aa9cb28-cf3b-4f29-b071-e107bc0ca7d4&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Editor name | Quirefield |
| `[CANDIDATE]` | Candidate name | Mira Calder |
| `[PROFESSION]` | Target role | Exhibit Designer |
| `[CAREER_FOCUS]` | Career focus | Accessible museum exhibits, tactile interpretation, and small touring installations |

## How to use it

1. Copy [prompt.md](prompt.md), or run `npx vibefather add resume-builder-web-app` in your project.
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- A career coach working with graduates: set CANDIDATE to the student, rewrite the summary around coursework and campus roles, and hide the Projects section until they have one.
- An independent designer: keep PROFESSION as designer, set CAREER_FOCUS to fabrication and short contracts, and use the Technical layout for compact project entries.
- A museum or gallery hiring adviser: set BRAND to your organization, swap the sample for a junior role, and export JSON so several candidates share one layout.
- A student applying for a first internship: set CAREER_FOCUS to your field, move Education above Experience, and add a custom section for volunteer work.

## FAQ

### How do I edit the sample resume in the Resume Builder Web App template?
The Resume Builder Web App template opens on a filled sample for Mira Calder, an exhibit designer. Expand Experience in the left panel and change the role, organization, duration and bullets; the preview sheet updates as you type. Contact, Summary, Education, Skills and Projects work the same way, and Add section creates a custom titled section for anything the default set does not cover.

### What is the plain-text view in the Resume Builder Web App template for?
The plain-text view in the Resume Builder Web App template lists every visible section in reading order before you print. It is a check for screen readers and for automated application systems that read a resume as a sequence of text. Hidden sections are left out of the plain-text view, the printed sheet and the JSON export, so what you read is what gets sent.

### Can I change the paper size and layout of the resume before printing?
The Resume Builder Web App template offers three layouts and two paper sizes. Classic leaves a generous measure for a narrative application, Sidebar groups supporting details into a narrow column, and Technical packs short roles and projects close together. Each layout works on Letter or A4 paper, and the page indicator tells you when content crosses a sheet boundary. The print action opens a clean copy of the selected layout for saving as a PDF.

### Where is my resume saved when I use the Resume Builder Web App template?
Changes in the Resume Builder Web App template save in the browser on the current device, which the header reports as saved on this device. To carry the work to another session, use Export JSON from the File menu; that copy preserves the editable sections and layout settings, and Import JSON restores them. The template has no backend and no account, so nothing is stored on a server.

### Is the Resume Builder Web App template free, and can a career coach use it with students?
The Resume Builder Web App template is free, and its prompt and DESIGN.md are free for personal, non-commercial use under CC BY-NC 4.0. A career coach charging for resume help, or anyone using it for clients, needs Pro. The template suits job seekers, students and advisers: replace the sample with a recent graduate's coursework and campus responsibilities, then print or export the result.

### How do I build a resume builder web app template with AI?
Copy the prompt from this page or run npx vibefather add resume-builder-web-app, replace [BRAND], [CANDIDATE], [PROFESSION] and [CAREER_FOCUS] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demos were built from exactly that text.

### Which AI model built the Resume Builder Web App template demo?
The Food program coordinator case was built by Gemini 4 Neon in Antigravity; the Museum exhibit designer case was built by GPT-6 Astra in Codex. Each build used the published prompt with nothing added, so you can compare the models side by side.

### What tech stack and pages does the Resume Builder Web App template use?
Resume Builder Web App is a single-page website template tailored for showcasing work and personal branding, built with React and drag & physics and micro-interactions. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Can I use the Resume Builder Web App template for a client or a business?
The Resume Builder Web App template prompt and DESIGN.md are free for personal, non-commercial projects under CC BY-NC 4.0. Client work and commercial use need VibeFather Pro, which also includes the source code of the live demo.

### Does the Resume Builder Web App template work on mobile?
Yes. Every Resume Builder Web App build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All templates](../../README.md) · [More SaaS, AI & App Sites](../../README.md#saas-ai--app-sites) · [Resume Builder Web App on VibeFather](https://vibefather.ai/templates/resume-builder-web-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
