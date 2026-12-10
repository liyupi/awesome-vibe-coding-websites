# Author Website

> A warm literary home for novels, excerpts, events and reader letters.

<a href="https://vibefather.ai/templates/author-website?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/author-website/a94beb5d-a017-4d41-97cf-dc12c630344a/webp.4fa70d627c.webp" width="100%" alt="Author Website — Author Website with Code-Drawn Covers built by Kimi K3.1 Pro and DeepSeek V4.1 Flash"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/author-website?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文译文](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md)

Author Website is a complete multi-page site for a novelist who wants readers to explore the work, not just scan a bio. It suits fiction writers, memoirists and poets with a small backlist, as well as independent authors who need one place for excerpts, event details and press material. The structure includes a portrait-led home page, a reusable book detail page, an events archive, an about page and a practical press kit.

The visual direction is warm and editorial: vellum-colored space, dark ink typography, oxblood accents, fine rules and generous reading columns. Fraunces gives headlines a literary voice, while Source Sans 3 keeps event details and forms clear. Each book receives an original cover drawn with SVG geometry, contour lines and typography, so the design does not depend on existing cover art. A single generated fictional author portrait anchors the home and biography pages and remains available as a press download.

The interactions are useful and restrained. Covers respond gently to hover, readers can follow an excerpt progress indicator, event buttons download calendar files, and press biographies can be copied without manual selection. Buy controls are explicitly placeholders ready for real retailer URLs. The newsletter form demonstrates validation and local browser storage without pretending to contact a server. All event, book and author content sits in one content file.

Change the six variables to move the site to a different pen name, genre, location, featured title, newsletter or contact address. The alternate case shows how the same composition works for a speculative-fiction author. React, TypeScript, Tailwind CSS and Motion provide reusable components and quiet transitions while Vite produces five static HTML pages with local assets and no backend.

| | |
|---|---|
| Category | [Portfolios, Studios & Blogs](../../README.md#portfolios-studios--blogs) |
| Site type | [Personal Site](../../types/personal.md), [Portfolio](../../types/portfolio.md) |
| Style | [Editorial](../../styles/editorial.md), [Minimal](../../styles/minimal.md) |
| Effects | Scroll Animation, Micro-interactions |
| Stack | Vite 5 + React 18 + TypeScript 5 + Tailwind CSS 3.4 + Motion + lucide-react |
| Pages | 5 |
| Built with | <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/kimi.svg"><img src="https://vibefather.ai/icons/tools/kimi.svg" width="13" height="13" alt=""></picture> [Kimi K3.1 Pro](../../models/kimi-k3-1-pro.md) in Kimi Code, <img src="https://vibefather.ai/icons/tools/deepseek.svg" width="13" height="13" alt=""> [DeepSeek V4.1 Flash](../../models/deepseek-v4-1-flash.md) in DeepSeek Harness |
| Access | Free for personal and non-commercial use (CC BY-NC 4.0) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/author-website?case=a94beb5d-a017-4d41-97cf-dc12c630344a&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/author-website/a94beb5d-a017-4d41-97cf-dc12c630344a/shot_desktop.f488f76dcf.webp" width="100%" alt="Author Website — Literary mystery novelist, built by Kimi K3.1 Pro in Kimi Code"></a><br>
<b>Literary mystery novelist</b><br>
<sub>Built by <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/kimi.svg"><img src="https://vibefather.ai/icons/tools/kimi.svg" width="12" height="12" alt=""></picture>&nbsp;Kimi K3.1 Pro in Kimi Code · <a href="https://vibefather.ai/templates/author-website?case=a94beb5d-a017-4d41-97cf-dc12c630344a&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/author-website?case=eb6daf74-ad3b-4999-b325-f494e6af85db&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/author-website/eb6daf74-ad3b-4999-b325-f494e6af85db/shot_desktop.9f9d841d74.webp" width="100%" alt="Author Website — Speculative fiction author, built by DeepSeek V4.1 Flash in DeepSeek Harness"></a><br>
<b>Speculative fiction author</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/deepseek.svg" width="12" height="12" alt="">&nbsp;DeepSeek V4.1 Flash in DeepSeek Harness · <a href="https://vibefather.ai/templates/author-website?case=eb6daf74-ad3b-4999-b325-f494e6af85db&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Author name | Mara Ellison |
| `[GENRE]` | Genre descriptor | Literary mysteries |
| `[FEATURED_BOOK]` | Featured book title | The Cartographer of Low Tides |
| `[LOCATION]` | Author location | Portland, Maine |
| `[NEWSLETTER_NAME]` | Newsletter name | Notes from the Margin |
| `[CONTACT_EMAIL]` | Public contact email | hello@maraellison.example |

## How to use it

1. Copy [prompt.md](prompt.md), or run `npx vibefather add author-website` in your project.
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- A debut novelist: set BRAND to your pen name, FEATURED_BOOK to your launch title, and rewrite the home hero and excerpt to match your opening chapter.
- A poet with a small collection: keep the vellum palette, change GENRE to poetry, and replace the four book covers with your chapbook titles and motifs.
- A memoirist booking readings: update LOCATION and the events archive with your appearances, and point the calendar buttons at your real dates.
- A translator or literary essayist: use the press kit for your bio and downloadable portrait, and repurpose the book pages for translated titles and essays.

## FAQ

### Is there a free author website template I can build with AI?
Yes. The Author Website template on VibeFather is free to download and build with, and its prompt is free for personal, non-commercial use. It produces five static pages: a portrait-led home page, a reusable book detail page, an events archive, an about page and a press kit. Commercial or client projects need Pro, which also includes the demo source code.

### What does the author biography template include for a writer's site?
The Author Website template includes a literary biography page anchored by a generated fictional author portrait, a home page that introduces the author and the featured novel, a book detail page with excerpts, an events archive and a press kit with a copyable biography and downloadable portrait. All author facts, books, events and links sit in one content file so the biography can be rewritten in one place.

### How do I change the pen name, genre and featured book in the Author Website template?
Set the six variables in the prompt before you build: BRAND for the pen name, GENRE for the genre label, LOCATION for the city and region, FEATURED_BOOK for the latest title, NEWSLETTER_NAME for the signup and CONTACT_EMAIL for the public address. Then rewrite the headlines, book excerpts, event details and biography to match, keeping the same tone and structure. The alternate demo shows the composition working for a speculative-fiction author.

### Can I add a newsletter signup and event calendar downloads to an author site built with this template?
The Author Website template already includes a newsletter form that validates input and stores the address in the browser, plus event buttons that download calendar files. The form is a front-end demonstration and does not contact a server, so connect it to your mailing list provider before launch. Event details live in the content file and can be edited or replaced with your own readings and appearances.

### What should I change first in the Author Website template if I am a poet or memoirist?
Start with BRAND, GENRE, LOCATION and FEATURED_BOOK, then rewrite the hero copy and the book excerpts so they describe your own work rather than the default mystery novel. Replace the four code-drawn covers' titles and author text, update the events, and revise the press kit biography. The warm vellum palette, Fraunces headlines and reading columns suit poetry and memoir without layout changes.

### How do I build an author website template with AI?
Copy the prompt from this page or run npx vibefather add author-website, replace [BRAND], [GENRE], [FEATURED_BOOK] and [LOCATION] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demos were built from exactly that text.

### Which AI model built the Author Website template demo?
The Literary mystery novelist case was built by Kimi K3.1 Pro in Kimi Code; the Speculative fiction author case was built by DeepSeek V4.1 Flash in DeepSeek Harness. Each build used the published prompt with nothing added, so you can compare the models side by side.

### What tech stack and pages does the Author Website template use?
Author Website is a 5-page website template tailored for personal branding and showcasing work, built with Tailwind CSS, React and Motion and scroll animation and micro-interactions. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Can I use the Author Website template for a client or a business?
The Author Website template prompt and DESIGN.md are free for personal, non-commercial projects under CC BY-NC 4.0. Client work and commercial use need VibeFather Pro, which also includes the source code of the live demo.

### Does the Author Website template work on mobile?
Yes. Every Author Website build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All templates](../../README.md) · [More Portfolios, Studios & Blogs](../../README.md#portfolios-studios--blogs) · [Author Website on VibeFather](https://vibefather.ai/templates/author-website?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
