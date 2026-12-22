# Company All-Hands Presentation Deck

> Lively 11-slide all-hands deck with KPI sparklines, shipped spotlights, and live Q&A upvote board.

<a href="https://vibefather.ai/templates/company-all-hands-presentation-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/company-all-hands-presentation-deck/3836ef63-d601-490b-857c-6b22a8734830/webp.4dd535d195.webp" width="100%" alt="Company All-Hands Presentation Deck — Interactive Company All-Hands Web Slide Deck built by GLM-5.4 and Gemini 4 Neon"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/company-all-hands-presentation-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

Company All-Hands Presentation Deck is an energetic 11-slide 16:9 widescreen web presentation designed for distributed software teams running monthly town halls. Rather than static exported slides, the deck lives natively in the browser with full keyboard arrows, Spacebar, Home/End, touch swipe, bottom segmented progress navigation, a G-key thumbnail overview grid, an N-key presenter notes drawer with a live talk timer, F-key fullscreen mode, and clean @media print landscape PDF pagination. Inside the deck, leadership walks through the agenda, four interactive KPI cards paired with inline SVG trend sparklines and team filters, What We Shipped product spotlight cards, a customer love quote wall, a new teammates and work-anniversary shoutout grid, an upcoming milestones timeline, and a working live-style Q&A upvote board where attendees click to upvote questions or submit new mock questions right inside the slide. Styled in crisp soft porcelain (#F7F8FC) and midnight navy (#131B2E) accented with bright violet (#7C3AED) and fresh mint (#14B8A6), the deck uses self-hosted Plus Jakarta Sans and JetBrains Mono for unmistakable readability from laptop to projector. Swap the company name, host, headline theme, and team count in src/content.ts.

| | |
|---|---|
| Category | [Interactive Explainers & Slides](../../README.md#interactive-explainers--slides) |
| Site type | [Slide Deck](../../types/slides.md) |
| Style | [Minimal](../../styles/minimal.md), [Editorial](../../styles/editorial.md), [Bento Grid](../../styles/bento.md) |
| Effects | Micro-interactions, Page Transitions |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + lucide-react |
| Pages | 1 |
| Built with | <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/zcode.svg"><img src="https://vibefather.ai/icons/tools/zcode.svg" width="13" height="13" alt=""></picture> [GLM-5.4](../../models/glm-5-4.md) in ZCode, <img src="https://vibefather.ai/icons/tools/gemini.svg" width="13" height="13" alt=""> [Gemini 4 Neon](../../models/gemini-4-neon.md) in Antigravity |
| Access | Free for personal and non-commercial use (CC BY-NC 4.0) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/company-all-hands-presentation-deck?case=3836ef63-d601-490b-857c-6b22a8734830&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/company-all-hands-presentation-deck/3836ef63-d601-490b-857c-6b22a8734830/shot_desktop.f487805093.webp" width="100%" alt="Company All-Hands Presentation Deck — Remote design studio quarterly sync, built by GLM-5.4 in ZCode"></a><br>
<b>Remote design studio quarterly sync</b><br>
<sub>Built by <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/zcode.svg"><img src="https://vibefather.ai/icons/tools/zcode.svg" width="12" height="12" alt=""></picture>&nbsp;GLM-5.4 in ZCode · <a href="https://vibefather.ai/templates/company-all-hands-presentation-deck?case=3836ef63-d601-490b-857c-6b22a8734830&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/company-all-hands-presentation-deck?case=25818737-f484-4bb1-9fc0-f150e0583f3e&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/company-all-hands-presentation-deck/25818737-f484-4bb1-9fc0-f150e0583f3e/shot_desktop.983c473c1c.webp" width="100%" alt="Company All-Hands Presentation Deck — Distributed SaaS monthly town hall, built by Gemini 4 Neon in Antigravity"></a><br>
<b>Distributed SaaS monthly town hall</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/gemini.svg" width="12" height="12" alt="">&nbsp;Gemini 4 Neon in Antigravity · <a href="https://vibefather.ai/templates/company-all-hands-presentation-deck?case=25818737-f484-4bb1-9fc0-f150e0583f3e&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Company name | RelayGrid |
| `[HOST_NAME]` | All-hands host | Claire Morales, CEO |
| `[DECK_THEME]` | Session headline | Building Together Across Six Timezones |
| `[TEAM_SIZE]` | Team badge | 118 Teammates · 6 Timezones |
| `[MANTRA]` | Closing mantra | Clarity over noise. Craft over rush. |

## How to use it

1. Copy [prompt.md](prompt.md), or run `npx vibefather add company-all-hands-presentation-deck` in your project.
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- A remote design studio: set BRAND and DECK_THEME to your quarterly sync, swap the KPI sparklines for project health, and replace shipped spotlights with client launches.
- A developer tools startup: keep the engineering latency slide, point the milestones timeline at your release train, and rewrite the quote wall for developer feedback.
- A marketing team lead: change TEAM_SIZE to your squad, replace open roles with campaign priorities, and use the shoutout grid for new hires and anniversaries.
- A founder running investor updates: set HOST_NAME to yourself, swap the Q&A board for an ask-and-answer slide, and edit the closing mantra to your company line.

## FAQ

### What slides and sections come in the Company All-Hands Presentation Deck template?
The Company All-Hands Presentation Deck template ships with 11 slides: a cover with a midnight navy telemetry card, an agenda, four KPI cards with inline SVG sparklines and team filters, three What We Shipped spotlights with an impact toggle, an engineering latency bar slide, a customer quote wall, a new teammates and work-anniversary shoutout grid, a 90-day milestones timeline, team priorities and open roles, an interactive Q&A upvote board, and a closing mantra slide with a next-sync call to action.

### How do the presenter controls and live Q&A board work in the all-hands deck?
The Company All-Hands Presentation Deck template runs natively in the browser with arrow keys, Spacebar, Home and End for navigation, touch swipe, a G-key thumbnail overview grid, an N-key speaker notes drawer with a live talk timer, an F-key fullscreen toggle, and print CSS that paginates one slide per landscape page. The Q&A slide lets attendees click a question to upvote it or type a new mock question directly inside the slide.

### Which variables do I change first to make the all-hands deck mine?
Start with the five variables in the content file: BRAND for your company name, HOST_NAME for the presenter on the cover, DECK_THEME for the session headline, TEAM_SIZE for the cover badge, and MANTRA for the closing line. The Company All-Hands Presentation Deck prompt asks you to rewrite every headline, paragraph and label for your values, keeping the same length, tone and structure.

### Can I print or export the all-hands deck to PDF for people who missed the town hall?
The Company All-Hands Presentation Deck template includes print CSS that lays out the slides in landscape with one slide per page, so you can send the deck to a PDF from the browser and share it with anyone who missed the live session. The print stylesheet is part of the published prompt, so the deck stays readable as a document as well as on a projector.

### Does the all-hands deck need a backend for the Q&A upvotes?
No. The Company All-Hands Presentation Deck template builds to static files with no backend, server code or external APIs, so the Q&A upvote board runs in the browser as a live-style interaction. The questions and vote counts are mock content you edit in the content file, which keeps the deck easy to host anywhere static files are served.

### How do I build a company All-Hands presentation deck template with AI?
Copy the prompt from this page or run npx vibefather add company-all-hands-presentation-deck, replace [BRAND], [HOST_NAME], [DECK_THEME] and [TEAM_SIZE] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demos were built from exactly that text.

### Which AI model built the Company All-Hands Presentation Deck template demo?
The Remote design studio quarterly sync case was built by GLM-5.4 in ZCode; the Distributed SaaS monthly town hall case was built by Gemini 4 Neon in Antigravity. Each build used the published prompt with nothing added, so you can compare the models side by side.

### What tech stack and pages does the Company All-Hands Presentation Deck template use?
Company All-Hands Presentation Deck is a single-page website template tailored for data & metrics and showcasing work, built with React and Tailwind CSS and micro-interactions and page transitions. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Can I use the Company All-Hands Presentation Deck template for a client or a business?
The Company All-Hands Presentation Deck template prompt and DESIGN.md are free for personal, non-commercial projects under CC BY-NC 4.0. Client work and commercial use need VibeFather Pro, which also includes the source code of the live demo.

### Does the Company All-Hands Presentation Deck template work on mobile?
Yes. Every Company All-Hands Presentation Deck build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All templates](../../README.md) · [More Interactive Explainers & Slides](../../README.md#interactive-explainers--slides) · [Company All-Hands Presentation Deck on VibeFather](https://vibefather.ai/templates/company-all-hands-presentation-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
