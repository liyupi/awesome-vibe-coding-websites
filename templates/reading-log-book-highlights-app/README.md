# Reading Log & Book Highlights App <sup>PRO</sup>

> Zero-bezel warm-paper mobile PWA for logging daily pages, capturing tactile highlight quotes, tracking reading streaks, and bookshelf tags.

<a href="https://vibefather.ai/templates/reading-log-book-highlights-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/reading-log-book-highlights-app/62fa07b9-25bf-4629-abec-ebdc97356731/webp.f4cd5e5b78.webp" width="100%" alt="Reading Log &amp; Book Highlights App — Book Highlights &amp; Reading Tracker PWA built by Gemini 4 Neon"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/reading-log-book-highlights-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文译文](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md)

A serene, zero-bezel warm-paper mobile-first reading companion PWA designed to feel like a physical Moleskine notebook paired with an effortless digital library. Built in Cotton Book Paper, Espresso Ink, Bookmark Crimson, and Sage Margin Olive (with zero fake phone-frame bezel so it fills mobile edge-to-edge cleanly and centers gracefully at 440px–960px on desktop), it includes a Now Reading shelf with 1-tap `+10 / +25 / Custom Page` progress logging and live remaining-time estimates, a tactile Highlight Quote Capture modal with page number, color highlighter tag (`Amber`, `Sage`, `Crimson`, `Slate`), and personal margin note, a 12-Week Daily Reading Streak Heatmap SVG, bookshelf filter tabs (`Reading`, `Finished`, `Want to Read`), live search across all saved quotes, `localStorage` persistence, and 1-click Markdown Highlights export.

| | |
|---|---|
| Category | [SaaS, AI & App Sites](../../README.md#saas-ai--app-sites) |
| Site type | [Mobile App](../../types/mobile-app.md) |
| Style | [Editorial](../../styles/editorial.md), [Minimal](../../styles/minimal.md), [Warm](../../styles/warm.md) |
| Effects | Micro-interactions, Local Storage, Interactive Chart |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + lucide-react |
| Pages | 1 |
| Built with | <img src="https://vibefather.ai/icons/tools/gemini.svg" width="13" height="13" alt=""> [Gemini 4 Neon](../../models/gemini-4-neon.md) in Antigravity |
| Access | Pro — brief, stack and variables are public; [full prompt with VibeFather Pro](https://vibefather.ai/templates/reading-log-book-highlights-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-access) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/reading-log-book-highlights-app?case=62fa07b9-25bf-4629-abec-ebdc97356731&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/reading-log-book-highlights-app/62fa07b9-25bf-4629-abec-ebdc97356731/shot_desktop.854e23ca05.webp" width="100%" alt="Reading Log &amp; Book Highlights App — FolioMark — Personal Reading &amp; Highlights PWA, built by Gemini 4 Neon in Antigravity"></a><br>
<b>FolioMark — Personal Reading &amp; Highlights PWA</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/gemini.svg" width="12" height="12" alt="">&nbsp;Gemini 4 Neon in Antigravity · <a href="https://vibefather.ai/templates/reading-log-book-highlights-app?case=62fa07b9-25bf-4629-abec-ebdc97356731&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Reading companion PWA name | FolioMark |
| `[BRAND_SLUG]` | Lowercase domain handle | foliomark |
| `[DAILY_GOAL]` | Daily page target text | 30 pages / day |
| `[READER_NAME]` | Reader first name | Clara |
| `[STREAK_LABEL]` | Current reading habit streak | 14-Day Reading Streak |

## How to use it

1. Get the full prompt on the [template page](https://vibefather.ai/templates/reading-log-book-highlights-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-howto) (VibeFather Pro), or read the public part in [prompt.md](prompt.md).
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- A book club organizer: set [BRAND] to your club name, rename the bookshelf tabs to monthly picks, and use margin notes to record discussion points for each passage.
- A nonfiction author or researcher: keep the Highlight Quote Capture modal but relabel the four highlighter tags to source types and export the Markdown file into your research notes.
- A reading teacher or tutor: set [DAILY_GOAL] to a class page target, use [READER_NAME] per student copy, and check the 12-week streak heatmap to see reading habits.
- An indie builder shipping a habit app: keep the zero-bezel mobile PWA layout and localStorage persistence, then change the four dock tabs to your own tracking categories.

## FAQ

### How do I capture a book quote with a page number and margin note in the Reading Log & Book Highlights App?
The Reading Log & Book Highlights App opens a Highlight Quote Capture modal where you paste the passage, enter the page number, pick one of four highlighter tags (Amber, Sage, Crimson or Slate) and add a personal margin note. Saved quotes go into the Highlights tab, are searchable across all books, and persist in localStorage so they survive a reload.

### Can I export my book highlights as Markdown from this reading app?
Yes. The Reading Log & Book Highlights App has a one-click Markdown Highlights export that downloads or copies every saved quote as clean Markdown, with the filename built from the [BRAND_SLUG] variable. The export includes the passage, page number, highlighter tag and your margin note, so you can paste the file into a notes app or a reading journal.

### How does the 12-week reading streak heatmap work in the Reading Log & Book Highlights App?
The Reading Log & Book Highlights App draws a 12-Week Daily Reading Streak Heatmap as an SVG, filling each day from the reading session history stored in localStorage. Logging pages with the +10, +25 or Custom Page buttons marks the day, and the header habit badge shows the [STREAK_LABEL] value. All history stays in the browser, with no backend or account required.

### Can I use the Reading Log & Book Highlights App as a base for a book club or reading journal product?
The Reading Log & Book Highlights App is a Pro template, so its full prompt and demo source code come with Pro membership. You can set [BRAND], [BRAND_SLUG], [READER_NAME], [DAILY_GOAL] and [STREAK_LABEL] for your own book club or journal, then extend the bookshelf tabs, quote capture and Markdown export from the existing sections. Commercial and client work needs Pro.

### What should I change first when customizing the Reading Log & Book Highlights App template?
Start with the variables in the content file: [BRAND] for the app name, [BRAND_SLUG] for the Markdown export filename, [READER_NAME] for the greeting, [DAILY_GOAL] for the reading ring target and [STREAK_LABEL] for the header badge. Then review the default bookshelf entries and sample quotes so the Reading, Finished and Want to Read tabs reflect your own library.

### How do I build a reading log & book highlights app template with AI?
Copy the full prompt (Pro) from this page or run npx vibefather add reading-log-book-highlights-app, replace [BRAND], [BRAND_SLUG], [DAILY_GOAL] and [READER_NAME] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demo was built from exactly that text.

### Which AI model built the Reading Log & Book Highlights App template demo?
The FolioMark — Personal Reading & Highlights PWA case was built by Gemini 4 Neon in Antigravity. Each build used the published prompt with nothing added.

### What tech stack and pages does the Reading Log & Book Highlights App template use?
Reading Log & Book Highlights App is a single-page website template tailored for productivity and habit tracker, built with Tailwind CSS, React and Vite and micro-interactions, local storage and interactive chart. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Is the Reading Log & Book Highlights App template free to use?
Reading Log & Book Highlights App is a Pro website template: the brief, stack and variables are public, and the full prompt, the source code of the live demo and a commercial license come with VibeFather Pro. Its DESIGN.md is free for personal projects.

### Does the Reading Log & Book Highlights App template work on mobile?
Yes. Every Reading Log & Book Highlights App build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All templates](../../README.md) · [More SaaS, AI & App Sites](../../README.md#saas-ai--app-sites) · [Reading Log & Book Highlights App on VibeFather](https://vibefather.ai/templates/reading-log-book-highlights-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
