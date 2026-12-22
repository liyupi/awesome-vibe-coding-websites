# University Admissions Website

> A confident admissions site with a program finder, cost estimator, and visit-day sign-up.

<a href="https://vibefather.ai/templates/university-admissions-website?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/university-admissions-website/1520efad-2c63-46b5-8b39-75cafc5d6773/webp.0f5df2ff2f.webp" width="100%" alt="University Admissions Website — Admissions Site with Program Finder built by DeepSeek V4.1 Flash and GLM-5.3"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/university-admissions-website?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

University Admissions Website is a confident one-page recruiting site for a fictional university, built around two working tools: a program finder and a cost-and-aid estimator. The finder filters eleven invented programs by level, area, and format with a live results count and a shortlist you can toggle; the estimator turns two sliders — family contribution and living arrangement — into a clearly labeled sample net price with a stacked cost bar. A campus-life photo strip, an apply-review-decide timeline with round deadline labels, and a visit-day sign-up saved in the browser complete the page.

Visually it trades crests for confidence: a strong typographic wordmark set in Fraunces, deep collegiate blue over warm stone and parchment, brass accents, near-square editorial corners, and one photographic set of golden-hour campus scenes — quads, arches, a riverwalk, studios — with people only distant and seen from behind. The hero anchors on a full-bleed quad photograph under a navy scrim.

The template suits admissions offices, small colleges, conservatories, and training institutes — anywhere a program catalog, a transparent cost story, and visit scheduling drive applications. It adapts to any catalog-driven institution by swapping the program records and filter vocabularies in one content file.

Variables cover the university, location, audience, and signature strength. The estimator math, program list, timeline copy, and visit slots are specified exactly, so two builds from the same prompt land on the same site: a static Vite + React + Tailwind build with Motion transitions, self-hosted fonts, generated photography, and localStorage for the shortlist and visit request. No real institutions, no calendar dates, no aid promises — invented samples, clearly labeled.

| | |
|---|---|
| Category | [Local Business & Services](../../README.md#local-business--services) |
| Site type | [Landing Page](../../types/landing-page.md) |
| Style | [Editorial](../../styles/editorial.md), [Swiss](../../styles/swiss.md) |
| Effects | Micro-interactions, Scroll Animation |
| Stack | Vite 6 + React 18 + TypeScript + Tailwind CSS 3.4 + motion + lucide-react |
| Pages | 1 |
| Built with | <img src="https://vibefather.ai/icons/tools/deepseek.svg" width="13" height="13" alt=""> [DeepSeek V4.1 Flash](../../models/deepseek-v4-1-flash.md) in DeepSeek Harness, <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/zcode.svg"><img src="https://vibefather.ai/icons/tools/zcode.svg" width="13" height="13" alt=""></picture> [GLM-5.3](../../models/glm-5-3.md) in ZCode |
| Access | Free for personal and non-commercial use (CC BY-NC 4.0) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/university-admissions-website?case=1520efad-2c63-46b5-8b39-75cafc5d6773&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/university-admissions-website/1520efad-2c63-46b5-8b39-75cafc5d6773/shot_desktop.d4470c22d6.webp" width="100%" alt="University Admissions Website — Music conservatory admissions, built by DeepSeek V4.1 Flash in DeepSeek Harness"></a><br>
<b>Music conservatory admissions</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/deepseek.svg" width="12" height="12" alt="">&nbsp;DeepSeek V4.1 Flash in DeepSeek Harness · <a href="https://vibefather.ai/templates/university-admissions-website?case=1520efad-2c63-46b5-8b39-75cafc5d6773&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/university-admissions-website?case=379c9e84-9204-4956-bf7c-4d6e8d0429b0&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/university-admissions-website/379c9e84-9204-4956-bf7c-4d6e8d0429b0/shot_desktop.73d448dd7b.webp" width="100%" alt="University Admissions Website — Stonewater University, built by GLM-5.3 in ZCode"></a><br>
<b>Stonewater University</b><br>
<sub>Built by <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/zcode.svg"><img src="https://vibefather.ai/icons/tools/zcode.svg" width="12" height="12" alt=""></picture>&nbsp;GLM-5.3 in ZCode · <a href="https://vibefather.ai/templates/university-admissions-website?case=379c9e84-9204-4956-bf7c-4d6e8d0429b0&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | University name | Stonewater University |
| `[LOCATION]` | Location | Millhaven, Vermont |
| `[AUDIENCE]` | Audience | first-year, transfer, and graduate applicants |
| `[SIGNATURE_STRENGTH]` | Signature strength | freshwater science and sustainability studies |

## How to use it

1. Copy [prompt.md](prompt.md), or run `npx vibefather add university-admissions-website` in your project.
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- A small liberal arts college: set BRAND and LOCATION to your campus, rewrite the eleven program records for your majors and keep the cost estimator with your published figures.
- A music conservatory: point SIGNATURE_STRENGTH at performance and composition, replace the program levels with instrument and degree tracks, and swap the campus photo strip for rehearsal and recital hall scenes.
- A training institute for adult learners: set AUDIENCE to career changers, filter programs by part-time and online formats, and relabel the timeline rounds for rolling admission.
- A graduate school: narrow the program finder to master's and doctoral areas, adjust the estimator sliders for assistantships and housing, and keep the visit-day sign-up for open house requests.

## FAQ

### What does the University Admissions Website template include besides the hero?
The University Admissions Website template is a one-page admissions site with a program finder that filters eleven invented programs by level, area and format with a live results count and a toggleable shortlist, a cost-and-aid estimator that turns family contribution and living arrangement sliders into a labeled sample net price with a stacked cost bar, a campus-life photo strip, an apply-review-decide timeline with round deadline labels, and a visit-day sign-up saved in the browser.

### How do I change the programs and filters in the program finder?
All eleven program records and the filter vocabularies live in one content file, so you swap the program names, levels, areas, formats and one-liners there and the finder rebuilds around them. The same file holds the estimator constants, timeline copy, visit-day slots and brand strings, so a college, conservatory or training institute can replace the invented catalog without touching the layout.

### Is the cost estimator on this admissions site real financial aid information?
No. The cost-and-aid estimator on the University Admissions Website template uses clearly invented sample figures and a specified formula to show a labeled sample net price, not a real aid offer. The template states no real institutions and no aid promises, so an admissions office adapting it should replace the figures with its own published numbers and keep the sample label visible.

### What should I change first to make this admissions template my own college?
Start with the four variables: set BRAND to your institution name, LOCATION to your town and state, AUDIENCE to the applicants you serve, and SIGNATURE_STRENGTH to what you are known for. The crest-free wordmark, storage keys and slugs derive from BRAND, so changing it first avoids leftover default-brand text in the header, footer and saved visit requests.

### Where is the visit-day sign-up stored, and does it need a backend?
The visit-day sign-up on the University Admissions Website template is saved in the visitor's browser with localStorage, namespaced to the brand slug, and the shortlist is stored the same way. The build is static Vite with React and Tailwind CSS, with no backend and no external APIs, so a real admissions office would connect the saved request to its own form or scheduling system.

### How do I build an university admissions website template with AI?
Copy the prompt from this page or run npx vibefather add university-admissions-website, replace [BRAND], [LOCATION], [AUDIENCE] and [SIGNATURE_STRENGTH] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demos were built from exactly that text.

### Which AI model built the University Admissions Website template demo?
The Music conservatory admissions case was built by DeepSeek V4.1 Flash in DeepSeek Harness; the Stonewater University case was built by GLM-5.3 in ZCode. Each build used the published prompt with nothing added, so you can compare the models side by side.

### What tech stack and pages does the University Admissions Website template use?
University Admissions Website is a single-page website template tailored for lead generation and showcasing work, built with React, Tailwind CSS and Motion and micro-interactions and scroll animation. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Can I use the University Admissions Website template for a client or a business?
The University Admissions Website template prompt and DESIGN.md are free for personal, non-commercial projects under CC BY-NC 4.0. Client work and commercial use need VibeFather Pro, which also includes the source code of the live demo.

### Does the University Admissions Website template work on mobile?
Yes. Every University Admissions Website build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All templates](../../README.md) · [More Local Business & Services](../../README.md#local-business--services) · [University Admissions Website on VibeFather](https://vibefather.ai/templates/university-admissions-website?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
