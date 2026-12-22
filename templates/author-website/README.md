# Author Website

> A warm literary home for novels, excerpts, events and reader letters.

<a href="https://vibefather.ai/templates/author-website?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/author-website/a94beb5d-a017-4d41-97cf-dc12c630344a/webp.4fa70d627c.webp" width="100%" alt="Author Website — Author Website with Code-Drawn Covers built by Kimi K3.1 Pro and DeepSeek V4.1 Flash"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/author-website?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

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

- A debut novelist: set BRAND to your pen name, FEATURED_BOOK to your first novel and GENRE to your category, then replace the sample excerpts with your opening chapter.
- A poet with a small chapbook: keep the portrait hero, swap the bibliography for your collections and use the events page for readings and workshop dates.
- A memoirist writing under a pen name: change BRAND and LOCATION, rewrite the about page in first person and point CONTACT_EMAIL at your agent or publicist.
- An independent author running a reader list: rename NEWSLETTER_NAME to your letter, keep the local signup demo and connect the buy buttons to your retailer pages.

## FAQ

### Is there a free author website template I can build with an AI coding agent?
The Author Website template on VibeFather is free to use for personal, non-commercial projects. Its prompt and DESIGN.md are published under CC BY-NC 4.0, and you can add it to a project with npx vibefather add author-website. Commercial or client work requires Pro, which also includes the source code of the demos.

### How do I turn this author website template into a writer website for my own pen name?
Change the six variables: BRAND to your pen name, GENRE to your genre label, LOCATION to your city and region, FEATURED_BOOK to your latest title, NEWSLETTER_NAME to your newsletter, and CONTACT_EMAIL to your public address. Then rewrite the headlines, biography, book details and event copy in the single content file so they match your work.

### What does the author website template include for press and book clubs?
The Author Website template has five pages: a portrait-led home page with the bibliography, a reusable book detail page with excerpts and placeholder buy controls, an events archive with calendar downloads, an about page, and a press kit. The press kit offers a copyable biography and a downloadable author portrait, which suits journalists, booksellers and festival organizers.

### Can I use the author biography template as a printable press sheet?
The press kit page in the Author Website template holds a short biography you can copy with one click and a portrait available as a download, so you can paste the text into a printed press sheet or a festival program. The template itself is a web page, not a print layout, so set your own print styles if you need a paper version.

### How do the book covers and buy buttons work in the Author Website template?
Each book in the Author Website template gets an original cover drawn with SVG geometry, contour lines and typography, so you do not need existing cover art. The buy controls are explicit placeholders: connect them to your real retailer URLs in the content file. The newsletter form validates input and stores it in the browser without contacting a server.

### How do I build an author website template with AI?
Copy the prompt from this page or run npx vibefather add author-website, replace [BRAND], [GENRE], [FEATURED_BOOK] and [LOCATION] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demos were built from exactly that text.

### Which AI model built the Author Website template demo?
The Literary mystery novelist case was built by Kimi K3.1 Pro in Kimi Code; the Speculative fiction author case was built by DeepSeek V4.1 Flash in DeepSeek Harness. Each build used the published prompt with nothing added, so you can compare the models side by side.

### What tech stack and pages does the Author Website template use?
Author Website is a 5-page website template tailored for personal branding and showcasing work, built with React, Tailwind CSS and Motion and scroll animation and micro-interactions. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Can I use the Author Website template for a client or a business?
The Author Website template prompt and DESIGN.md are free for personal, non-commercial projects under CC BY-NC 4.0. Client work and commercial use need VibeFather Pro, which also includes the source code of the live demo.

### Does the Author Website template work on mobile?
Yes. Every Author Website build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All templates](../../README.md) · [More Portfolios, Studios & Blogs](../../README.md#portfolios-studios--blogs) · [Author Website on VibeFather](https://vibefather.ai/templates/author-website?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
