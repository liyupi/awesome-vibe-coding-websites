# Elastic Bento Testimonial Marquee Wall

> Dual-row counter-scrolling tonal bento quote showcase with velocity-damped hover glide, spotlight lift, and metric filter pills.

<a href="https://vibefather.ai/components/elastic-bento-testimonial-marquee-wall?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/elastic-bento-testimonial-marquee-wall/9c50dedf-cc8f-4183-80bc-c7daab3efdea/webp.fecdbe10c0.webp" width="100%" alt="Elastic Bento Testimonial Marquee Wall — Dual-Row Bento Testimonial Marquee Widget built by Claude Opus 5.6"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/components/elastic-bento-testimonial-marquee-wall?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

This standalone social-proof component transforms customer testimonials into an expressive tonal bento marquee card ready to drop into SaaS landing pages, pricing sections, or product launch hubs. Framed on a pure uniform lilac-tinted porcelain studio canvas with zero surrounding headers, sidebars, or marketing footers, the widget opens directly in its signature gliding state: two counter-scrolling horizontal tracks of asymmetric bento quote cards drifting effortlessly in opposite directions beneath soft edge fade masks. Driven by a smooth requestAnimationFrame velocity engine rather than abrupt CSS animation pauses, hovering over either track gently decelerates motion to a cushioned silk glide while elevating the focused quote card with a crisp violet-coral spotlight ring and softening neighboring cards for effortless reading. Each card pairs a concise fictional customer quote with a bespoke geometric inline-SVG avatar emblem, verified indicator, author role, and a high-contrast tonal outcome metric badge. Visitors can click interactive category pills across All, Velocity, Reliability, and Craft to spotlight matching impact metrics, or click any quote card to pin a full spotlight preview bar cleanly inside the component frame. Built with Bricolage Grotesque display accents, Plus Jakarta Sans body copy, and JetBrains Mono metrics, the card stays crisp across 1440px desktop and 390px mobile viewports. Optional studio controls—motion speed preset, synthesized Web Audio click mute, and a copyable React and Tailwind TSX code drawer—sit neatly in a bottom-right corner pill tagged with data-vf-stage-chrome.

| | |
|---|---|
| Asset kind | [Standalone UI Component](../README.md) |
| Style | Dynamic Tonal Pill UI, Bento Grid, Playful |
| Effects | Marquee, Micro-interactions, Tactile Sound |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + lucide-react |
| shadcn CLI | `npx shadcn@latest add https://vibefather.ai/r/elastic-bento-testimonial-marquee-wall.json` |
| Built with | <img src="https://vibefather.ai/icons/tools/claude.svg" width="13" height="13" alt=""> [Claude Opus 5.6](../../models/claude-opus-5-6.md) in Claude Code |
| Access | Free for personal and non-commercial use (CC BY-NC 4.0) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/components/elastic-bento-testimonial-marquee-wall?case=9c50dedf-cc8f-4183-80bc-c7daab3efdea&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/elastic-bento-testimonial-marquee-wall/9c50dedf-cc8f-4183-80bc-c7daab3efdea/shot_desktop.bb8f04546f.webp" width="100%" alt="Elastic Bento Testimonial Marquee Wall — Design workflow platform, built by Claude Opus 5.6 in Claude Code"></a><br>
<b>Design workflow platform</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/claude.svg" width="12" height="12" alt="">&nbsp;Claude Opus 5.6 in Claude Code · <a href="https://vibefather.ai/components/elastic-bento-testimonial-marquee-wall?case=9c50dedf-cc8f-4183-80bc-c7daab3efdea&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Product brand name | Trellis Craft |
| `[RATING_SUMMARY]` | Verified rating badge | 4.9 / 5 · 1,240 teams |
| `[HEADLINE_TAG]` | Widget micro-title | Customer Outcomes |
| `[PRIMARY_CATEGORY]` | Default filter category | All |

## How to use it

1. Install directly with `npx shadcn@latest add https://vibefather.ai/r/elastic-bento-testimonial-marquee-wall.json`, or copy [prompt.md](prompt.md) / run `npx vibefather add elastic-bento-testimonial-marquee-wall`.
2. Replace the `[VARIABLES]` with your own brand, labels and palette.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent to adapt to React, Vue, Svelte or plain HTML. [DESIGN.md](DESIGN.md) holds the standalone tokens.

## Make it yours

- A B2B SaaS founder: set [BRAND] and [RATING_SUMMARY], then replace the ten quotes with real customer outcomes and keep the Velocity, Reliability and Craft pills matching your own metric badges.
- A product marketing lead launching a new feature: swap [HEADLINE_TAG] to Launch Results and rewrite each quote around the metric that changed for that customer.
- A design studio or agency: use the Craft filter as the default [PRIMARY_CATEGORY] and fill the cards with client praise, project outcomes and named roles.
- A developer advocate showing off an API: keep the marquee and rewrite the bento quotes as developer feedback, with outcome badges for integration time or uptime.

## FAQ

### What is the Elastic Bento Testimonial Marquee Wall and where would I drop it on a site?
The Elastic Bento Testimonial Marquee Wall is a standalone social-proof component: two counter-scrolling rows of asymmetric bento quote cards on a soft lilac studio canvas, with metric filter pills and a clickable spotlight preview. Because it ships as a single self-contained card with no header, navigation or footer around it, it drops cleanly into a SaaS landing page, a pricing section or a product launch hub.

### How do I replace the sample customer quotes and company names with my own testimonials?
The prompt keeps every brand value, the ten fictional customer quotes, the categories and the metric tags in one content file, so you edit that file rather than the layout. Set [BRAND] to your product name, [RATING_SUMMARY] to your real verified rating, [HEADLINE_TAG] to a short label such as Customer Outcomes, and swap each quote, author role, company and outcome metric badge for your own.

### How does the hover glide and spotlight effect work on the testimonial marquee?
The Elastic Bento Testimonial Marquee Wall drives both rows with a smooth animation loop that eases the scroll speed down from full pace to a slow glide when you hover a track, instead of stopping the cards abruptly. The card under your pointer lifts slightly with a violet ring while the neighbouring cards soften, so one quote is easy to read while the rest stay visible.

### Can I filter the testimonials by outcome, and what do the category pills do?
The Elastic Bento Testimonial Marquee Wall has four filter pills across the top of the card: All, Velocity, Reliability and Craft. Selecting Velocity, Reliability or Craft dims the non-matching quote cards and highlights the ones carrying that metric badge, and clicking any quote pins a full spotlight preview bar inside the card frame. [PRIMARY_CATEGORY] sets which filter is active on load.

### Is the Elastic Bento Testimonial Marquee Wall free, and what do I get with the prompt?
The Elastic Bento Testimonial Marquee Wall is a free template, and its prompt plus the DESIGN.md are free for personal, non-commercial use under CC BY-NC 4.0. Commercial and client work needs Pro, which also unlocks the full prompt and the demo source code. The live demo was built by Claude Opus 5.6 in Claude Code, and you can add the template with the VibeFather CLI command.

### How do I install or reuse the Elastic Bento Testimonial Marquee Wall UI component in my project?
Run npx shadcn@latest add https://vibefather.ai/r/elastic-bento-testimonial-marquee-wall.json for direct React + Tailwind integration, or copy the prompt (npx vibefather add elastic-bento-testimonial-marquee-wall) and replace [BRAND], [RATING_SUMMARY], [HEADLINE_TAG] and [PRIMARY_CATEGORY] inside Claude Code, Cursor, or Codex.

### Does Elastic Bento Testimonial Marquee Wall work with Vue, Svelte, Ant Design, or non-shadcn apps?
Yes. Alongside React/Tailwind source and shadcn Registry JSON, Elastic Bento Testimonial Marquee Wall includes a framework-agnostic prompt and Google Labs DESIGN.md tokens so any AI coding agent can adapt the exact physics, surfaces, and states to your stack.

### Can I use Elastic Bento Testimonial Marquee Wall in personal and commercial projects?
Elastic Bento Testimonial Marquee Wall's live demo, prompt, DESIGN.md, and shadcn Registry endpoint are free for personal non-commercial projects under CC BY-NC 4.0. Commercial apps and client delivery require VibeFather Pro.

---

[← All assets](../../README.md) · [All UI components](../README.md) · [Elastic Bento Testimonial Marquee Wall on VibeFather](https://vibefather.ai/components/elastic-bento-testimonial-marquee-wall?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
