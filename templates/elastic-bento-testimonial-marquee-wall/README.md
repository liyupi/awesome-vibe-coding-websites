# Elastic Bento Testimonial Marquee Wall

> Dual-row counter-scrolling tonal bento quote showcase with velocity-damped hover glide, spotlight lift, and metric filter pills.

<a href="https://vibefather.ai/templates/elastic-bento-testimonial-marquee-wall?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/elastic-bento-testimonial-marquee-wall/9c50dedf-cc8f-4183-80bc-c7daab3efdea/webp.fecdbe10c0.webp" width="100%" alt="Elastic Bento Testimonial Marquee Wall — Dual-Row Bento Testimonial Marquee Widget built by Claude Opus 5.6"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/elastic-bento-testimonial-marquee-wall?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

This standalone social-proof component transforms customer testimonials into an expressive tonal bento marquee card ready to drop into SaaS landing pages, pricing sections, or product launch hubs. Framed on a pure uniform lilac-tinted porcelain studio canvas with zero surrounding headers, sidebars, or marketing footers, the widget opens directly in its signature gliding state: two counter-scrolling horizontal tracks of asymmetric bento quote cards drifting effortlessly in opposite directions beneath soft edge fade masks. Driven by a smooth requestAnimationFrame velocity engine rather than abrupt CSS animation pauses, hovering over either track gently decelerates motion to a cushioned silk glide while elevating the focused quote card with a crisp violet-coral spotlight ring and softening neighboring cards for effortless reading. Each card pairs a concise fictional customer quote with a bespoke geometric inline-SVG avatar emblem, verified indicator, author role, and a high-contrast tonal outcome metric badge. Visitors can click interactive category pills across All, Velocity, Reliability, and Craft to spotlight matching impact metrics, or click any quote card to pin a full spotlight preview bar cleanly inside the component frame. Built with Bricolage Grotesque display accents, Plus Jakarta Sans body copy, and JetBrains Mono metrics, the card stays crisp across 1440px desktop and 390px mobile viewports. Optional studio controls—motion speed preset, synthesized Web Audio click mute, and a copyable React and Tailwind TSX code drawer—sit neatly in a bottom-right corner pill tagged with data-vf-stage-chrome.

| | |
|---|---|
| Category | [SaaS, AI & App Sites](../../README.md#saas-ai--app-sites) |
| Site type | [SaaS](../../types/saas.md), [Landing Page](../../types/landing-page.md) |
| Style | [Dynamic Tonal Pill UI](../../styles/tonal-expressive.md), [Bento Grid](../../styles/bento.md), [Playful](../../styles/playful.md) |
| Effects | Marquee, Micro-interactions, Tactile Sound |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + lucide-react |
| Pages | 1 |
| Built with | <img src="https://vibefather.ai/icons/tools/claude.svg" width="13" height="13" alt=""> [Claude Opus 5.6](../../models/claude-opus-5-6.md) in Claude Code |
| Access | Free for personal and non-commercial use (CC BY-NC 4.0) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/elastic-bento-testimonial-marquee-wall?case=9c50dedf-cc8f-4183-80bc-c7daab3efdea&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/elastic-bento-testimonial-marquee-wall/9c50dedf-cc8f-4183-80bc-c7daab3efdea/shot_desktop.bb8f04546f.webp" width="100%" alt="Elastic Bento Testimonial Marquee Wall — Design workflow platform, built by Claude Opus 5.6 in Claude Code"></a><br>
<b>Design workflow platform</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/claude.svg" width="12" height="12" alt="">&nbsp;Claude Opus 5.6 in Claude Code · <a href="https://vibefather.ai/templates/elastic-bento-testimonial-marquee-wall?case=9c50dedf-cc8f-4183-80bc-c7daab3efdea&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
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

1. Copy [prompt.md](prompt.md), or run `npx vibefather add elastic-bento-testimonial-marquee-wall` in your project.
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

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

### How do I build an elastic bento testimonial marquee wall website template with AI?
Copy the prompt from this page or run npx vibefather add elastic-bento-testimonial-marquee-wall, replace [BRAND], [RATING_SUMMARY], [HEADLINE_TAG] and [PRIMARY_CATEGORY] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demo was built from exactly that text.

### Which AI model built the Elastic Bento Testimonial Marquee Wall website template demo?
The Design workflow platform case was built by Claude Opus 5.6 in Claude Code. Each build used the published prompt with nothing added.

### What tech stack and pages does the Elastic Bento Testimonial Marquee Wall website template use?
Elastic Bento Testimonial Marquee Wall is a single-page website template tailored for product launches and lead generation, built with React and Tailwind CSS and marquee, micro-interactions and tactile sound. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Can I use the Elastic Bento Testimonial Marquee Wall website template for a client or a business?
The Elastic Bento Testimonial Marquee Wall website template prompt and DESIGN.md are free for personal, non-commercial projects under CC BY-NC 4.0. Client work and commercial use need VibeFather Pro, which also includes the source code of the live demo.

### Does the Elastic Bento Testimonial Marquee Wall website template work on mobile?
Yes. Every Elastic Bento Testimonial Marquee Wall build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All templates](../../README.md) · [More SaaS, AI & App Sites](../../README.md#saas-ai--app-sites) · [Elastic Bento Testimonial Marquee Wall on VibeFather](https://vibefather.ai/templates/elastic-bento-testimonial-marquee-wall?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
