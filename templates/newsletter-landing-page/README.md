# Newsletter Landing Page

> Sign-up page for a writer's newsletter with the author's portrait, issue previews, reader quotes, an archive and a sticky subscribe form.

<a href="https://vibefather.ai/templates/newsletter-landing-page?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/newsletter-landing-page/be54a155-c4e3-49ab-8a79-efd076ceaa8d/webp.eab0805d00.webp" width="100%" alt="Newsletter Landing Page — Newsletter Page with Archive built by DeepSeek V4.1 Flash and GLM-5.3"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/newsletter-landing-page?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

A single-page sign-up page for a writer's newsletter: the name and one-line promise beside a subscribe form and three proof points, the three latest issues previewed as readable cards, a subscriber figure with a plain sample-data note, four reader testimonials, a ten-issue archive list, a 'what lands in your inbox' section and an unsubscribe promise — with a sticky subscribe bar that follows once the hero form scrolls away. The default content follows an invented letter about the craft of small software teams, written every Tuesday at 6am by an invented author, but the page suits any newsletter: change the name, author, topic, cadence and subscriber figure and every section still reads true. The subscribe form validates inline, confirms with a small welcome card and remembers the reader in the browser — nothing is submitted anywhere. The look is paper editorial: warm paper, deep brown-black ink, one muted red accent for links and the form, Newsreader for both display and body with a Space Mono eyebrow voice, drop caps on issue previews and an envelope-styled latest-issue card with a drawn stamp. To adapt it, swap the variables and rewrite the copy in one content file; issues, quotes and archive all read from it.

| | |
|---|---|
| Category | [Portfolios, Studios & Blogs](../../README.md#portfolios-studios--blogs) |
| Site type | [Personal Site](../../types/personal.md) |
| Style | [Editorial](../../styles/editorial.md), [Minimal](../../styles/minimal.md) |
| Effects | Scroll Animation, Micro-interactions |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + motion + lucide-react |
| Pages | 1 |
| Built with | <img src="https://vibefather.ai/icons/tools/deepseek.svg" width="13" height="13" alt=""> [DeepSeek V4.1 Flash](../../models/deepseek-v4-1-flash.md) in DeepSeek Harness, <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/zcode.svg"><img src="https://vibefather.ai/icons/tools/zcode.svg" width="13" height="13" alt=""></picture> [GLM-5.3](../../models/glm-5-3.md) in ZCode |
| Access | Free for personal and non-commercial use (CC BY-NC 4.0) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/newsletter-landing-page?case=be54a155-c4e3-49ab-8a79-efd076ceaa8d&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/newsletter-landing-page/be54a155-c4e3-49ab-8a79-efd076ceaa8d/shot_desktop.b821aa1248.webp" width="100%" alt="Newsletter Landing Page — Rail travel newsletter, built by DeepSeek V4.1 Flash in DeepSeek Harness"></a><br>
<b>Rail travel newsletter</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/deepseek.svg" width="12" height="12" alt="">&nbsp;DeepSeek V4.1 Flash in DeepSeek Harness · <a href="https://vibefather.ai/templates/newsletter-landing-page?case=be54a155-c4e3-49ab-8a79-efd076ceaa8d&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/newsletter-landing-page?case=22ff8f0c-a2ed-4776-85bc-476994c677bc&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/newsletter-landing-page/22ff8f0c-a2ed-4776-85bc-476994c677bc/shot_desktop.ce0d643709.webp" width="100%" alt="Newsletter Landing Page — Software-craft newsletter, built by GLM-5.3 in ZCode"></a><br>
<b>Software-craft newsletter</b><br>
<sub>Built by <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/zcode.svg"><img src="https://vibefather.ai/icons/tools/zcode.svg" width="12" height="12" alt=""></picture>&nbsp;GLM-5.3 in ZCode · <a href="https://vibefather.ai/templates/newsletter-landing-page?case=22ff8f0c-a2ed-4776-85bc-476994c677bc&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Newsletter name | The Margin Note |
| `[AUTHOR]` | Author | June Okafor |
| `[TOPIC]` | What it's about | the craft of small software teams |
| `[CADENCE]` | Cadence | Tuesdays, 6am |
| `[SUBS]` | Subscriber figure | 11,204 |

## How to use it

1. Copy [prompt.md](prompt.md), or run `npx vibefather add newsletter-landing-page` in your project.
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- A food writer launching a Sunday recipe letter: set BRAND to the letter's name, TOPIC to home cooking, CADENCE to Sundays, and swap the issue previews for three recent recipes.
- A solo consultant building a personal-brand newsletter: set AUTHOR to your name, rewrite the about section around your practice, and replace the archive with past client-facing essays.
- A local bike shop running a route-and-repair letter: set TOPIC to gravel routes and maintenance, change the quotes to customer notes, and point the subscribe form at the shop's mailing list.
- A photographer sending a monthly field journal: set CADENCE to the first of the month, rewrite the inbox section around photo sets, and change SUBS to a sample reader figure.

## FAQ

### Is there a free newsletter landing page template I can build with AI?
The Newsletter Landing Page is a free VibeFather template: its prompt and DESIGN.md are free for personal, non-commercial use under CC BY-NC 4.0. You can run the prompt in an AI coding agent and get the single-page sign-up site with issue previews, reader quotes, an archive and a sticky subscribe form. Commercial or client use needs Pro.

### What should I change first in the Newsletter Landing Page template?
Start with the five variables in the content file: set BRAND to your newsletter name, AUTHOR to your name, TOPIC to the one phrase your letter is about, CADENCE to the day and time you send, and SUBS to a sample subscriber figure. Then rewrite the three issue previews, four reader quotes and ten-issue archive so they match your writing.

### How does the subscribe form work if there is no backend?
The subscribe form on the Newsletter Landing Page validates the email inline, shows a small welcome card and remembers the reader in the browser through localStorage. Nothing is submitted anywhere, so to collect real addresses you connect the form to your own mailing list provider or form endpoint after generating the site.

### Can I adapt the Newsletter Landing Page for a travel or industry newsletter instead of software writing?
Yes. The default content follows an invented letter about the craft of small software teams, but every section reads from one content file. Change BRAND, AUTHOR, TOPIC, CADENCE and SUBS, then rewrite the issue previews, quotes and archive for your subject. The live demos include a rail travel newsletter built from the same prompt.

### Which AI coding tools can build the Newsletter Landing Page template?
The published demos were built by GLM-5.3 in ZCode and DeepSeek V4.1 Flash in DeepSeek Harness. The prompt is written for any AI coding agent that can scaffold a Vite and React project, including Claude Code, Codex, Cursor, GitHub Copilot, Windsurf and Gemini CLI. You can also add the template with npx vibefather add newsletter-landing-page.

### How do I build a newsletter landing page website template with AI?
Copy the prompt from this page or run npx vibefather add newsletter-landing-page, replace [BRAND], [AUTHOR], [TOPIC] and [CADENCE] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demos were built from exactly that text.

### Which AI model built the Newsletter Landing Page website template demo?
The Rail travel newsletter case was built by DeepSeek V4.1 Flash in DeepSeek Harness; the Software-craft newsletter case was built by GLM-5.3 in ZCode. Each build used the published prompt with nothing added, so you can compare the models side by side.

### What tech stack and pages does the Newsletter Landing Page website template use?
Newsletter Landing Page is a single-page website template tailored for personal branding, built with React, Tailwind CSS and Motion and scroll animation and micro-interactions. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Can I use the Newsletter Landing Page website template for a client or a business?
The Newsletter Landing Page website template prompt and DESIGN.md are free for personal, non-commercial projects under CC BY-NC 4.0. Client work and commercial use need VibeFather Pro, which also includes the source code of the live demo.

### Does the Newsletter Landing Page website template work on mobile?
Yes. Every Newsletter Landing Page build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All templates](../../README.md) · [More Portfolios, Studios & Blogs](../../README.md#portfolios-studios--blogs) · [Newsletter Landing Page on VibeFather](https://vibefather.ai/templates/newsletter-landing-page?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
