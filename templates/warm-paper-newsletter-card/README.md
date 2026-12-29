# Warm Paper Newsletter Card

> Editorial warm linen newsletter card with terracotta wax-seal emblem, selectable topic chips, live validation, and stamp confirmation.

<a href="https://vibefather.ai/templates/warm-paper-newsletter-card?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/warm-paper-newsletter-card/8a56f9ed-a5bb-46b6-8b1d-632b63bf3c3b/webp.dc3c85307e.webp" width="100%" alt="Warm Paper Newsletter Card — Editorial Wax-Seal Newsletter Signup Card built by Claude Opus 5.6"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/warm-paper-newsletter-card?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

Warm Paper Newsletter Card is a tactile, high-conversion editorial subscription component framed centered on a uniform warm linen parchment studio canvas. Built without surrounding publication headers, marketing hero sections, or footers, the refined ivory stationery card opens with a handcrafted terracotta wax-seal SVG medallion, graceful serif editorial typography, and three interactive topic and cadence chips — Weekly Essay, Design Tokens, and Case Notes — that readers can toggle with soft detent feedback. Beneath sits a responsive, crisp email input field offering calm real-time format validation, a helpful inline quick-fill sample option for immediate live testing, and a tactile terracotta Subscribe action button. Submitting a valid address launches a gratifying stamped-envelope wax-seal confirmation state: the card folds smoothly into a bespoke sealed letter receipt displaying the embossed wax crest, chosen topics, subscribed address, and a quiet Reset button to replay the ritual, accompanied by a gentle gesture-gated Web Audio paper-rustle and wax-stamp thump. Engineered in React, TypeScript, and Tailwind CSS with self-hosted Cormorant Garamond, Inter, and IBM Plex Mono fonts and zero external network calls, it tucks audio mute, stationery Controls, and a clean copyable shadcn and Tailwind React TypeScript component snippet into a collapsed bottom-right corner capsule marked with data-vf-stage-chrome.

| | |
|---|---|
| Category | [Portfolios, Studios & Blogs](../../README.md#portfolios-studios--blogs) |
| Site type | [Landing Page](../../types/landing-page.md), [Blog](../../types/blog.md) |
| Style | [Warm](../../styles/warm.md), [Editorial](../../styles/editorial.md), [Minimal](../../styles/minimal.md) |
| Effects | Micro-interactions, Tactile Sound |
| Stack | Vite 6 + React 19 + TypeScript + Tailwind CSS 4 + lucide-react + @tailwindcss/vite |
| Pages | 1 |
| Built with | <img src="https://vibefather.ai/icons/tools/claude.svg" width="13" height="13" alt=""> [Claude Opus 5.6](../../models/claude-opus-5-6.md) in Claude Code |
| Access | Free for personal and non-commercial use (CC BY-NC 4.0) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/warm-paper-newsletter-card?case=8a56f9ed-a5bb-46b6-8b1d-632b63bf3c3b&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/warm-paper-newsletter-card/8a56f9ed-a5bb-46b6-8b1d-632b63bf3c3b/shot_desktop.f27a2d693e.webp" width="100%" alt="Warm Paper Newsletter Card — Design craft letter signup, built by Claude Opus 5.6 in Claude Code"></a><br>
<b>Design craft letter signup</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/claude.svg" width="12" height="12" alt="">&nbsp;Claude Opus 5.6 in Claude Code · <a href="https://vibefather.ai/templates/warm-paper-newsletter-card?case=8a56f9ed-a5bb-46b6-8b1d-632b63bf3c3b&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Fictional Editorial Publication Name | Loom & Margin |
| `[NEWSLETTER_TITLE]` | Newsletter Card Heading | The Quiet Craft Dispatch |
| `[DISPATCH_TAG]` | Stationery Edition Tag | LETTER NO. 18 · FREE |
| `[CTA_LABEL]` | Subscribe Action Button Copy | Subscribe |

## How to use it

1. Copy [prompt.md](prompt.md), or run `npx vibefather add warm-paper-newsletter-card` in your project.
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- An independent design studio: set the brand to your practice, rename the topic chips to studio notes, process posts and client work, and link the form to your mailing list.
- A paid newsletter writer: change the edition tag to your issue cadence, swap the chips for your regular sections, and route the Subscribe button to your subscription checkout.
- A product team running a launch waitlist: replace the newsletter title with the launch name, retitle the chips as product updates, and connect the email field to your waitlist tool.
- A print or stationery shop: set the brand to your imprint, keep the wax-seal motif, and offer chips for new releases, restocks and behind-the-scenes notes.

## FAQ

### Is the Warm Paper Newsletter Card template free to use for my own newsletter?
The Warm Paper Newsletter Card template is free for personal, non-commercial use, and its prompt and DESIGN.md are released under CC BY-NC 4.0. Commercial or client work needs Pro, which also unlocks the full prompt and the demo source code. The template ships as a single-page component with no backend, so you connect the email field to your own mailing list provider.

### Does the Warm Paper Newsletter Card actually send subscribers to my mailing list?
No. The Warm Paper Newsletter Card template is a front-end component with no backend and no external network calls. Submitting a valid address plays the stamped-envelope confirmation locally and stores nothing. To collect real signups, point the submit action at your email provider's form endpoint or a serverless function, and keep the existing validation and confirmation state.

### What can I change on the Warm Paper Newsletter Card without breaking the layout?
The Warm Paper Newsletter Card template exposes four variables: the brand name, the newsletter title, the stationery edition tag, and the Subscribe button label. The three topic chips, the wax-seal emblem, the validation messages and the confirmation heading are written into the content file, so edit them there and keep the same tone and length so the card footprint stays stable.

### Can I turn off the paper-rustle and wax-stamp sounds on the newsletter card?
Yes. The Warm Paper Newsletter Card template synthesizes its sounds in the browser with the Web Audio API and only starts them after a user gesture. A mute toggle sits in the collapsed corner capsule, and the Controls popover also lets you switch the wax seal motif, fill a sample email instantly, or reset the card.

### Can I drop the Warm Paper Newsletter Card into an existing site instead of using it as a standalone page?
The Warm Paper Newsletter Card template is built as a standalone centered card on a plain warm linen canvas, with no header, hero or footer, so it works well as a section inside a longer page. The corner capsule includes a Code drawer that exports a copy-ready React and Tailwind CSS snippet you can paste into an existing project.

### How do I build a warm paper newsletter card website template with AI?
Copy the prompt from this page or run npx vibefather add warm-paper-newsletter-card, replace [BRAND], [NEWSLETTER_TITLE], [DISPATCH_TAG] and [CTA_LABEL] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demo was built from exactly that text.

### Which AI model built the Warm Paper Newsletter Card website template demo?
The Design craft letter signup case was built by Claude Opus 5.6 in Claude Code. Each build used the published prompt with nothing added.

### What tech stack and pages does the Warm Paper Newsletter Card website template use?
Warm Paper Newsletter Card is a single-page website template tailored for waitlists & signups and lead generation, built with React and Tailwind CSS and micro-interactions and tactile sound. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Can I use the Warm Paper Newsletter Card website template for a client or a business?
The Warm Paper Newsletter Card website template prompt and DESIGN.md are free for personal, non-commercial projects under CC BY-NC 4.0. Client work and commercial use need VibeFather Pro, which also includes the source code of the live demo.

### Does the Warm Paper Newsletter Card website template work on mobile?
Yes. Every Warm Paper Newsletter Card build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All templates](../../README.md) · [More Portfolios, Studios & Blogs](../../README.md#portfolios-studios--blogs) · [Warm Paper Newsletter Card on VibeFather](https://vibefather.ai/templates/warm-paper-newsletter-card?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
