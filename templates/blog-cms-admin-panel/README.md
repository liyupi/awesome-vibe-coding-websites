# Blog CMS Admin Panel <sup>PRO</sup>

> Editorial headless blog CMS admin with split Markdown studio, live SEO score, and scheduling queue.

<a href="https://vibefather.ai/templates/blog-cms-admin-panel?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/blog-cms-admin-panel/f50bba78-d78a-4b47-abaf-6e48c51cb600/webp.0f45ac575f.webp" width="100%" alt="Blog CMS Admin Panel — Headless Editorial Blog CMS &amp; Markdown Admin built by MiniMax M4"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/blog-cms-admin-panel?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文译文](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md)

Blog CMS Admin Panel is a calm, publication-grade headless content management workstation designed for editorial engineering blogs, startup content teams, indie newsletters, and digital magazines. Centered around a distraction-free workflow, editors move smoothly between a filterable Article Pipeline—filtering by Published, Draft, or Scheduled status, topic tag, author, and search query—and a Split-Pane Markdown Authoring Studio. Inside the editor, a tactile formatting toolbar inserts headings, bold/italic styles, pull quotes, inline callouts, and fenced code blocks while a real-time Reader Preview renders crisp editorial typography side by side. A collapsible SEO & Distribution Inspector checks title and meta-description character ranges with live status bars, edits the URL slug, computes live word count and reading time, and displays an instant Search Result and Social Share Card preview. Editors can publish drafts immediately, schedule upcoming articles onto the Editorial Calendar Queue, manage authors and tags, and export clean Markdown with YAML frontmatter—all persisted cleanly in localStorage with zero backend dependencies. Built with Vite, React, TypeScript, Tailwind CSS, and self-hosted Fraunces, Inter, and JetBrains Mono fonts.

| | |
|---|---|
| Category | [SaaS, AI & App Sites](../../README.md#saas-ai--app-sites) |
| Site type | [Blog](../../types/blog.md), [Dashboard](../../types/dashboard.md) |
| Style | [Editorial](../../styles/editorial.md), [Minimal](../../styles/minimal.md), [Swiss](../../styles/swiss.md) |
| Effects | Micro-interactions |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + lucide-react |
| Pages | 1 |
| Built with | <img src="https://vibefather.ai/icons/tools/minimax.svg" width="13" height="13" alt=""> [MiniMax M4](../../models/minimax-m4.md) in MiniMax Code |
| Access | Pro — brief, stack and variables are public; [full prompt with VibeFather Pro](https://vibefather.ai/templates/blog-cms-admin-panel?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-access) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/blog-cms-admin-panel?case=f50bba78-d78a-4b47-abaf-6e48c51cb600&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/blog-cms-admin-panel/f50bba78-d78a-4b47-abaf-6e48c51cb600/shot_desktop.5c9bc4bdab.webp" width="100%" alt="Blog CMS Admin Panel — Inkline Dispatch — Dev Blog Admin, built by MiniMax M4 in MiniMax Code"></a><br>
<b>Inkline Dispatch — Dev Blog Admin</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/minimax.svg" width="12" height="12" alt="">&nbsp;MiniMax M4 in MiniMax Code · <a href="https://vibefather.ai/templates/blog-cms-admin-panel?case=f50bba78-d78a-4b47-abaf-6e48c51cb600&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | CMS / publication name | FolioPress |
| `[PUBLICATION_DOMAIN]` | Live blog domain | foliopress.journal |
| `[CHIEF_EDITOR]` | Default editor name | Clara Novak |
| `[PRIMARY_TOPIC]` | Editorial focus | Product Design & Architecture |

## How to use it

1. Get the full prompt on the [template page](https://vibefather.ai/templates/blog-cms-admin-panel?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-howto) (VibeFather Pro), or read the public part in [prompt.md](prompt.md).
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- A developer-relations team: set BRAND to your engineering blog, PRIMARY_TOPIC to your platform, and seed the Article Pipeline with release notes and tutorials tagged by product area.
- An indie newsletter writer: use CHIEF_EDITOR as your byline, set PUBLICATION_DOMAIN to your newsletter site, and schedule issues through the Editorial Calendar Queue.
- A design studio's journal: point BRAND at the studio, make PRIMARY_TOPIC case studies, and use the SEO inspector to tune titles and share cards for each project write-up.
- A multi-author digital magazine: add each contributor in the author directory, tag articles by section, and export finished pieces as Markdown with frontmatter for your static site.

## FAQ

### How do I add a new article to the Blog CMS Admin Panel and schedule it for later?
The Blog CMS Admin Panel creates articles in the Split-Pane Markdown Authoring Studio, where the formatting toolbar inserts headings, pull quotes, callouts and fenced code blocks while the Reader Preview renders the result beside it. To schedule rather than publish, move the post onto the Editorial Calendar Queue instead of publishing immediately. The Article Pipeline then filters it under Scheduled status, alongside Published and Draft, so you can see what is waiting and what has already gone live.

### Does the Blog CMS Admin Panel check SEO before I publish an article?
Yes. The collapsible SEO & Distribution Inspector in the Blog CMS Admin Panel checks title and meta-description character ranges with live status bars, lets you edit the URL slug, and computes word count and reading time. It also shows an instant Search Result preview and a Social Share Card preview, so you can see how the article will look in search and when shared. Everything updates as you type in the Markdown studio.

### Where is the content stored, and can I export it as Markdown?
The Blog CMS Admin Panel persists all articles, authors and tags in localStorage in the browser, with no backend, server code or external APIs. You can export any article as clean Markdown with YAML frontmatter, which makes it easy to move posts into a static site generator or a Git-based publishing workflow. Because storage is local, clearing browser data removes the posts, so export anything you want to keep.

### Can I use the Blog CMS Admin Panel for a client's publication or a commercial blog?
The Blog CMS Admin Panel is a Pro template, so commercial and client use requires Pro. Free templates' prompts and every DESIGN.md are free for personal, non-commercial use under CC BY-NC 4.0, but Pro templates show the brief, stack and variables publicly and the full prompt plus the demo source code to Pro members. That makes the Pro version the right choice for agency work or a paid publication.

### What should I change first to make the Blog CMS Admin Panel fit my publication?
Start with the four variables: set BRAND to your publication name, PUBLICATION_DOMAIN to your live blog domain, CHIEF_EDITOR to the default editor account and PRIMARY_TOPIC to your editorial focus. The SEO inspector and slug preview use the domain, so it should be correct before you write. Then rewrite the starter articles and headlines for your subject, keeping the same tone and structure, and keep the copy in one content file so it can be swapped later.

### How do I build a blog CMS admin panel website template with AI?
Copy the full prompt (Pro) from this page or run npx vibefather add blog-cms-admin-panel, replace [BRAND], [PUBLICATION_DOMAIN], [CHIEF_EDITOR] and [PRIMARY_TOPIC] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demo was built from exactly that text.

### Which AI model built the Blog CMS Admin Panel website template demo?
The Inkline Dispatch — Dev Blog Admin case was built by MiniMax M4 in MiniMax Code. Each build used the published prompt with nothing added.

### What tech stack and pages does the Blog CMS Admin Panel website template use?
Blog CMS Admin Panel is a single-page website template tailored for personal branding and showcasing work, built with Tailwind CSS and React and micro-interactions. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Is the Blog CMS Admin Panel website template free to use?
Blog CMS Admin Panel is a Pro website template: the brief, stack and variables are public, and the full prompt, the source code of the live demo and a commercial license come with VibeFather Pro. Its DESIGN.md is free for personal projects.

### Does the Blog CMS Admin Panel website template work on mobile?
Yes. Every Blog CMS Admin Panel build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All templates](../../README.md) · [More SaaS, AI & App Sites](../../README.md#saas-ai--app-sites) · [Blog CMS Admin Panel on VibeFather](https://vibefather.ai/templates/blog-cms-admin-panel?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
