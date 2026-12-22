# Private Tutor Website

> A personal tutoring site with subject guidance, sample progress, clear packages, and intro-call scheduling.

<a href="https://vibefather.ai/templates/private-tutor-website?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/private-tutor-website/ee8ccfb1-719e-4bd6-a57b-f9175932b310/webp.4bf9e3b364.webp" width="100%" alt="Private Tutor Website — Private Tutor Website with Booking Calendar built by Kimi K3.1 Pro and DeepSeek V4.1 Flash"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/private-tutor-website?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

Private Tutor Website is a warm, credible one-person tutoring site for independent teachers who want their first impression to feel as thoughtful as their lessons. It gives families and adult learners one clear path through subjects and levels, the teaching process, sample progress, prices, availability, and a free introductory-call request. The experience is personal without relying on inflated claims: the tutor is visible, practical details are specific, and every sample outcome is labeled as illustrative.

The design combines an editorial serif with a crisp sans serif, chalk-white surfaces, midnight ink, periwinkle, and a restrained apricot accent. A spacious working portrait anchors the hero, while a consistent set of fictional tutoring photographs brings the teaching approach to life. Subject tabs and level rows make expertise easy to scan. Four process steps explain what happens before, during, and after a session. Package cards feed the visitor's selection into a rolling availability calendar, where choosing a day and time carries directly into the booking form.

The defaults introduce Mara Ellison Tutoring, an invented mathematics and physics practice for high school students in Cambridge, Massachusetts. Six variables change the brand, tutor, subjects, audience, location, and hourly rate; dependent lesson descriptions, packages, contact details, and calls to action are rewritten with them. The alternate case turns the same layout into a writing and study-skills practice. Filtering, calendar navigation, field validation, local draft persistence, and the confirmation state all run in the browser. No appointment is presented as real, making the finished site suitable for static hosting while providing a complete front-end foundation for a tutor's own booking workflow.

| | |
|---|---|
| Category | [Portfolios, Studios & Blogs](../../README.md#portfolios-studios--blogs) |
| Site type | [Landing Page](../../types/landing-page.md), [Personal Site](../../types/personal.md) |
| Style | [Editorial](../../styles/editorial.md), [Minimal](../../styles/minimal.md) |
| Effects | Micro-interactions, Scroll Animation |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + motion + lucide-react |
| Pages | 1 |
| Built with | <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/kimi.svg"><img src="https://vibefather.ai/icons/tools/kimi.svg" width="13" height="13" alt=""></picture> [Kimi K3.1 Pro](../../models/kimi-k3-1-pro.md) in Kimi Code, <img src="https://vibefather.ai/icons/tools/deepseek.svg" width="13" height="13" alt=""> [DeepSeek V4.1 Flash](../../models/deepseek-v4-1-flash.md) in DeepSeek Harness |
| Access | Free for personal and non-commercial use (CC BY-NC 4.0) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/private-tutor-website?case=ee8ccfb1-719e-4bd6-a57b-f9175932b310&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/private-tutor-website/ee8ccfb1-719e-4bd6-a57b-f9175932b310/shot_desktop.bb4fcc7e73.webp" width="100%" alt="Private Tutor Website — Math and physics tutor, built by Kimi K3.1 Pro in Kimi Code"></a><br>
<b>Math and physics tutor</b><br>
<sub>Built by <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/kimi.svg"><img src="https://vibefather.ai/icons/tools/kimi.svg" width="12" height="12" alt=""></picture>&nbsp;Kimi K3.1 Pro in Kimi Code · <a href="https://vibefather.ai/templates/private-tutor-website?case=ee8ccfb1-719e-4bd6-a57b-f9175932b310&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/private-tutor-website?case=b79b8198-111f-4212-855b-bacbf2f9339e&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/private-tutor-website/b79b8198-111f-4212-855b-bacbf2f9339e/shot_desktop.43e196d596.webp" width="100%" alt="Private Tutor Website — Writing and study tutor, built by DeepSeek V4.1 Flash in DeepSeek Harness"></a><br>
<b>Writing and study tutor</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/deepseek.svg" width="12" height="12" alt="">&nbsp;DeepSeek V4.1 Flash in DeepSeek Harness · <a href="https://vibefather.ai/templates/private-tutor-website?case=b79b8198-111f-4212-855b-bacbf2f9339e&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Tutoring practice name | Mara Ellison Tutoring |
| `[TUTOR_NAME]` | Tutor name | Mara Ellison |
| `[SUBJECTS]` | Subjects taught | mathematics and physics |
| `[AUDIENCE]` | Learner audience | high school students preparing for exams |
| `[LOCATION]` | Tutor location | Cambridge, Massachusetts |
| `[HOURLY_RATE]` | Single-session price | $68 |

## How to use it

1. Copy [prompt.md](prompt.md), or run `npx vibefather add private-tutor-website` in your project.
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- A solo writing coach: set SUBJECTS to essay writing and study skills, swap the math levels for drafting stages, and rewrite the sample progress notes as before-and-after drafts.
- A test-prep tutor: set AUDIENCE to exam candidates, keep the four process steps, and rename the package cards around diagnostic, practice and review sessions.
- A music teacher: set SUBJECTS to piano and theory, replace the progress examples with practice milestones, and link the intro-call form to your own scheduling.
- An adult learner tutor: set AUDIENCE to adult professionals, rewrite the parent guidance into career-focused notes, and adjust the hourly rate and package totals.

## FAQ

### Is there a free home tutor website template I can build with AI?
The Private Tutor Website template on VibeFather is free. Its prompt and DESIGN.md are free for personal, non-commercial use under CC BY-NC 4.0, so you can build your own tutor site with an AI coding agent at no cost. Commercial or client use requires Pro, which also gives you the source code of the demos.

### What should I change first in the Private Tutor Website template?
Start with the six variables: BRAND, TUTOR_NAME, SUBJECTS, AUDIENCE, LOCATION and HOURLY_RATE. The template rewrites dependent lesson descriptions, packages, contact details and calls to action from those values. Then check the subject tabs, the sample progress section and the package cards against your own practice, and confirm that every sample outcome is still labeled as illustrative.

### How does the availability calendar and free intro-call booking work?
The Private Tutor Website template includes a rolling sample availability calendar generated in the browser. A visitor picks a package, chooses a day and time from the calendar, and that selection carries into the intro-call request form. Field validation, local draft persistence and the confirmation state all run client-side, so no appointment is real and the site can be hosted as static files.

### Can the Private Tutor Website template be adapted for a writing tutor or a different subject?
Yes. The template's alternate demo is a writing and study-skills practice, built from the same layout with different values. To adapt it, set SUBJECTS to your own subjects, rewrite the subject and level records, and update the tutor bio, sample outcomes, packages, FAQs and contact details. The prompt asks for every dependent piece of copy to be rewritten when variables change.

### Where can I see private tutor website examples built from this prompt?
Two live demos of the Private Tutor Website template are published on the page: a math and physics tutor built by Kimi K3.1 Pro with Kimi Code, and a writing and study tutor built by DeepSeek V4.1 Flash with DeepSeek Harness. Each demo shows the full single-page experience, including subject tabs, the four process steps, sample progress, packages and the availability calendar.

### How do I build a private tutor website template with AI?
Copy the prompt from this page or run npx vibefather add private-tutor-website, replace [BRAND], [TUTOR_NAME], [SUBJECTS] and [AUDIENCE] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demos were built from exactly that text.

### Which AI model built the Private Tutor Website template demo?
The Math and physics tutor case was built by Kimi K3.1 Pro in Kimi Code; the Writing and study tutor case was built by DeepSeek V4.1 Flash in DeepSeek Harness. Each build used the published prompt with nothing added, so you can compare the models side by side.

### What tech stack and pages does the Private Tutor Website template use?
Private Tutor Website is a single-page website template tailored for teaching & explaining and bookings & reservations, built with React, Tailwind CSS and Motion and micro-interactions and scroll animation. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Can I use the Private Tutor Website template for a client or a business?
The Private Tutor Website template prompt and DESIGN.md are free for personal, non-commercial projects under CC BY-NC 4.0. Client work and commercial use need VibeFather Pro, which also includes the source code of the live demo.

### Does the Private Tutor Website template work on mobile?
Yes. Every Private Tutor Website build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All templates](../../README.md) · [More Portfolios, Studios & Blogs](../../README.md#portfolios-studios--blogs) · [Private Tutor Website on VibeFather](https://vibefather.ai/templates/private-tutor-website?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
