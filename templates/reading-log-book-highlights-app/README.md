# Reading Log & Book Highlights App <sup>PRO</sup>

> Zero-bezel warm-paper mobile PWA for logging daily pages, capturing tactile highlight quotes, tracking reading streaks, and bookshelf tags.

<a href="https://vibefather.ai/templates/reading-log-book-highlights-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/reading-log-book-highlights-app/62fa07b9-25bf-4629-abec-ebdc97356731/webp.f4cd5e5b78.webp" width="100%" alt="Reading Log &amp; Book Highlights App — Book Highlights &amp; Reading Tracker PWA built by Gemini 4 Neon"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/reading-log-book-highlights-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

A serene, zero-bezel warm-paper mobile-first reading companion PWA designed to feel like a physical Moleskine notebook paired with an effortless digital library. Built in Cotton Book Paper, Espresso Ink, Bookmark Crimson, and Sage Margin Olive (with zero fake phone-frame bezel so it fills mobile edge-to-edge cleanly and centers gracefully at 440px–960px on desktop), it includes a Now Reading shelf with 1-tap `+10 / +25 / Custom Page` progress logging and live remaining-time estimates, a tactile Highlight Quote Capture modal with page number, color highlighter tag (`Amber`, `Sage`, `Crimson`, `Slate`), and personal margin note, a 12-Week Daily Reading Streak Heatmap SVG, bookshelf filter tabs (`Reading`, `Finished`, `Want to Read`), live search across all saved quotes, `localStorage` persistence, and 1-click Markdown Highlights export.

| | |
|---|---|
| Category | [SaaS, AI & App Sites](../../categories/saas-ai-apps.md) |
| Site type | [Mobile App](../../types/mobile-app.md) |
| Style | [Warm](../../styles/warm.md), [Minimal](../../styles/minimal.md), [Editorial](../../styles/editorial.md) |
| Effects | Local Storage, Micro-interactions, Interactive Chart |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + lucide-react |
| Pages | 1 |
| Built with | <img src="https://vibefather.ai/icons/tools/gemini.svg" width="13" height="13" alt=""> [Gemini 4 Neon](../../models/gemini-4-neon.md) in Antigravity |
| Access | Pro — brief, stack and variables are public; [full prompt & source with VibeFather Pro](https://vibefather.ai/templates/reading-log-book-highlights-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-access) |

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

- A book club organizer: set [BRAND] to the club name, [READER_NAME] to the current pick's lead reader, and use the Highlights tab to collect passages members want to discuss.
- A classroom teacher: set [DAILY_GOAL] to the class reading target and [STREAK_LABEL] to the term, then use bookshelf tabs for assigned, finished and wish-list titles.
- A nonfiction researcher: keep [BRAND] as your own reading desk, tag quotes by source with the four highlighter colors and export the Markdown file into your notes.
- An indie PWA builder: replace the sample books with your own library, change [BRAND_SLUG] for the export filename, and use the 12-week heatmap as the retention screen for a new reading app.

## FAQ

### How do I add a wine club signup to a winery website built with AI?
The Reading Log & Book Highlights App template does not include a wine club signup, so you would add that section to the prompt before building. Ask the AI agent to place a signup form on the Reading tab or a new tab, and decide where submissions go, since the template persists everything in localStorage with no backend. For a winery site, pair it with a template that already has a form, or have the agent write the signup as a local list you export.

### How do I change the daily reading goal, reader name and streak label in the Reading Log & Book Highlights App?
The Reading Log & Book Highlights App template exposes four text variables in its prompt: [BRAND] for the app name, [READER_NAME] for the greeting in the top bar, [DAILY_GOAL] for the target shown in the daily reading ring, and [STREAK_LABEL] for the habit badge in the header. Replace them with your own values and rewrite every headline and label that mentions the defaults, keeping the same length and tone.

### Can I export my book highlights from the Reading Log & Book Highlights App as Markdown?
The Reading Log & Book Highlights App template includes a one-click Markdown highlights export, and the filename uses the lowercase [BRAND_SLUG] value. Captured quotes carry a page number, a color highlighter tag from Amber, Sage, Crimson or Slate, and a personal margin note, and all of it is saved in localStorage. The export is real, so you can copy or download your quotes and keep them outside the app.

### Does the Reading Log & Book Highlights App template work for a book club or a classroom reading tracker?
The Reading Log & Book Highlights App template suits a book club or classroom because it already tracks a Now Reading shelf, one-tap page logging with remaining-time estimates, bookshelf tabs for Reading, Finished and Want to Read, a 12-week streak heatmap and search across saved quotes. Set [BRAND] to the club or class name, [READER_NAME] to the member, and adjust [DAILY_GOAL] and [STREAK_LABEL] to match the group's reading pace.

### How do I capture a highlight quote with a color tag and margin note in the Reading Log & Book Highlights App?
The Reading Log & Book Highlights App template opens a tactile Highlight Quote Capture modal where you enter the quote, the page number, a color highlighter tag (Amber, Sage, Crimson or Slate) and a personal margin note. Saved highlights appear in the Highlights tab and are searchable across all books. Everything is stored in localStorage, so the notes stay on the device until you export them as Markdown.

### How do I build a reading log & book highlights app template with AI?
Copy the full prompt (Pro) from this page or run npx vibefather add reading-log-book-highlights-app, replace [BRAND], [BRAND_SLUG], [DAILY_GOAL] and [READER_NAME] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demo was built from exactly that text.

### Which AI model built the Reading Log & Book Highlights App template demo?
The FolioMark — Personal Reading & Highlights PWA case was built by Gemini 4 Neon in Antigravity. Each build used the published prompt with nothing added.

### What tech stack and pages does the Reading Log & Book Highlights App template use?
Reading Log & Book Highlights App is a single-page website template tailored for habit tracker and productivity, built with React, Tailwind CSS and Vite and local storage, micro-interactions and interactive chart. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Is the Reading Log & Book Highlights App template free to use?
Reading Log & Book Highlights App is a Pro website template: the brief, stack and variables are public, and the full prompt, the source code of the live demo and a commercial license come with VibeFather Pro. Its DESIGN.md is free for personal projects.

### Does the Reading Log & Book Highlights App template work on mobile?
Yes. Every Reading Log & Book Highlights App build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All assets](../../README.md) · [More SaaS, AI & App Sites](../../categories/saas-ai-apps.md) · [Reading Log & Book Highlights App on VibeFather](https://vibefather.ai/templates/reading-log-book-highlights-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
