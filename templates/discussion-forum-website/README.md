# Discussion Forum Website

> Community forum for an amateur astronomy club, with 40 seeded threads, polls, profiles, notifications and moderation.

<a href="https://vibefather.ai/templates/discussion-forum-website?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/discussion-forum-website/eab43f74-04f8-4f22-adcd-5ffe6e15fe88/webp.c1d11761ba.webp" width="100%" alt="Discussion Forum Website — Community Forum for an Astronomy Club built by GLM-5.4 and Kimi K3.1 Pro"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/discussion-forum-website?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

A community forum for a fictional amateur astronomy club, built as a conversation forum rather than a question-and-answer site. Six categories carry their own colours and descriptions, and the thread list sorts by latest, top and unanswered. Thread pages have nested replies with quotes, icon-based reactions and working polls whose bars update when you vote. Member profiles show trust badges and recent activity, a notifications page collects replies and mentions, and the composer has a Markdown preview tab. Moderation is part of the interface: threads can be pinned and locked, and a report queue lists flagged posts with reasons and actions. The site is seeded with forty realistic threads about eyepieces, observing reports, astrophotography and star parties, so every screen is dense from the first load. Midnight, star yellow and nebula pink sit on soft white cards, with a code-drawn star chart behind the header. The visitor's own replies, votes, notifications and moderation decisions are kept in the browser. Change the club name, city and welcome thread in the content file, or reseed the threads for any hobby club; layout, palette and motion stay as they are.

| | |
|---|---|
| Category | [SaaS, AI & App Sites](../../README.md#saas-ai--app-sites) |
| Site type | [SaaS](../../types/saas.md) |
| Style | [Playful](../../styles/playful.md), [Minimal](../../styles/minimal.md) |
| Effects | Micro-interactions |
| Stack | Vite 6 + React 18 + TypeScript + Tailwind CSS 3.4 + motion + lucide-react |
| Pages | 6 |
| Built with | <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/zcode.svg"><img src="https://vibefather.ai/icons/tools/zcode.svg" width="13" height="13" alt=""></picture> [GLM-5.4](../../models/glm-5-4.md) in ZCode, <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/kimi.svg"><img src="https://vibefather.ai/icons/tools/kimi.svg" width="13" height="13" alt=""></picture> [Kimi K3.1 Pro](../../models/kimi-k3-1-pro.md) in Kimi Code |
| Access | Free for personal and non-commercial use (CC BY-NC 4.0) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/discussion-forum-website?case=eab43f74-04f8-4f22-adcd-5ffe6e15fe88&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/discussion-forum-website/eab43f74-04f8-4f22-adcd-5ffe6e15fe88/shot_desktop.904ad477bb.webp" width="100%" alt="Discussion Forum Website — Astronomy club forum, built by GLM-5.4 in ZCode"></a><br>
<b>Astronomy club forum</b><br>
<sub>Built by <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/zcode.svg"><img src="https://vibefather.ai/icons/tools/zcode.svg" width="12" height="12" alt=""></picture>&nbsp;GLM-5.4 in ZCode · <a href="https://vibefather.ai/templates/discussion-forum-website?case=eab43f74-04f8-4f22-adcd-5ffe6e15fe88&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/discussion-forum-website?case=6956272e-357c-4e15-ab1b-71bab96e2117&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/discussion-forum-website/6956272e-357c-4e15-ab1b-71bab96e2117/shot_desktop.a8add6f8e0.webp" width="100%" alt="Discussion Forum Website — Bayhaven astronomy club forum, built by Kimi K3.1 Pro in Kimi Code"></a><br>
<b>Bayhaven astronomy club forum</b><br>
<sub>Built by <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/kimi.svg"><img src="https://vibefather.ai/icons/tools/kimi.svg" width="12" height="12" alt=""></picture>&nbsp;Kimi K3.1 Pro in Kimi Code · <a href="https://vibefather.ai/templates/discussion-forum-website?case=6956272e-357c-4e15-ab1b-71bab96e2117&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Community name | Northfield Astronomical Society |
| `[CITY]` | Town or city | Northfield |
| `[FEATURED_THREAD]` | Title of the pinned welcome thread | Start here: how this forum works |

## How to use it

1. Copy [prompt.md](prompt.md), or run `npx vibefather add discussion-forum-website` in your project.
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- A photography club: set [BRAND] to your club, rename the six categories to gear, critique, field trips, editing, events and clubhouse, and reseed the threads with camera talk.
- A running group: change [CITY] to your town, swap the astronomy categories for routes, race reports, kit, injuries, meet-ups and off-topic, and rewrite the pinned [FEATURED_THREAD] welcome post.
- A book club: keep the forum structure, replace the seeded threads with monthly reads and reviews, and set the Events category to your meeting schedule with sign-up threads.
- A local makerspace: use the report queue and pin and lock tools for member moderation, and rename the categories to tools, projects, safety, events and general chat.

## FAQ

### Is there a free community forum website template I can build with AI?
The Discussion Forum Website template on VibeFather is free to use. Its prompt and DESIGN.md are free for personal, non-commercial use under CC BY-NC 4.0, so you can build a forum for your own hobby club at no cost. Commercial and client use needs Pro, which also gives you the full prompt and the demo source code.

### What does the Discussion Forum Website template include out of the box?
The Discussion Forum Website template ships with six categories, forty seeded threads, nested replies with quotes and reactions, working polls, member profiles with trust badges, a notifications page and a Markdown composer with preview. Moderation tools cover pinning, locking and a report queue. The visitor's replies, votes and moderation decisions are stored in the browser.

### How do I change the club name, city and welcome thread in the forum template?
The Discussion Forum Website template exposes three variables: BRAND for the community name, CITY for the town, and FEATURED_THREAD for the pinned welcome thread. Edit them in the content file, then rewrite every headline and label that mentions the old club so the copy stays consistent. Layout, palette and motion stay as they are.

### Can I reseed the forum threads for a different hobby club?
Yes. The seeded threads, members, categories, polls and report reasons live in one data file, so you can replace the astronomy content with threads for a photography club, a running group or a book club. Keep the same tone and length, and update the category names, colours and descriptions to match the new subject.

### What are some good discussion forum examples built with AI?
VibeFather shows two live demos of the Discussion Forum Website template: an astronomy club forum built by GLM-5.4 in ZCode and a Bayhaven astronomy club forum built by Kimi K3.1 Pro in Kimi Code. Both show the same categories, thread pages, polls and moderation screens, so you can compare how two agents handled the same brief.

### How do I build a discussion forum website template with AI?
Copy the prompt from this page or run npx vibefather add discussion-forum-website, replace [BRAND], [CITY] and [FEATURED_THREAD] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demos were built from exactly that text.

### Which AI model built the Discussion Forum Website template demo?
The Astronomy club forum case was built by GLM-5.4 in ZCode; the Bayhaven astronomy club forum case was built by Kimi K3.1 Pro in Kimi Code. Each build used the published prompt with nothing added, so you can compare the models side by side.

### What tech stack and pages does the Discussion Forum Website template use?
Discussion Forum Website is a 6-page website template tailored for personal branding and creative, built with React, Tailwind CSS and Motion and micro-interactions. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Can I use the Discussion Forum Website template for a client or a business?
The Discussion Forum Website template prompt and DESIGN.md are free for personal, non-commercial projects under CC BY-NC 4.0. Client work and commercial use need VibeFather Pro, which also includes the source code of the live demo.

### Does the Discussion Forum Website template work on mobile?
Yes. Every Discussion Forum Website build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All templates](../../README.md) · [More SaaS, AI & App Sites](../../README.md#saas-ai--app-sites) · [Discussion Forum Website on VibeFather](https://vibefather.ai/templates/discussion-forum-website?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
