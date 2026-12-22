# Editorial Law Firm Website

> Editorial two-page law firm site: big serif type, case results in figures and a multi-step intake form.

<a href="https://vibefather.ai/templates/editorial-law-firm-website?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/editorial-law-firm-website/1e98ec9c-c2c2-4fbc-9355-ca6e2a3c5877/webp.f3bc36a549.webp" width="100%" alt="Editorial Law Firm Website — Serif Design, Case Results and Intake Form built by Claude Opus 5.5 and Claude Sonnet 5.5"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/editorial-law-firm-website?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

A two-page website for a small litigation and employment law firm, built to read like a serious publication rather than a brochure. The home page runs as a set of numbered sections: a masthead hero with an oversized high-contrast serif headline and a ledger of three firm figures, six practice areas with what each covers and its typical outcome, case results set as large figures on a dark ground, attorney profiles with monogram avatars, education and bar admissions, a four-step consultation intake, an insights list that opens inline, a fee table with an FAQ, and a contact block that shows whether the office is open right now. The second page goes deep on each practice area with a sticky index that tracks your position as you read. It suits small law practices, solo attorneys, and other professional services that sell judgement and track record: tax advisers, mediators, consultancies, architects. The look is warm paper, near-black ink and a single oxblood accent, with hairline rules, small mono labels and real photographs of offices, corridors, libraries and documents treated in a muted, slightly desaturated way and captioned like figures in a report. People's faces never appear; attorneys are shown as typographic monograms. Motion is quiet: headlines rise out of a mask, figures count up once, links draw their underline, and everything stops under reduced-motion settings. The intake form validates each step, shows a review screen and ends in a success state with a reference number, all in the browser. To adapt it, change the firm name, the practice focus, the city and the clients you serve; the prompt asks the builder to rewrite every headline, figure, profile and answer to match, and to keep all copy in one content file so later edits stay simple.

| | |
|---|---|
| Category | [Local Business & Services](../../README.md#local-business--services) |
| Site type | [Landing Page](../../types/landing-page.md) |
| Style | [Editorial](../../styles/editorial.md), [Minimal](../../styles/minimal.md) |
| Effects | Scroll Animation, Parallax, Micro-interactions |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + motion + lucide-react |
| Pages | 2 |
| Built with | <img src="https://vibefather.ai/icons/tools/claude.svg" width="13" height="13" alt=""> [Claude Opus 5.5](../../models/claude-opus-5-5.md) in Cursor, <img src="https://vibefather.ai/icons/tools/claude.svg" width="13" height="13" alt=""> [Claude Sonnet 5.5](../../models/claude-sonnet-5-5.md) in Cursor |
| Access | Free for personal and non-commercial use (CC BY-NC 4.0) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/editorial-law-firm-website?case=1e98ec9c-c2c2-4fbc-9355-ca6e2a3c5877&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/editorial-law-firm-website/1e98ec9c-c2c2-4fbc-9355-ca6e2a3c5877/shot_desktop.dfb96e8ee8.webp" width="100%" alt="Editorial Law Firm Website — Employment law firm, built by Claude Opus 5.5 in Cursor"></a><br>
<b>Employment law firm</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/claude.svg" width="12" height="12" alt="">&nbsp;Claude Opus 5.5 in Cursor · <a href="https://vibefather.ai/templates/editorial-law-firm-website?case=1e98ec9c-c2c2-4fbc-9355-ca6e2a3c5877&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/editorial-law-firm-website?case=0f3b0c66-62c5-417b-8e5a-b292c751e382&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/editorial-law-firm-website/0f3b0c66-62c5-417b-8e5a-b292c751e382/shot_desktop.1ac22a3324.webp" width="100%" alt="Editorial Law Firm Website — Immigration &amp; family practice, built by Claude Sonnet 5.5 in Cursor"></a><br>
<b>Immigration &amp; family practice</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/claude.svg" width="12" height="12" alt="">&nbsp;Claude Sonnet 5.5 in Cursor · <a href="https://vibefather.ai/templates/editorial-law-firm-website?case=0f3b0c66-62c5-417b-8e5a-b292c751e382&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Firm name | Wrenfield & Osei |
| `[PRACTICE_FOCUS]` | Practice focus | litigation and employment law |
| `[CITY]` | City | Portland, Oregon |
| `[CLIENTS]` | Who the firm represents | employees, executives and growing companies |

## How to use it

1. Copy [prompt.md](prompt.md), or run `npx vibefather add editorial-law-firm-website` in your project.
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- A solo employment mediator: set BRAND to your name, PRACTICE_FOCUS to workplace mediation, and rewrite the six practice areas and fee table for mediation sessions and hourly rates.
- A tax advisory firm: keep the editorial layout, set CLIENTS to owner-managed businesses, and replace case results with settlement figures and the fee table with engagement models.
- An architecture studio: use the numbered sections for project types, swap attorney monograms for studio principals, and turn case results into built-area and project figures.
- An immigration and family practice: set PRACTICE_FOCUS to immigration and family law, rewrite the intake matter types, and change the bar admissions and insights to match your jurisdictions.

## FAQ

### What is included in the Editorial Law Firm Website template?
The Editorial Law Firm Website template is a two-page site. The home page has a masthead hero with a ledger of three firm figures, six practice areas, case results as large figures, attorney profiles with monogram avatars, a four-step consultation intake with a review screen and reference number, an insights list, a fee table with FAQ and a contact block showing whether the office is open. The second page covers each practice area with a sticky index.

### How do I change the firm name, city and practice focus in the Editorial Law Firm Website?
Set the BRAND, PRACTICE_FOCUS, CITY and CLIENTS variables before you build. The Editorial Law Firm Website prompt asks the AI agent to rewrite every headline, figure, attorney profile, case result, intake matter type, insight and FAQ answer to match those values, and to keep all copy in one content file so later edits stay simple. Change all four together, because the practice areas and case results follow the focus.

### Is the Editorial Law Firm Website template free to use?
The Editorial Law Firm Website template is free. Its prompt and DESIGN.md are free for personal, non-commercial use under CC BY-NC 4.0. Commercial use, including building a site for a paying client, needs Pro. The two live demos, an employment law firm and an immigration and family practice, were built with Claude Opus 5.5 and Claude Sonnet 5.5 in Cursor.

### How does the consultation intake form work on the Editorial Law Firm Website?
The consultation intake on the Editorial Law Firm Website is a four-step form that runs entirely in the browser. It asks about the matter, your details and your contact information, validates each step before you continue, shows a review screen and ends in a success state with a reference number. No backend is involved, so connect it to your own form service or email if you need to receive submissions.

### Can I adapt the Editorial Law Firm Website for a mediator, tax adviser or architecture practice?
The Editorial Law Firm Website suits any professional service that sells judgement and track record. The template description names tax advisers, mediators, consultancies and architects alongside small law practices and solo attorneys. Set BRAND and CITY, change PRACTICE_FOCUS to your discipline, rewrite the six practice areas, case results and fee table for your work, and keep the editorial type and numbered sections.

### How do I build an editorial law firm website template with AI?
Copy the prompt from this page or run npx vibefather add editorial-law-firm-website, replace [BRAND], [PRACTICE_FOCUS], [CITY] and [CLIENTS] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demos were built from exactly that text.

### Which AI model built the Editorial Law Firm Website template demo?
The Employment law firm case was built by Claude Opus 5.5 in Cursor; the Immigration & family practice case was built by Claude Sonnet 5.5 in Cursor. Each build used the published prompt with nothing added, so you can compare the models side by side.

### What tech stack and pages does the Editorial Law Firm Website template use?
Editorial Law Firm Website is a 2-page website template tailored for lead generation and bookings & reservations, built with React, Tailwind CSS and Motion and scroll animation, parallax and micro-interactions. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Can I use the Editorial Law Firm Website template for a client or a business?
The Editorial Law Firm Website template prompt and DESIGN.md are free for personal, non-commercial projects under CC BY-NC 4.0. Client work and commercial use need VibeFather Pro, which also includes the source code of the live demo.

### Does the Editorial Law Firm Website template work on mobile?
Yes. Every Editorial Law Firm Website build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All templates](../../README.md) · [More Local Business & Services](../../README.md#local-business--services) · [Editorial Law Firm Website on VibeFather](https://vibefather.ai/templates/editorial-law-firm-website?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
