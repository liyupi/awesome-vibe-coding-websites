# 3D Animal Cell Explainer

> Interactive risograph 3D animal cell cutaway in Three.js with organelle fly-ins, live animations, and protein pathway.

<a href="https://vibefather.ai/templates/3d-animal-cell-explainer?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/3d-animal-cell-explainer/c5bdc96b-152b-4890-853c-db383fd155e9/webp.0800ae0ae4.webp" width="100%" alt="3D Animal Cell Explainer — Interactive 3D Animal Cell Biology Guide built by GPT-6.2 Sol and Gemini 4 Neon"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/3d-animal-cell-explainer?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文译文](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md)

A tactile, classroom-inspired biology explainer featuring a complete cutaway 3D animal cell built procedurally in Three.js with zero external model files. Rendered in a warm risograph print aesthetic with pastel fills and confident ink outlines, readers can orbit freely, click or scroll through 10 organelles (nucleus, rough and smooth ER, Golgi apparatus, mitochondria, lysosomes, ribosomes, centrioles, cytoskeleton, and channel-studded membrane), trace the 'Follow a Protein' pathway from DNA to secretion, toggle 3D labels, and test comprehension with an interactive quiz.

| | |
|---|---|
| Category | [Interactive Explainers & Slides](../../README.md#interactive-explainers--slides) |
| Site type | [Interactive Explainer](../../types/explainer.md), Interactive Guide |
| Style | [Editorial](../../styles/editorial.md), Risograph, Pastel |
| Effects | 3D Model, Scroll Camera, Interactive Diagram |
| Stack | Vite 6 + React 18 + TypeScript + Tailwind CSS 4 + three + lucide-react |
| Pages | 1 |
| Built with | <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/chatgpt.svg"><img src="https://vibefather.ai/icons/tools/chatgpt.svg" width="13" height="13" alt=""></picture> [GPT-6.2 Sol](../../models/gpt-6-2-sol.md) in Codex, <img src="https://vibefather.ai/icons/tools/gemini.svg" width="13" height="13" alt=""> [Gemini 4 Neon](../../models/gemini-4-neon.md) in Antigravity |
| Access | Free for personal and non-commercial use (CC BY-NC 4.0) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/3d-animal-cell-explainer?case=c5bdc96b-152b-4890-853c-db383fd155e9&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/3d-animal-cell-explainer/c5bdc96b-152b-4890-853c-db383fd155e9/shot_desktop.decac333b9.webp" width="100%" alt="3D Animal Cell Explainer — Biofield Studio · The Living Cell Cutaway, built by GPT-6.2 Sol in Codex"></a><br>
<b>Biofield Studio · The Living Cell Cutaway</b><br>
<sub>Built by <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/chatgpt.svg"><img src="https://vibefather.ai/icons/tools/chatgpt.svg" width="12" height="12" alt=""></picture>&nbsp;GPT-6.2 Sol in Codex · <a href="https://vibefather.ai/templates/3d-animal-cell-explainer?case=c5bdc96b-152b-4890-853c-db383fd155e9&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/3d-animal-cell-explainer?case=9d298af3-2b58-4b68-b434-5f5074094893&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/3d-animal-cell-explainer/9d298af3-2b58-4b68-b434-5f5074094893/shot_desktop.974a33040b.webp" width="100%" alt="3D Animal Cell Explainer — Cellfolio Press · Inside the Animal Cell, built by Gemini 4 Neon in Antigravity"></a><br>
<b>Cellfolio Press · Inside the Animal Cell</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/gemini.svg" width="12" height="12" alt="">&nbsp;Gemini 4 Neon in Antigravity · <a href="https://vibefather.ai/templates/3d-animal-cell-explainer?case=9d298af3-2b58-4b68-b434-5f5074094893&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Publisher Name | Cellfolio Press |
| `[TITLE]` | Explainer Headline | Inside the Animal Cell |
| `[SUBTITLE]` | Hero Deck | A cutaway risograph specimen you can orbit, zoom, and animate in real time. |
| `[COURSE_TAG]` | Atlas Code | BIO-101 · Cutaway Specimen Atlas |

## How to use it

1. Copy [prompt.md](prompt.md), or run `npx vibefather add 3d-animal-cell-explainer` in your project.
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- A high school biology teacher: set BRAND to your department, TITLE to your unit name, and rewrite the organelle captions and five quiz questions for your syllabus.
- A science museum kiosk: keep the cutaway cell, set COURSE_TAG to your exhibit code, and trim the field guide to the organelles your floor signage covers.
- A university lecturer: use the Follow a Protein pathway as a lecture walkthrough, then point students to the quiz as a pre-lab check.
- An interactive journalism desk: keep the risograph look, set BRAND to your publication, and rewrite the captions as plain-English explainer copy for a general audience.

## FAQ

### How do I change the cell explainer's brand name, headline and course tag?
The 3D Animal Cell Explainer template keeps its copy in one content file, so you edit four variables: set BRAND to your studio or department name, TITLE to your explainer headline, SUBTITLE to the deck under it, and COURSE_TAG to the small mono catalog label in the header. Rewrite the organelle captions, protein pathway steps and quiz questions in the same file to match your course.

### Does the 3D cell model need external files or a download before it loads?
No. The 3D Animal Cell Explainer builds its entire cutaway cell procedurally in Three.js, so there are no external 3D model files or bitmaps to host. The scene renders synchronously on the first frame on warm paper, which keeps the page light and means you can deploy the static build to any host without asset pipelines or model licensing.

### Can I edit the organelle captions and the quiz questions for my own biology lesson?
Yes. All organelle captions, scale metrics, protein journey steps and the five quiz questions live in the template's content file, separate from the 3D scene. You can rewrite the plain-language text for your syllabus, adjust the micrometer and nanometer scale bars, and swap quiz answers without touching the Three.js code that draws the cell.

### How does the Follow a Protein mode work in the 3D Animal Cell Explainer?
Follow a Protein is a guided mode that animates a glowing coral-butter cargo bead along a 3D spline through five steps: DNA transcription in the nucleus, ribosome folding on the rough ER, COPII vesicle shuttle, Golgi sugar tagging and sorting, then exocytosis at the plasma membrane. You press Play Pathway or step through 1 to 5 while the camera tracks the cargo.

### Is the 3D Animal Cell Explainer free, and can I use it in a classroom?
The 3D Animal Cell Explainer is a free template, and its prompt and DESIGN.md are licensed for personal, non-commercial use under CC BY-NC 4.0, which covers classroom teaching. Commercial use, client work or a paid course needs Pro, which also gives you the full prompt and the source code of the demos.

### How do I build a 3D animal cell explainer website template with AI?
Copy the prompt from this page or run npx vibefather add 3d-animal-cell-explainer, replace [BRAND], [TITLE], [SUBTITLE] and [COURSE_TAG] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demos were built from exactly that text.

### Which AI model built the 3D Animal Cell Explainer website template demo?
The Biofield Studio · The Living Cell Cutaway case was built by GPT-6.2 Sol in Codex; the Cellfolio Press · Inside the Animal Cell case was built by Gemini 4 Neon in Antigravity. Each build used the published prompt with nothing added, so you can compare the models side by side.

### What tech stack and pages does the 3D Animal Cell Explainer website template use?
3D Animal Cell Explainer is a single-page website template tailored for teach concept and educate visitors, built with Three.js, React and Vite and 3d model, scroll camera and interactive diagram. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Can I use the 3D Animal Cell Explainer website template for a client or a business?
The 3D Animal Cell Explainer website template prompt and DESIGN.md are free for personal, non-commercial projects under CC BY-NC 4.0. Client work and commercial use need VibeFather Pro, which also includes the source code of the live demo.

### Does the 3D Animal Cell Explainer website template work on mobile?
Yes. Every 3D Animal Cell Explainer build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

## Credits

- Inspired by [Interactive 3D Animal Cell Risograph Model](https://autoshowcaser.com/) by @kevin_t_ngo
- Everything in the demos — code, copy and imagery — was generated for VibeFather; nothing was copied from the source of inspiration.

---

[← All templates](../../README.md) · [More Interactive Explainers & Slides](../../README.md#interactive-explainers--slides) · [3D Animal Cell Explainer on VibeFather](https://vibefather.ai/templates/3d-animal-cell-explainer?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
